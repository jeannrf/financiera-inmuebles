# Modelo de Dominio y Diagrama Entidad-Relación (ERD) — Núcleo SaaS y Motor de Cobro Recurrente

| Atributo | Valor |
|----------|-------|
| **Documento** | `MOD-NUC-01` |
| **Versión** | 1.1 — sin tipo de cambio, soles y dólares separados (`MOD-D-12`) |
| **Fecha** | 2027-01-02 (v1.0: 2026-12-31) |
| **Issue** | `FIN-7` — Diseño del Modelo Conceptual y ERD del Núcleo SaaS y Motores |
| **Alcance** | Tablas `nuc_` del núcleo (contextos `K1`–`K9`) y `mcr_` del Motor de Contratos y Cobro Recurrente |
| **Fuentes normativas** | [SRS del Núcleo](../02-srs/01-srs-nucleo-saas.md) (§2.4, §3.1.5, §3.3, §3.5, Apéndice A) y [Especificación del Motor de Cobro Recurrente](../02-srs/02-especificacion-motor-cobro-recurrente.md) (§2, §3, §5) |
| **Documentos complementarios** | [02. Diagramas de estados y actividades](02-diagramas-estados-y-actividades-nucleo.md) · [03. Diccionario semántico-ontológico de atributos](03-diccionario-semantico-ontologico-nucleo.md) |

---

## Índice

1. [Cómo leer este documento](#1-cómo-leer-este-documento)
2. [Versión ejecutiva del modelo (para el cliente)](#2-versión-ejecutiva-del-modelo-para-el-cliente)
3. [Modelo conceptual técnico: mapa de tablas](#3-modelo-conceptual-técnico-mapa-de-tablas)
4. [ERD por contexto, con explicación de cada tabla](#4-erd-por-contexto-con-explicación-de-cada-tabla)
5. [Garantías del modelo](#5-garantías-del-modelo)
6. [Decisiones de modelado tomadas en este documento](#6-decisiones-de-modelado-tomadas-en-este-documento)
7. [Lo que no se modela aquí](#7-lo-que-no-se-modela-aquí)
8. [Trazabilidad tabla → requerimientos](#8-trazabilidad-tabla--requerimientos)

---

## 1. Cómo leer este documento

### 1.1 Del diagrama de clases al ERD

El SRS del núcleo (Apéndice A.1) y el del motor (§2) traen **diagramas de clases conceptuales**: dicen qué cosas existen y
cómo se relacionan. Este documento los convierte en **tablas** de PostgreSQL. Para eso completa lo que un diagrama de
clases no necesita y una base de datos sí: claves primarias y foráneas, `organizacion_id` en todas las tablas de cliente,
tipos exactos y restricciones. Cada cambio respecto de los diagramas del SRS se justifica en la [sección 6](#6-decisiones-de-modelado-tomadas-en-este-documento).

### 1.2 Convenciones

| Convención | Significado | Fuente |
|------------|-------------|--------|
| Prefijo `nuc_` / `mcr_` | Tabla del núcleo (Capa 1) / del Motor de Cobro Recurrente (Capa 2). | SRS núcleo §3.4 punto 2 |
| `id UUID PK` | Toda tabla tiene una clave primaria UUID, salvo los catálogos globales que usan un código. | SRS núcleo A.1 |
| `organizacion_id NOT NULL` | Toda tabla con datos de un cliente lleva la organización y se protege con `FORCE ROW LEVEL SECURITY`. | `NUC-RNF-14`, `NUC-I-01` |
| `negocio_id NOT NULL` | Toda tabla cuyos datos pertenecen a un negocio lleva el negocio. | `NUC-D-12`, SRS motor §2 |
| `NUMERIC_14_2` | **`NUMERIC(14,2)`**: montos de dinero. Se escribe así porque Mermaid no admite comas dentro del tipo. | `NUC-RNF-10`, `NUC-I-14` |
| `NUMERIC_10_6` | **`NUMERIC(10,6)`**: factores y porcentajes (por ejemplo, un incremento programado). ~~Tipos de cambio~~: el modelo no guarda tipo de cambio (`MOD-D-12`). | `NUC-RNF-10` |
| `TIMESTAMPTZ` | Fecha y hora con zona horaria (los negocios operan en `America/Lima`). | `NUC-CU-20` |
| `ref_tipo` + `ref_id` | Referencia polimórfica `RefRegistro`: apunta a un registro de cualquier capa sin FK física; el servidor la valida contra el catálogo `D1`. | `NUC-D-13`, SRS núcleo §3.5 |
| `PK` / `FK` / `UK` | Clave primaria / clave foránea / restricción de unicidad. | — |
| `[PROPUESTO]` | Columna o tabla que no aparece en los diagramas del SRS y que este documento agrega para cumplir una regla del SRS. | Convención del repo |

**Columnas comunes que no se repiten en cada diagrama:** toda tabla transaccional tiene además `creado_en TIMESTAMPTZ` y
`creado_por UUID FK → nuc_usuario`. Y toda columna `organizacion_id` / `negocio_id` es FK hacia `nuc_organizacion` /
`nuc_negocio`; esas dos flechas no se dibujan en los diagramas por contexto para no saturarlos, pero sí en el
[mapa de la sección 3](#3-modelo-conceptual-técnico-mapa-de-tablas).

### 1.3 Tres tipos de tabla según su aislamiento

| Tipo | Lleva `organizacion_id` | Ejemplos | Por qué |
|------|:-----------------------:|----------|---------|
| **Catálogo global de plataforma** | No | `nuc_modulo`, `nuc_version_modulo`, `nuc_plantilla`, `nuc_permiso` | Son las piezas del software, iguales para todos los clientes; las publica el equipo. |
| **Identidad global** | No | `nuc_usuario` | Un mismo usuario puede trabajar en varias organizaciones sin duplicar su login (`NUC-D-02`). Lo que ve cada organización se controla por `nuc_membresia`. |
| **Datos del cliente** | **Sí, `NOT NULL`** | Todas las demás | Frontera absoluta de aislamiento (`NUC-RN-20`, `NUC-I-01`). |

`nuc_parametro` es el único caso mixto: un parámetro de ámbito `plataforma` (por ejemplo, el IGV) tiene
`organizacion_id` nulo y lo leen todos; uno de ámbito `organizacion` o `negocio` lo lleva lleno y queda bajo RLS.

---

## 2. Versión ejecutiva del modelo (para el cliente)

*Esta sección está pensada para presentarse al cliente piloto: usa palabras de su negocio y no muestra columnas.*

```mermaid
flowchart LR
    EMP["Su empresa"] --> NEG["Sus negocios\n(Alquileres, Inversiones)"]
    EMP --> EQ["Su equipo\n(usuarios y permisos)"]
    EMP --> PER["Personas\n(inquilinos, proveedores)"]
    NEG --> CON["Contratos\n(alquiler pactado y su historial)"]
    PER --> CON
    CON -->|"cada mes"| DEU["Cuotas por cobrar\no por pagar"]
    DEU --> PAG["Pagos con voucher"]
    PAG --> REV["Revisión del dueño"]
    REV --> DIN["Dinero confirmado\nen sus cuentas"]
    DIN --> REP["Tablero y reportes"]
    CON --> GAR["Garantías\n(dinero de terceros)"]
    GAR -.->|"nunca cuenta\ncomo ingreso"| DIN
    DEU --> ALE["Alertas\n(vencimientos, atrasos)"]
```

| Lo que usted conoce | Cómo lo guarda el sistema | Qué le garantiza |
|---------------------|---------------------------|------------------|
| Su empresa y sus negocios | Una **organización** con varios **negocios**, cada uno con su moneda y su cierre de mes | Un negocio atrasado no bloquea a los demás. |
| Sus inquilinos y proveedores | Un **directorio** donde cada persona se registra una sola vez por su DNI o RUC | No hay personas duplicadas; sus datos no se comparten con otros clientes. |
| El contrato de alquiler | Un **contrato** con su **historial de montos**: cada aumento se agrega con su fecha | Los meses pasados siempre muestran el monto que se cobró en su momento. |
| La cuota de cada mes | Una **deuda** que el sistema genera sola el día pactado | No se olvida ni se duplica ninguna cuota. |
| El voucher que le mandan | Un **pago** con su comprobante, que espera su revisión | Nada cuenta como cobrado hasta que una persona lo confirma. |
| Lo que entró al banco | Un **movimiento** en la cuenta, que no se puede editar ni borrar | Si hubo un error, se corrige con un registro de reversa y queda la huella. |
| Sus soles y sus dólares | **Cuentas separadas por moneda**: una cuenta es en soles o en dólares, nunca las dos | Lo que se cobra en soles queda en soles y lo que se cobra en dólares queda en dólares; los totales se muestran por separado y el sistema nunca los convierte. |
| La garantía del inquilino | Un **fondo de terceros**, separado de sus ingresos | La garantía nunca infla sus ganancias. |
| Los avisos | **Alertas** por vencimientos y atrasos, en la app y por correo | Se entera a tiempo, sin revisar todo a mano. |

**~~Tres~~ Cuatro promesas del modelo:**

1. **Nada se borra.** Montos, tarifas y movimientos se conservan al menos 10 años; los cambios crean un registro nuevo.
2. **El dinero de terceros no es suyo.** Las garantías se guardan aparte y no entran a su estado de resultados.
3. **Sus datos son solo suyos.** Ningún otro cliente puede ver ni deducir su información.
4. **Soles y dólares por separado.** Cada cuenta es de una sola moneda y el sistema nunca convierte: no depende de un tipo de cambio que cambia cada día.

---

## 3. Modelo conceptual técnico: mapa de tablas

Mapa de todas las tablas y sus relaciones principales, sin columnas. El detalle de cada una está en la sección 4.

```mermaid
erDiagram
    nuc_organizacion ||--o{ nuc_negocio : "tiene"
    nuc_organizacion ||--o{ nuc_suscripcion : "contrata"
    nuc_organizacion ||--o{ nuc_membresia : "agrupa"
    nuc_organizacion ||--o{ nuc_cargo : "define"
    nuc_organizacion ||--o{ nuc_contacto : "registra"
    nuc_organizacion ||--o{ nuc_acceso_soporte : "autoriza"
    nuc_usuario ||--o{ nuc_membresia : "pertenece"
    nuc_cargo ||--o{ nuc_membresia : "asigna"
    nuc_negocio ||--o{ nuc_activacion : "activa"
    nuc_version_modulo ||--o{ nuc_activacion : "en version"
    nuc_modulo ||--|{ nuc_version_modulo : "publica"
    nuc_plantilla |o--o{ nuc_negocio : "configura"
    nuc_contacto ||--o{ nuc_papel_contacto : "cumple"
    nuc_negocio ||--o{ nuc_papel_contacto : "en"
    nuc_negocio ||--o{ nuc_periodo : "cierra"
    nuc_negocio ||--o{ nuc_cuenta : "tiene"
    nuc_negocio ||--o{ nuc_obligacion : "registra"
    nuc_contacto ||--o{ nuc_obligacion : "debe o cobra"
    nuc_obligacion ||--o{ nuc_aplicacion : "recibe"
    nuc_pago ||--o{ nuc_aplicacion : "reparte"
    nuc_lote_verificacion ||--|{ nuc_pago : "verifica"
    nuc_cuenta ||--o{ nuc_pago : "en"
    nuc_pago ||--o{ nuc_comprobante_pago : "sustenta"
    nuc_cuenta ||--o{ nuc_movimiento : "asienta"
    nuc_periodo ||--o{ nuc_movimiento : "contiene"
    nuc_aplicacion |o--o| nuc_movimiento : "origina"
    nuc_fondo_terceros ||--|{ nuc_movimiento : "custodia"
    nuc_documento ||--o{ nuc_comprobante_pago : "archivo"
    nuc_regla_alerta |o--o{ nuc_alerta : "dispara"
    nuc_alerta ||--o{ nuc_notificacion : "envia"
    nuc_regla_aprobacion |o--o{ nuc_solicitud_aprobacion : "exige"
    mcr_contrato_recurrente ||--|{ mcr_participante_contrato : "tiene"
    mcr_contrato_recurrente ||--|{ mcr_concepto_recurrente : "pacta"
    mcr_concepto_recurrente ||--|{ mcr_tarifa_vigencia : "historial"
    mcr_concepto_recurrente ||--o{ mcr_registro_emision_periodo : "emite"
    mcr_registro_emision_periodo ||--|| nuc_obligacion : "crea"
    mcr_contrato_recurrente ||--o{ mcr_garantia_vinculada : "exige"
    mcr_garantia_vinculada |o--o| nuc_fondo_terceros : "se custodia en"
    nuc_contacto ||--o{ mcr_participante_contrato : "participa"
```

**Cómo se conectan las capas:** el motor (`mcr_`) apunta al núcleo (`nuc_obligacion`, `nuc_contacto`,
`nuc_centro_costo`, `nuc_categoria`, `nuc_fondo_terceros`), nunca al revés. El núcleo solo sabe que una obligación nació
de un contrato por su `ref_tipo = 'mcr.contrato'` + `ref_id`, sin FK física hacia el motor (`NUC-RNF-15`, SRS núcleo
§3.4 punto 2).

---

## 4. ERD por contexto, con explicación de cada tabla

### 4.1 `K1` — Plataforma y catálogo

**Para qué sirve el contexto:** define **de quién son los datos** (la organización y sus negocios) y **qué software
tiene encendido cada negocio** (módulos y plantillas). Fuente: SRS núcleo §2.3, §2.4, §3.2.1, A.1.1.

```mermaid
erDiagram
    nuc_organizacion {
        UUID id PK
        VARCHAR nombre
        VARCHAR estado "Activa, Suspendida, DadaDeBaja"
        TIMESTAMPTZ creado_en
    }
    nuc_suscripcion {
        UUID id PK
        UUID organizacion_id FK
        VARCHAR plan "fundador o regular"
        VARCHAR estado
        DATE vigente_desde
        DATE vigente_hasta "nulo si sigue vigente"
    }
    nuc_negocio {
        UUID id PK
        UUID organizacion_id FK
        VARCHAR nombre
        VARCHAR moneda_base "PEN o USD; solo valor por defecto, no convierte"
        VARCHAR zona_horaria "America/Lima"
        UUID plantilla_id FK "nulo si no usa plantilla"
        VARCHAR estado "EnConfiguracion, Activo, Suspendido, DadoDeBaja"
        TIMESTAMPTZ creado_en
    }
    nuc_modulo {
        VARCHAR codigo PK "mcr, c1-activos, inv"
        VARCHAR nombre
        VARCHAR tipo "motor, paquete, modulo_extra"
    }
    nuc_version_modulo {
        UUID id PK
        VARCHAR modulo_codigo FK
        VARCHAR version UK "semver, unico por modulo"
        VARCHAR estado "Publicada, Retirada"
        TIMESTAMPTZ publicada_en
    }
    nuc_plantilla {
        UUID id PK
        VARCHAR codigo UK "1.1-inmobiliaria"
        VARCHAR version UK "unico con codigo"
        JSONB vocabulario
        VARCHAR estado
    }
    nuc_activacion {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR modulo_codigo FK "UK con negocio_id"
        UUID version_modulo_id FK
        BOOLEAN activo
        TIMESTAMPTZ activado_en
        TIMESTAMPTZ desactivado_en
    }
    nuc_organizacion ||--o{ nuc_suscripcion : "contrata"
    nuc_organizacion ||--o{ nuc_negocio : "tiene"
    nuc_plantilla |o--o{ nuc_negocio : "configura"
    nuc_negocio ||--o{ nuc_activacion : "activa"
    nuc_modulo ||--|{ nuc_version_modulo : "publica"
    nuc_modulo ||--o{ nuc_activacion : "se activa"
    nuc_version_modulo ||--o{ nuc_activacion : "en version"
```

| Tabla | Para qué sirve (según la documentación) | Fuente | Restricciones clave |
|-------|------------------------------------------|--------|---------------------|
| **`nuc_organizacion`** | El **cliente que contrata el SaaS** y la frontera absoluta de aislamiento: todo dato de cliente cuelga de ella. ~~`moneda_consolidacion` es la moneda en que el Holding View suma sus negocios.~~ No tiene moneda propia: el Holding View muestra **un total por moneda** (S/ por un lado, US$ por otro) y nunca los suma entre sí (`MOD-D-12`). | Glosario A.5; `NUC-RN-20`; A.1.1 | Es la raíz del RLS: la política compara su `id` con `app.organizacion_id`. |
| **`nuc_suscripcion`** `[PROPUESTO]` como tabla | El **plan contratado** (`fundador` o `regular`) y su vigencia. En A.1.1 era un texto dentro de `Organizacion`; §2.4 lo lista como concepto propio y §3.1.4 ya nombra la tabla `nuc_suscripcion`. Un cambio de plan crea una fila nueva. | §2.4 (`K1`); `NUC-RF` de facturación SaaS (Etapa 3+); §3.1.4 | `NUC-RN-01`: el plan anterior no se sobrescribe. |
| **`nuc_negocio`** | Cada **actividad económica** del dueño: tiene su moneda base (solo la moneda que se propone por defecto al crear cuentas y tarifas; no sirve para convertir, `MOD-D-12`), zona horaria, plantilla, cuentas, obligaciones y su propio calendario de períodos. El objetivo mensual se guarda como parámetro con vigencia (`nuc_parametro`, clave de meta mensual). | §2.3; `NUC-RF` de N negocios; `NUC-D-11`, `NUC-D-12`; ciclo de vida en §3.2.1 | Estados del ciclo de vida de `Negocio` (ver documento 02). |
| **`nuc_modulo`** | **Catálogo global** de piezas de software: motores (Capa 2), paquetes de clúster (Capa 3) y módulos extra. | `NUC-RF` de catálogo versionado; A.1.1 | Tabla global, sin `organizacion_id`. |
| **`nuc_version_modulo`** `[PROPUESTO]` como tabla | Cada **versión publicada** de un módulo, para poder activar una versión concreta y revertir (publicación por tandas). En A.1.1 era el atributo `Modulo.version`; §2.4 lo lista como concepto propio. | §2.4 (`K1`); `NUC-RF` de publicación progresiva | `UNIQUE (modulo_codigo, version)`. |
| **`nuc_plantilla`** | La **configuración por rubro** (Capa 4): vocabulario, campos extra, estados y cargos base, versionada. Ejemplo: `1.1-inmobiliaria` muestra "Inquilino" donde el núcleo dice "Cliente". | §2.1 (Capa 4); `NUC-RF` de configuración declarativa; `NUC-D-01` | `UNIQUE (codigo, version)`. Tabla global. |
| **`nuc_activacion`** | Dice **qué módulos tiene encendidos cada negocio** y en qué versión. Resuelve la relación muchos a muchos entre negocio y módulo. | `NUC-D-01`; `NUC-EV-02`; A.1.1 | `UNIQUE (negocio_id, modulo_codigo)`: un módulo se activa una sola vez por negocio. |

### 4.2 `K2` — Identidad y acceso

**Para qué sirve el contexto:** controla **quién entra y qué puede hacer**. Los permisos son acciones granulares
agrupadas en cargos, y se evalúan en el servidor. Fuente: SRS núcleo §2.5, §3.2.2, A.1.1, `NUC-D-02`, `NUC-D-03`.

```mermaid
erDiagram
    nuc_usuario {
        UUID id PK
        VARCHAR correo UK
        VARCHAR password_hash
        BOOLEAN activo
        TIMESTAMPTZ creado_en
    }
    nuc_cargo {
        UUID id PK
        UUID organizacion_id FK
        VARCHAR nombre UK "unico por organizacion"
        VARCHAR origen "plantilla o personalizado"
    }
    nuc_permiso {
        VARCHAR codigo PK "finanzas.ver_totales"
        VARCHAR modulo_codigo FK "quien lo declara en D2"
        VARCHAR descripcion
    }
    nuc_cargo_permiso {
        UUID cargo_id PK, FK
        VARCHAR permiso_codigo PK, FK
        UUID organizacion_id FK
    }
    nuc_membresia {
        UUID id PK
        UUID organizacion_id FK
        UUID usuario_id FK "UK con organizacion_id"
        UUID cargo_id FK
        VARCHAR alcance "organizacion o negocios"
        BOOLEAN activo
    }
    nuc_membresia_negocio {
        UUID membresia_id PK, FK
        UUID negocio_id PK, FK
        UUID organizacion_id FK
    }
    nuc_acceso_soporte {
        UUID id PK
        UUID organizacion_id FK
        UUID soporte_usuario_id FK
        UUID autorizado_por FK "usuario Dueño"
        TIMESTAMPTZ desde
        TIMESTAMPTZ hasta "NOT NULL"
        VARCHAR motivo "NOT NULL"
        TIMESTAMPTZ revocado_en
    }
    nuc_usuario ||--o{ nuc_membresia : "pertenece"
    nuc_cargo ||--o{ nuc_membresia : "asigna"
    nuc_cargo ||--o{ nuc_cargo_permiso : "agrupa"
    nuc_permiso ||--o{ nuc_cargo_permiso : "se otorga"
    nuc_membresia ||--o{ nuc_membresia_negocio : "limita a"
    nuc_usuario ||--o{ nuc_acceso_soporte : "recibe acceso"
```

| Tabla | Para qué sirve (según la documentación) | Fuente | Restricciones clave |
|-------|------------------------------------------|--------|---------------------|
| **`nuc_usuario`** | La **persona que inicia sesión**. Es global: un mismo correo puede trabajar en varias organizaciones sin duplicar su login. | `NUC-D-02`; `NUC-CU-03`, `NUC-CU-04` | `correo` único. Sin `organizacion_id` (ver §1.3). |
| **`nuc_cargo`** | El **rol** (Dueño, Analista, Operador): un paquete de permisos. Los cargos base vienen de la plantilla y el Dueño puede ajustarlos, por eso cada organización tiene los suyos. | `NUC-D-03`; §2.5 | `UNIQUE (organizacion_id, nombre)`. `[PROPUESTO]` el `organizacion_id` (ver MOD-D-02). |
| **`nuc_permiso`** `[PROPUESTO]` como tabla | **Catálogo de acciones granulares** que declara cada módulo al registrarse (`D2`), por ejemplo `finanzas.ver_totales`, `finanzas.verificar_pago`, `mcr.modificar_tarifa`. En A.1.1 era un JSONB dentro de `Cargo`. | §2.4 (`K2`); §3.1.5 (`D2`); SRS motor §5.1 | Tabla global; el código es la PK. |
| **`nuc_cargo_permiso`** `[PROPUESTO]` | Qué permisos tiene cada cargo. Reemplaza el JSONB `Cargo.permisos` para tener FK reales hacia el catálogo. | `NUC-D-03` | PK compuesta `(cargo_id, permiso_codigo)`. |
| **`nuc_membresia`** | Une a un **usuario con una organización**, con su cargo y su alcance: toda la organización o solo algunos negocios. | `NUC-D-02`; `NUC-CU-03` | `UNIQUE (organizacion_id, usuario_id)`. |
| **`nuc_membresia_negocio`** `[PROPUESTO]` | Los negocios a los que se limita una membresía cuando `alcance = negocios`. Reemplaza el JSONB `negocios_ids` de A.1.1. | `NUC-CU-03` ("uno, varios o toda la organización") | PK compuesta `(membresia_id, negocio_id)`. |
| **`nuc_acceso_soporte`** | **Permiso temporal** que el Dueño da al equipo de soporte para entrar a su organización, con vencimiento y motivo. Sin una fila vigente, soporte no ve nada. | `NUC-CU-05`; `NUC-I-13`; `NUC-RN-22` | `hasta` y `motivo` `NOT NULL`; `hasta > desde`; todo uso queda en auditoría. |

### 4.3 `K3` — Directorio

**Para qué sirve el contexto:** registra **una sola vez** a cada persona o empresa con la que trata la organización y
le asigna papeles por negocio. Fuente: SRS núcleo §3.2.3, A.1.1, `NUC-RN-21`.

```mermaid
erDiagram
    nuc_contacto {
        UUID id PK
        UUID organizacion_id FK
        VARCHAR tipo_persona "natural o juridica"
        VARCHAR tipo_documento "DNI, RUC, CE"
        VARCHAR numero_documento "UK con organizacion y tipo"
        VARCHAR nombre_completo
        JSONB campos_adicionales "validado por JSON Schema"
    }
    nuc_papel_contacto {
        UUID id PK
        UUID organizacion_id FK
        UUID contacto_id FK
        UUID negocio_id FK
        VARCHAR papel "cliente, proveedor, empleado"
        BOOLEAN activo
    }
    nuc_calificacion_pago {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID contacto_id FK "UK con negocio_id"
        NUMERIC puntaje
        VARCHAR nivel
        TIMESTAMPTZ calculado_en
    }
    nuc_contacto ||--o{ nuc_papel_contacto : "cumple"
    nuc_contacto ||--o{ nuc_calificacion_pago : "se califica"
```

| Tabla | Para qué sirve (según la documentación) | Fuente | Restricciones clave |
|-------|------------------------------------------|--------|---------------------|
| **`nuc_contacto`** | **Cualquier persona o empresa externa** (inquilino, proveedor, empleado), única por organización según su documento. No lleva `negocio_id` porque la misma persona puede actuar en varios negocios. `campos_adicionales` guarda los campos extra de la plantilla sin crear columnas. | `NUC-RN-21`; `NUC-CU` de registro de contacto; §3.5 (JSONB validado) | `UNIQUE (organizacion_id, tipo_documento, numero_documento)`. La búsqueda por documento nunca sale de la organización. |
| **`nuc_papel_contacto`** | El **papel del contacto en cada negocio**: Juan puede ser "cliente" (inquilino) en Alquileres y "proveedor" en otro negocio, sin duplicar a Juan. | A.1.1; `NUC-CU` de registro de contacto | `UNIQUE (contacto_id, negocio_id, papel)`. |
| **`nuc_calificacion_pago`** `[PROPUESTO]` como tabla | La **calificación de comportamiento de pago** del contacto en un negocio. Es una proyección: se recalcula escuchando eventos de `K4` (pago verificado, obligación vencida) y criterios `E7`, sin que `K3` consulte las tablas de `K4`. En A.1.1 era un texto dentro de `PapelContacto`. | §2.4 (`K3`); resolución `K3 ↔ K4` en §2.4; `E7` | `UNIQUE (negocio_id, contacto_id)`; recalculable, no se edita a mano. |

### 4.4 `K4` — Finanzas (contexto central)

**Para qué sirve el contexto:** registra **lo que se debe**, **lo que alguien dice que pagó** y **lo que una persona
confirmó que entró o salió**. Solo lo confirmado (`nuc_movimiento`) alimenta el tablero y el P&L. Fuente: SRS núcleo
§3.2.4, A.1.2, `NUC-D-04` a `NUC-D-11`.

**El recorrido del dinero:** `nuc_obligacion` (deuda) → `nuc_pago` + `nuc_comprobante_pago` (voucher) →
`nuc_aplicacion` (a qué deuda va) → `nuc_lote_verificacion` (aprobación humana) → `nuc_movimiento` (dinero confirmado).

```mermaid
erDiagram
    nuc_categoria {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR nombre
        VARCHAR tipo "ingreso o egreso"
        BOOLEAN activo
    }
    nuc_centro_costo {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR nombre
        VARCHAR ref_tipo "c1.departamento, mcr.contrato"
        UUID ref_id "UK con negocio_id y ref_tipo"
    }
    nuc_cuenta {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR nombre
        VARCHAR tipo "caja, banco, billetera, inversion"
        VARCHAR moneda "PEN o USD; una sola y no cambia"
        BOOLEAN activo
    }
    nuc_periodo {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        SMALLINT anio "UK con negocio_id y mes"
        SMALLINT mes
        VARCHAR estado "Abierto, EnCierre, Cerrado"
        TIMESTAMPTZ cerrado_en
        UUID cerrado_por FK
    }
    nuc_obligacion {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID contacto_id FK
        UUID categoria_id FK
        UUID centro_costo_id FK
        VARCHAR sentido "por_cobrar o por_pagar"
        VARCHAR concepto
        NUMERIC_14_2 monto "CHECK mayor que 0"
        NUMERIC_14_2 saldo "CHECK entre 0 y monto"
        VARCHAR moneda "la de su tarifa o concepto"
        DATE vence_en
        VARCHAR estado "Pendiente, Parcial, Vencida, Pagada, Anulada"
        VARCHAR origen "manual o generador E1"
        VARCHAR ref_tipo "mcr.contrato"
        UUID ref_id
    }
    nuc_lote_verificacion {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR politica "por_pago o por_cierre_de_caja"
        NUMERIC_14_2 monto_declarado "arqueo ciego, opcional"
        VARCHAR moneda "PROPUESTO: la de todos sus pagos"
        VARCHAR estado "PorVerificar, Verificado, Rechazado"
        UUID verificado_por FK
        TIMESTAMPTZ verificado_en
    }
    nuc_pago {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID cuenta_id FK
        UUID contacto_id FK
        UUID lote_verificacion_id FK
        VARCHAR sentido "recibido o entregado"
        VARCHAR tipo_imputacion "aplicacion_obligaciones, cobro_directo, saldo_a_favor"
        UUID categoria_id FK "solo cobro_directo"
        UUID centro_costo_id FK "solo cobro_directo"
        NUMERIC_14_2 monto "CHECK mayor que 0"
        VARCHAR moneda "igual a la de su cuenta"
        VARCHAR medio
        DATE fecha_operacion
        VARCHAR estado "PorVerificar, Verificado, Rechazado, Revertido"
        UUID registrado_por FK
    }
    nuc_aplicacion {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID pago_id FK "UK con obligacion_id"
        UUID obligacion_id FK
        NUMERIC_14_2 monto_aplicado "CHECK mayor que 0"
    }
    nuc_comprobante_pago {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID pago_id FK
        UUID documento_id FK
        VARCHAR nro_operacion
        VARCHAR hash_sha256 "indice para advertir duplicados"
    }
    nuc_movimiento {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID cuenta_id FK
        UUID periodo_id FK "periodo Abierto"
        VARCHAR clase "ingreso, egreso, transferencia, fondo_terceros, saldo_a_favor"
        NUMERIC_14_2 monto "con signo"
        VARCHAR moneda "igual a la de su cuenta"
        UUID categoria_id FK "NULL si transferencia o fondo_terceros"
        UUID centro_costo_id FK
        UUID pago_id FK
        UUID aplicacion_id FK
        UUID lote_verificacion_id FK
        UUID fondo_terceros_id FK
        UUID transferencia_par_id FK
        UUID revierte_a FK "UK parcial, una sola reversa"
        DATE fecha_operacion
        TIMESTAMPTZ creado_en
    }
    nuc_fondo_terceros {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID contacto_id FK "dueño del dinero"
        VARCHAR concepto "garantia, prima, suplido"
        VARCHAR moneda "la de la cuenta que lo custodia"
        NUMERIC_14_2 saldo_disponible "CHECK mayor o igual a 0"
    }
    nuc_contacto ||--o{ nuc_obligacion : "debe o cobra"
    nuc_categoria |o--o{ nuc_obligacion : "clasifica"
    nuc_centro_costo |o--o{ nuc_obligacion : "imputa"
    nuc_obligacion ||--o{ nuc_aplicacion : "recibe"
    nuc_pago ||--o{ nuc_aplicacion : "reparte"
    nuc_cuenta ||--o{ nuc_pago : "en"
    nuc_lote_verificacion ||--|{ nuc_pago : "verifica"
    nuc_pago ||--o{ nuc_comprobante_pago : "sustenta"
    nuc_documento ||--o{ nuc_comprobante_pago : "archivo"
    nuc_cuenta ||--o{ nuc_movimiento : "asienta"
    nuc_periodo ||--o{ nuc_movimiento : "contiene"
    nuc_categoria |o--o{ nuc_movimiento : "clasifica"
    nuc_centro_costo |o--o{ nuc_movimiento : "imputa"
    nuc_pago |o--o{ nuc_movimiento : "genera"
    nuc_aplicacion |o--o| nuc_movimiento : "origina"
    nuc_lote_verificacion |o--o{ nuc_movimiento : "confirma"
    nuc_fondo_terceros ||--|{ nuc_movimiento : "custodia"
    nuc_movimiento |o--o| nuc_movimiento : "revierte_a"
    nuc_contacto ||--o{ nuc_fondo_terceros : "es dueño"
```

| Tabla | Para qué sirve (según la documentación) | Fuente | Restricciones clave |
|-------|------------------------------------------|--------|---------------------|
| **`nuc_categoria`** | **Clasifica ingresos y egresos** para el P&L ("Alquileres", "Mantenimiento", "Arbitrios"). | A.1.2; `NUC-RF` de ingresos y egresos | `tipo IN ('ingreso','egreso')`. |
| **`nuc_centro_costo`** | **A qué unidad se carga el dinero**. Apunta a un registro de otra capa por `RefRegistro` (un departamento de `c1`, un contrato de `mcr`), así el núcleo no necesita saber qué es un departamento. | `NUC-D-13`; tabla de parametrización de `E2`–`E4` en A.3 ("Unidad / Inmueble" en C1) | `UNIQUE (negocio_id, ref_tipo, ref_id)`. |
| **`nuc_cuenta`** | **Dónde está el dinero**: caja, banco, billetera o inversión, **cada una en una sola moneda**: una cuenta en soles nunca recibe dólares y al revés. Si el negocio maneja las dos monedas, tiene dos cuentas. Su saldo se calcula desde los movimientos, no se guarda. | `NUC-CU-12`; `NUC-RF` de cuentas y conciliación; `MOD-D-12` | `tipo IN ('caja','banco','billetera','inversion')`; `moneda IN ('PEN','USD')`, y un trigger impide cambiarla después de creada. |
| **`nuc_periodo`** | El **mes contable de cada negocio**. Pueden coexistir varios abiertos; un período cerrado es definitivo y no admite movimientos. | `NUC-CU-14`; `NUC-D-12`; `NUC-RN-11`; `NUC-I-11` | `UNIQUE (negocio_id, anio, mes)`; `Cerrado` es estado terminal. |
| **`nuc_obligacion`** | **Una deuda por cobrar o por pagar**: es una sola tabla para los dos sentidos. `saldo` es lo que falta pagar. `origen` y `ref_tipo`/`ref_id` dicen quién la generó (una persona o el contrato `mcr.contrato` vía `E1`). | `NUC-D-04`; `NUC-CU-08`; `E1`; ciclo de vida en §3.2.4 | `CHECK (monto > 0)`; `CHECK (saldo >= 0 AND saldo <= monto)` (`NUC-I-03`). |
| **`nuc_lote_verificacion`** | La **aprobación humana** de uno o varios pagos: pago por pago (alquileres) o por cierre de caja con arqueo ciego (alto volumen). Una persona decide si el comprobante es válido. | `NUC-D-06`; `E4`; `NUC-RN-04`; escenario `S05` | `verificado_por <> pago.registrado_por` salvo `E4.permitir_autoverificacion` (`NUC-I-15`); `moneda` `[PROPUESTO]`: todos los pagos del lote son de esa moneda, para que el arqueo compare soles con soles (`MOD-D-13`). |
| **`nuc_pago`** | **Dinero que alguien dice que entró o salió** de una cuenta, con su comprobante. Nace en `PorVerificar` y no cuenta en nada hasta verificarse. `tipo_imputacion` dice si paga deudas, si es una venta al contado o si queda como saldo a favor. | `NUC-D-05`; `NUC-CU-09`; `NUC-I-04` | `CHECK (monto > 0)`; ~~`tipo_cambio = 1.000000` si la moneda es la base~~ `moneda` = moneda de su `cuenta_id` (trigger, `MOD-D-12`); `cobro_directo` exige categoría y centro de costo. |
| **`nuc_aplicacion`** | **Reparte un pago entre deudas**: un pago puede cubrir varias obligaciones y una obligación puede pagarse en partes. | `NUC-D-05`; `NUC-CU-09` | `Σ monto_aplicado <= pago.monto` por pago (`NUC-I-02`, trigger); `UNIQUE (pago_id, obligacion_id)`; solo une un pago y una obligación **de la misma moneda**: un pago en US$ no cancela una deuda en S/ (trigger, `MOD-D-12`). |
| **`nuc_comprobante_pago`** | La **evidencia** del pago: el archivo guardado en `K5`, el número de operación y su hash para advertir vouchers repetidos. | A.1.2; `C1-RF-30`; secuencia de `NUC-CU-09` | Índice `(organizacion_id, hash_sha256)`: advierte, no bloquea. |
| **`nuc_movimiento`** | El **libro mayor**: el dinero confirmado y la única fuente del tablero y del P&L. **Solo se inserta.** Un error se corrige con otro movimiento que lo revierte. Una transferencia crea dos movimientos enlazados. | `NUC-D-07`, `NUC-D-08`; `NUC-CU-10`; `NUC-I-05`–`I-08`; §3.4 punto 4 | Trigger anti-`UPDATE`/`DELETE`; `UNIQUE (revierte_a) WHERE revierte_a IS NOT NULL`; `CHECK`: si `clase IN ('transferencia','fondo_terceros')` entonces `categoria_id IS NULL`; solo en período `Abierto`; `moneda` = moneda de su cuenta, y los dos movimientos de una transferencia tienen la misma moneda y suman `0.00` (no hay transferencia S/ ↔ US$, `MOD-D-12`). |
| **`nuc_fondo_terceros`** | **Dinero que está en la cuenta pero no es del dueño**: garantías, primas, gastos suplidos. Se recibe, se devuelve o se aplica a una deuda siempre con movimientos de clase `fondo_terceros`, que nunca entran al P&L. | `NUC-D-09`; `NUC-RN-27`; `NUC-CU-13`; `NUC-I-07` | `CHECK (saldo_disponible >= 0)`; sus movimientos van a cuentas de su misma `moneda`; detalle en §5.2. |

### 4.5 `K5` Documentos, `K6` Colaboración y `K7` Alertas

**Para qué sirven estos contextos:** son servicios que se **cuelgan de cualquier registro** del sistema mediante
`RefRegistro`: archivos, tareas, aprobaciones, mensajes y alertas. Fuente: SRS núcleo §3.2.5–§3.2.7, A.1.3, `NUC-D-13`.

```mermaid
erDiagram
    nuc_documento {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK "nulo si es de la organizacion"
        VARCHAR tipo_documento
        VARCHAR ref_tipo "nuc.tarea, mcr.contrato, inv.operacion"
        UUID ref_id
        VARCHAR archivo_ruta
        VARCHAR hash_sha256
        VARCHAR periodo "YYYY-MM"
        BOOLEAN sensible
        DATE conservar_hasta "mínimo 10 años"
    }
    nuc_tarea {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR titulo
        VARCHAR ref_tipo
        UUID ref_id
        UUID asignada_por FK
        UUID responsable_id FK
        DATE vence_en
        VARCHAR estado "Pendiente, EnCurso, PorAprobar, Cerrada, Cancelada"
        UUID cerrada_por FK
    }
    nuc_regla_aprobacion {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR tipo_operacion
        NUMERIC_14_2 monto_desde
        VARCHAR moneda "PROPUESTO: unidad de monto_desde"
        UUID cargo_aprobador_id FK
        BOOLEAN activo
    }
    nuc_solicitud_aprobacion {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID regla_aprobacion_id FK
        VARCHAR tipo
        VARCHAR ref_tipo
        UUID ref_id
        UUID solicitante_id FK
        UUID aprobador_id FK
        NUMERIC_14_2 monto
        VARCHAR moneda
        VARCHAR estado "Pendiente, Aprobada, Rechazada, Retirada"
        VARCHAR motivo_resolucion
    }
    nuc_mensaje {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR ref_tipo
        UUID ref_id
        UUID autor_id FK
        TEXT texto
        JSONB leido_por
        TIMESTAMPTZ creado_en
    }
    nuc_regla_alerta {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR evento_o_condicion "obligacion.por_vencer"
        INTEGER dias_umbral
        JSONB canales "app, correo, whatsapp"
        INTEGER escalar_tras "dias"
        BOOLEAN activo
    }
    nuc_alerta {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID regla_alerta_id FK "nulo si nace de un evento"
        VARCHAR ref_tipo
        UUID ref_id
        DATE fecha_generacion "UK con regla y ref"
        UUID responsable_id FK
        VARCHAR severidad
        VARCHAR estado "Abierta, Vista, Escalada, Atendida"
    }
    nuc_notificacion {
        UUID id PK
        UUID organizacion_id FK
        UUID alerta_id FK
        UUID destinatario_id FK
        VARCHAR canal "app, correo, sms, whatsapp"
        VARCHAR estado "Pendiente, Enviada, Fallida"
        INTEGER intentos
        TIMESTAMPTZ ultimo_intento_en
    }
    nuc_trabajo_programado {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR codigo_trabajo "mcr.emision_periodica"
        DATE fecha_ejecucion "UK con negocio y codigo"
        VARCHAR estado
        JSONB resultado
        TIMESTAMPTZ ejecutado_en
    }
    nuc_regla_aprobacion |o--o{ nuc_solicitud_aprobacion : "exige"
    nuc_regla_alerta |o--o{ nuc_alerta : "dispara"
    nuc_alerta ||--o{ nuc_notificacion : "envia"
```

| Tabla | Para qué sirve (según la documentación) | Fuente | Restricciones clave |
|-------|------------------------------------------|--------|---------------------|
| **`nuc_documento`** (`K5`) | **Cualquier archivo**: vouchers, contratos, DNI, constancias. Se cuelga de un registro por `RefRegistro`, guarda su hash para detectar duplicados, se marca si es sensible y no se puede borrar antes de `conservar_hasta`. La evidencia de una tarea es un documento con `ref_tipo = 'nuc.tarea'`. | A.1.3; `NUC-RNF-13`; `NUC-I-12`; `NUC-RN-29` | `conservar_hasta >= cierre del ejercicio + 10 años` para documentos financieros. |
| **`nuc_tarea`** (`K6`) | **Encargo simple entre personas**, con responsable y vencimiento. Solo la cierra quien la asignó o el Dueño, nunca el propio responsable. | A.1.3; `NUC-P-19`; `NUC-RN-28`; `NUC-I-09` | `cerrada_por <> responsable_id`. |
| **`nuc_regla_aprobacion`** (`K6`) `[PROPUESTO]` como tabla | **Cuándo un egreso necesita permiso del Dueño**, por tipo de operación y monto (en el piloto, todo egreso). §2.4 la lista en `K6`; A.1.3 no la dibuja. | §2.4 (`K6`); `NUC-CU-11`; `NUC-RN-15` | Por negocio; `moneda` `[PROPUESTO]`: el umbral se compara solo con operaciones de su misma moneda (`MOD-D-13`). |
| **`nuc_solicitud_aprobacion`** (`K6`) | **El pedido concreto de aprobación**: la analista pide aprobar un gasto de S/ 800 y el Dueño lo aprueba o lo rechaza. Al aprobarse, `K6` invoca a `K4` para registrar el egreso. | A.1.3; `NUC-CU-11`; `NUC-I-10` | `aprobador_id <> solicitante_id`. |
| **`nuc_mensaje`** (`K6`) | **Comentario anclado a un registro**, con registro de quién lo leyó. | A.1.3; `NUC-RF-06`; `NUC-P-13` | Mensajería auditada: no se edita. |
| **`nuc_regla_alerta`** (`K7`) | **Cuándo avisar**: qué evento o condición, con cuántos días de anticipación, por qué canales y tras cuántos días escalar al Dueño. | A.1.3; `NUC-RF-07`; `NUC-P-14` | Los umbrales son configurables, no fijos en código (`NUC-RN-25`). |
| **`nuc_alerta`** (`K7`) | **Un aviso concreto** generado por una regla o un evento, con responsable y severidad. | A.1.3; `NUC-CU-19`; ciclo de vida en §3.2.7 | `UNIQUE (regla_alerta_id, ref_tipo, ref_id, fecha_generacion)`: la ronda diaria no duplica alertas (escenario `S11`). |
| **`nuc_notificacion`** (`K7`) | **Cada envío** de una alerta por un canal, con sus reintentos; si agota los intentos queda `Fallida` y la alerta sigue visible en la app. | A.1.3; `NUC-CU-21` | `intentos >= 0`. |
| **`nuc_trabajo_programado`** (`K7`) `[PROPUESTO]` como tabla | **Bitácora de la ronda diaria**: qué trabajo se corrió para qué negocio y qué día, para no repetirlo si el planificador se ejecuta de nuevo. §2.4 la lista en `K7`; A.1.3 no la dibuja. | §2.4 (`K7`); `NUC-CU-20`; `NUC-RNF-09` | `UNIQUE (negocio_id, codigo_trabajo, fecha_ejecucion)`. |

### 4.6 `K9` — Configuración, auditoría y bus de eventos

**Para qué sirve el contexto:** guarda los **valores configurables con su historia** y **quién cambió qué**. Se incluye
aquí la tabla del Outbox transaccional, que es infraestructura del núcleo. Fuente: SRS núcleo §3.2.9, §3.1.5 (`E5`),
§3.4, A.1.3.

```mermaid
erDiagram
    nuc_parametro {
        UUID id PK
        VARCHAR ambito "plataforma, organizacion, negocio"
        UUID organizacion_id FK "nulo si ambito plataforma"
        UUID negocio_id FK "solo si ambito negocio"
        VARCHAR clave "igv_tasa, inv.smv_tasa, meta_mensual"
        JSONB valor
        DATE vigente_desde "UK con ambito, org, negocio y clave"
        UUID creado_por FK
    }
    nuc_registro_auditoria {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK "nulo si es de la organizacion"
        UUID usuario_id FK
        VARCHAR accion
        VARCHAR ref_tipo
        UUID ref_id
        JSONB antes
        JSONB despues
        TIMESTAMPTZ fecha
    }
    nuc_outbox_evento {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR evento_tipo "pago.verificado"
        VARCHAR ref_tipo
        UUID ref_id
        JSONB payload
        VARCHAR estado "Pendiente, Despachado, Fallido"
        INTEGER intentos
        TIMESTAMPTZ creado_en
        TIMESTAMPTZ despachado_en
    }
```

| Tabla | Para qué sirve (según la documentación) | Fuente | Restricciones clave |
|-------|------------------------------------------|--------|---------------------|
| **`nuc_parametro`** | **Valores configurables con vigencia**: tasas, umbrales, pesos, meta mensual, UIT. Un cambio **inserta una fila nueva** con su `vigente_desde`; los cálculos de un período usan el valor vigente en ese período. | `NUC-D-14`; `NUC-RN-01`, `NUC-RN-02`, `NUC-RN-25`; caso de uso de parámetros en §3.2.9 | `UNIQUE (ambito, organizacion_id, negocio_id, clave, vigente_desde)`; sin `UPDATE` de `valor`. |
| **`nuc_registro_auditoria`** | **Quién cambió qué**, con los valores antes y después: toda excepción (reversa, autoverificación, recuperación de incobrable) y todo acceso de soporte. | A.1.3; `NUC-RN-22`; `NUC-RNF-03` | Solo inserción. |
| **`nuc_outbox_evento`** | **Bus de eventos confiable**: cada evento (`pago.verificado`, `obligacion.vencida`…) se guarda en la misma transacción que el cambio que lo produce, y un despachador lo entrega con reintentos. Así el motor y los paquetes se enteran sin acoplarse a `K4`. | §3.1.5 (`E5`); `NUC-RNF-09`; §3.4 punto 1 | Bajo RLS como el resto; idempotente al despachar. |

### 4.7 Motor de Contratos y Cobro Recurrente (`mcr_`)

**Para qué sirve el motor:** recuerda **lo pactado en cada contrato** (quién paga, qué conceptos y a qué tarifa desde
cuándo) y, cada período, **genera las obligaciones en `K4`** sin duplicarlas. No registra pagos ni los verifica.
Fuente: SRS motor §1.3, §2, §3.

```mermaid
erDiagram
    mcr_contrato_recurrente {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        VARCHAR codigo
        VARCHAR objeto_ref_tipo "c1.unidad"
        UUID objeto_ref_id
        UUID centro_costo_id FK
        VARCHAR moneda "PEN o USD; la heredan tarifas y cuotas"
        DATE fecha_inicio
        DATE fecha_fin "nulo si es continuo"
        SMALLINT dia_vencimiento "1 a 31"
        VARCHAR regla_mes_corto
        INTEGER dias_aviso_renovacion
        VARCHAR estado "Borrador, Vigente, PorVencer, Renovado, Finalizado, Rescindido, Cancelado"
        DATE fecha_efectiva_cierre
        VARCHAR motivo_cierre
        UUID contrato_origen_id FK
        JSONB campos_adicionales
    }
    mcr_participante_contrato {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID contrato_id FK
        UUID contacto_id FK
        VARCHAR rol "titular_pagador, co_ocupante, fiador_garante"
        DATE vigente_desde
        DATE vigente_hasta
    }
    mcr_concepto_recurrente {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID contrato_id FK
        VARCHAR nombre "Alquiler mensual"
        VARCHAR sentido "por_cobrar o por_pagar"
        UUID categoria_id FK
        VARCHAR periodicidad "mensual a anual"
        BOOLEAN activo
    }
    mcr_tarifa_vigencia {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID concepto_id FK "UK con vigente_desde"
        NUMERIC_14_2 monto "CHECK mayor que 0"
        VARCHAR moneda "la de su contrato"
        DATE vigente_desde
        VARCHAR motivo
        UUID documento_sustento_id FK
        UUID creado_por FK
        TIMESTAMPTZ creado_en
    }
    mcr_regla_incremento_programado {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID concepto_id FK
        VARCHAR modo "porcentaje, monto_fijo, indice"
        NUMERIC_10_6 valor
        INTEGER cada_n_meses
        DATE proxima_fecha_aplicacion
        BOOLEAN aplicacion_automatica
        BOOLEAN activo
    }
    mcr_registro_emision_periodo {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID contrato_id FK
        UUID concepto_id FK "UK con periodo"
        VARCHAR periodo "YYYY-MM"
        UUID tarifa_vigencia_id FK
        UUID obligacion_id FK "UK"
        NUMERIC_14_2 monto_emitido
        DATE vence_en
        TIMESTAMPTZ emitido_en
    }
    mcr_garantia_vinculada {
        UUID id PK
        UUID organizacion_id FK
        UUID negocio_id FK
        UUID contrato_id FK
        UUID fondo_terceros_id FK "nulo hasta recibirla"
        NUMERIC_14_2 monto_pactado
        VARCHAR moneda
    }
    mcr_contrato_recurrente ||--|{ mcr_participante_contrato : "tiene"
    mcr_contrato_recurrente ||--|{ mcr_concepto_recurrente : "pacta"
    mcr_contrato_recurrente ||--o{ mcr_garantia_vinculada : "exige"
    mcr_contrato_recurrente |o--o| mcr_contrato_recurrente : "renueva a"
    mcr_concepto_recurrente ||--|{ mcr_tarifa_vigencia : "historial append-only"
    mcr_concepto_recurrente ||--o{ mcr_regla_incremento_programado : "programa"
    mcr_concepto_recurrente ||--o{ mcr_registro_emision_periodo : "emite"
    mcr_tarifa_vigencia ||--o{ mcr_registro_emision_periodo : "aplicada en"
    mcr_registro_emision_periodo ||--|| nuc_obligacion : "crea"
    nuc_contacto ||--o{ mcr_participante_contrato : "participa"
    nuc_centro_costo |o--o{ mcr_contrato_recurrente : "imputa"
    nuc_categoria ||--o{ mcr_concepto_recurrente : "clasifica"
    nuc_fondo_terceros |o--o| mcr_garantia_vinculada : "custodia"
    nuc_documento |o--o{ mcr_tarifa_vigencia : "sustenta"
```

| Tabla | Para qué sirve (según la documentación) | Fuente | Restricciones clave |
|-------|------------------------------------------|--------|---------------------|
| **`mcr_contrato_recurrente`** | **El acuerdo periódico**: moneda, fechas, día de vencimiento, preaviso de renovación y estado. Puede apuntar a lo contratado (una unidad de `c1`) por `RefRegistro` e imputa sus cuotas a un centro de costo. Una renovación crea un contrato nuevo enlazado al anterior. | SRS motor §2, §3.1; `MCR-RF-01`, `MCR-RF-08`, `MCR-RF-09` | `CHECK (fecha_fin IS NULL OR fecha_inicio <= fecha_fin)` (`MCR-I-05`); `CHECK (dia_vencimiento BETWEEN 1 AND 31)`. `[PROPUESTO]` `fecha_efectiva_cierre` y `motivo_cierre`, que pide `MCR-RF-09`. |
| **`mcr_participante_contrato`** | **Quién participa y cómo**: exactamente un `titular_pagador` vigente (a su nombre se emiten las obligaciones), más co-ocupantes y garantes. | SRS motor §2; `MCR-RN-01` | Índice único parcial: un solo `titular_pagador` vigente por contrato. |
| **`mcr_concepto_recurrente`** | **Cada rubro periódico pactado**: alquiler, mantenimiento fijo, iguala, pensión. Define el sentido, la categoría de `K4` y la periodicidad. | SRS motor §2; `MCR-RF-02` | `periodicidad IN ('mensual','bimestral','trimestral','semestral','anual')`. |
| **`mcr_tarifa_vigencia`** | **El historial de montos**, de solo inserción. Cada cambio de tarifa es una fila nueva con su `vigente_desde`; la tarifa de un período es la última con `vigente_desde <= inicio del período`. | SRS motor §3.2; `MCR-RN-02`, `MCR-RN-03`; `MCR-RF-03` | `UNIQUE (concepto_id, vigente_desde)` (`MCR-I-01`); trigger anti-`UPDATE`/`DELETE` (`MCR-I-02`); `CHECK (monto > 0)` (`MCR-I-04`). |
| **`mcr_regla_incremento_programado`** | **Un aumento futuro ya pactado** (porcentaje, monto fijo o índice, cada N meses). Al llegar la fecha inserta una nueva tarifa o avisa para confirmarla. | SRS motor §2; `MCR-RF-04` | Nunca modifica tarifas existentes: solo inserta. |
| **`mcr_registro_emision_periodo`** | **Constancia de cada cuota emitida**: qué concepto, qué período, con qué tarifa y qué obligación creó en `K4`. Es la llave de la idempotencia: si la ronda diaria corre dos veces, la segunda no duplica. | SRS motor §2 (diccionario), §5.2; `MCR-RF-05`; `MCR-RN-05` | `UNIQUE (concepto_id, periodo)` (`MCR-I-03`); `obligacion_id` único. |
| **`mcr_garantia_vinculada`** | **La garantía exigida por el contrato**. El dinero recibido se custodia en `nuc_fondo_terceros`, de modo que nunca cuenta como ingreso; al terminar el contrato se devuelve o se aplica a deudas. | SRS motor §2; `MCR-RF-09`; `NUC-RN-27` | `fondo_terceros_id` nulo hasta que el dinero entra. |

---

## 5. Garantías del modelo

### 5.1 Inmutabilidad histórica (`NUC-RN-01`)

"Nada se borra" no se logra de una sola forma; el modelo usa cuatro mecanismos según el tipo de dato:

| Mecanismo | Cómo funciona | Tablas | Enforcement |
|-----------|---------------|--------|-------------|
| **Vigencia por inserción** | Un cambio de valor es una fila nueva con `vigente_desde`; la fila anterior queda intacta. El valor de un período es el último con `vigente_desde <= inicio del período` (`NUC-RN-02`). | `mcr_tarifa_vigencia`, `nuc_parametro`, `nuc_suscripcion`, `mcr_participante_contrato` | `UNIQUE (…, vigente_desde)` + trigger que rechaza `UPDATE` de valor/fecha y `DELETE`. |
| **Solo inserción con reversa** | Un movimiento nunca se edita; un error se corrige con un movimiento nuevo de signo contrario que apunta al original por `revierte_a`, y solo puede revertirse una vez. | `nuc_movimiento` | Trigger anti-`UPDATE`/`DELETE` + `UNIQUE (revierte_a) WHERE revierte_a IS NOT NULL` (`NUC-I-06`). |
| **Bitácora de solo inserción** | Registros que existen para dejar constancia. | `nuc_registro_auditoria`, `mcr_registro_emision_periodo`, `nuc_trabajo_programado`, `nuc_outbox_evento` | Sin `DELETE`; permisos de base de datos solo `INSERT`/`SELECT` (el outbox también actualiza su estado de despacho). |
| **Estado terminal en lugar de borrado** | Lo que deja de valer se **anula** o se **cierra**, no se borra; un período `Cerrado` ya no recibe movimientos. | `nuc_obligacion` (`Anulada`), `nuc_pago` (`Rechazado`, `Revertido`), `nuc_periodo` (`Cerrado`), `mcr_contrato_recurrente` (estados terminales) | Validación de transiciones (documento 02) + `NUC-I-05`, `NUC-I-11`. |

Además, `nuc_documento.conservar_hasta` y la política de retención impiden el borrado físico de documentos y registros
financieros antes de 10 años (`NUC-RN-29`, `NUC-I-12`), incluso si el cliente da de baja su cuenta (SRS núcleo §3.5).

**Ejemplo con el piloto** (SRS motor §3.2):

| `mcr_tarifa_vigencia` | `monto` | `vigente_desde` | Se usa para |
|-----------------------|--------:|-----------------|-------------|
| Fila #1 | 1,500.00 | 2026-01-01 | Cuotas de enero a diciembre de 2026 |
| Fila #2 (insertada en noviembre de 2026) | 1,600.00 | 2027-01-01 | Cuotas desde enero de 2027 |

Insertar la fila #2 no cambia la #1 ni las cuotas de 2026 ya emitidas: cada `mcr_registro_emision_periodo` guarda la
`tarifa_vigencia_id` que usó.

### 5.2 Separación de fondos de terceros (`NUC-RN-27`)

La garantía de un inquilino entra a la cuenta del dueño, pero **no es suya**. El modelo lo garantiza por construcción
del esquema (`NUC-D-09`), no por disciplina de quien registra:

```mermaid
flowchart LR
    G["Garantía recibida\nS/ 3,000"] --> M1["nuc_movimiento\nclase = fondo_terceros\ncategoria_id = NULL"]
    M1 --> F["nuc_fondo_terceros\nsaldo_disponible = 3,000"]
    F --> D["Devolución al final\nnuc_movimiento fondo_terceros\n-3,000"]
    F --> A["Aplicación a una deuda\nmovimiento documentado"]
    M1 -.->|"excluido"| PL["Estado de resultados (P&L)"]
```

1. **Clase propia:** todo movimiento de dinero de terceros tiene `clase = 'fondo_terceros'` y apunta a su
   `nuc_fondo_terceros`.
2. **Sin categoría:** `CHECK (clase NOT IN ('fondo_terceros','transferencia') OR categoria_id IS NULL)` (`NUC-I-07`).
   Como el P&L se arma por categorías de ingreso y egreso, un movimiento sin categoría no puede aparecer en él.
3. **Filtro fijo en el P&L:** el cálculo del P&L solo suma movimientos verificados de clase `ingreso` y `egreso`
   (`NUC-RF` de P&L en base caja).
4. **Saldo controlado:** `nuc_fondo_terceros.saldo_disponible >= 0`: no se puede devolver o aplicar más de lo recibido.
5. **Vínculo con el contrato:** `mcr_garantia_vinculada` dice qué contrato exigió la garantía y apunta al fondo donde
   se custodia; al rescindir o finalizar el contrato se liquida (`MCR-RF-09`).

### 5.3 Aislamiento entre organizaciones

Toda tabla de cliente lleva `organizacion_id NOT NULL`, y PostgreSQL aplica la política en cada consulta aunque el
código olvide el `WHERE` (`NUC-RNF-14`, SRS núcleo §3.4 punto 3). Política tipo, ilustrativa:

```sql
ALTER TABLE nuc_obligacion ENABLE ROW LEVEL SECURITY;
ALTER TABLE nuc_obligacion FORCE ROW LEVEL SECURITY;
CREATE POLICY aislamiento_organizacion ON nuc_obligacion
    USING (organizacion_id = current_setting('app.organizacion_id')::uuid);
-- Cada petición ejecuta: SET LOCAL app.organizacion_id = '<uuid>';
```

Por eso las tablas hijas (`nuc_aplicacion`, `nuc_comprobante_pago`, `mcr_tarifa_vigencia`…) **repiten**
`organizacion_id` y `negocio_id` aunque podrían deducirlos de su tabla padre: la política RLS necesita la columna en la
propia tabla.

### 5.4 Precisión monetaria

Todo monto es `NUMERIC(14,2)` y todo ~~tipo de cambio o~~ factor `NUMERIC(10,6)`; nunca `float`, `double` ni `REAL`. El
redondeo es `HALF_UP` a 2 decimales por moneda (`NUC-RNF-10`, `NUC-I-14`). Cada registro con dinero guarda su
`moneda`~~, y los que pueden estar en una moneda distinta de la base del negocio guardan además su `tipo_cambio`
(`NUC-D-11`)~~.

### 5.5 Soles y dólares nunca se mezclan

La moneda es la **unidad de medida** del monto: `100.00` no dice nada sin saber si son soles o dólares, igual que `100`
no dice nada sin saber si son metros o kilos. Dos montos en unidades distintas no se suman, así que el modelo no guarda
tipo de cambio y **nunca convierte** (`MOD-D-12`). El análisis completo del atributo está en el
[diccionario semántico-ontológico, §3.3](03-diccionario-semantico-ontologico-nucleo.md#33-moneda-la-unidad-de-medida-del-monto).

| Regla | Dónde se garantiza |
|-------|--------------------|
| Una cuenta tiene **una sola moneda** y no la cambia nunca. | `nuc_cuenta.moneda`, `CHECK (moneda IN ('PEN','USD'))` y trigger anti-cambio. |
| La moneda viaja sin cambiar por toda la cadena: tarifa → obligación → aplicación ← pago → movimiento → cuenta. | Triggers: `obligacion.moneda = tarifa.moneda`; `pago.moneda = cuenta.moneda`; la aplicación exige `pago.moneda = obligacion.moneda`; `movimiento.moneda = cuenta.moneda`. |
| Un pago en dólares no cancela una deuda en soles, ni al revés. | Trigger de `nuc_aplicacion`. |
| Las transferencias solo van entre cuentas de la **misma moneda**. No hay transferencia S/ ↔ US$. Cómo anotar un cambio hecho fuera del sistema (por ejemplo, en una casa de cambio) sin que infle el P&L queda pendiente para el equipo (`MOD-D-12`). | Par de `transferencia` con la misma moneda y suma `0.00`. |
| Saldos, tablero, Holding View y P&L muestran **un total por moneda**. No existe un gran total que sume soles con dólares. | Toda consulta agrupa por `moneda` (`GROUP BY moneda`). |

---

## 6. Decisiones de modelado tomadas en este documento

Diferencias respecto de los diagramas de clases del SRS, todas para cumplir reglas que el propio SRS ya establece.
Origen: `[PROPUESTO]`, a validar por el equipo en la revisión del PR.

| ID | Diagrama del SRS | En este ERD | Por qué |
|----|------------------|-------------|---------|
| `MOD-D-01` | Varias tablas de `K4`–`K9` sin `organizacion_id`; `Aplicacion`, `ComprobantePago`, `LoteVerificacion` y `FondoTerceros` sin `negocio_id` | Toda tabla de cliente lleva `organizacion_id NOT NULL` y, si pertenece a un negocio, `negocio_id NOT NULL` | `NUC-RNF-14` exige la columna en todas las tablas de negocio para aplicar RLS (§5.3). |
| `MOD-D-02` | `Cargo` sin organización | `nuc_cargo.organizacion_id` | El Dueño puede ajustar los cargos (§2.5); sin la columna, un ajuste afectaría a todos los clientes. |
| `MOD-D-03` | `Cargo.permisos` y `Membresia.negocios_ids` como JSONB | Tablas puente `nuc_cargo_permiso` y `nuc_membresia_negocio`, más el catálogo `nuc_permiso` | Un JSONB no admite FK: no se podría garantizar que el permiso o el negocio existen. |
| `MOD-D-04` | `VersionModulo`, `Suscripcion`, `Permiso`, `CalificacionPago` como atributos | Tablas propias | §2.4 los lista como conceptos de su contexto, y la vigencia (`NUC-RN-01`) pide guardar su historia. |
| `MOD-D-05` | Flechas sin columna: `LoteVerificacion → Pago`, `ReglaAlerta → Alerta`, `Alerta → Notificacion` | FK `nuc_pago.lote_verificacion_id`, `nuc_alerta.regla_alerta_id`, `nuc_notificacion.alerta_id` | Un ERD necesita la FK que materialice cada relación. |
| `MOD-D-06` | `Movimiento` sin vínculo al pago ni al lote | FK `pago_id` y `lote_verificacion_id` en `nuc_movimiento` | Un `cobro_directo` no tiene `Aplicacion` y aun así genera movimiento (`NUC-CU-10`); el lote es la evidencia de quién lo confirmó. |
| `MOD-D-07` | `FondoTerceros.movimiento_id` (un fondo, un movimiento) | `nuc_movimiento.fondo_terceros_id` (un fondo, varios movimientos) | La recepción, la devolución y la aplicación son movimientos distintos del mismo fondo (`NUC-CU-13`); así se evita además una referencia circular. |
| `MOD-D-08` | `Pago` sin `registrado_por` | `nuc_pago.registrado_por` | `NUC-I-15` compara `verificado_por` con `registrado_por`. |
| `MOD-D-09` | `Tarea → Documento` como relación directa | El documento apunta a la tarea con `ref_tipo = 'nuc.tarea'` | Reutiliza `RefRegistro` (`NUC-D-13`) en lugar de una FK especial. |
| `MOD-D-10` | `ReglaAprobacion` y `TrabajoProgramado` no dibujados en A.1.3 | Tablas `nuc_regla_aprobacion` y `nuc_trabajo_programado` | §2.4 las lista y `NUC-CU-11` / `NUC-CU-20` las usan. |
| `MOD-D-11` | Objetivo mensual del negocio sin entidad | Parámetro con vigencia en `nuc_parametro` | El SRS lo trata como parámetro ("meta mensual", caso de uso de parámetros de `K9`). |
| `MOD-D-12` `[EQUIPO — 02/Ene/2027]` | `Organizacion.moneda_consolidacion`; `Pago.tipo_cambio` y `Movimiento.tipo_cambio` (`NUC-D-11`); transferencias entre monedas convertidas (`NUC-I-08`) | **Sin tipo de cambio en ninguna tabla.** Una cuenta tiene una sola moneda, fija; pago, aplicación y movimiento llevan la moneda de su cuenta y de su obligación; los totales salen por moneda. `moneda_base` del negocio queda solo como valor por defecto. | Decisión del equipo: el tipo de cambio varía y un negocio que trabaja en soles cobra en soles; convertir daría cifras que dependen del día elegido. Sigue la línea del módulo de inversiones (`INV-D-08`). Pendiente: cómo anotar un cambio de moneda hecho fuera del sistema. |
| `MOD-D-13` | `LoteVerificacion.monto_declarado` y `ReglaAprobacion.monto_desde` sin moneda | Columna `moneda` `[PROPUESTO]` en `nuc_lote_verificacion` y en `nuc_regla_aprobacion` | Resultado del análisis semántico ([doc 03, §3.3](03-diccionario-semantico-ontologico-nucleo.md#33-moneda-la-unidad-de-medida-del-monto)): un monto sin moneda es una cantidad sin unidad y no se puede comparar. Donde la moneda se deduce de otra tabla (`monto_aplicado`, `monto_emitido`), no se agrega columna. |

---

## 7. Lo que no se modela aquí

| Elemento | Por qué no es una tabla en este documento |
|----------|-------------------------------------------|
| `CampoConfigurable`, `FlujoEstado`, `Calculadora`, `TipoDocumento`, `PlantillaPDF` | Son **metadatos declarados** por plantillas y módulos (YAML versionado en Etapas 1–2, `D1`–`D3`), no datos del cliente. Se cargan y validan al arrancar. |
| `K8` Tablero (`Objetivo`, `Indicador`, `Tarjeta`, `EstadoResultadosPL`) | Son **vistas calculadas** sobre `nuc_movimiento` y `E2`; no guardan datos propios. |
| Conciliación bancaria (`NUC-CU-12`, Etapa 2) | El SRS no define aún sus atributos; se modelará cuando se especifique. |
| Tablas `c1_` (Clúster 1) e `inv_` (Inversiones) | Tienen su propia carpeta `03-modelado/`; extienden este modelo, no lo copian. |
| Otros motores (CRM, Agenda, Inventario, Comisiones) | Todavía no tienen especificación. |
| DDL físico completo (índices, triggers, particiones) | Se detalla en el ERD físico; aquí se fijan las tablas, claves y restricciones que exigen las reglas. |

---

## 8. Trazabilidad tabla → requerimientos

| Tabla | Requerimientos / casos de uso | Reglas | Invariantes |
|-------|-------------------------------|--------|-------------|
| `nuc_organizacion`, `nuc_suscripcion` | `NUC-CU-01` | `NUC-RN-20` | `NUC-I-01` |
| `nuc_negocio`, `nuc_activacion`, `nuc_modulo`, `nuc_version_modulo`, `nuc_plantilla` | `NUC-CU-02`; `NUC-EV-01`, `EV-02` | `NUC-RN-18`, `RN-24` | `NUC-I-01` |
| `nuc_usuario`, `nuc_membresia`, `nuc_membresia_negocio`, `nuc_cargo`, `nuc_permiso`, `nuc_cargo_permiso` | `NUC-CU-03`, `CU-04` | `NUC-RN-12`, `RN-13`, `RN-30` | — |
| `nuc_acceso_soporte` | `NUC-CU-05` | `NUC-RN-22` | `NUC-I-13` |
| `nuc_contacto`, `nuc_papel_contacto`, `nuc_calificacion_pago` | Casos de uso de `K3`; `E7` | `NUC-RN-21` | `NUC-I-01` |
| `nuc_obligacion` | `NUC-CU-08`; `E1` | `NUC-RN-02` | `NUC-I-03` |
| `nuc_pago`, `nuc_aplicacion`, `nuc_comprobante_pago`, `nuc_lote_verificacion` | `NUC-CU-09`, `CU-10`; `E4` | `NUC-RN-04` | `NUC-I-02`, `I-04`, `I-15` |
| `nuc_movimiento`, `nuc_cuenta` | `NUC-CU-10`, `CU-12` | `NUC-RN-01` | `NUC-I-05`, `I-06`, `I-07`, `I-08`, `I-14` |
| `nuc_fondo_terceros` | `NUC-CU-13` | `NUC-RN-27` | `NUC-I-07` |
| `nuc_periodo` | `NUC-CU-14`; `E3` | `NUC-RN-11` | `NUC-I-05`, `I-11` |
| `nuc_categoria`, `nuc_centro_costo` | Ingresos y egresos con centro de costo; P&L | `NUC-RN-24` | `NUC-I-07` |
| `nuc_documento` | Casos de uso de `K5` | `NUC-RN-29` | `NUC-I-12` |
| `nuc_tarea`, `nuc_regla_aprobacion`, `nuc_solicitud_aprobacion`, `nuc_mensaje` | `NUC-CU-11`; `NUC-RF-06` | `NUC-RN-15`, `RN-28` | `NUC-I-09`, `I-10` |
| `nuc_regla_alerta`, `nuc_alerta`, `nuc_notificacion`, `nuc_trabajo_programado` | `NUC-CU-19`, `CU-20`, `CU-21`; `E6` | `NUC-RN-25` | — |
| `nuc_parametro`, `nuc_registro_auditoria`, `nuc_outbox_evento` | Casos de uso de `K9`; `E5` | `NUC-RN-01`, `RN-02`, `RN-22`, `RN-25` | — |
| `mcr_contrato_recurrente`, `mcr_participante_contrato` | `MCR-RF-01`, `RF-07`, `RF-08`, `RF-09` | `MCR-RN-01`, `RN-06`, `RN-07` | `MCR-I-05`, `I-06` |
| `mcr_concepto_recurrente`, `mcr_tarifa_vigencia`, `mcr_regla_incremento_programado` | `MCR-RF-02`, `RF-03`, `RF-04`, `RF-10` | `MCR-RN-02`, `RN-03`, `RN-08` | `MCR-I-01`, `I-02`, `I-04` |
| `mcr_registro_emision_periodo` | `MCR-RF-05`, `RF-06` | `MCR-RN-04`, `RN-05` | `MCR-I-03` |
| `mcr_garantia_vinculada` | `MCR-RF-09` | `NUC-RN-27` | `NUC-I-07` |
