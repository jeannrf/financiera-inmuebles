# Especificación de Requerimientos de Software (SRS) v1.0 — Clúster 1: Activos, Alquileres y Espacios (`C1`)

| Atributo | Valor |
|----------|-------|
| **Código de documento** | `SRS-C1-01` |
| **Versión** | `1.0` |
| **Fecha** | 2026-11-30 |
| **Issue asociada** | `FIN-05` |
| **Estado** | En revisión. Listo para diseño de detalle (`FIN-07`, `FIN-08`), sujeto a los puntos pendientes de alinear con `SRS-NUC-01` (Apéndice E.2) |
| **Estándar de referencia** | Adaptado de IEEE Std 830 / ISO/IEC/IEEE 29148, con el mismo formato que `SRS-NUC-01` |
| **Ámbito** | **Capa 3** (paquete `c1-activos`) y **Capa 4** (plantilla `1.1-inmobiliaria`) |
| **Dependencias** | `SRS-NUC-01 >= 1.0` ([SRS del núcleo](../../../general/02-srs/01-srs-nucleo-saas.md)) · `SRS-MCR-01 >= 1.0` ([Motor de Cobro Recurrente](../../../general/02-srs/02-especificacion-motor-cobro-recurrente.md)) |
| **Fuentes consolidadas** | [Análisis del clúster 1](../01-analisis-negocio/00-README.md) (00 a 09), [cliente piloto](../../../clientes/cliente-piloto/README.md) (Ronda 1 del 10–13/Nov/2026 y Ronda 2 del 24/Nov/2026), [tablero maestro de decisiones](../../../clientes/cliente-piloto/02-preguntas-abiertas.md) y [mapa de clústeres](../../../general/01-analisis-negocio/10-mapa-de-clusters-y-reutilizacion.md) |

---

## Tabla de contenido

- [1. Introducción](#1-introducción)
- [2. Descripción general](#2-descripción-general)
- [3. Modelo de dominio del paquete `c1-activos`](#3-modelo-de-dominio-del-paquete-c1-activos)
- [4. Ciclos de vida](#4-ciclos-de-vida)
- [5. Requerimientos funcionales por proceso](#5-requerimientos-funcionales-por-proceso)
- [6. Reglas de negocio y cálculos](#6-reglas-de-negocio-y-cálculos)
- [7. Contratos con el núcleo y el motor](#7-contratos-con-el-núcleo-y-el-motor)
- [8. Requerimientos no funcionales](#8-requerimientos-no-funcionales)
- [Apéndice A. Extensibilidad para las verticales 1.1 a 1.4](#apéndice-a-extensibilidad-para-las-verticales-11-a-14)
- [Apéndice B. Matriz de trazabilidad](#apéndice-b-matriz-de-trazabilidad)
- [Apéndice C. Escenarios de validación](#apéndice-c-escenarios-de-validación)
- [Apéndice D. Parámetros configurables y valores del piloto](#apéndice-d-parámetros-configurables-y-valores-del-piloto)
- [Apéndice E. Preguntas abiertas, defaults y puntos por alinear](#apéndice-e-preguntas-abiertas-defaults-y-puntos-por-alinear)

---

## 1. Introducción

### 1.1 Propósito

Este documento especifica **solo lo que el Clúster 1 agrega** a la plataforma: el paquete de código `c1-activos` (Capa 3) y la plantilla declarativa `1.1-inmobiliaria` (Capa 4). Todo lo que ya resuelven el núcleo (`SRS-NUC-01`) o el Motor de Cobro Recurrente (`SRS-MCR-01`) se **referencia por su ID** y no se vuelve a redactar.

Está dirigido a:
- **Ingeniería**, como contrato de implementación del paquete `paquetes/c1-activos/` y de la plantilla `1.1-inmobiliaria`.
- **QA**, como base de las pruebas de cálculo (prorrateo, saldos, rendimiento, ocupación) y de los escenarios `C1-S01` a `C1-S18`.
- **Autores del modelado** (`FIN-07`, `FIN-08`), que derivan de la sección 3 las tablas `c1_*`.

> **Prueba de pertenencia.** Si un requerimiento se puede redactar sin palabras del rubro ("inquilino", "departamento", "submedidor", "suministro"), pertenece al núcleo o al motor y **no** se especifica aquí.

### 1.2 Alcance

| Incluido | Detalle |
|----------|---------|
| **Vertical piloto (1.1 + piezas de 1.2)** | Dueño que **construye o compra y alquila** sus propias unidades (8 departamentos, 2 cocheras y 1 puesto de mercado), con cobranza mensual, servicios prorrateados por suministro, rol de limpieza, mejoras, rendimiento por m² y cierre de mes. |
| **Requerimientos** | `C1-RF-20` a `C1-RF-54`, `C1-RF-55` a `C1-RF-71`, `C1-RF-83` y `C1-RNF-01` a `C1-RNF-03`. |
| **Verticales 1.3 y 1.4 y extensión de 1.1 y 1.2** | Solo como hipótesis de extensibilidad (Apéndice A, `C1-RF-100` a `C1-RF-143`). No hay cliente real que las valide. |

### 1.3 Exclusiones

| Elemento | Motivo |
|----------|--------|
| ~~Valorización del inmueble indexada a la UIT~~ (`C1-RF-45`, `C1-RN-09`, cálculo B2) | **Descartada** el 24/Nov/2026 (`C1-Q-62`). La UIT solo existe en el núcleo como parámetro tributario (`K9`, `NUC-RF-11`). El valor sale del **valor por m² depreciado** (B1-bis). |
| ~~Dossier judicial de desalojo~~ (`C1-RF-51`) | **Descartado** el 13/Nov/2026 (`C1-RN-50`). La empresa gestiona los desalojos fuera del sistema. |
| Liquidación a propietarios terceros | El piloto es el propietario (vertical 1.1 de administración de terceros: Apéndice A). |
| Publicación automática en portales inmobiliarios | Fuera de alcance ([07-fases](../01-analisis-negocio/07-fases-y-alcance.md#fuera-de-alcance)). |
| GPS, telemetría de flotas y control físico de accesos | Fuera de alcance. |
| Tasación profesional del inmueble | Se usa la aproximación del cliente: valor de mercado por m² depreciado. |
| Corte físico de servicios | El sistema **solo registra** la suspensión decidida por el dueño; no actúa sobre medidores ni proveedores (`C1-RN-46`). |
| Contratos, tarifas con vigencia, incrementos, emisión mensual y renovación | Ya los especifica `SRS-MCR-01`. Aquí solo se indica qué agrega el paquete (sección 5.1). |
| Pagos, verificación, documentos, alertas, aprobaciones, P&L, tablero y cierre | Ya los especifica `SRS-NUC-01`. Aquí solo se indica cómo los **parametriza o extiende** C1. |

### 1.4 Convenciones

**Marcas de origen** (las mismas de [docs/README.md](../../../README.md#convenciones) y de `SRS-NUC-01` §1.4):

| Marca | Significado |
|-------|-------------|
| `[CONFIRMADO]` | Lo dijo o validó el cliente piloto (Ronda 1, 10–13/Nov/2026). |
| `[CONFIRMADO — Ronda 2]` | Confirmado el 24/Nov/2026. |
| `[CONFIRMADO — PPT cliente]` / `[CONFIRMADO — Excel cliente]` | Viene de la presentación o de los Excel que entregó el cliente. |
| `[EQUIPO]` | Decisión técnica o de producto del equipo. |
| `[INFERIDO]` | Deducido del contexto; pendiente de validar. |
| `[PROPUESTO]` | Añadido por este SRS; requiere decisión. |
| `⚙` | Default enviado al cliente en la Ronda 2 o decisión del equipo registrada en el [tablero maestro](../../../clientes/cliente-piloto/02-preguntas-abiertas.md); rige salvo objeción. |
| `[PENDIENTE C1-Q-xx]` | Depende de una pregunta sin respuesta ni default. |

**Prefijos de identificadores:**

| Prefijo | Uso |
|---------|-----|
| `C1-RF-xx` / `C1-RNF-xx` | Requerimiento funcional o no funcional del clúster (se conservan los números del análisis). |
| `C1-RN-xx` | Regla de negocio del clúster. `C1-RN-52` en adelante son nuevas de este SRS. |
| `C1-P-xx` | Proceso de negocio del clúster ([04-procesos](../01-analisis-negocio/04-procesos-de-negocio.md)). |
| `C1-F-xx` | Fórmula normativa de este SRS (sección 6.2). |
| `C1-I-xx` | Invariante del paquete. |
| `C1-S-xx` | Escenario de validación (Apéndice C). |
| `C1-Q-xx` | Pregunta abierta del clúster. |
| `c1.*` | Tipos de registro (`D1`), permisos (`D2`), generadores (`E1`), indicadores (`E2`), condiciones (`E3`) y trabajos (`E6`) del paquete. |
| `NUC-*` / `MCR-*` | Elementos del núcleo y del motor; **solo se referencian**. |

**Ficha de requerimiento.** Igual a la de `SRS-NUC-01`, con dos campos propios: `Capa` (3 = paquete, 4 = plantilla) y `Apoya en` (piezas del núcleo o del motor que reutiliza). Los requerimientos que ya cubre el motor o el núcleo usan una **ficha de referencia** con los campos `Satisfecho por` y `Agrega C1`.

**Montos.** Todos los importes usan `NUMERIC(14,2)` y redondeo `HALF_UP` (`NUC-RNF-10`, `NUC-I-14`); los porcentajes intermedios no se redondean y se muestran con 2 decimales. Las cifras de los ejemplos son ilustrativas, salvo los totales de recibos tomados de los Excel del cliente.

### 1.5 Referencias

- `SRS-NUC-01`: [SRS del núcleo SaaS v1.0](../../../general/02-srs/01-srs-nucleo-saas.md)
- `SRS-MCR-01`: [Motor de Contratos y Cobro Recurrente v1.0](../../../general/02-srs/02-especificacion-motor-cobro-recurrente.md) (en especial §5.3)
- Análisis del clúster: [01-contexto](../01-analisis-negocio/01-contexto-y-objetivos.md) · [02-dominio](../01-analisis-negocio/02-dominio.md) · [03-actores](../01-analisis-negocio/03-actores-roles-privilegios.md) · [04-procesos](../01-analisis-negocio/04-procesos-de-negocio.md) · [05-reglas](../01-analisis-negocio/05-reglas-de-negocio-y-calculos.md) · [06-requerimientos](../01-analisis-negocio/06-requerimientos-preliminares.md) · [07-fases](../01-analisis-negocio/07-fases-y-alcance.md) · [08-preguntas](../01-analisis-negocio/08-preguntas-abiertas.md) · [09-glosario](../01-analisis-negocio/09-glosario.md)
- Cliente piloto: [configuración y datos](../../../clientes/cliente-piloto/03-configuracion-y-datos.md) · [Ronda 2](../../../clientes/cliente-piloto/05-cuestionario-ronda2-cierre.md) · [tablero maestro](../../../clientes/cliente-piloto/02-preguntas-abiertas.md)
- [Mapa de clústeres y reutilización](../../../general/01-analisis-negocio/10-mapa-de-clusters-y-reutilizacion.md)

---

## 2. Descripción general

### 2.1 Qué agrega C1 sobre el núcleo y el motor

El clúster responde tres preguntas del dueño: **¿está ocupada cada unidad?, ¿me pagaron? y ¿cuánto me rinde cada unidad?** Para eso combina piezas existentes con un paquete propio:

```mermaid
flowchart TB
    PL["Plantilla 1.1-inmobiliaria (Capa 4)\nVocabulario, cargos, alertas, campos extra, reportes"]
    PQ["Paquete c1-activos (Capa 3)\nInmuebles, unidades, suministros, lecturas, prorrateo,\nlimpieza, mejoras, incobrable, rendimiento por m²"]
    MCR["Motor cobro-recurrente (Capa 2)\nContrato, tarifas con vigencia, incrementos,\nemisión mensual, renovación"]
    NUC["Núcleo (Capa 1)\nK3 Contactos · K4 Obligaciones, pagos, cierre\nK5 Documentos · K6 Aprobaciones y flujos\nK7 Alertas · K8 Tablero · K9 Parámetros"]

    PL -->|"elige y configura"| PQ
    PL -->|"elige y configura"| MCR
    PQ -->|"usa servicios de"| MCR
    PQ -->|"E1, E2, E3, E4, E5, E6, E7 y D1 a D4"| NUC
    MCR -->|"E1, E3, E5, E6"| NUC
```

| Concepto del rubro | Pieza que lo resuelve | Dónde se especifica |
|--------------------|-----------------------|---------------------|
| Inquilino | `Contacto` + `PapelContacto = cliente` (K3), campos extra por `D3` | `NUC-RF-34`; C1 agrega campos (C1-RF-22) |
| Copia de DNI, boleta de pago | `Documento` (K5) con tipos sensibles `D4` | `NUC-RF-10`; C1 declara tipos (C1-RF-23) |
| Contrato de alquiler | `ContratoRecurrente` (MCR) con `objeto_ref = c1.unidad` | `MCR-RF-01`; C1 valida traslapes (C1-RF-24) |
| Alquiler, mantenimiento fijo, limpieza fija | `ConceptoRecurrente` + `TarifaVigencia` (MCR) | `MCR-RF-02`, `MCR-RF-03` |
| Cuota | `Obligacion` (K4), vocabulario "Cuota" | `NUC-RF-31`, `MCR-RF-05` |
| Voucher | `Pago` + `ComprobantePago` (K4) | `NUC-CU-09`, `NUC-CU-10` |
| Cuota de agua, luz o gas | `Obligacion` emitida por el generador `E1 c1.prorrateo_servicios` | **C1** (sección 5.3) |
| Cargo por reemplazo de limpieza | `Obligacion` emitida por `E1 c1.cargo_reemplazo_limpieza` | **C1** (sección 5.4) |
| Inmueble, unidad, tipo de unidad | Entidades `c1_*`; centros de costo `c1.inmueble` y `c1.unidad` | **C1** (sección 5.1) |
| Suministro, submedidor, lectura, recibo, prorrateo | Entidades `c1_*` | **C1** (sección 5.3) |
| Morosa, con acuerdo, incobrable | Marcas del paquete sobre `Obligacion`; incobrable = `Anulada` con motivo | **C1** (sección 5.2) |
| Propuesta de incobrable al dueño | `SolicitudAprobacion` (K6) creada por el trabajo `E6 c1.evaluar_morosidad` | **C1** (sección 5.2) |
| Suspensión de agua y luz | Entidad `c1_suspension` (solo registro) | **C1** (sección 5.2) |
| Rol de limpieza | `FlujoEstado` del núcleo (`NUC-RF-36`) sobre `c1_turno_limpieza` | **C1** (sección 5.4) |
| Gasto de mantenimiento con aprobación | Egreso (K4) + `ReglaAprobacion` (K6) | `NUC-CU-11`, `NUC-RF-17`; C1 parametriza (C1-RF-42) |
| Mejora (Capex) | Egreso (K4) + entidad `c1_mejora` | **C1** (sección 5.4) |
| Estudio de mercado, tasa de plazo fijo, rendimiento por m² | Entidades `c1_*` + cálculo del paquete | **C1** (sección 5.5) |
| Ocupación en el tablero | Indicador `E2 c1.indicador_ocupacion` | **C1** (sección 5.5) |
| Cobrado vs. objetivo | `K8` (núcleo) desde `Movimiento` | `NUC-RF-05` |
| Candado de mes | `Periodo` (K4) + condiciones `E3` del paquete | `NUC-RF-18`; C1 aporta condiciones (C1-RF-47) |
| Semáforo del inquilino | `CalificacionPago` (K3) + criterios `E7` | `NUC-RF-37`; C1 aporta criterios (C1-RF-36) |

### 2.2 Actores y permisos

Los actores son los del núcleo (`SRS-NUC-01` §2.5) con el vocabulario de la plantilla. En el piloto operan el **Dueño** y **1 analista** [CONFIRMADO]. El **inquilino** es contraparte externa: recibe correos y no inicia sesión en las etapas 1 y 2 (`C1-Q-30`); manda vouchers y fotos por WhatsApp al analista, que los sube [CONFIRMADO — 13/Nov/2026].

La matriz siguiente **extiende** la matriz del núcleo con los permisos `D2` del paquete y los del motor que asigna la plantilla. Los permisos del núcleo (`finanzas.*`, `periodo.*`, `tareas.*`…) no se repiten.

Leyenda: `SI` permitido por defecto · `NO` prohibido · `CONF` configurable por cargo.

| Permiso | Declarado por | Dueño | Analista (piloto) | Origen |
|---------|---------------|:-----:|:-----------------:|--------|
| `c1.gestionar_inmuebles` (inmuebles, unidades, tipos, suministros) | `D2` c1 | `SI` | `NO` | [INFERIDO] matriz C1 §3.2 |
| `c1.leer_medidores` (lecturas con foto) | `D2` c1 | `SI` | `SI` | [CONFIRMADO] |
| `c1.registrar_recibos` (recibos del proveedor) | `D2` c1 | `SI` | `SI` | [CONFIRMADO] |
| `c1.ejecutar_prorrateo` (calcular y emitir) | `D2` c1 | `SI` | `SI` | [CONFIRMADO] C1-P-05 |
| `c1.gestionar_limpieza` (turnos, fotos, cumplido o incumplido, reemplazo) | `D2` c1 | `SI` | `SI` | [CONFIRMADO — 13/Nov] |
| `c1.registrar_acuerdo_pago` | `D2` c1 | `SI` | `SI` | [INFERIDO] |
| `c1.decidir_incobrable` | `D2` c1 | `SI` | **`NO`** | [CONFIRMADO — Ronda 2] C1-Q-68; ver E.2-2 |
| `c1.registrar_suspension` (suspensión y reposición) | `D2` c1 | `SI` | `SI` | [INFERIDO] |
| `c1.registrar_mejora` | `D2` c1 | `SI` | `NO` | [INFERIDO] |
| `c1.registrar_estudio_mercado` | `D2` c1 | `SI` | `SI` | [CONFIRMADO] P11 |
| `c1.validar_estudio_mercado` | `D2` c1 | `SI` | `NO` | [CONFIRMADO] P11 |
| `c1.registrar_tasa_plazo_fijo` | `D2` c1 | `SI` | `SI` | [CONFIRMADO — 13/Nov] |
| `c1.ver_rendimiento` (rendimiento, valor por m², alquiler sugerido, recuperación) | `D2` c1 | `SI` | **`NO`** | [CONFIRMADO] P9; exige además `finanzas.ver_totales` |
| `c1.importar_excel` | `D2` c1 | `SI` | `NO` | [EQUIPO] |
| `mcr.gestionar_contratos` | `D2` MCR | `SI` | `NO` | [INFERIDO] C1-P-02 paso 3 |
| `mcr.modificar_tarifa` (montos e incrementos) | `D2` MCR | `SI` | `NO` | [INFERIDO] matriz C1 §3.2 |
| `mcr.rescindir_contrato` | `D2` MCR | `SI` | `NO` | `MCR-RF-09` |

> **Regla de visibilidad del analista** (`NUC-RN-12`, `NUC-RN-30`, [CONFIRMADO — P9]): el analista ve el monto individual de cada cuota, su saldo y el total de **un** recibo del proveedor que él mismo registra, pero nunca sumas entre inquilinos o unidades, recaudación, ocupación, valor ni rendimiento. La única suma que ve es el **estado de cuenta de un solo inquilino** (C1-RN-57), que necesita para cobrar; esta interpretación está pendiente de alinear con el núcleo (E.2-8).

### 2.3 Restricciones y suposiciones

**Restricciones:**
1. **Sin estados propios para la cuota:** el paquete no agrega estados a `Obligacion` (`NUC-RN-24`). "Morosa", "Con acuerdo" y "Con pago parcial" son **marcas** calculadas por el paquete; "Incobrable" es `Anulada` con motivo `incobrable` (sección 4.1).
2. **Totales ocultos al analista** en toda vista, reporte y exportación del paquete (`NUC-RN-30`, `C1-RF-63`).
3. **Datos sensibles** (copia de DNI, boleta de pago, datos laborales) bajo Ley N.º 29733: consentimiento al registrar y acceso restringido (`C1-RNF-01`, `D4`).
4. **La suspensión de servicios solo se registra.** El sistema no envía órdenes al proveedor ni corta nada; el riesgo legal lo asume el cliente y queda documentado (`C1-RN-46`, `C1-Q-67`).
5. **Sin desalojos** (`C1-RN-50`): el sistema conserva los datos del inquilino y su estado de cuenta, nada más.
6. **Prohibiciones del núcleo** (`SRS-NUC-01` §3.1.5): el paquete no escribe en tablas `nuc_*` ni `mcr_*`; usa los servicios de dominio. No importa código de otros paquetes.
7. **Vocabulario:** los términos del rubro solo existen en `paquetes/c1-activos/` y en la plantilla (`SRS-NUC-01` §3.4.5).

**Suposiciones:**
- Moneda base `PEN` para el negocio inmobiliario del piloto; ninguna operación de C1 usa `USD` en las etapas 1 y 2 [INFERIDO].
- Zona horaria `America/Lima`; el planificador corre a las 06:00 (`NUC-CU-20`).
- El período de lectura de medidores va del día 5 al día 5 [CONFIRMADO — Excel cliente].
- Volumen del piloto: 11 unidades, 1 analista, 2 negocios en la organización [CONFIRMADO].

---

## 3. Modelo de dominio del paquete `c1-activos`

Todas las entidades del paquete usan el prefijo físico `c1_`, llevan `organizacion_id NOT NULL` y `negocio_id NOT NULL` y quedan bajo `FORCE ROW LEVEL SECURITY` (`NUC-RF-13`, `NUC-I-01`). Las clases con estereotipo `<<K3>>`, `<<K4>>`, `<<K5>>`, `<<K6>>`, `<<K9>>` o `<<MCR>>` **no son del paquete**: se muestran solo para indicar cómo se enlazan, y el paquete las usa mediante servicios de dominio o `RefRegistro`.

### 3.1 Diagrama de clases

```mermaid
classDiagram
    class Zona {
        +UUID id
        +String nombre
        +String distrito
    }
    class Inmueble {
        +UUID id
        +UUID organizacion_id
        +UUID negocio_id
        +String nombre
        +String direccion
        +String distrito
        +UUID zona_id
        +Integer anio_construccion
        +Date fecha_adquisicion
        +Decimal costo_adquisicion
        +String modalidad_servicios
        +String estado
    }
    class TipoUnidad {
        +UUID id
        +String codigo
        +String nombre
        +Boolean usa_submedidores
        +Boolean admite_gas
        +Boolean cobra_mantenimiento
        +Boolean participa_limpieza
        +Boolean cuenta_ocupacion
    }
    class Unidad {
        +UUID id
        +UUID inmueble_id
        +UUID tipo_unidad_id
        +String codigo
        +Integer piso
        +Decimal area_m2
        +String modalidad_servicios
        +String estado_operativo
        +JSONB campos_adicionales
    }
    class Suministro {
        +UUID id
        +UUID inmueble_id
        +String servicio
        +String numero
        +UUID proveedor_contacto_id
        +String modalidad
    }
    class Submedidor {
        +UUID id
        +UUID unidad_id
        +UUID suministro_id
        +String numero
        +Integer decimales
        +Date vigente_desde
        +Date vigente_hasta
    }
    class Lectura {
        +UUID id
        +UUID submedidor_id
        +String periodo
        +Date fecha_lectura
        +Decimal valor
        +UUID foto_documento_id
        +String origen
    }
    class ReciboServicio {
        +UUID id
        +UUID suministro_id
        +String periodo
        +Date lectura_desde
        +Date lectura_hasta
        +Decimal monto_total
        +JSONB montos_por_concepto
        +UUID documento_id
        +UUID obligacion_proveedor_id
    }
    class Prorrateo {
        +UUID id
        +UUID recibo_id
        +String estado
        +UUID calculado_por
        +DateTime emitido_en
    }
    class LineaProrrateo {
        +UUID id
        +UUID prorrateo_id
        +UUID unidad_id
        +String concepto
        +Decimal consumo
        +Decimal porcentaje
        +Decimal monto_calculado
        +Decimal ajuste_residuo
        +Decimal monto_final
        +UUID obligacion_id
        +String motivo_exclusion
    }
    class Mejora {
        +UUID id
        +UUID inmueble_id
        +UUID unidad_id
        +Date fecha
        +String descripcion
        +Decimal monto
        +UUID pago_egreso_id
    }
    class Autovaluo {
        +UUID id
        +UUID inmueble_id
        +Integer anio
        +Decimal valor_autovaluo
        +Decimal impuesto_predial
        +Decimal arbitrios_anuales
        +Date fecha_pago
        +UUID documento_id
    }
    class AcuerdoPago {
        +UUID id
        +UUID obligacion_id
        +Date fecha_pedido
        +JSONB fechas_prometidas
        +String estado
    }
    class DecisionIncobrable {
        +UUID id
        +UUID obligacion_id
        +UUID solicitud_id
        +String resultado
        +String motivo
        +UUID decidido_por
        +DateTime decidido_en
    }
    class Suspension {
        +UUID id
        +UUID unidad_id
        +JSONB servicios
        +UUID obligacion_id
        +Date fecha_suspension
        +UUID ordenada_por
        +Date fecha_reposicion
        +String motivo_reposicion
    }
    class TurnoLimpieza {
        +UUID id
        +UUID inmueble_id
        +UUID unidad_id
        +Date desde
        +Date hasta
        +String estado
        +Decimal cargo_reemplazo
        +UUID obligacion_cargo_id
    }
    class EstudioMercado {
        +UUID id
        +UUID zona_id
        +UUID tipo_unidad_id
        +Date fecha
        +Date vigente_desde
        +Decimal alquiler_m2
        +Decimal precio_nuevo_m2
        +String estado
        +UUID validado_por
    }
    class Comparable {
        +UUID id
        +UUID estudio_id
        +String clase
        +String fuente
        +Decimal area_m2
        +Decimal precio
        +Date fecha_aviso
    }
    class TasaPlazoFijo {
        +UUID id
        +Decimal tasa_anual
        +Date vigente_desde
        +String fuente
    }
    class Contacto {
        <<K3>>
    }
    class Obligacion {
        <<K4>>
    }
    class Pago {
        <<K4>>
    }
    class Documento {
        <<K5>>
    }
    class SolicitudAprobacion {
        <<K6>>
    }
    class ContratoRecurrente {
        <<MCR>>
    }

    Zona "1" --> "*" Inmueble
    Inmueble "1" --> "1..*" Unidad
    TipoUnidad "1" --> "*" Unidad
    Inmueble "1" --> "*" Suministro
    Suministro "1" --> "*" Submedidor
    Unidad "1" --> "*" Submedidor
    Submedidor "1" --> "*" Lectura
    Suministro "1" --> "*" ReciboServicio
    ReciboServicio "1" --> "0..*" Prorrateo
    Prorrateo "1" --> "1..*" LineaProrrateo
    LineaProrrateo "*" --> "0..1" Obligacion : emite
    ReciboServicio "*" --> "0..1" Obligacion : por pagar al proveedor
    Inmueble "1" --> "*" Mejora
    Inmueble "1" --> "*" Autovaluo
    Inmueble "1" --> "*" TurnoLimpieza
    Unidad "1" --> "*" TurnoLimpieza
    Unidad "1" --> "*" Suspension
    Obligacion "1" --> "0..*" AcuerdoPago
    Obligacion "1" --> "0..*" DecisionIncobrable
    DecisionIncobrable "*" --> "1" SolicitudAprobacion
    Zona "1" --> "*" EstudioMercado
    EstudioMercado "1" --> "*" Comparable
    ContratoRecurrente "*" --> "1" Unidad : objeto_ref c1.unidad
    Contacto "1" --> "*" ContratoRecurrente : titular_pagador
    Lectura "*" --> "0..1" Documento : foto
    Mejora "*" --> "0..1" Pago : egreso
```

### 3.2 Diccionario de entidades

| Entidad (tabla) | Tipo `D1` | Qué guarda | Reglas clave |
|-----------------|-----------|------------|--------------|
| `Zona` (`c1_zona`) | — | Distrito o sector usado por el estudio de mercado. | Catálogo del negocio. |
| `Inmueble` (`c1_inmueble`) | `c1.inmueble` | Edificio o predio: dirección, zona, **año de construcción**, fecha y costo de adquisición o construcción, modalidad de servicios por defecto. Es **centro de costo**. | Sin valor UIT (`C1-Q-62`). |
| `TipoUnidad` (`c1_tipo_unidad`) | — | Catálogo configurable: departamento, cochera, puesto de mercado. Cada tipo declara qué usa (submedidores, gas, mantenimiento, limpieza, ocupación). | `C1-RF-60`, `NUC-RN-25`. |
| `Unidad` (`c1_unidad`) | `c1.unidad` | Unidad alquilable: código libre ("1A", "501", "C-03"), piso, **área en m²**, modalidad de servicios (hereda la del inmueble), estado operativo. Es **centro de costo**. | `C1-I-02`, `C1-RN-32`. |
| `Suministro` (`c1_suministro`) | `c1.suministro` | Número de servicio del proveedor (agua, luz o gas) del inmueble y su modalidad: `prorrateo` o `traslado_directo`. | Gas siempre `traslado_directo` ⚙ (`C1-Q-34`). |
| `Submedidor` (`c1_submedidor`) | `c1.submedidor` | Medidor interno de una unidad, ligado a **un** suministro del mismo servicio. `decimales = 3` para agua. | `C1-I-05`. |
| `Lectura` (`c1_lectura`) | `c1.lectura` | Lectura del período con foto como evidencia. | `C1-I-03`, `C1-RN-58`. |
| `ReciboServicio` (`c1_recibo_servicio`) | `c1.servicio_recibo` | Recibo del proveedor por suministro y período, con montos por concepto (agua y alcantarillado; energía; gas) y archivo. Crea la obligación por pagar al proveedor. | `C1-RF-37`, `C1-RF-41`. |
| `Prorrateo` y `LineaProrrateo` (`c1_prorrateo`, `c1_linea_prorrateo`) | `c1.prorrateo` | Cálculo del reparto de un recibo y su resultado por unidad y concepto, con el ajuste de residuo. | `C1-I-01`, `C1-I-04`, `C1-F-03`. |
| `Mejora` (`c1_mejora`) | `c1.mejora` | Inversión de capital en el inmueble o una unidad, enlazada al egreso del núcleo. | `C1-RN-08`. |
| `Autovaluo` (`c1_autovaluo`) | `c1.autovaluo` | Autovalúo anual, impuesto predial, arbitrios, fecha de pago y archivo. | `C1-RF-55`, ⚙ `C1-Q-57`. |
| `AcuerdoPago` (`c1_acuerdo_pago`) | `c1.acuerdo_pago` | Pedido de pagar por partes: fecha del pedido y fechas prometidas. | `C1-RN-45`. |
| `DecisionIncobrable` (`c1_decision_incobrable`) | `c1.decision_incobrable` | Resultado de la propuesta del día 7: declarada o rechazada, por quién y cuándo. | `C1-RN-47`. |
| `Suspension` (`c1_suspension`) | `c1.suspension` | Registro de suspensión de agua o luz y su reposición. | `C1-RN-46`, `C1-I-08`. |
| `TurnoLimpieza` (`c1_turno_limpieza`) | `c1.turno_limpieza` | Turno rotativo de limpieza de áreas comunes con fotos y cargo por reemplazo. | `C1-RN-14`. |
| `EstudioMercado` y `Comparable` (`c1_estudio_mercado`, `c1_comparable`) | `c1.estudio_mercado` | Avisos de alquiler y de venta de nuevos por zona y tipo de unidad, y sus promedios por m² con vigencia. | `C1-RN-44`, `C1-I-06`. |
| `TasaPlazoFijo` (`c1_tasa_plazo_fijo`) | `c1.tasa_plazo_fijo` | Tasa media anual de plazo fijo con fecha y fuente. | `C1-RN-49`. |

**Lo que el paquete no modela** porque ya existe: el contrato, sus participantes, conceptos y tarifas (`mcr_*`); la cuota, el pago, el voucher y el movimiento (`nuc_*` de K4); los archivos (K5); las aprobaciones y el flujo de estados (K6); las alertas (K7); los parámetros (K9).

### 3.3 Invariantes del paquete

| ID | Invariante | Garantía |
|----|------------|----------|
| `C1-I-01` | En un prorrateo `Emitido`, la suma de `monto_final` de cada concepto es **exactamente** el monto de ese concepto en el recibo. | Validación transaccional al emitir + `CHECK` diferido; prueba `C1-RNF-03`. |
| `C1-I-02` | Una unidad no tiene dos contratos `Vigente` o `PorVencer` con fechas que se traslapen (`C1-RN-30`). | Validación del paquete antes de delegar en `MCR-RF-01` y `MCR-RF-08`. |
| `C1-I-03` | `lectura_actual >= lectura_anterior` del mismo submedidor, salvo que la lectura tenga `origen = cambio_medidor`. | `CHECK` en servicio + motivo obligatorio. |
| `C1-I-04` | Un recibo tiene como máximo un prorrateo `Emitido`. | Índice `UNIQUE` parcial sobre `(recibo_id) WHERE estado = 'Emitido'`. |
| `C1-I-05` | Un submedidor pertenece a un único suministro del **mismo servicio** y del **mismo inmueble** que su unidad. | `CHECK` + llaves compuestas. |
| `C1-I-06` | Un estudio de mercado `Validado` no se edita; un cambio crea un estudio nuevo con su `vigente_desde` (`NUC-RN-01`). | Trigger anti-`UPDATE` sobre campos de precio. |
| `C1-I-07` | Una unidad tiene como máximo una suspensión abierta por servicio. | Índice `UNIQUE` parcial `(unidad_id, servicio) WHERE fecha_reposicion IS NULL`. |
| `C1-I-08` | Toda entidad `c1_*` pertenece a una única `organizacion_id` y un único `negocio_id`. | Herencia de `NUC-I-01` (`FORCE RLS`). |

---

## 4. Ciclos de vida

### 4.1 Cuota (`Obligacion` del núcleo)

La cuota usa **solo los estados del núcleo** (`SRS-NUC-01` §3.2.4): `Pendiente`, `Parcial`, `Vencida`, `Pagada` y `Anulada`. El paquete no agrega estados (`NUC-RN-24`). Lo propio del rubro son **marcas calculadas**, que se muestran junto al estado:

| Marca del paquete | Condición | Dónde se usa |
|-------------------|-----------|--------------|
| **Morosa** | `saldo > 0` y `días_atraso >= umbral_morosidad` (7 en el piloto), con `días_atraso` contado desde el **vencimiento original** aunque haya abonos (⚙ `C1-Q-60`, `C1-F-02`). | Alerta del día 7, celda en rojo (`C1-RF-70`), propuesta de incobrable. |
| **Con pago parcial** | `0 < Σ aplicaciones verificadas < monto`. | Vista tipo tabla y estado de cuenta. |
| **Con acuerdo** | Existe un `AcuerdoPago` en estado `Vigente` sobre la cuota. | Suspende la propuesta de incobrable (`C1-RN-45`). |
| **Incobrable** | Estado `Anulada` con `motivo = incobrable` y una `DecisionIncobrable` declarada por el dueño. | Cierre de mes, historial, semáforo. |
| **Incobrable no recuperable** | Incobrable cuyo período quedó `Cerrado` sin cobro (si se cobra después, se registra recuperación en el mes abierto actual sin reabrir el mes cerrado). | Historial del inquilino (`C1-RN-48`). |

"Por verificar" **no** es estado de la cuota: es estado del `Pago` (`NUC-I-04`). Mientras un voucher espera verificación, la cuota conserva su estado y su saldo.

```mermaid
stateDiagram-v2
    [*] --> Pendiente: emisión por MCR o por E1 c1
    Pendiente --> Parcial: pago verificado menor al saldo
    Pendiente --> Pagada: pago verificado deja saldo 0
    Pendiente --> Vencida: pasa vence_en con saldo mayor a 0
    Parcial --> Pagada: saldo llega a 0
    Parcial --> Vencida: pasa vence_en con saldo mayor a 0
    Vencida --> Parcial: abono verificado
    Vencida --> Pagada: liquidación del saldo
    Vencida --> Anulada: dueño declara incobrable (estado terminal)
    note right of Vencida
        Marca Morosa desde el día 7
        Marca Con acuerdo si hay AcuerdoPago vigente
    end note
    note right of Anulada
        Motivo incobrable (estado terminal)
        Conserva sus aplicaciones previas
        Si se cobra luego: recuperación en período abierto (C1-RN-48)
    end note
```

> La transición `Parcial → Anulada` (incobrable con abonos previos) **no existe** hoy en el núcleo, que exige "sin pagos aplicados" para `Pendiente → Anulada`. La propuesta de alineación está en E.2-1.

### 4.2 Unidad

La **ocupación** no se guarda: se deriva de si existe un contrato del motor en `Vigente` o `PorVencer` cuyo `objeto_ref` es la unidad y cuyo rango de fechas incluye el día consultado. El paquete solo guarda el **estado operativo**.

```mermaid
stateDiagram-v2
    [*] --> Disponible: alta de la unidad
    Disponible --> Ocupada: contrato MCR pasa a Vigente
    Ocupada --> Disponible: contrato Finalizado o Rescindido sin sucesor
    Ocupada --> Ocupada: renovación MCR-RF-08
    Disponible --> EnMantenimiento: dueño la retira del alquiler
    EnMantenimiento --> Disponible: dueño la reintegra
    Disponible --> DadaDeBaja: venta o baja definitiva
    EnMantenimiento --> DadaDeBaja: baja definitiva
    DadaDeBaja --> [*]
```

| Estado | Cuenta como alquilable (`C1-F-08`) | Puede recibir contrato nuevo |
|--------|:----------------------------------:|:----------------------------:|
| `Disponible` (libre) | Sí | Sí |
| `Ocupada` | Sí | No (`C1-I-02`), salvo contrato sucesor que empiece al terminar el actual |
| `EnMantenimiento` | **No** (`C1-RN-32`) | No |
| `DadaDeBaja` | No | No |

Un tipo de unidad con `cuenta_ocupacion = false` tampoco cuenta como alquilable.

### 4.3 Turno de limpieza

Se implementa con el motor genérico de estados del núcleo (`FlujoEstado`, `NUC-RF-36`), declarado por la plantilla. El reemplazo **no es un estado**: es una acción sobre `Incumplido` que genera un cargo [CONFIRMADO — 13/Nov/2026].

```mermaid
stateDiagram-v2
    [*] --> Programado: E6 c1.generar_turnos_limpieza
    Programado --> Reportado: analista sube las fotos del inquilino
    Reportado --> Cumplido: analista revisa y aprueba
    Reportado --> Incumplido: fotos no acreditan la limpieza
    Programado --> Incumplido: vence el turno sin fotos o el inquilino pide reemplazo
    Cumplido --> [*]
    Incumplido --> [*]
    note right of Incumplido
        Acción registrar reemplazo
        emite el cargo por E1 c1.cargo_reemplazo_limpieza
    end note
```

| Transición | Quién | Condición |
|------------|-------|-----------|
| `Programado → Reportado` | Analista o Dueño (`c1.gestionar_limpieza`) | Al menos 1 foto adjunta (`K5`). |
| `Reportado → Cumplido` / `Reportado → Incumplido` | Analista o Dueño | Comentario obligatorio si es `Incumplido`. |
| `Programado → Incumplido` | Planificador (día siguiente a `hasta` sin fotos) o Analista (pedido del inquilino) | Automática o con motivo. |
| Acción *registrar reemplazo* | Analista o Dueño | Solo en `Incumplido`; una sola vez por turno. |

### 4.4 Prorrateo

```mermaid
stateDiagram-v2
    [*] --> Borrador: recibo registrado
    Borrador --> Calculado: todas las lecturas del suministro cargadas
    Calculado --> Borrador: se corrige una lectura
    Calculado --> Emitido: analista confirma y E1 crea las cuotas
    Emitido --> Anulado: dueño anula con motivo
    Anulado --> [*]
    Emitido --> [*]
```

Un prorrateo `Emitido` no se edita. Si hubo un error, el dueño lo anula: el paquete pide al núcleo anular las cuotas sin aplicaciones y deja las que ya tienen pagos para corregirlas con una nota de crédito o devolución [PROPUESTO]; luego se calcula uno nuevo.

### 4.5 Acuerdo de pago por partes

```mermaid
stateDiagram-v2
    [*] --> Vigente: se registra el pedido del inquilino
    Vigente --> Cumplido: la cuota llega a saldo 0
    Vigente --> Incumplido: vence una fecha prometida sin el abono
    Incumplido --> [*]
    Cumplido --> [*]
```

Al pasar a `Incumplido`, la cuota vuelve a ser candidata a la propuesta de incobrable [PROPUESTO].

### 4.6 Mes (`Periodo` del núcleo)

El ciclo es el del núcleo (`SRS-NUC-01` §3.2.4: `Abierto → EnCierre → Cerrado`, cierre definitivo sin reapertura para preservar el P&L en base caja `NUC-D-10`). El paquete solo aporta:
- Las condiciones de cierre `E3` (sección 7.1 y `C1-RF-47`).
- La categoría de ingreso **"Recuperación de incobrable"** para que el `Dueño` registre cualquier cobro posterior en el período `Abierto` actual referenciando la cuota incobrable original vía `RefRegistro` (`C1-RN-48`, alineado con `NUC-Q-35` cerrada).

---

## 5. Requerimientos funcionales por proceso

### 5.0 Disposición de todos los requerimientos del clúster

Prioridad MoSCoW y etapa según [06-requerimientos](../01-analisis-negocio/06-requerimientos-preliminares.md) y [07-fases](../01-analisis-negocio/07-fases-y-alcance.md). **Tipo:** `ESP` especificado aquí · `MCR` satisfecho por el motor (solo se agrega lo propio) · `NUC` satisfecho por el núcleo (solo se parametriza) · `DESC` descartado.

| ID | Requerimiento | Prio. | Etapa | Tipo | Sección |
|----|---------------|:-----:|:-----:|:----:|:-------:|
| C1-RF-20 | Registrar inmuebles | M | 1 | ESP | 5.1 |
| C1-RF-21 | Registrar unidades | M | 1 | ESP | 5.1 |
| C1-RF-22 | Registrar inquilinos | M | 1 | NUC | 5.1 |
| C1-RF-23 | Adjuntar DNI y boleta de pago | M | 1 | NUC | 5.1 |
| C1-RF-24 | Registrar contratos | M | 1 | MCR | 5.1 |
| C1-RF-25 | Cuotas mensuales automáticas | M | 1 | MCR | 5.1 |
| C1-RF-26 | Historial de montos | M | 1 | MCR | 5.1 |
| C1-RF-27 | Incrementos programados | M | 1 | MCR | 5.1 |
| C1-RF-28 | Registrar pago y voucher | M | 1 | NUC | 5.2 |
| C1-RF-29 | Verificar voucher | M | 1 | NUC | 5.2 |
| C1-RF-30 | Aviso de archivo duplicado | S | 1 | NUC | 5.2 |
| C1-RF-31 | Consultar vouchers por inquilino y período | M | 1 | NUC | 5.2 |
| C1-RF-32 | Lista semanal y "hoy vence" | M | 1 | ESP | 5.2 |
| C1-RF-33 | Alerta al dueño por atraso | M | 1 | NUC | 5.2 |
| C1-RF-34 | Alerta de renovación | M | 1 | MCR | 5.1 |
| C1-RF-35 | Historial del inquilino | M | 1 | ESP | 5.1 |
| C1-RF-36 | Calificación del inquilino | S | 2 | ESP | 5.2 |
| C1-RF-37 | Registrar recibos del proveedor | M | 2 | ESP | 5.3 |
| C1-RF-38 | Registrar lecturas con foto | M | 2 | ESP | 5.3 |
| C1-RF-39 | Calcular el prorrateo | M | 2 | ESP | 5.3 |
| C1-RF-40 | Resumen de servicios por correo | S | 2 | ESP | 5.3 |
| C1-RF-41 | Pago del recibo al proveedor | S | 2 | ESP | 5.3 |
| C1-RF-42 | Gastos de mantenimiento con aprobación | S | 2 | NUC | 5.4 |
| C1-RF-43 | Rol de limpieza | S | 2 | ESP | 5.4 |
| C1-RF-44 | Registrar mejoras | M | 2 | ESP | 5.4 |
| ~~C1-RF-45~~ | ~~Valor actualizado con la UIT~~ | — | — | DESC | 1.3 |
| C1-RF-46 | Rendimiento neto por m² | M | 2 | ESP | 5.5 |
| C1-RF-47 | Cierre de mes y recuperación de incobrables | S | 2 | ESP | 5.6 |
| C1-RF-48 | Saludo de cumpleaños | C | 2 | ESP | 5.2 |
| C1-RF-49 | Exportar reportes | S | 2 | ESP | 5.2 |
| C1-RF-50 | Importar los Excel del cliente | S | 1 | ESP | 5.1 |
| ~~C1-RF-51~~ | ~~Dossier de desalojo~~ | — | — | DESC | 1.3 |
| C1-RF-52 | Estado de cuenta en PDF | S | 2 | NUC | 5.2 |
| C1-RF-53 | Propuesta y decisión de incobrable | M | 1 | ESP | 5.2 |
| C1-RF-54 | Comparación con tasa de plazo fijo | S | 2 | ESP | 5.5 |
| C1-RF-55 | Autovalúo anual | M | 1 | ESP | 5.1 |
| C1-RF-56 | Vista tipo tabla de cuotas | M | 1 | MCR | 5.1 |
| C1-RF-57 | Alerta por falta de pago al analista y al dueño | M | 1 | NUC | 5.2 |
| C1-RF-58 | Traslado del gas sin prorrateo | S | 2 | ESP | 5.3 |
| C1-RF-59 | Pagos parciales sin intereses | M | 1 | NUC | 5.2 |
| C1-RF-60 | Catálogo de tipos de unidad | M | 1 | ESP | 5.1 |
| C1-RF-61 | Submedidor ligado a suministro | M | 2 | ESP | 5.3 |
| C1-RF-62 | Indicador de ocupación | S | 2 | ESP | 5.5 |
| C1-RF-63 | Ocultar sumas al analista | M | 1 | NUC | 5.2 |
| C1-RF-64 | Estudio de mercado por zona | M | 2 | ESP | 5.5 |
| C1-RF-65 | Área y antigüedad | M | 1 | ESP | 5.1 |
| C1-RF-66 | Alquiler sugerido | S | 2 | ESP | 5.5 |
| C1-RF-67 | Acuerdo de pago por partes | M | 1 | ESP | 5.2 |
| C1-RF-68 | Suspensión y reposición de servicios | S | 2 | ESP | 5.2 |
| C1-RF-69 | Pagos de servicios del inquilino | M | 2 | NUC | 5.3 |
| C1-RF-70 | Morosidad marcada en la cuota | M | 1 | ESP | 5.2 |
| C1-RF-71 | Reglas de conversión del Excel | S | 1 | ESP | 5.1 |
| C1-RF-83 | Portal del inquilino | C | 3 | ESP | 5.7 |

---

### 5.1 Cartera: inmuebles, unidades, inquilinos y contratos (`C1-P-01`, `C1-P-02`, `C1-P-04`, `C1-P-11`)

```mermaid
sequenceDiagram
    autonumber
    actor D as Dueño
    actor A as Analista
    participant C1 as Paquete c1-activos
    participant K3 as K3 Directorio
    participant K5 as K5 Documentos
    participant MCR as Motor cobro-recurrente
    participant K4 as K4 Finanzas

    D->>C1: Registrar inmueble, unidades, tipos y área (C1-RF-20, 21, 60, 65)
    A->>K3: Buscar DNI en la organización (NUC-CU-06)
    K3-->>A: Ficha existente con semáforo o alta nueva
    A->>K5: Adjuntar DNI y boleta como documentos sensibles D4 (C1-RF-23)
    D->>C1: Crear contrato de alquiler sobre la unidad 2A (C1-RF-24)
    C1->>C1: Validar que 2A no tenga contrato traslapado (C1-I-02)
    C1->>MCR: Registrar y activar contrato con titular y conceptos (MCR-RF-01, 02)
    MCR->>K4: Emitir cuota del mes vía E1 mcr.emision_periodica (MCR-RF-05)
```

```text
ID:            C1-RF-20
Nombre:        Registro de inmuebles
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 1
Origen:        [CONFIRMADO] C1-P-01, P11; [CONFIRMADO — Ronda 2] C1-Q-62
Descripción:   El Dueño registra cada inmueble con nombre, dirección, distrito, zona, año de
               construcción, fecha y costo de adquisición o construcción y modalidad de servicios
               por defecto (`dueño_paga_y_prorratea` | `inquilino_paga_directo`). El inmueble se
               registra como centro de costo `c1.inmueble` (D1). No se pide ningún valor UIT.
Apoya en:      NUC-RF-30 (CentroCosto vía RefRegistro), K9 (zona como catálogo del negocio)
Reglas:        C1-RN-08, NUC-RN-24
Criterio de aceptación:
  Dado un Dueño en el negocio inmobiliario,
  cuando registra el inmueble "Edificio SMP" en la zona "San Martín de Porres", año de construcción 2016,
  costo S/ 500,000.00 y modalidad "dueño paga y prorratea",
  entonces el inmueble queda disponible como centro de costo, su antigüedad en 2026 se calcula en 10 años
  y el formulario no muestra ningún campo de UIT ni de valor actualizado.
```

```text
ID:            C1-RF-21
Nombre:        Registro de unidades alquilables
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 1
Origen:        [CONFIRMADO] P5, C1-P-01; [CONFIRMADO — Ronda 2] C1-Q-58
Descripción:   El Dueño registra las unidades de un inmueble con tipo (C1-RF-60), código libre único
               dentro del inmueble, piso opcional, área en m² (C1-RF-65), modalidad de servicios
               (hereda la del inmueble y puede cambiarse por unidad [INFERIDO]) y estado operativo
               inicial `Disponible`. Cada unidad es un centro de costo `c1.unidad`.
Apoya en:      NUC-RF-30 (CentroCosto), D1 c1.unidad
Reglas:        C1-RN-32, C1-I-02
Criterio de aceptación:
  Dado el inmueble "Edificio SMP",
  cuando el Dueño registra las unidades "1A" (departamento, 80 m²), "C-01" (cochera, 12.5 m²) y otra "1A",
  entonces se crean "1A" y "C-01" como centros de costo y la segunda "1A" se rechaza por código duplicado en el inmueble.
```

```text
ID:            C1-RF-60
Nombre:        Catálogo configurable de tipos de unidad
Capa:          3 (paquete) con valores iniciales en la plantilla (Capa 4)
Prioridad:     M          Etapa: 1
Origen:        [CONFIRMADO] P5; [CONFIRMADO — Ronda 2] C1-Q-58; ⚙ C1-Q-73
Descripción:   El paquete mantiene un catálogo de tipos de unidad por negocio. Cada tipo declara si usa
               submedidores, si admite gas, si cobra mantenimiento, si participa del rol de limpieza y si
               cuenta para la ocupación. La plantilla carga 3 tipos iniciales: Departamento (todo sí),
               Cochera (contrato sí; submedidores, gas, mantenimiento y limpieza no) y Puesto de mercado
               (solo alquiler ⚙ C1-Q-73). Al agregar un concepto recurrente al contrato, el paquete rechaza
               los conceptos que el tipo no admite.
Apoya en:      MCR-RF-02 (conceptos), D3 (vocabulario), NUC-RN-25
Reglas:        NUC-RN-25
Criterio de aceptación:
  Dado un contrato sobre la cochera "C-01" con alquiler de S/ 150.00,
  cuando el Analista intenta agregar el concepto "Mantenimiento" de S/ 185.00,
  entonces el sistema lo rechaza indicando que el tipo "Cochera" no cobra mantenimiento,
  y el mismo concepto sí se acepta en el departamento "1A".
```

```text
ID:            C1-RF-65
Nombre:        Área de la unidad, año de construcción y antigüedad
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 1
Origen:        [CONFIRMADO] P11
Descripción:   El área en m² es obligatoria en toda unidad (NUMERIC(10,2), > 0) y el año de construcción
               en todo inmueble. El paquete calcula la antigüedad y la tasa de depreciación aplicable
               según C1-F-04, con la tasa anual y el tope leídos de K9 (1 % y 50 % en el piloto, ⚙ C1-Q-64).
               El valor depreciado se calcula en C1-RF-46 (Etapa 2); en Etapa 1 solo se capturan los datos.
Apoya en:      NUC-RF-11 (Parametro con vigencia)
Reglas:        C1-RN-43, C1-F-04
Criterio de aceptación:
  Dado un inmueble construido en 1966 y la tasa de depreciación de 1 % anual con tope de 50 %,
  cuando se consulta la antigüedad en 2026,
  entonces el sistema muestra 60 años y una depreciación aplicada de 50 % (no 60 %).
```

```text
ID:             C1-RF-22
Nombre:         Registro de inquilinos
Capa:           4 (plantilla: campos extra D3 sobre Contacto)
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO] C1-P-02
Satisfecho por: NUC-RF-34, NUC-CU-06 (contacto único por documento en la organización, NUC-RN-21)
Agrega C1:      El papel `cliente` se rotula "Inquilino" (D3). JSON Schema de `campos_adicionales`:
                `fecha_nacimiento` (date), `empresa_razon_social`, `empresa_ruc` (11 dígitos),
                `direccion_trabajo` (strings). Los datos laborales se marcan sensibles (D4, C1-RNF-01).
                Teléfono y correo se toman de los campos de contacto del núcleo (ver E.2-7).
Criterio de aceptación:
  Dado un inquilino con DNI 12345678 ya registrado en el negocio de inversiones de la misma organización,
  cuando el Analista lo registra como inquilino con RUC de empresa "2010012345" (10 dígitos),
  entonces el sistema reutiliza el contacto, agrega el papel "Inquilino" y rechaza el RUC por no tener 11 dígitos.
```

```text
ID:             C1-RF-23
Nombre:         Copia del DNI y boleta de pago del inquilino
Capa:           4 (plantilla: tipos de documento) y D4
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO] C1-P-02
Satisfecho por: NUC-RF-10 (repositorio y retención), NUC-RNF-21 (sensibles D4)
Agrega C1:      Declara los tipos de documento `c1.dni_copia` y `c1.boleta_pago` como sensibles (D4) y
                exige el indicador de consentimiento Ley 29733 al adjuntarlos (C1-RNF-01).
Criterio de aceptación:
  Dado un Analista que adjunta la copia del DNI (PDF de 1.2 MB) sin marcar el consentimiento,
  cuando guarda el documento,
  entonces el sistema rechaza la carga; al marcar el consentimiento se guarda cifrado y solo lo ven cargos con permiso de sensibles.
```

```text
ID:             C1-RF-24
Nombre:         Contrato de alquiler sobre una unidad
Capa:           3 (validación del paquete) sobre Capa 2
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO] C1-P-02; ⚙ C1-Q-11, C1-Q-29
Satisfecho por: MCR-RF-01, MCR-RF-02 (contrato, participantes y conceptos), MCR-RF-08 (renovación como contrato nuevo)
Agrega C1:      (1) `objeto_ref` obligatorio de tipo `c1.unidad` y `centro_costo` = esa unidad.
                (2) Validación C1-I-02: la unidad no puede tener otro contrato Vigente o PorVencer con
                fechas traslapadas, ni estar `EnMantenimiento` o `DadaDeBaja` (C1-RN-30, C1-RN-32).
                (3) Conceptos admitidos según el tipo de unidad (C1-RF-60).
                (4) Co-inquilinos como `co_ocupante` y un único `titular_pagador` (MCR-RN-01, ⚙ C1-Q-11).
Criterio de aceptación:
  Dada la unidad "2A" con contrato vigente del 2026-03-01 al 2027-02-28,
  cuando el Dueño intenta crear otro contrato para "2A" desde el 2026-12-01,
  entonces el sistema lo rechaza por traslape; un contrato desde el 2027-03-01 sí se acepta.
```

```text
ID:             C1-RF-25
Nombre:         Cuotas mensuales automáticas
Capa:           — (satisfecho por el motor)
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO]; ⚙ C1-Q-28
Satisfecho por: MCR-RF-05, MCR-RF-06 (vencimiento en mes corto, MCR-RN-04)
Agrega C1:      Nada para la renta fija. Las cuotas variables de servicios las emite C1-RF-39 y los cargos de
                limpieza C1-RF-43, con generadores E1 propios.
Criterio de aceptación:
  Dado el contrato de "1A" con alquiler de S/ 2,200.00 y día de pago 30,
  cuando corre la ronda del 2026-02-01,
  entonces existe una sola "Cuota" de alquiler de febrero por S/ 2,200.00 con vencimiento 2026-02-28.
```

```text
ID:             C1-RF-26
Nombre:         Historial inmutable de montos por contrato
Capa:           — (satisfecho por el motor)
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO]
Satisfecho por: MCR-RF-03, MCR-I-01, MCR-I-02
Agrega C1:      Nada (SRS-MCR-01 §5.3).
Criterio de aceptación:
  Dado el contrato de "1A" con S/ 2,000.00 desde 2026-01-01 y S/ 2,200.00 desde 2026-07-01,
  cuando se consulta la cuota de marzo 2026,
  entonces muestra S/ 2,000.00 y ninguna pantalla permite editar ni borrar ese tramo.
```

```text
ID:             C1-RF-27
Nombre:         Incrementos programados de alquiler
Capa:           — (motor) con apoyo visual del paquete
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO] C1-P-04, C1-RN-03
Satisfecho por: MCR-RF-04
Agrega C1:      Junto al incremento muestra el alquiler sugerido de la unidad (C1-RF-66, Etapa 2) solo a quien
                tiene `c1.ver_rendimiento`. Registrar el incremento exige `mcr.modificar_tarifa` (Dueño).
Criterio de aceptación:
  Dado el contrato de "1A" con S/ 2,200.00 y un alquiler sugerido de S/ 2,400.00,
  cuando el Dueño programa S/ 2,350.00 desde 2027-03-01 (3 meses antes),
  entonces la vista del contrato muestra el incremento y el sugerido; el Analista ve el incremento pero no el sugerido.
```

```text
ID:             C1-RF-34
Nombre:         Alerta de renovación de contrato
Capa:           4 (parámetros de la plantilla)
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO]; ⚙ C1-Q-29
Satisfecho por: MCR-RF-07, MCR-RF-08
Agrega C1:      Valores por defecto de la plantilla: avisos a 60 y a 30 días antes de `fecha_fin`, al Dueño y al
                Analista, por bandeja y correo. El motor admite hoy un solo `dias_aviso_renovacion` (E.2-11).
Criterio de aceptación:
  Dado el contrato de "2B" con fecha de fin 2027-01-31,
  cuando corren las rondas del 2026-12-02 y del 2027-01-01,
  entonces se genera una alerta de renovación en cada fecha (60 y 30 días) y ninguna duplicada si la ronda se repite.
```

```text
ID:             C1-RF-56
Nombre:         Vista tipo tabla de cuotas por contrato
Capa:           4 (vocabulario y columnas) sobre Capa 2
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO — PPT cliente]
Satisfecho por: MCR-RF-10, MCR-RN-08, NUC-RN-30
Agrega C1:      Columnas "Unidad", "Inquilino", "Cuota", "Vence", "Pagado el", "Estado" con las marcas de C1
                (Morosa, Con acuerdo, Incobrable) y la marca de celda de C1-RF-70.
Criterio de aceptación:
  Dado el contrato de "1A" con 12 cuotas de 2026, una de ellas Morosa,
  cuando el Analista abre la vista,
  entonces ve las 12 filas con su monto individual, la cuota morosa marcada en su celda y ninguna fila de total.
```

```text
ID:            C1-RF-35
Nombre:        Historial del inquilino: estadías, atrasos y deudas
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 1
Origen:        [CONFIRMADO] C1-P-11
Descripción:   En la ficha del inquilino, el paquete agrega una sección "Estadías" con cada contrato
               (actual y anteriores, incluidos los de antes de un reingreso): unidad, inmueble, fechas,
               cuotas con atraso (días máximos), incobrables y si salió con deuda. Los datos salen de MCR
               (contratos y participantes) y de K4 (obligaciones); el paquete no copia montos.
Apoya en:      NUC-CU-06 (ficha del contacto), MCR-RF-10
Reglas:        NUC-RN-01, NUC-RN-21, C1-RN-47
Criterio de aceptación:
  Dado un inquilino que vivió en "1B" de 2023-01 a 2024-06 con 1 incobrable de S/ 900.00 y que vuelve en 2026 a "2A",
  cuando el Analista abre su ficha,
  entonces ve 2 estadías, la de "1B" con 1 incobrable y el monto de esa cuota, sin ninguna suma de deudas entre estadías.
```

```text
ID:            C1-RF-55
Nombre:        Autovalúo anual del inmueble
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 1
Origen:        [CONFIRMADO — PPT cliente]; ⚙ C1-Q-57
Descripción:   Registrar por inmueble y año el valor del autovalúo, el impuesto predial, los arbitrios
               anuales, la fecha de pago y el archivo (tipo de documento `c1.autovaluo`, con retención de
               10 años, NUC-RN-29). El predial y los arbitrios alimentan los impuestos del mes en el
               rendimiento neto (C1-F-05). Un año tiene un solo registro; una corrección crea una versión
               nueva con motivo.
Apoya en:      NUC-RF-10 (documento y retención), NUC-RF-30 (el pago del predial es un egreso del inmueble)
Reglas:        NUC-RN-01, NUC-RN-29
Criterio de aceptación:
  Dado el "Edificio SMP" con autovalúo 2026 de S/ 420,000.00, predial S/ 1,260.00 y arbitrios S/ 540.00,
  cuando el Dueño intenta registrar otro autovalúo 2026,
  entonces el sistema pide registrarlo como corrección con motivo y conserva la versión anterior.
```

```text
ID:            C1-RF-50
Nombre:        Importación inicial desde los Excel del cliente
Capa:          3 (paquete c1-activos)
Prioridad:     S          Etapa: 1
Origen:        [CONFIRMADO — Excel cliente] CLI-Q-02; ⚙ C1-Q-73
Descripción:   Con el negocio en estado `EnConfiguracion` (NUC-CU-02), el Dueño o Soporte (con AccesoSoporte)
               sube el Excel de alquileres. El paquete hace una **vista previa** sin guardar nada, con las
               filas que se crearán, las advertencias y los errores; al confirmar, importa todo en una sola
               transacción o nada. Crea unidades, inquilinos, contratos con su tarifa vigente y, como saldo
               de apertura, las cuotas impagas como obligaciones pendientes con su vencimiento original.
               Los meses ya pagados se guardan como historial importado de solo lectura para la ficha y el
               semáforo, sin crear movimientos en K4 [PROPUESTO, ver E.3-4].
Apoya en:      NUC-CU-02 (EnConfiguracion), MCR-RF-01, MCR-RF-02, NUC-RF-31
Reglas:        C1-RF-71, NUC-RN-01
Criterio de aceptación:
  Dado un Excel con 11 filas, de las cuales 1 tiene el DNI vacío,
  cuando el Dueño ejecuta la vista previa,
  entonces el sistema informa 10 filas listas y 1 con error, y no permite confirmar hasta corregirla o excluirla.
```

```text
ID:            C1-RF-71
Nombre:        Reglas de conversión de los Excel actuales
Capa:          3 (paquete c1-activos)
Prioridad:     S          Etapa: 1
Origen:        [CONFIRMADO — Excel cliente] 3.2.1
Descripción:   El importador aplica estas conversiones:
               (1) Ubicación en texto libre a código y piso: "SEGUNDO PISO A" → código "2A", piso 2;
                   "5 PISO" → código "5", piso 5. Si no reconoce el texto, pide el código en la vista previa.
               (2) Día de pago en texto a número: "30 de cada Mes" → 30 (1..31).
               (3) Columnas por mes a cuotas por período: "PAGO Abril 2025" → 2025-04. Una columna sin año
                   ("Enero") toma el año de la primera columna con año a su derecha si su mes es menor;
                   si queda ambigua, se pide confirmar en la vista previa [PROPUESTO].
               (4) La columna sin encabezado con 9 dígitos que empiezan en 9 se toma como teléfono del inquilino.
               (5) Celda de mes con monto → mes pagado (historial); celda vacía con período vencido → cuota pendiente.
Apoya en:      C1-RF-50
Reglas:        MCR-RN-04
Criterio de aceptación:
  Dada la fila "SEGUNDO PISO A" | (sin título) "987654321" | "30 de cada Mes" | S/ 1,200.00 | columnas
  "Enero" = 1,200, "Febrero" = vacía, "PAGO Abril 2025" = 1,200,
  cuando se ejecuta la vista previa,
  entonces propone la unidad "2A" piso 2, teléfono 987654321, día de pago 30, tarifa S/ 1,200.00,
  enero 2025 pagado, y una cuota pendiente de febrero 2025 por S/ 1,200.00 con vencimiento 2025-02-28.
```

---

### 5.2 Cobranza, morosidad y día 7 (`C1-P-03`, `C1-RN-45` a `C1-RN-48`)

```mermaid
sequenceDiagram
    autonumber
    participant PL as Planificador K7
    participant C1 as c1.evaluar_morosidad (E6)
    participant K4 as K4 Finanzas
    participant K7 as K7 Alertas
    actor A as Analista
    actor D as Dueño

    PL->>K4: Ronda diaria 06:00
    K4-->>K7: obligacion.vencida (día 0)
    PL->>C1: Ejecutar E6 por negocio
    C1->>K4: Cuotas con saldo mayor a 0 y 7 días desde el vencimiento original
    C1->>K7: Alerta Morosa al analista y al dueño por bandeja y correo (C1-RF-57)
    alt Cuota sin acuerdo de pago vigente
        C1->>K7: Propuesta de incobrable al dueño (C1-RF-53)
        D->>C1: Decide declarar incobrable con motivo (c1.decidir_incobrable)
        C1->>K4: Anular el saldo de la cuota con motivo incobrable
        C1->>C1: Registrar suspensión de agua y luz (C1-RF-68)
        C1->>K7: Avisar al analista que registre la suspensión real
    else Cuota con acuerdo vigente
        C1->>C1: No propone y espera las fechas prometidas (C1-RF-67)
    end
```

```text
ID:             C1-RF-28
Nombre:         Registro de pago con voucher de la cuota
Capa:           3 (regla del paquete) sobre Capa 1
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO] C1-P-03, C1-RN-05; ⚙ C1-Q-12
Satisfecho por: NUC-CU-09, NUC-RF-31 (pago Por verificar, aplicaciones, comprobante)
Agrega C1:      (1) En este negocio todo pago recibido debe tener al menos una aplicación a una cuota (C1-RN-56):
                así el voucher queda atado a inquilino + unidad + período + concepto (C1-RN-05).
                (2) Catálogo de medios: Yape, Plin, Transferencia, Efectivo (⚙ C1-Q-12).
Criterio de aceptación:
  Dado el inquilino de "1A" con la cuota de alquiler de enero 2026 por S/ 2,200.00,
  cuando el Analista sube un voucher de Yape por S/ 2,200.00 sin elegir cuota,
  entonces el sistema no lo guarda; al aplicarlo a "1A · Alquiler · 2026-01" queda Por verificar con esa referencia.
```

```text
ID:             C1-RF-29
Nombre:         Verificación humana del voucher
Capa:           4 (política E4 de la plantilla)
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO] P9, C1-Q-31
Satisfecho por: NUC-CU-10, NUC-I-04, E4
Agrega C1:      Política `E4 = por_pago`; verifican el Dueño y el Analista con `finanzas.verificar_pago`. La pantalla
                muestra lado a lado el voucher y la referencia "inquilino + unidad + período + concepto + monto".
                Al rechazar, la cuota queda exactamente como estaba.
Criterio de aceptación:
  Dada la cuota de "1A" de S/ 2,200.00 con un voucher de S/ 2,200.00 Por verificar,
  cuando el Analista lo rechaza con motivo "voucher de otro mes",
  entonces la cuota sigue Pendiente con saldo S/ 2,200.00 y no se crea ningún movimiento.
```

```text
ID:             C1-RF-30
Nombre:         Aviso de voucher duplicado
Capa:           4 (mensaje de la plantilla)
Prioridad:      S          Etapa: 1
Origen:         [CONFIRMADO]
Satisfecho por: NUC-CU-09 (hash SHA-256 del archivo)
Agrega C1:      El aviso **no bloquea**. Mensaje: "Este archivo ya se subió el {fecha} para {inquilino} · {unidad} ·
                {período} · {concepto} ({estado del pago}). ¿Desea continuar?". El Analista ve el voucher anterior
                y su estado, y si continúa debe escribir un motivo, que queda en auditoría (NUC-RF-12).
Criterio de aceptación:
  Dado un voucher subido el 2026-01-30 para "1A · Alquiler · 2026-01" y verificado,
  cuando el Analista sube el mismo archivo para "1A · Alquiler · 2026-02",
  entonces ve el mensaje con la fecha 30/01/2026 y la referencia anterior, y puede continuar escribiendo un motivo.
```

```text
ID:             C1-RF-31
Nombre:         Consulta de vouchers por inquilino y período
Capa:           4 (filtros y vocabulario)
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO]
Satisfecho por: NUC-RF-10, NUC-CU-07
Agrega C1:      Filtros por inquilino, unidad, inmueble, concepto y año, con el vocabulario de la plantilla.
Criterio de aceptación:
  Dado un inquilino con 14 vouchers entre 2025 y 2026,
  cuando el Analista filtra "año 2026",
  entonces recupera solo los vouchers de 2026, cada uno con su unidad, período y concepto.
```

```text
ID:            C1-RF-32
Nombre:        Lista semanal de cobros y lista "hoy vence" del analista
Capa:          3 (trabajo E6 y vista del paquete) con parámetros en Capa 4
Prioridad:     M          Etapa: 1
Origen:        [CONFIRMADO] C1-RN-07
Descripción:   El trabajo `E6 c1.lista_semanal_cobros` envía cada lunes (día configurable) al Analista,
               por bandeja y correo, la lista de cuotas que vencen de lunes a domingo, y la vista "Hoy vence"
               muestra las cuotas con `vence_en = hoy`. Cada fila: inquilino, unidad, concepto, vencimiento,
               monto individual y saldo. **Sin fila de total ni conteo de dinero** (NUC-RN-30).
Apoya en:      E6, K7 (NUC-RF-07, NUC-RF-08)
Reglas:        NUC-RN-30, C1-RN-07
Criterio de aceptación:
  Dadas 4 cuotas que vencen entre el lunes 2026-11-30 y el domingo 2026-12-06 por S/ 2,200.00, 1,800.00, 150.00 y 185.00,
  cuando corre el trabajo del lunes 2026-11-30,
  entonces el Analista recibe un correo con las 4 filas y sus montos y ninguna línea de "Total" ni "S/ 4,335.00".
```

```text
ID:             C1-RF-33 / C1-RF-57
Nombre:         Alerta por falta de pago al analista y al dueño
Capa:           4 (ReglaAlerta de la plantilla)
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO] P7; [CONFIRMADO — Ronda 2] C1-Q-56
Satisfecho por: NUC-RF-07, NUC-RF-08, NUC-CU-19
Agrega C1:      Dos reglas: N₁ = 7 días para el Analista y N₂ = 7 días para el Dueño, canales [app, correo], contadas
                desde el vencimiento original (C1-F-02). El Dueño la recibe aunque el Analista no haga nada (C1-RN-38).
                El paquete marca la cuota como Morosa al disparar la regla.
Criterio de aceptación:
  Dada una cuota de S/ 1,800.00 vencida el 2026-10-30 con un abono verificado de S/ 500.00 el 2026-11-03,
  cuando corre la ronda del 2026-11-06,
  entonces el Analista y el Dueño reciben una alerta cada uno por bandeja y correo, con saldo S/ 1,300.00 y 7 días de atraso.
```

```text
ID:             C1-RF-59
Nombre:         Pagos parciales sin intereses ni penalidad
Capa:           4 (configuración)
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO] P8, C1-RN-39, C1-RN-40
Satisfecho por: NUC-RF-31, NUC-D-05, C1-F-01
Agrega C1:      La plantilla no declara ninguna regla de interés ni de penalidad (C1-RN-40). Muestra la marca
                "Con pago parcial" y el saldo.
Criterio de aceptación:
  Dada una cuota de S/ 2,200.00 con abonos verificados de S/ 1,000.00 y S/ 700.00 y uno de S/ 500.00 Por verificar,
  cuando se consulta la cuota 20 días después del vencimiento,
  entonces el saldo es S/ 500.00, la marca es "Con pago parcial" y no aparece ningún interés ni recargo.
```

```text
ID:             C1-RF-63
Nombre:         Sumas y subtotales ocultos al analista
Capa:           3 y 4 (todas las vistas del paquete)
Prioridad:      M          Etapa: 1
Origen:         [CONFIRMADO] P9
Satisfecho por: NUC-RF-03, NUC-RN-30
Agrega C1:      Toda vista, reporte y exportación del paquete se declara con su clasificación de agregados y pasa
                la prueba S09 del núcleo. Excepciones del rubro: el total de un recibo que el propio analista
                registra y el estado de cuenta de un solo inquilino (C1-RN-57, pendiente de alinear en E.2-8).
Criterio de aceptación:
  Dada la vista de prorrateo de un recibo de S/ 125.00 entre 3 unidades,
  cuando la abre el Analista,
  entonces ve el total del recibo y los 3 montos, y no ve ningún acumulado de recibos del mes ni del edificio.
```

```text
ID:            C1-RF-70
Nombre:        Morosidad marcada solo en la cuota afectada
Capa:          3 (vista del paquete)
Prioridad:     M          Etapa: 1
Origen:        [CONFIRMADO — Excel cliente] 24/Nov/2026
Descripción:   En la vista tipo tabla (C1-RF-56) y en la lista de cobros, la marca roja se aplica solo a la
               celda y al estado de la cuota Vencida, Morosa o Incobrable. El semáforo del inquilino
               (C1-RF-36) se muestra aparte, en la columna del inquilino. Ninguna fila se pinta entera.
Apoya en:      C1-RF-56, MCR-RF-10
Reglas:        C1-RN-55
Criterio de aceptación:
  Dado un inquilino con las cuotas de septiembre (Pagada), octubre (Morosa) y noviembre (Pendiente),
  cuando el Analista abre la tabla,
  entonces solo la celda de octubre aparece en rojo con la marca "Morosa"; los datos del inquilino y las otras celdas no cambian de color.
```

```text
ID:            C1-RF-67
Nombre:        Acuerdo de pago por partes
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 1
Origen:        [CONFIRMADO] P12, C1-RN-45
Descripción:   El Analista o el Dueño registra sobre una cuota con saldo el pedido del inquilino: fecha del
               pedido y fechas prometidas con monto (la suma de montos prometidos es igual al saldo). Mientras
               el acuerdo esté `Vigente`, la cuota lleva la marca "Con acuerdo" y no se propone como
               incobrable. Si pasa una fecha prometida sin abono verificado que la cubra, el acuerdo pasa a
               `Incumplido` y la cuota vuelve a evaluarse en la siguiente ronda [PROPUESTO]. Puede
               registrarse aun después del día 7 mientras el dueño no haya decidido; en ese caso la propuesta
               pendiente se retira [PROPUESTO].
Apoya en:      NUC-RF-31 (saldo), E6 c1.evaluar_morosidad
Reglas:        C1-RN-45, C1-RN-60
Criterio de aceptación:
  Dada una cuota con saldo S/ 1,300.00 y 5 días de atraso,
  cuando el Analista registra un acuerdo con S/ 650.00 al 2026-11-10 y S/ 650.00 al 2026-11-20,
  entonces la cuota muestra "Con acuerdo" y al cumplir 7 días de atraso no se genera propuesta de incobrable;
  si el 2026-11-11 no hay abono verificado, el acuerdo pasa a Incumplido.
```

```text
ID:            C1-RF-53
Nombre:        Propuesta de incobrable al dueño y decisión
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 1
Origen:        [CONFIRMADO] P12; [CONFIRMADO — Ronda 2] C1-Q-68
Descripción:   El trabajo `E6 c1.evaluar_morosidad` busca cada día las cuotas Morosas (C1-F-02) sin acuerdo
               vigente y sin decisión previa, y crea **una** propuesta por cuota para el Dueño: en Etapa 1
               como alerta K7 con la acción "Decidir"; desde Etapa 2 además como `SolicitudAprobacion`
               (NUC-CU-17) de tipo `c1.declarar_incobrable`. Solo quien tiene `c1.decidir_incobrable`
               (el Dueño) resuelve:
               - **Declara incobrable**: escribe el motivo; el paquete pide al núcleo dar de baja el **saldo**
                 de la cuota (estado `Anulada`, motivo `incobrable`) conservando los abonos aplicados (E.2-1),
                 guarda la `DecisionIncobrable` y ordena la suspensión (C1-RF-68).
               - **No la declara**: la cuota sigue Vencida y Morosa; no se vuelve a proponer sola; el Dueño
                 puede declararla después desde la cuota [PROPUESTO].
               La deuda nunca se borra del historial (C1-RN-47).
Apoya en:      E6, K7 (NUC-CU-19), K6 (NUC-CU-17), K4 anulación auditada
Reglas:        C1-RN-45, C1-RN-47, C1-RN-60, NUC-RN-04, NUC-RN-22
Criterio de aceptación:
  Dada una cuota de S/ 1,800.00 con abono de S/ 500.00, vencida el 2026-10-30 y sin acuerdo,
  cuando corre la ronda del 2026-11-06 y el Dueño la declara incobrable con motivo "no responde",
  entonces la cuota queda Anulada con motivo incobrable, conserva el abono de S/ 500.00, se da de baja el saldo de S/ 1,300.00,
  y si el Analista intenta decidir otra propuesta recibe HTTP 403.
```

```text
ID:            C1-RF-68
Nombre:        Suspensión y reposición de agua y luz
Capa:          3 (paquete c1-activos)
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO] P12, C1-RN-46; [CONFIRMADO — Ronda 2] C1-Q-67; ⚙ C1-Q-69
Descripción:   Al declararse un incobrable, el paquete crea una `Suspension` de agua y luz de esa unidad con
               la fecha de la decisión y el Dueño como quien la ordenó, y avisa al Analista para que registre
               la fecha real del corte. El sistema **solo registra**: no actúa sobre medidores ni proveedores.
               Cuando la cuota llega a saldo 0 (evento `obligacion.pagada`), el paquete avisa que corresponde
               reponer; el Analista registra la fecha de reposición y el motivo ("pago" o "acuerdo"). Sin cargo
               de reconexión (⚙ C1-Q-69). Mientras esté abierta, la unidad no consume en el prorrateo de ese
               servicio (C1-RN-53).
Apoya en:      E5 (obligacion.pagada), K7, K9 auditoría
Reglas:        C1-RN-46, C1-RN-53, C1-I-07
Criterio de aceptación:
  Dada la unidad "2B" con incobrable declarado el 2026-11-06,
  cuando el Analista registra el corte el 2026-11-07 y el inquilino paga el saldo de S/ 1,300.00 el 2026-11-20,
  entonces existe una suspensión del 07/11 al día de reposición registrado, sin cargo de reconexión,
  y el prorrateo de agua de noviembre excluye a "2B" si estuvo suspendida todo el período de lectura.
```

```text
ID:            C1-RF-36
Nombre:        Calificación del inquilino (semáforo)
Capa:          3 (criterios E7) y 4 (pesos y umbrales)
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO] P12; ⚙ C1-Q-25
Descripción:   El paquete registra en E7 los criterios de C1-F-09 calculados sobre todas las cuotas de alquiler
               y servicios del inquilino en el negocio, incluidas las de contratos anteriores: puntualidad,
               atraso promedio y deuda vigente, con pesos 50/30/20 y umbrales Verde ≥ 80, Amarillo 50–79 y
               Rojo < 50 leídos de K9. Un incobrable no recuperado en los últimos 24 meses fija la calificación
               en Rojo [PROPUESTO]. "Ámbar" del núcleo se rotula "Amarillo" (D3). El Analista ve el color, no
               el puntaje.
Apoya en:      NUC-RF-37, E7
Reglas:        C1-RN-47, C1-F-09
Criterio de aceptación:
  Dado un inquilino con 10 cuotas evaluadas (9 a tiempo), atraso promedio de 3 días y sin deuda vencida,
  cuando el planificador recalcula,
  entonces el puntaje es 90.50 y el semáforo Verde; si además tuviera un incobrable no recuperado, el semáforo sería Rojo.
```

```text
ID:            C1-RF-48
Nombre:        Saludo de cumpleaños por correo
Capa:          3 (trabajo E6) y 4 (plantilla de correo)
Prioridad:     C          Etapa: 2
Origen:        [CONFIRMADO]; ⚙ C1-Q-14
Descripción:   El trabajo `E6 c1.saludo_cumpleanos` envía cada día a las 08:00 un correo con plantilla editable
               a los inquilinos con contrato vigente cuya fecha de nacimiento coincide con el día, si tienen
               correo y consentimiento de comunicaciones (C1-RN-63). Los nacidos el 29 de febrero reciben el
               saludo el 28 en años no bisiestos [PROPUESTO]. Sin descuentos (C1-RN-16).
Apoya en:      E6, K7 (NUC-RF-08), K9 (plantilla)
Reglas:        C1-RN-16, C1-RN-63
Criterio de aceptación:
  Dados 2 inquilinos con contrato vigente nacidos un 30 de noviembre, uno sin consentimiento,
  cuando corre el trabajo del 2026-11-30,
  entonces se envía 1 solo correo y la segunda ejecución del mismo día no envía ninguno.
```

```text
ID:             C1-RF-52
Nombre:         Estado de cuenta del inquilino en PDF
Capa:           4 (plantilla PDF)
Prioridad:      S          Etapa: 2
Origen:         [CONFIRMADO] C1-P-05
Satisfecho por: NUC-RF-35
Agrega C1:      Plantilla `c1.estado_cuenta_inquilino`: cuotas con saldo del inquilino por concepto y período, abonos
                y saldo total **de ese inquilino** (C1-RN-57). Se archiva como documento del contacto y del período.
Criterio de aceptación:
  Dado un inquilino con saldo de alquiler S/ 1,300.00 y de agua S/ 96.63,
  cuando el Analista genera y envía su estado de cuenta,
  entonces el PDF muestra ambas cuotas, "Saldo total: S/ 1,396.63" y queda archivado en el período.
```

```text
ID:            C1-RF-49
Nombre:        Reportes de cobranza, morosidad y rendimiento
Capa:          4 (definición de reportes) con cálculos de Capa 3
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO]
Descripción:   La plantilla declara 3 reportes exportables a Excel y PDF: (1) Cobranza del mes por unidad
               (cuota, pagado, saldo, estado); (2) Morosidad (cuotas Morosas e Incobrables con días de atraso);
               (3) Rendimiento por unidad e inmueble (C1-RF-46), solo con `c1.ver_rendimiento`. Las
               exportaciones del Analista omiten toda fila de total (NUC-RF-03).
Apoya en:      NUC-RF-03, NUC-RF-35, D3 (reportes tabulares)
Reglas:        NUC-RN-30
Criterio de aceptación:
  Dado el reporte de cobranza de octubre con 11 unidades,
  cuando el Dueño y el Analista lo exportan a Excel,
  entonces el archivo del Dueño incluye la fila "Total" y el del Analista tiene las 11 filas sin total; el Analista no puede abrir el reporte de rendimiento.
```

---

### 5.3 Servicios y prorrateo (`C1-P-05`)

```mermaid
sequenceDiagram
    autonumber
    actor A as Analista
    actor D as Dueño
    participant C1 as Paquete c1-activos
    participant K5 as K5 Documentos
    participant K4 as K4 Finanzas
    participant K7 as K7 Alertas

    A->>C1: Registrar recibo del suministro L1 de octubre con su archivo (C1-RF-37)
    C1->>K5: Guardar recibo (hash y retención)
    C1->>K4: Crear obligación por pagar al proveedor (C1-RF-41)
    A->>C1: Registrar lecturas actuales con foto (C1-RF-38)
    C1->>C1: Consumo = actual menos anterior por unidad del suministro
    C1->>C1: Calcular reparto proporcional y ajustar residuo (C1-F-03)
    A->>C1: Confirmar prorrateo
    C1->>K4: E1 c1.prorrateo_servicios emite una cuota por unidad y concepto
    C1->>K7: Enviar resumen de servicios a cada inquilino (C1-RF-40)
    D->>K4: Pagar el recibo al proveedor y el analista registra el comprobante (C1-RF-41)
```

```text
ID:            C1-RF-61
Nombre:        Suministros del inmueble y submedidores ligados a un suministro
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] P10; [CONFIRMADO — Excel cliente] 3.2.3
Descripción:   El Dueño registra los suministros del inmueble (servicio agua | luz | gas, número, proveedor
               como contacto con papel `proveedor` en K3 y modalidad `prorrateo` | `traslado_directo`) y liga
               cada submedidor de unidad a **un** suministro del mismo servicio. Un inmueble puede tener N
               suministros por servicio. El cambio de suministro de una unidad cierra el submedidor anterior
               (`vigente_hasta`) y abre uno nuevo, sin borrar lecturas.
Apoya en:      NUC-RF-34 (proveedor como contacto)
Reglas:        C1-RN-41, C1-I-05
Criterio de aceptación:
  Dado el "Edificio SMP" con los suministros de luz L1 y L2,
  cuando el Dueño liga el submedidor de luz de "1A" a L1 y el de "2B" a L2,
  entonces el prorrateo de L1 solo incluye a las unidades ligadas a L1, y ligar el submedidor de agua de "1A" a L1 se rechaza por servicio distinto.
```

```text
ID:            C1-RF-37
Nombre:        Registro del recibo del proveedor por suministro
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] P10; [CONFIRMADO — Excel cliente] 3.2.2
Descripción:   El Analista registra el recibo de un suministro con período (el mes del rótulo; en el piloto
               la lectura va del día 5 al 5), fechas de lectura, montos por concepto (agua: `agua` y
               `alcantarillado`; luz: `energia`; gas: `gas`), monto total igual a la suma de conceptos,
               consumo facturado (informativo) y archivo. Un suministro tiene un solo recibo por período.
Apoya en:      NUC-RF-10 (archivo con hash y retención 10 años)
Reglas:        C1-RN-41, NUC-RN-29
Criterio de aceptación:
  Dado el suministro de agua del "Edificio SMP",
  cuando el Analista registra el recibo de octubre con agua S/ 192.54 y alcantarillado S/ 89.76,
  entonces el recibo queda con total S/ 282.30; un segundo recibo de octubre para el mismo suministro se rechaza.
```

```text
ID:            C1-RF-38
Nombre:        Lecturas de submedidores con foto
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] C1-P-05; [CONFIRMADO — Excel cliente] (3 decimales en agua)
Descripción:   El Analista registra la lectura actual de cada submedidor con foto obligatoria (desde el
               celular, C1-RNF-02). La lectura anterior se toma de la lectura del período previo del mismo
               submedidor. El consumo es `actual − anterior` (C1-RN-58). Si la actual es menor, solo se acepta
               como "cambio de medidor" con lectura inicial del nuevo medidor y motivo (C1-I-03). La primera
               lectura de un submedidor nuevo solo fija la base y no genera consumo.
Apoya en:      NUC-RF-10 (foto como documento), E6 c1.recordatorio_lecturas
Reglas:        C1-RN-58, C1-I-03
Criterio de aceptación:
  Dado el submedidor de agua de "1A" con lectura de septiembre 45.000 m³,
  cuando el Analista registra 57.000 m³ con foto, y luego 40.000 m³ sin marcar cambio de medidor,
  entonces la primera da un consumo de 12.000 m³ y la segunda se rechaza.
```

```text
ID:            C1-RF-39
Nombre:        Cálculo del prorrateo de servicios por suministro
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] C1-P-05, C1-RN-10, C1-RN-41, P10; [CONFIRMADO — Excel cliente] C1-Q-61
Descripción:   Para un recibo con modalidad `prorrateo`, el paquete reparte **cada concepto** del recibo entre
               las unidades del suministro en proporción a su consumo, según C1-F-03: montos en NUMERIC con
               HALF_UP a 2 decimales y el residuo de céntimos a la unidad de mayor consumo (C1-RN-52). En
               agua, `agua` y `alcantarillado` se reparten por separado, ambos con el % de consumo de agua.
               Quedan fuera las unidades con modalidad "inquilino paga directo" (C1-RN-54) y las que tuvieron
               el servicio suspendido todo el período (C1-RN-53). Si la suma de consumos es 0, no se calcula
               y se pide revisar las lecturas (C1-RN-59). Al confirmar, el generador `E1 c1.prorrateo_servicios`
               emite una cuota por unidad y concepto al titular del contrato vigente (C1-RN-61), con
               vencimiento `c1.dias_vencimiento_servicios` días después de emitida (7 por defecto) [PROPUESTO, E.3-3].
Apoya en:      NUC-RF-31 (Obligacion), E1 c1.prorrateo_servicios
Reglas:        C1-RN-10, C1-RN-41, C1-RN-52 a C1-RN-54, C1-RN-59, C1-RN-61, C1-F-03, C1-I-01
Criterio de aceptación:
  Dado un recibo de S/ 300.00 del suministro L1 con consumos 12, 18 y 30,
  cuando el analista ejecuta el prorrateo,
  entonces se emiten obligaciones de S/ 60.00, 90.00 y 150.00 que suman exactamente S/ 300.00;
  y con un recibo de S/ 125.00 y consumos 45, 61 y 83 se emiten S/ 29.76, 40.34 y 54.90 (residuo de S/ 0.01 a la de 83), que suman S/ 125.00.
```

```text
ID:            C1-RF-58
Nombre:        Traslado del gas sin prorrateo
Capa:          3 (paquete) con modalidad declarada en la plantilla
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO — Excel cliente] 3.2.3; ⚙ C1-Q-34
Descripción:   Un suministro de gas es siempre `traslado_directo` y está ligado a una sola unidad. Su recibo
               genera una sola cuota por el 100 % del monto a esa unidad, por el mismo generador E1.
               No se piden lecturas de gas.
Apoya en:      E1 c1.prorrateo_servicios
Reglas:        C1-RN-54
Criterio de aceptación:
  Dado el suministro de gas G-3B ligado solo a "3B",
  cuando el Analista registra el recibo de octubre por S/ 47.00,
  entonces se emite una cuota "Gas" de S/ 47.00 a "3B" sin pedir lecturas, y ligar G-3B a una segunda unidad se rechaza.
```

```text
ID:            C1-RF-40
Nombre:        Resumen de servicios por inquilino
Capa:          3 (armado) y 4 (plantilla PDF y correo)
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO] C1-P-05
Descripción:   Cuando están emitidas las cuotas de servicios del período de una unidad, el paquete arma el
               resumen del inquilino: por cada servicio, consumo, % y monto; mantenimiento y limpieza si
               aplican; y el total de servicios **de ese inquilino** (C1-RN-57). Adjunta la copia de los recibos
               y la foto de su medidor. El Analista lo envía por correo (K7) y el PDF se archiva (NUC-RF-35).
Apoya en:      NUC-RF-35, NUC-RF-08
Reglas:        C1-RN-57
Criterio de aceptación:
  Dada la unidad "1A" con agua S/ 65.91, alcantarillado S/ 30.72 (34.23 % del consumo de agua) y luz S/ 29.76,
  cuando el Analista envía el resumen de octubre,
  entonces el correo lleva el PDF con las 3 líneas, "Total servicios: S/ 126.39", la copia de ambos recibos y las fotos de sus medidores.
```

```text
ID:            C1-RF-41
Nombre:        Pago del recibo al proveedor
Capa:          3 (enlace del paquete) sobre Capa 1
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO]; ⚙ C1-Q-70
Descripción:   Al registrar un recibo (C1-RF-37), el paquete crea en K4 una obligación `por_pagar` al proveedor por
               el total, con vencimiento del recibo, categoría del servicio y centro de costo del inmueble. El
               Dueño paga; el Analista registra el pago `entregado` con su comprobante y se verifica según E4.
               El recibo muestra "Pagado al proveedor" cuando esa obligación queda `Pagada`.
Apoya en:      NUC-RF-31, NUC-CU-09, NUC-CU-10
Reglas:        ⚙ C1-Q-70
Criterio de aceptación:
  Dado el recibo de luz L1 de octubre por S/ 343.00,
  cuando el Analista registra el comprobante del pago del Dueño por S/ 343.00 y se verifica,
  entonces la obligación por pagar queda Pagada, nace un egreso de S/ 343.00 en el centro de costo del inmueble y el recibo figura como pagado.
```

```text
ID:             C1-RF-69
Nombre:         Pagos de servicios del inquilino
Capa:           — (núcleo, igual que el alquiler)
Prioridad:      M          Etapa: 2
Origen:         [CONFIRMADO — 13/Nov/2026] C1-RN-51
Satisfecho por: NUC-CU-09, NUC-CU-10, C1-RF-28, C1-RF-29
Agrega C1:      Nada: las cuotas de servicios son obligaciones como las de alquiler.
Criterio de aceptación:
  Dada la cuota de agua de "1A" por S/ 65.91,
  cuando el Analista sube y verifica un voucher de S/ 65.91 aplicado a ella,
  entonces la cuota queda Pagada igual que una cuota de alquiler.
```

---

### 5.4 Edificio: mantenimiento, limpieza y mejoras (`C1-P-06` a `C1-P-08`)

```mermaid
sequenceDiagram
    autonumber
    participant PL as Planificador K7
    participant C1 as Paquete c1-activos
    actor A as Analista
    participant K6 as K6 FlujoEstado
    participant K4 as K4 Finanzas

    PL->>C1: E6 c1.generar_turnos_limpieza
    C1->>K6: Crear turno de 2A del 19 al 24 en Programado
    A->>K6: Subir fotos que mandó el inquilino (Reportado)
    alt Fotos válidas
        A->>K6: Marcar Cumplido
    else Sin fotos o fotos no válidas
        A->>K6: Marcar Incumplido con comentario
        A->>C1: Registrar reemplazo contratado
        C1->>K4: E1 c1.cargo_reemplazo_limpieza emite cargo de S/ 40.00
    end
```

```text
ID:             C1-RF-42
Nombre:         Gastos de mantenimiento con aprobación del dueño
Capa:           4 (parametrización)
Prioridad:      S          Etapa: 2
Origen:         [CONFIRMADO] C1-P-06; ⚙ C1-Q-33, C1-Q-36
Satisfecho por: NUC-CU-11, NUC-RF-17, NUC-RF-30
Agrega C1:      (1) `ReglaAprobacion` de la plantilla: todo egreso registrado por el Analista requiere aprobación
                del Dueño (umbral S/ 0.00, ⚙ C1-Q-36). (2) Categorías de egreso: Vigilancia, Ascensor, Energía de
                áreas comunes, Limpieza, Reparaciones. (3) Imputación obligatoria al centro de costo del inmueble o
                de una unidad. (4) La cuota de mantenimiento que pagan los inquilinos es un concepto fijo del
                contrato (S/ 185.00 en el piloto, ⚙ C1-Q-33); el reparto variable por gastos del mes queda
                [PENDIENTE C1-Q-33] como modalidad futura.
Criterio de aceptación:
  Dado el Analista que registra un gasto de ascensor de S/ 450.00 para el "Edificio SMP",
  cuando guarda el egreso,
  entonces nace una solicitud de aprobación al Dueño y no existe movimiento hasta que la apruebe.
```

```text
ID:            C1-RF-43
Nombre:        Rol de limpieza de áreas comunes
Capa:          3 (paquete) con FlujoEstado declarado en la plantilla
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO — 13/Nov/2026] C1-P-07, C1-RN-14; ⚙ C1-Q-35
Descripción:   El trabajo `E6 c1.generar_turnos_limpieza` crea los turnos del mes siguiente por inmueble,
               rotando entre las unidades **ocupadas** cuyo tipo participa de la limpieza (las cocheras no),
               en orden de código y continuando donde quedó la rotación anterior (C1-RN-62). La frecuencia y
               la duración del turno son parámetros por inmueble (semanal y 6 días en el piloto, ⚙ C1-Q-35).
               Los estados y transiciones son los de la sección 4.3. En `Incumplido`, la acción "registrar
               reemplazo" pide la persona contratada y el monto (por defecto el parámetro del inmueble,
               S/ 40.00) y el generador `E1 c1.cargo_reemplazo_limpieza` emite una cuota "Limpieza (reemplazo)"
               al titular del contrato de esa unidad.
Apoya en:      NUC-RF-36 (FlujoEstado), NUC-RF-10 (fotos), E1, E6
Reglas:        C1-RN-14, C1-RN-62
Criterio de aceptación:
  Dado el inmueble con "1A", "1B", "2A" y "2B" ocupados, la cochera "C-01" y rotación semanal,
  cuando se generan 5 turnos semanales,
  entonces toca 1A, 1B, 2A, 2B y de nuevo 1A, nunca C-01; y si el turno de "2A" del 19 al 24 queda Incumplido
  y se registra el reemplazo, se emite una cuota de S/ 40.00 a su titular y una segunda acción de reemplazo en ese turno se rechaza.
```

```text
ID:            C1-RF-44
Nombre:        Registro de mejoras (Capex)
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] C1-P-08, C1-RN-08; ⚙ C1-Q-65
Descripción:   El Dueño registra una mejora sobre un inmueble o una unidad con fecha, descripción, monto y
               comprobantes, enlazada al egreso verificado en K4 (categoría "Mejoras", centro de costo del
               inmueble o la unidad). La mejora **siempre suma** a la inversión total del inmueble (C1-F-07)
               y **no cambia** el valor por m² depreciado ni la antigüedad (⚙ C1-Q-65).
Apoya en:      NUC-RF-30 (egreso), NUC-RF-10 (comprobantes)
Reglas:        C1-RN-08, C1-F-07
Criterio de aceptación:
  Dado un inmueble con costo S/ 500,000.00 e ingreso neto anual S/ 28,000.00 (recuperación 17.86 años),
  cuando el Dueño registra una mejora de pisos por S/ 50,000.00,
  entonces la inversión total pasa a S/ 550,000.00, la recuperación a 19.64 años y el rendimiento por m² no cambia.
```

---

### 5.5 Rendimiento y ocupación (`C1-P-09`)

```mermaid
sequenceDiagram
    autonumber
    actor A as Analista
    actor D as Dueño
    participant C1 as Paquete c1-activos
    participant K9 as K9 Parámetros
    participant K8 as K8 Tablero

    A->>C1: Registrar estudio de mercado de la zona con avisos (C1-RF-64)
    C1->>C1: Calcular alquiler por m² y precio nuevo por m² (C1-F-11)
    D->>C1: Validar el estudio (queda inmutable con vigencia)
    A->>C1: Registrar tasa media de plazo fijo con fuente (C1-RF-54)
    D->>C1: Consultar rendimiento por unidad e inmueble (C1-RF-46)
    C1->>K9: Leer depreciación, tope e impuestos vigentes
    C1-->>D: Rendimiento neto, diferencia con plazo fijo y alquiler sugerido
    K8->>C1: E2 c1.indicador_ocupacion
    C1-->>K8: Ocupación y lista de unidades libres (C1-RF-62)
```

```text
ID:            C1-RF-64
Nombre:        Estudio de mercado por zona
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] P11, C1-RN-44; ⚙ C1-Q-66
Descripción:   El Analista registra un estudio por zona y tipo de unidad con sus avisos comparables (clase
               `alquiler` o `venta_nuevo`, fuente o enlace, fecha, área y precio). El paquete calcula el
               alquiler promedio por m² y el precio nuevo promedio por m² (C1-F-11). El Dueño lo valida; desde
               entonces es inmutable y rige desde su `vigente_desde` (C1-I-06). Se registra bajo demanda
               (⚙ C1-Q-66). Cocheras y puestos usan su propio estudio [INFERIDO].
Apoya en:      NUC-RN-01 (vigencia)
Reglas:        C1-RN-44, C1-F-11, C1-I-06
Criterio de aceptación:
  Dados 3 avisos de alquiler (S/ 2,400.00 en 80 m², S/ 2,100.00 en 75 m², S/ 3,200.00 en 100 m²)
  y 3 de venta de nuevos (S/ 540,000.00 en 90 m², S/ 357,500.00 en 65 m², S/ 455,000.00 en 70 m²),
  cuando el Analista guarda el estudio,
  entonces el sistema calcula S/ 30.00 por m² de alquiler y S/ 6,000.00 por m² de compra, y tras la validación del Dueño ya no se puede editar.
```

```text
ID:            C1-RF-66
Nombre:        Alquiler sugerido de la unidad
Capa:          3 (paquete c1-activos)
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO] P11
Descripción:   Para cada unidad con estudio validado de su zona y tipo, el paquete muestra el alquiler sugerido
               (C1-F-06) junto al alquiler vigente y su diferencia en soles y en %. Solo lo ven quienes tienen
               `c1.ver_rendimiento`. Es informativo: no cambia ninguna tarifa (el cambio se hace con MCR-RF-04).
Apoya en:      MCR-RF-04, MCR-RF-10
Reglas:        C1-F-06
Criterio de aceptación:
  Dada la unidad "1A" de 80 m² con alquiler vigente S/ 2,200.00 y un estudio de S/ 30.00 por m²,
  cuando el Dueño abre la unidad,
  entonces ve alquiler sugerido S/ 2,400.00 y diferencia −S/ 200.00 (−8.33 %); el Analista no ve esa sección.
```

```text
ID:            C1-RF-46
Nombre:        Rendimiento neto por m² (Cap Rate del piloto) y años de recuperación
Capa:          3 (paquete c1-activos)
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] P11, C1-RN-43; [CONFIRMADO — Ronda 2] C1-Q-63; ⚙ C1-Q-62, C1-Q-64, C1-Q-65
Descripción:   El "Cap Rate" del glosario (ingreso neto anual / valor del activo) se implementa, para el piloto,
               como el **rendimiento neto por m²** de B1-bis: alquiler neto por m² dividido entre el valor por m²
               depreciado (C1-F-04 y C1-F-05). El paquete lo muestra por unidad, por inmueble y para todo el
               negocio (C1-F-12), mensual y anual, con la diferencia frente a la tasa de plazo fijo (C1-RF-54).
               Como dato secundario muestra los años de recuperación sobre la inversión total con mejoras
               (C1-F-07). Solo con `c1.ver_rendimiento` y `finanzas.ver_totales`.
               Usa el alquiler **vigente** (rendimiento proyectado). Como columna opcional muestra el
               rendimiento **real** con lo cobrado del mes (⚙ C1-Q-17). La vacancia no se resta: se muestra
               como dato informativo y su fórmula queda [PENDIENTE C1-Q-40].
Apoya en:      MCR (tarifa vigente), K9 (tasas e impuestos), C1-RF-55 (predial y arbitrios), C1-RF-64
Reglas:        C1-RN-43, C1-RN-49, C1-F-04, C1-F-05, C1-F-07, C1-F-12
Criterio de aceptación:
  Dada la unidad "1A" de 80 m² en un inmueble de 10 años, alquiler vigente S/ 2,200.00, impuestos del mes S/ 160.00
  (renta 5 % = S/ 110.00 + predial y arbitrios S/ 600.00 / 12), mantenimiento a cargo del dueño S/ 40.00
  y precio nuevo de la zona S/ 6,000.00 por m²,
  cuando el Dueño consulta el rendimiento,
  entonces ve alquiler neto S/ 2,000.00 (S/ 25.00 por m²), valor por m² depreciado S/ 5,400.00,
  rendimiento mensual 0.46 % y anual 5.56 %; y el Analista recibe HTTP 403 al pedir la misma vista.
```

```text
ID:            C1-RF-54
Nombre:        Comparación con la tasa media de plazo fijo
Capa:          3 (paquete c1-activos)
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO — 13/Nov/2026] C1-RN-49
Descripción:   El Analista o el Dueño registra la tasa media anual de plazo fijo con fecha y fuente (ej.
               comparabien.com); cada registro nuevo rige desde su `vigente_desde` y no borra los anteriores.
               El paquete calcula la diferencia en puntos porcentuales entre el rendimiento anual y la tasa
               vigente a la fecha consultada, con el texto "rinde más" o "rinde menos que un plazo fijo".
               No depende del módulo de inversiones.
Apoya en:      NUC-RN-01, NUC-RN-02
Reglas:        C1-RN-49, C1-F-05
Criterio de aceptación:
  Dada la unidad "1A" con rendimiento anual 5.56 % y una tasa de plazo fijo de 5.75 % vigente desde 2026-11-01,
  cuando el Dueño consulta la comparación en noviembre,
  entonces ve −0.19 puntos y "rinde menos que un plazo fijo"; al registrar 5.50 % desde 2026-12-01, noviembre sigue mostrando −0.19.
```

```text
ID:            C1-RF-62
Nombre:        Indicador de ocupación en la tarjeta del tablero
Capa:          3 (indicador E2 del paquete)
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO] P6, C1-RN-42; ⚙ C1-Q-59
Descripción:   El paquete implementa `E2 c1.indicador_ocupacion`: devuelve la ocupación de C1-F-08 (sin contar
               unidades `EnMantenimiento` ni tipos que no cuentan), objetivo 100 %, semáforo verde solo al
               100 % y enlace a la lista de unidades libres. El "cobrado vs. objetivo" lo calcula el núcleo
               (NUC-RF-05). Además, el trabajo `E6 c1.sugerir_meta_mensual` propone el día 1 la meta del mes
               según C1-F-10 y, si el Dueño activó `c1.meta_automatica`, la registra como parámetro con vigencia
               (⚙ C1-Q-59). Ver E.2-9 sobre qué ingresos cuentan contra la meta.
Apoya en:      NUC-RF-05, E2, E6, K9
Reglas:        C1-RN-32, C1-RN-42, C1-F-08, C1-F-10
Criterio de aceptación:
  Dado un negocio con 11 unidades alquilables y 10 ocupadas,
  cuando el Dueño abre el tablero,
  entonces la tarjeta muestra ocupación 90.91 % en rojo con enlace a la unidad libre;
  si además una de las ocupadas pasa a EnMantenimiento al terminar su contrato, la ocupación es 9 de 10 = 90.00 %.
```

---

### 5.6 Cierre de mes (`C1-P-10`)

```mermaid
sequenceDiagram
    autonumber
    actor D as Dueño
    participant K4 as K4 Periodo
    participant MCR as mcr.cuotas_del_periodo_emitidas
    participant C1 as Condiciones E3 de c1
    participant K9 as K9 Auditoría

    D->>K4: Cerrar octubre 2026
    K4->>K4: Núcleo sin pagos Por verificar
    K4->>MCR: Cuotas del período emitidas
    K4->>C1: c1.prorrateos_conciliados y c1.cuotas_resueltas
    alt Alguna condición falla
        C1-->>K4: Lista accionable de pendientes
        K4-->>D: Cierre rechazado con el detalle
    else Todas aprueban
        K4->>K9: Auditar cierre
        K4-->>D: Octubre Cerrado
    end
    Note over D,K4: Si luego se cobra un incobrable de octubre, el Dueño registra "Recuperación de incobrable" en el mes abierto actual sin reabrir octubre (C1-RN-48)
```

```text
ID:            C1-RF-47
Nombre:        Condiciones de cierre definitivo del mes y recuperación posterior de incobrable
Capa:          3 (condiciones E3 del paquete)
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO — 13/Nov/2026] C1-P-10, C1-RN-48; ⚙ C1-Q-71 (armonizado con NUC-D-10 / NUC-Q-35)
Descripción:   El núcleo ejecuta el cierre definitivo (NUC-RF-18) y exige que no haya pagos Por verificar.
               El motor aporta `mcr.cuotas_del_periodo_emitidas`. El paquete aporta:
               (1) `c1.prorrateos_conciliados`: cada suministro con modalidad `prorrateo` tiene el recibo del
                   período y su prorrateo `Emitido` (C1-I-01).
               (2) `c1.cuotas_resueltas`: toda cuota del período en unidades del negocio está `Pagada` o
                   `Anulada` con motivo incobrable.
               (3) `c1.servicios_pagados` [PENDIENTE alinear, E.2-4]: el recibo de cada suministro del período
                   figura como pagado al proveedor (C1-RF-41). Desactivable por parámetro hasta resolverlo.
               Cada condición devuelve la lista de pendientes con enlace. Al cerrarse el período, las cuotas
               incobrables sin cobro quedan marcadas como "Incobrable no recuperable" y el mes NO se reabre
               (protegiendo el P&L en base caja, NUC-D-10). Si el inquilino paga posteriormente esa deuda,
               solo el Dueño puede registrar el cobro en el período `Abierto` actual bajo la categoría
               "Recuperación de incobrable" enlazado vía `RefRegistro` a la cuota original y auditado (C1-RN-48).
Apoya en:      NUC-RF-18, NUC-CU-14, E3, NUC-EV-13
Reglas:        C1-RN-48, NUC-RN-11, NUC-D-10, NUC-I-05, NUC-I-11
Criterio de aceptación:
  Dado octubre 2026 con el prorrateo de luz L2 aún Calculado y la cuota de "2B" Vencida con saldo S/ 1,300.00,
  cuando el Dueño intenta cerrar,
  entonces el cierre se rechaza listando "L2 · octubre sin emitir" y "2B · Alquiler · saldo S/ 1,300.00";
  tras emitir L2 y declarar incobrable la cuota de "2B", el cierre procede de forma definitiva;
  si en diciembre el inquilino paga esa deuda, octubre permanece cerrado e intacto y solo el Dueño registra
  la "Recuperación de incobrable" en diciembre (el Analista recibe HTTP 403 al intentarlo).
```

---

### 5.7 Etapa 3

```text
ID:            C1-RF-83
Nombre:        Portal del inquilino
Capa:          3 (paquete) sobre un futuro motor "Portal externo"
Prioridad:     C          Etapa: 3
Origen:        [CONFIRMADO — PPT cliente]; C1-Q-30
Descripción:   Acceso web del inquilino, autenticado y limitado a sus propios datos, para ver sus cuotas y su
               estado de cuenta, subir vouchers y reportar su turno de limpieza con fotos. Un voucher subido
               entra como `Pago` Por verificar aplicado a la cuota que eligió (NUC-RN-04); las fotos llevan el
               turno a `Reportado`. Nada de lo que sube el inquilino mueve dinero sin verificación humana. Depende
               de un motor de portal externo aún no especificado (mapa de clústeres §10.4).
Apoya en:      NUC-CU-09, NUC-RF-36, futuro motor de portal
Reglas:        NUC-RN-04, NUC-RN-20, C1-RN-05
Criterio de aceptación:
  Dado un inquilino de "1A" con acceso al portal y una cuota de S/ 2,200.00,
  cuando sube un voucher por S/ 2,200.00 aplicado a esa cuota e intenta abrir la cuota de "1B",
  entonces su pago queda Por verificar sin movimiento y la cuota de "1B" le responde HTTP 404.
```

---

## 6. Reglas de negocio y cálculos

### 6.1 Reglas del clúster

Las reglas `C1-RN-03` a `C1-RN-51` vienen del [análisis](../01-analisis-negocio/05-reglas-de-negocio-y-calculos.md) y se conservan con su número. `C1-RN-52` en adelante son nuevas de este SRS. Las reglas universales `NUC-RN-*` no se repiten.

| ID | Regla | Origen | Se aplica en |
|----|-------|--------|--------------|
| C1-RN-03 | Los incrementos se programan con antelación (unos 3 meses, hasta 1 año). | [CONFIRMADO] | C1-RF-27 |
| C1-RN-05 | Cada voucher queda asociado a inquilino + unidad + período + concepto. | [CONFIRMADO] | C1-RF-28 |
| C1-RN-06 / C1-RN-38 | Alerta por atraso a los 7 días al analista y al dueño, por bandeja y correo; el dueño la recibe aunque el analista no actúe. | [CONFIRMADO] P7; [CONFIRMADO — Ronda 2] C1-Q-56 | C1-RF-33/57 |
| C1-RN-07 | El analista recibe cada semana la lista de cobros de la semana. | [CONFIRMADO] | C1-RF-32 |
| C1-RN-08 | Una mejora siempre suma a la inversión total del inmueble. | [CONFIRMADO] | C1-RF-44, C1-F-07 |
| ~~C1-RN-09~~ | ~~Valor actualizado con la UIT.~~ Descartada (C1-Q-62). | — | — |
| C1-RN-10 | El prorrateo no deja pérdida ni ganancia: lo cobrado suma exactamente el recibo. | [CONFIRMADO] | C1-RF-39, C1-I-01 |
| C1-RN-14 | Turno de limpieza incumplido: se contrata reemplazo y se cobra al inquilino. | [CONFIRMADO] | C1-RF-43 |
| C1-RN-16 | Sin descuentos por pronto pago ni por cumpleaños. | [CONFIRMADO] | C1-RF-48 |
| C1-RN-19 | Un inquilino con deuda no termina su contrato sin liquidación: al finalizar o rescindir (MCR-RF-09), el paquete muestra la liquidación de salida (saldos por concepto y lectura final de sus submedidores) y, si el saldo es mayor a 0, exige la confirmación del Dueño [PROPUESTO]. | C1-P-11 | C1-RF-24, C1-RF-35 |
| C1-RN-30 | Una unidad no tiene dos contratos que se traslapen. | [INFERIDO] | C1-RF-24, C1-I-02 |
| C1-RN-31 | La garantía no es ingreso: se registra como fondo de terceros (`NUC-RF-39`, `GarantiaVinculada` del motor). | [INFERIDO]; ⚙ C1-Q-12 | C1-RF-24 |
| C1-RN-32 | Una unidad `EnMantenimiento` no se alquila ni cuenta como alquilable. | [INFERIDO] | C1-RF-21, C1-RF-62 |
| C1-RN-39 / C1-RN-40 | Se aceptan pagos parciales, sin intereses ni penalidad. | [CONFIRMADO] P8 | C1-RF-59 |
| C1-RN-41 | El prorrateo es proporcional al consumo y se hace por suministro. | [CONFIRMADO] P10 | C1-RF-39, C1-RF-61 |
| C1-RN-42 | La meta del negocio es la ocupación total. | [CONFIRMADO] P6 | C1-RF-62 |
| C1-RN-43 / C1-RN-44 | Rendimiento neto por m² frente al precio nuevo depreciado; precios del estudio de mercado. | [CONFIRMADO] P11; C1-Q-63 | C1-RF-46, C1-RF-64 |
| C1-RN-45 | A los 7 días sin acuerdo de pago por partes, la cuota se propone como incobrable. | [CONFIRMADO] P12 | C1-RF-53, C1-RF-67 |
| C1-RN-46 | Declarado el incobrable, se registra la suspensión de agua y luz (solo registro; riesgo legal documentado). | [CONFIRMADO] P12; C1-Q-67 | C1-RF-68 |
| C1-RN-47 | El incobrable no se borra, baja la calificación y **lo decide el dueño** a propuesta del sistema. | [CONFIRMADO — Ronda 2] C1-Q-68 | C1-RF-53, C1-RF-36 |
| C1-RN-48 | Un mes cerrado no se reabre (protege el P&L en base caja `NUC-D-10`); las deudas incobrables sin cobro al cierre quedan como incobrables no recuperables y, si se cobran posteriormente, solo el Dueño registra la "Recuperación de incobrable" en el período abierto actual referenciando la cuota original. | [CONFIRMADO] C1-Q-15; ⚙ C1-Q-71 (armonizado con NUC-Q-35) | C1-RF-47 |
| C1-RN-49 | El rendimiento se compara con una tasa de plazo fijo que ingresa el analista. | [CONFIRMADO] C1-Q-37 | C1-RF-54 |
| C1-RN-50 | El sistema no gestiona desalojos. | [CONFIRMADO] C1-Q-39 | §1.3 |
| C1-RN-51 | El analista recibe y registra los pagos de servicios. | [CONFIRMADO] | C1-RF-69 |
| **C1-RN-52** | El residuo de céntimos de cada concepto prorrateado (positivo o negativo) se suma a la unidad de **mayor consumo**; si hay empate, a la de código menor en orden alfabético. | [INFERIDO] B3 | C1-F-03 |
| **C1-RN-53** | Una unidad con el servicio suspendido durante **todo** el período de lectura no participa en el prorrateo de ese servicio. Si la suspensión empezó a mitad del período, participa con su consumo medido. | [CONFIRMADO] P12 (exclusión); [PROPUESTO] (suspensión parcial) | C1-RF-39, C1-RF-68 |
| **C1-RN-54** | Las unidades con modalidad "inquilino paga directo" no participan en ningún prorrateo, y el gas siempre se traslada sin prorrateo a la unidad de su suministro. | [CONFIRMADO]; ⚙ C1-Q-34 | C1-RF-39, C1-RF-58 |
| **C1-RN-55** | Una cuota es **Morosa** si su saldo es mayor a 0 y tiene 7 o más días de atraso contados desde el vencimiento original, aunque tenga abonos. | [CONFIRMADO] P12; ⚙ C1-Q-60 | C1-F-02 |
| **C1-RN-56** | En este negocio todo pago recibido se aplica al menos a una cuota (no hay ventas al contado). | [EQUIPO] desde C1-RN-05 | C1-RF-28 |
| **C1-RN-57** | El analista puede ver la suma de las cuotas de **un solo inquilino** (estado de cuenta, resumen de servicios), porque es el monto individual que cobra; nunca sumas entre inquilinos o unidades. | [PROPUESTO], pendiente E.2-8 | C1-RF-40, C1-RF-52, C1-RF-63 |
| **C1-RN-58** | Consumo = lectura actual − lectura anterior del mismo submedidor; la lectura del agua se guarda con 3 decimales. | [CONFIRMADO] P10; Excel cliente | C1-RF-38 |
| **C1-RN-59** | Si la suma de consumos de un suministro es 0, el prorrateo no se calcula y se pide revisar lecturas. | [PROPUESTO] | C1-RF-39 |
| **C1-RN-60** | Se genera como máximo una propuesta de incobrable por cuota; no se propone mientras haya un acuerdo de pago vigente. | [PROPUESTO] | C1-RF-53, C1-RF-67 |
| **C1-RN-61** | Las cuotas de servicios se emiten al titular del contrato vigente en la fecha `lectura_hasta`. Si la unidad estaba libre, su parte no se cobra a nadie y la asume el dueño dentro del pago al proveedor. | [PROPUESTO] | C1-RF-39 |
| **C1-RN-62** | El rol de limpieza rota entre unidades ocupadas que participan de la limpieza, en orden de código, y continúa donde quedó el ciclo anterior. | [PROPUESTO]; ⚙ C1-Q-35 | C1-RF-43 |
| **C1-RN-63** | Los correos que no son de cobranza (cumpleaños) solo se envían a inquilinos con consentimiento de comunicaciones. | [EQUIPO] Ley 29733 | C1-RF-48 |

### 6.2 Fórmulas normativas

#### C1-F-01. Saldo de la cuota

```
saldo = monto − Σ monto_aplicado de los pagos en estado Verificado
```

Los pagos Por verificar no rebajan el saldo (`NUC-I-04`). Sin intereses ni penalidad (C1-RN-40).
**Ejemplo:** cuota S/ 2,200.00; abonos verificados S/ 1,000.00 y S/ 700.00; abono Por verificar S/ 500.00 → `saldo = 2,200.00 − 1,700.00 = S/ 500.00`.

#### C1-F-02. Días de atraso y marca Morosa

```
días_atraso = max(0, hoy − vence_en_original)     si saldo > 0;  0 si saldo = 0
Morosa      ⇔ saldo > 0  y  días_atraso ≥ umbral_morosidad   (7 en el piloto)
```

`vence_en_original` es el vencimiento con que nació la cuota (con el ajuste de mes corto de `MCR-RN-04`); los abonos no lo reinician (⚙ C1-Q-60).
**Ejemplo:** vence 2026-10-30, abono de S/ 500.00 el 2026-11-03, hoy 2026-11-06 → `días_atraso = 7` → Morosa con saldo S/ 1,300.00 (cuota de S/ 1,800.00).

#### C1-F-03. Prorrateo por suministro sin pérdida

Para cada recibo `r` de un suministro `s`, cada concepto `k` del recibo (agua, alcantarillado o energía) y cada unidad `i` que participa (C1-RN-53, C1-RN-54):

```
C              = Σ consumo_j                                  (j = unidades que participan en s)
porcentaje_i   = consumo_i / C                                (sin redondear)
calculado_i,k  = HALF_UP( monto_k × consumo_i / C , 2 )
residuo_k      = monto_k − Σ calculado_j,k                   (puede ser + o −)
final_i,k      = calculado_i,k + residuo_k   si i es la unidad de mayor consumo (C1-RN-52)
               = calculado_i,k               en otro caso
Garantía:       Σ final_j,k = monto_k   para cada concepto     (C1-I-01)
```

**Ejemplo 1 — sin residuo** (B3 del análisis): recibo de luz S/ 300.00.

| Unidad | Consumo | % | Calculado | Final |
|--------|--------:|--:|----------:|------:|
| 1A | 12 | 20.00 % | 60.00 | **60.00** |
| 1B | 18 | 30.00 % | 90.00 | **90.00** |
| 2A | 30 | 50.00 % | 150.00 | **150.00** |
| | **60** | | 300.00 | **300.00** |

**Ejemplo 2 — residuo positivo:** recibo de luz S/ 125.00.

| Unidad | Consumo (kWh) | % | Exacto | Calculado | Ajuste | Final |
|--------|--------------:|--:|-------:|----------:|-------:|------:|
| 1A | 45 | 23.81 % | 29.761905 | 29.76 | | **29.76** |
| 1B | 61 | 32.28 % | 40.343915 | 40.34 | | **40.34** |
| 2A | 83 | 43.92 % | 54.894180 | 54.89 | +0.01 | **54.90** |
| | **189** | | | 124.99 | +0.01 | **125.00** |

**Ejemplo 3 — residuo negativo:** recibo de luz S/ 100.00.

| Unidad | Consumo (kWh) | % | Exacto | Calculado | Ajuste | Final |
|--------|--------------:|--:|-------:|----------:|-------:|------:|
| 2B | 13 | 24.53 % | 24.528302 | 24.53 | | **24.53** |
| 3A | 17 | 32.08 % | 32.075472 | 32.08 | | **32.08** |
| 3B | 23 | 43.40 % | 43.396226 | 43.40 | −0.01 | **43.39** |
| | **53** | | | 100.01 | −0.01 | **100.00** |

**Ejemplo 4 — agua y alcantarillado por separado con el mismo %, y una unidad suspendida:** recibo de agua S/ 282.30 = agua S/ 192.54 + alcantarillado S/ 89.76 (totales del Excel del cliente). "2B" tuvo el agua suspendida todo el período y no participa (C1-RN-53).

| Unidad | Consumo (m³) | % | Agua | Alcantarillado | Costo de agua |
|--------|-------------:|--:|-----:|---------------:|--------------:|
| 1A | 12.345 | 34.23 % | 65.91 | 30.72 | **96.63** |
| 1B | 8.120 | 22.51 % | 43.35 | 20.21 | **63.56** |
| 2A | 15.600 | 43.26 % | 83.28 | 38.83 | **122.11** |
| 2B | — (suspendida) | — | — | — | — |
| | **36.065** | 100 % | **192.54** | **89.76** | **282.30** |

> Con el redondeo a 1 decimal del Excel actual, la suma cobrada daba S/ 282.40, 10 céntimos más que el recibo ([3.2.2](../../../clientes/cliente-piloto/03-configuracion-y-datos.md#322-tabla-de-agua-agua_luzjpg-parte-superior)). C1-F-03 lo evita por construcción.

#### C1-F-04. Valor por m² depreciado

```
antigüedad          = año del período consultado − año de construcción del inmueble
depreciación        = min( tasa_depreciación × antigüedad , tope_depreciación )    (1 % y 50 % en el piloto, ⚙ C1-Q-64)
valor_m2_depreciado = precio_nuevo_m2 × (1 − depreciación)
valor_unidad        = valor_m2_depreciado × área_unidad
```

**Ejemplos:** precio nuevo S/ 6,000.00 por m², 10 años → `6,000 × 0.90 = S/ 5,400.00`; 60 años → tope 50 % → `S/ 3,000.00`. Las mejoras no cambian este valor (⚙ C1-Q-65).

#### C1-F-05. Rendimiento neto por m² (Cap Rate del piloto)

```
impuestos_mes        = tasa_renta × alquiler_vigente
                       + (predial + arbitrios del año) / 12 × (área_unidad / Σ área del inmueble)    [PROPUESTO: reparto por área]
mantenimiento_mes    = costo mensual de mantenimiento a cargo del dueño no trasladado al inquilino   [PROPUESTO: parámetro por unidad, E.3-2]
alquiler_neto        = alquiler_vigente − impuestos_mes − mantenimiento_mes
alquiler_neto_m2     = alquiler_neto / área_unidad
rendimiento_mensual  = alquiler_neto_m2 / valor_m2_depreciado × 100
rendimiento_anual    = rendimiento_mensual × 12
diferencia_pp        = rendimiento_anual − tasa_plazo_fijo vigente                (C1-RN-49)
```

Los cálculos intermedios no se redondean; los porcentajes se muestran con 2 decimales.
**Ejemplo** ("1A", 80 m², inmueble de 240 m² con predial S/ 1,260.00 y arbitrios S/ 540.00):

| Paso | Cálculo | Resultado |
|------|---------|----------:|
| Impuestos del mes | 5 % × 2,200 + (1,260 + 540) / 12 × 80 / 240 = 110.00 + 50.00 | S/ 160.00 |
| Alquiler neto | 2,200.00 − 160.00 − 40.00 | S/ 2,000.00 |
| Neto por m² | 2,000.00 / 80 | S/ 25.00 |
| Valor por m² depreciado | C1-F-04 | S/ 5,400.00 |
| Rendimiento mensual | 25.00 / 5,400.00 × 100 = 0.462963 | **0.46 %** |
| Rendimiento anual | 0.462963 × 12 = 5.555556 | **5.56 %** |
| Diferencia con plazo fijo 5.75 % | 5.555556 − 5.75 = −0.194444 | **−0.19 pp** |

#### C1-F-06. Alquiler sugerido

```
alquiler_sugerido = alquiler_m2_de_la_zona × área_unidad
```

**Ejemplo:** `30.00 × 80 = S/ 2,400.00`; frente a S/ 2,200.00 vigentes, diferencia −S/ 200.00 (−8.33 %).

#### C1-F-07. Inversión total y años de recuperación (dato secundario)

```
inversión_total       = costo de adquisición o construcción + Σ mejoras        (C1-RN-08)
ingreso_neto_anual    = Σ alquiler_neto de las unidades del inmueble × 12
años_de_recuperación  = inversión_total / ingreso_neto_anual
```

**Ejemplo:** `500,000.00 / 28,000.00 = 17.86 años`; con una mejora de S/ 50,000.00 → `550,000.00 / 28,000.00 = 19.64 años`.

#### C1-F-08. Ocupación

```
alquilables = unidades con estado ≠ EnMantenimiento y ≠ DadaDeBaja, cuyo tipo cuenta_ocupacion = true
ocupadas    = alquilables con contrato Vigente o PorVencer que cubre la fecha consultada
ocupación % = ocupadas / alquilables × 100        semáforo verde solo si = 100 %
```

**Ejemplos:** 10 de 11 → **90.91 %** (rojo); con una unidad en mantenimiento, 9 de 10 → **90.00 %** (rojo).

#### C1-F-09. Calificación del inquilino

```
puntualidad     = cuotas pagadas a tiempo / cuotas con vencimiento ya cumplido × 100        (últimos 24 meses)
atraso          = max(0, 100 − días de atraso promedio × factor_atraso)                     (factor 5) [PROPUESTO]
deuda           = max(0, 100 − saldo vencido / alquiler vigente × 100)                       [PROPUESTO]
puntaje         = 0.50 × puntualidad + 0.30 × atraso + 0.20 × deuda                         (⚙ C1-Q-25)
semáforo        = Verde ≥ 80 · Amarillo 50 a 79.99 · Rojo < 50 ;  Rojo si hay incobrable no recuperado en 24 meses
```

**Ejemplos:** 9 de 10 a tiempo, 3 días promedio, sin deuda → `0.5 × 90 + 0.3 × 85 + 0.2 × 100 = 90.50` → Verde. 6 de 12 a tiempo, 8 días promedio, saldo vencido S/ 1,100.00 con alquiler S/ 2,200.00 → `0.5 × 50 + 0.3 × 60 + 0.2 × 50 = 53.00` → Amarillo.

#### C1-F-10. Meta mensual sugerida (⚙ C1-Q-59)

```
meta_sugerida = Σ alquiler vigente de las unidades ocupadas
              + Σ alquiler de referencia de las unidades libres alquilables
alquiler de referencia = último alquiler vigente de la unidad; si nunca tuvo contrato, su alquiler sugerido (C1-F-06)
```

**Ejemplo:** 10 ocupadas suman S/ 11,000.00 y la libre tuvo S/ 1,000.00 → meta S/ 12,000.00.

#### C1-F-11. Promedios del estudio de mercado

```
alquiler_m2      = promedio( precio_k / área_k )   k = avisos de alquiler
precio_nuevo_m2  = promedio( precio_k / área_k )   k = avisos de venta de nuevos
```

**Ejemplo:** alquiler `(2,400/80 + 2,100/75 + 3,200/100) / 3 = (30 + 28 + 32) / 3 = S/ 30.00`; venta `(540,000/90 + 357,500/65 + 455,000/70) / 3 = (6,000 + 5,500 + 6,500) / 3 = S/ 6,000.00`.

#### C1-F-12. Rendimiento de un inmueble o del negocio

```
rendimiento_anual_agregado = Σ alquiler_neto_i / Σ (valor_m2_depreciado_i × área_i) × 100 × 12
```

Es el promedio ponderado por valor; no se promedian porcentajes.
**Ejemplo:** "1A" (neto S/ 2,000.00, valor S/ 432,000.00) y "2B" (60 m², alquiler S/ 1,700.00, impuestos S/ 122.50, mantenimiento S/ 30.00, neto S/ 1,547.50, valor S/ 324,000.00) → `3,547.50 / 756,000.00 × 1200 = 5.63 %`.

---

## 7. Contratos con el núcleo y el motor

### 7.1 Puntos de extensión que implementa `c1-activos`

| Punto | Implementación | Qué hace |
|:-----:|----------------|----------|
| **E1** | `c1.prorrateo_servicios` | Emite una obligación por unidad y concepto de cada prorrateo confirmado (y la del gas por traslado directo). Idempotente por `(linea_prorrateo_id)`. Se invoca en la ronda diaria y, a pedido, al confirmar el prorrateo. |
| **E1** | `c1.cargo_reemplazo_limpieza` | Emite la cuota "Limpieza (reemplazo)" de un turno `Incumplido` con reemplazo registrado. Idempotente por `(turno_id)`. |
| **E2** | `c1.indicador_ocupacion` | `IndicadorMeta("Ocupación", valor %, objetivo 100, semáforo, url lista de libres)` (C1-F-08). |
| **E3** | `c1.prorrateos_conciliados`, `c1.cuotas_resueltas` y `c1.servicios_pagados` (pendiente E.2-4) | Condiciones de cierre definitivo de C1-RF-47 (sin reapertura). |
| **E4** | `{ modo: por_pago, permiso: finanzas.verificar_pago }` | Cada voucher se verifica individualmente (C1-RF-29). |
| **E5** | Ver 7.3 | Escucha eventos del núcleo. |
| **E6** | `c1.evaluar_morosidad` (diario), `c1.lista_semanal_cobros` (lunes), `c1.recordatorio_lecturas` (día de lectura), `c1.generar_turnos_limpieza` (día 25), `c1.saludo_cumpleanos` (diario), `c1.sugerir_meta_mensual` (día 1), `c1.vencer_turnos_limpieza` (diario) | Trabajos programados del paquete. |
| **E7** | `c1.criterios_calificacion` | Puntualidad, atraso, deuda e incobrables de C1-F-09. |

### 7.2 Declaraciones `D1` a `D4`

| Declaración | Contenido |
|-------------|-----------|
| **D1 Tipos de registro** | `c1.inmueble`, `c1.unidad` (ambos también como **origen de centro de costo**), `c1.suministro`, `c1.submedidor`, `c1.lectura`, `c1.servicio_recibo`, `c1.prorrateo`, `c1.mejora`, `c1.autovaluo`, `c1.acuerdo_pago`, `c1.decision_incobrable`, `c1.suspension`, `c1.turno_limpieza`, `c1.estudio_mercado`, `c1.tasa_plazo_fijo`. |
| **D2 Permisos** | Los 14 permisos `c1.*` de la sección 2.2, con su asignación inicial a los cargos `Dueño` y `Analista`. |
| **D3 Menús, vocabulario y campos** | Vocabulario: `contacto.cliente = "Inquilino"`, `obligacion = "Cuota"`, `centro_costo = "Inmueble / Unidad"`, `comprobante = "Voucher"`, `calificacion.ambar = "Amarillo"`, `mcr.contrato = "Contrato de alquiler"`. JSON Schema de `campos_adicionales` del inquilino (C1-RF-22). Menús: Inmuebles, Unidades, Inquilinos, Contratos, Cobranza, Servicios, Limpieza, Rendimiento. Reportes de C1-RF-49. |
| **D4 Datos sensibles** | Tipos de documento `c1.dni_copia` y `c1.boleta_pago`; campos `empresa_razon_social`, `empresa_ruc` y `direccion_trabajo` del inquilino (C1-RNF-01). |

### 7.3 Eventos que escucha (`E5`)

| Evento | Reacción del paquete |
|--------|----------------------|
| `obligacion.vencida` (`NUC-EV-06`) | Empieza a mostrar la cuota como Vencida en la tabla; la marca Morosa la pone `c1.evaluar_morosidad` al día 7 (E.2-5). |
| `pago.verificado` (`NUC-EV-09`) | Revisa si un acuerdo de pago quedó cumplido; refresca la marca "Con pago parcial"; si corresponde a "Recuperación de incobrable", registra la recuperación en la ficha del inquilino enlazada a la cuota original. |
| `obligacion.pagada` (`NUC-EV-07`) | Si la unidad tiene una suspensión abierta por esa cuota, avisa que corresponde reponer (C1-RF-68). Cierra el acuerdo como `Cumplido`. |
| `periodo.cerrado` (`NUC-EV-13`) | Marca como "Incobrable no recuperable" las cuotas incobrables del período sin cobro. |

Del **motor** el paquete usa servicios, no eventos: crear y activar contratos (`MCR-RF-01`), leer la tarifa vigente (`MCR-RN-03`), listar contratos vigentes por `objeto_ref` (ocupación) y la vista de línea de tiempo (`MCR-RF-10`).

### 7.4 Declaración del paquete y de la plantilla

Coherente con el ejemplo normativo de `SRS-NUC-01` §3.1.5 (mismos nombres). Las diferencias con ese ejemplo están comentadas y registradas en E.2.

```yaml
# Paquete (Capa 3)
modulo: c1-activos
tipo: paquete
version: 1.0.0
requiere_nucleo: ">=1.0.0"
dependencias_motores: ["cobro-recurrente>=1.0.0"]
declaraciones_d1_tipos:
  - "c1.inmueble"          # también origen de centro de costo
  - "c1.unidad"            # también origen de centro de costo
  - "c1.suministro"
  - "c1.submedidor"
  - "c1.lectura"
  - "c1.servicio_recibo"
  - "c1.prorrateo"
  - "c1.mejora"
  - "c1.autovaluo"
  - "c1.acuerdo_pago"
  - "c1.decision_incobrable"
  - "c1.suspension"
  - "c1.turno_limpieza"
  - "c1.estudio_mercado"
  - "c1.tasa_plazo_fijo"
declaraciones_d2_permisos:
  - "c1.gestionar_inmuebles"
  - "c1.leer_medidores"
  - "c1.registrar_recibos"
  - "c1.ejecutar_prorrateo"
  - "c1.gestionar_limpieza"
  - "c1.registrar_acuerdo_pago"
  - "c1.decidir_incobrable"         # E.2-2: no existe permiso equivalente en el núcleo
  - "c1.registrar_suspension"
  - "c1.registrar_mejora"
  - "c1.registrar_estudio_mercado"
  - "c1.validar_estudio_mercado"
  - "c1.registrar_tasa_plazo_fijo"
  - "c1.ver_rendimiento"
  - "c1.importar_excel"
declaraciones_d4_sensibles:
  documentos: ["c1.dni_copia", "c1.boleta_pago"]
  campos_contacto: ["empresa_razon_social", "empresa_ruc", "direccion_trabajo"]
extensiones_e1_generadores: ["c1.prorrateo_servicios", "c1.cargo_reemplazo_limpieza"]
extension_e2_tablero: "c1.indicador_ocupacion"
extension_e3_cierre:
  # E.2-3: el ejemplo del núcleo incluye "c1.cuotas_emitidas"; se omite porque repite mcr.cuotas_del_periodo_emitidas.
  - "c1.prorrateos_conciliados"
  - "c1.cuotas_resueltas"
  - "c1.servicios_pagados"           # E.2-4: alcance por confirmar; desactivable por parámetro
extension_e4_verificacion: { modo: "por_pago", permiso: "finanzas.verificar_pago" }
extension_e5_eventos: ["pago.verificado", "obligacion.vencida", "obligacion.pagada", "periodo.cerrado"]
extension_e6_trabajos:
  - { codigo: "c1.evaluar_morosidad", frecuencia: "diaria" }
  - { codigo: "c1.lista_semanal_cobros", dia_semana: 1 }
  - { codigo: "c1.recordatorio_lecturas", dia_mes: 5 }   # E.2-10: el ejemplo del núcleo usa 25; la lectura va del 5 al 5
  - { codigo: "c1.generar_turnos_limpieza", dia_mes: 25 }
  - { codigo: "c1.vencer_turnos_limpieza", frecuencia: "diaria" }
  - { codigo: "c1.saludo_cumpleanos", frecuencia: "diaria" }
  - { codigo: "c1.sugerir_meta_mensual", dia_mes: 1 }
extension_e7_calificacion: "c1.criterios_calificacion"
```

```yaml
# Plantilla (Capa 4): vertical 1.1 Inmobiliaria (piloto)
plantilla: "1.1-inmobiliaria"
version: "1.0.0"
modulos: ["c1-activos", "cobro-recurrente"]
modulos_extra_permitidos: ["inversiones-y-liquidez"]
vocabulario:
  contacto.cliente: "Inquilino"
  obligacion: "Cuota"
  centro_costo: "Inmueble / Unidad"
  comprobante: "Voucher"
  calificacion.ambar: "Amarillo"
  mcr.contrato: "Contrato de alquiler"
tipos_unidad_iniciales:
  - { codigo: "departamento", usa_submedidores: true,  admite_gas: true,  cobra_mantenimiento: true,  participa_limpieza: true,  cuenta_ocupacion: true }
  - { codigo: "cochera",      usa_submedidores: false, admite_gas: false, cobra_mantenimiento: false, participa_limpieza: false, cuenta_ocupacion: true }
  - { codigo: "puesto",       usa_submedidores: false, admite_gas: false, cobra_mantenimiento: false, participa_limpieza: false, cuenta_ocupacion: true }  # ⚙ C1-Q-73
medios_pago: ["Yape", "Plin", "Transferencia", "Efectivo"]   # ⚙ C1-Q-12
cargos_por_defecto:
  Dueño: ["*"]
  Analista:
    - "contactos.*"
    - "finanzas.registrar_obligacion"
    - "finanzas.registrar_pago"
    - "finanzas.verificar_pago"
    - "finanzas.registrar_egreso"
    - "documentos.*"
    - "tareas.*"
    - "c1.leer_medidores"
    - "c1.registrar_recibos"
    - "c1.ejecutar_prorrateo"
    - "c1.gestionar_limpieza"
    - "c1.registrar_acuerdo_pago"
    - "c1.registrar_suspension"
    - "c1.registrar_estudio_mercado"
    - "c1.registrar_tasa_plazo_fijo"
    - "-finanzas.ver_totales"
    - "-periodo.*"
    - "-c1.decidir_incobrable"
    - "-c1.ver_rendimiento"
reglas_alerta_por_defecto:
  - { evento: "obligacion.vencida", dias: 7, canales: ["app", "correo"], destinatario: "Analista" }
  - { evento: "obligacion.vencida", dias: 7, canales: ["app", "correo"], destinatario: "Dueño" }
parametros_motor:
  mcr.dias_aviso_renovacion: [60, 30]   # ⚙ C1-Q-29; E.2-11: MCR-RF-07 admite hoy un solo valor
reglas_aprobacion_por_defecto:
  - { operacion: "finanzas.registrar_egreso", umbral: 0.00, aprobador: "Dueño" }   # ⚙ C1-Q-36
flujos_estado:
  c1.turno_limpieza: ["Programado", "Reportado", "Cumplido", "Incumplido"]
plantillas_documento: ["c1.estado_cuenta_inquilino", "c1.resumen_servicios", "c1.saludo_cumpleanos"]
```

---

## 8. Requerimientos no funcionales

| ID | Requerimiento | Métrica objetiva | Método de verificación |
|----|---------------|------------------|------------------------|
| **`C1-RNF-01`** | **Datos del inquilino bajo Ley N.º 29733:** la copia del DNI, la boleta de pago y los datos laborales son información restringida (`D4`). Se registra el consentimiento (fecha y medio) al capturarlos; se cifran en reposo (`NUC-RNF-21`); solo los ven cargos con permiso de sensibles; cada lectura queda en auditoría. | `100 %` de altas con DNI o boleta registran consentimiento; `0` archivos sensibles legibles por un cargo sin permiso; `100 %` de descargas sensibles auditadas. | Prueba de integración: intentar subir sin consentimiento (rechazo), leer con un cargo sin permiso (`HTTP 403`) y revisar la bitácora tras una descarga. |
| **`C1-RNF-02`** | **Fotos desde el celular con fecha de captura:** lecturas y turnos de limpieza aceptan fotos tomadas o elegidas desde un navegador móvil (≥ 360 px). Se guarda la fecha de captura (EXIF `DateTimeOriginal`) y, si no existe, la fecha de subida con la marca "sin fecha de captura". Las fotos HEIC se convierten a JPG en el navegador antes de subir [PROPUESTO]. | Subida de una foto de 5 MB en `< 10 s` con 4G; `100 %` de fotos con fecha de captura o marca; límite de 10 MB del núcleo (`NUC-RNF-13`). | Prueba manual en Android e iOS con fotos con y sin EXIF; prueba automatizada de lectura de EXIF. |
| **`C1-RNF-03`** | **Pruebas automáticas de cuadre exacto del prorrateo:** C1-F-03 tiene pruebas unitarias con los 4 ejemplos de 6.2 y pruebas por propiedades con datos aleatorios. | En `10,000` casos aleatorios (2 a 30 unidades, consumos de 0.001 a 9,999.999, montos de S/ 0.01 a S/ 99,999.99): `Σ final = monto` en el `100 %` y `|residuo| ≤ 0.005 × número de unidades`. Ningún `float` en el cálculo. | Suite en CI obligatoria antes de cada merge (`NUC-RNF-11`); linter que prohíbe `float` en `paquetes/c1-activos/`. |

---

## Apéndice A. Extensibilidad para las verticales 1.1 a 1.4

> **Hipótesis sin cliente** [MAPEO]/[INFERIDO]. Este apéndice no especifica requerimientos: muestra que cada vertical se puede agregar **sin cambiar el núcleo**, con otra plantilla, extensiones del paquete o motores de Capa 2 que ya figuran en el [mapa de clústeres](../../../general/01-analisis-negocio/10-mapa-de-clusters-y-reutilizacion.md). Se especifican cuando llegue un cliente de esa vertical (caso B del modelo comercial).

| ID | Requerimiento | Vertical | Prio. | Cómo se agrega | Punto del núcleo que usa |
|----|---------------|:--------:|:-----:|----------------|--------------------------|
| C1-RF-100 | Calendario de ocupación por unidad | Todas | M | Motor Agenda (Capa 2) con `RefRegistro c1.unidad` | E5, D1 |
| C1-RF-101 | Garantías y depósitos como dinero de terceros | Todas | M | `GarantiaVinculada` del motor + `FondoTerceros` (`NUC-RF-39`); ya usable por el piloto (⚙ C1-Q-12) | K4 |
| C1-RF-102 | Tickets de mantenimiento o siniestro con costo por unidad | Todas | S | Entidad del paquete + `FlujoEstado` (`NUC-RF-36`) + egreso con centro de costo | E1, D1 |
| C1-RF-110 | Catálogo con ficha, galería, propietario y estado | 1.1 | M | Campos `D3` sobre `c1.unidad` + estados de unidad por plantilla | D3 |
| C1-RF-111 | Pipeline de comercialización | 1.1 | S | Motor CRM y Pipelines; al firmar, ejecuta C1-RF-24 | E5 |
| C1-RF-112 | Penalidad por mora y ajuste por IPC configurables | 1.1 | S | Generador `E1 c1.penalidad_mora` y `ReglaIncrementoProgramado` modo índice (`MCR-RF-04`); el piloto no los activa (C1-RN-40) | E1, K9 |
| C1-RF-113 | Liquidación a propietarios y comisiones de agentes | 1.1 | M | Motor de Comisiones + obligación `por_pagar` al propietario (C1-P-21) | E1, E3 |
| C1-RF-120 | Padrón de unidades con alícuota | 1.2 | M | Campo `alicuota` por `D3` en `c1.unidad` | D3 |
| C1-RF-121 | Emisión masiva de recibos y estado de cuenta por residente | 1.2 | M | Segundo modo de C1-F-03 por alícuota (método B del análisis) en el mismo generador | E1 |
| C1-RF-122 | Reserva de áreas comunes | 1.2 | S | Motor Agenda | E5 |
| C1-RF-123 | Fondo de reserva y bitácora de mantenimiento preventivo | 1.2 | S | `Cuenta` separada en K4 + `FlujoEstado` | K4, NUC-RF-36 |
| C1-RF-130 | Ficha con kilometraje u horómetro, seguros y revisiones | 1.3 | M | Tipo de unidad "vehículo" con campos `D3` + trabajos `E6` de vencimientos | D3, E6 |
| C1-RF-131 | Tarifario por hora, día, semana o mes con excesos | 1.3 | M | Periodicidades nuevas en `MCR` o paquete propio de alquiler por uso | E1 |
| C1-RF-132 | Actas digitales de entrega y devolución con fotos | 1.3 | M | Entidad del paquete + documentos `K5` | D1, K5 |
| C1-RF-133 | Cargos adicionales: combustible, multas y daños | 1.3 | S | Generador `E1` desde el acta de devolución | E1 |
| C1-RF-140 | Mapa lógico de espacios | 1.4 | M | Tipos de unidad "oficina", "escritorio", "bodega" | D3 |
| C1-RF-141 | Membresías recurrentes con créditos | 1.4 | M | `MCR` + saldo de créditos en el paquete | E1, E6 |
| C1-RF-142 | Reserva de salas con consumo de créditos | 1.4 | S | Motor Agenda + consumo de créditos | E5 |
| C1-RF-143 | Servicios adicionales y métrica por m² | 1.4 | C | Indicador `E2` "ingreso por m²" | E2 |

---

## Apéndice B. Matriz de trazabilidad

| Objetivo | Procesos | Requerimientos | Reglas y fórmulas | Escenarios |
|----------|----------|----------------|-------------------|------------|
| `OE-C1-01` Cobros recurrentes y alertas sin intervención | C1-P-02, C1-P-03, C1-P-04 | C1-RF-24 a 29, 32, 33, 34, 53, 56, 57, 59, 67, 70 | C1-RN-03, 05, 06/38, 07, 39/40, 45, 47, 55, 56, 60; C1-F-01, C1-F-02 | C1-S05, S06, S07, S08, S09, S11 |
| `OE-C1-02` Comprobantes por contraparte, unidad y período | C1-P-02, C1-P-03 | C1-RF-23, 28, 30, 31, 52, 55 | C1-RN-05; NUC-RN-29 | C1-S05, S06, S18 |
| `OE-C1-03` Rentabilidad por unidad con centro de costo | C1-P-01, C1-P-08, C1-P-09 | C1-RF-20, 21, 44, 46, 54, 64, 65, 66 | C1-RN-08, 43, 44, 49; C1-F-04 a C1-F-07, C1-F-11, C1-F-12 | C1-S14 |
| `OE-C1-04` Gastos comunes con cuadre exacto | C1-P-05, C1-P-06 | C1-RF-37 a 42, 58, 61, 69 | C1-RN-10, 41, 52, 53, 54, 58, 59, 61; C1-F-03; C1-RNF-03 | C1-S01, S02, S03, S04 |
| `OE-C1-05` Historial y calificación del inquilino | C1-P-02, C1-P-11 | C1-RF-22, 35, 36, 48 | C1-RN-19, 47, 63; C1-F-09 | C1-S09, S18 |
| `OE-C1-06` Disponibilidad y ocupación | C1-P-01, C1-P-02 | C1-RF-21, 24, 60, 62 | C1-RN-30, 32, 42; C1-F-08, C1-F-10 | C1-S11, S12, S15 |
| `OE-C1-07` Valor y retorno frente a otras opciones | C1-P-09 | C1-RF-46, 54, 64, 66 | C1-RN-43, 44, 49; C1-F-04, C1-F-05 | C1-S14 |
| Transversal: operación del edificio | C1-P-06, C1-P-07, C1-P-10 | C1-RF-42, 43, 47, 49, 50, 63, 68, 71 | C1-RN-14, 46, 48, 57, 62 | C1-S10, S13, S16, S17 |
| `OE-C1-08` Garantías y estado del bien | — (1.3 y 1.4) | Apéndice A | — | — |

---

## Apéndice C. Escenarios de validación

| ID | Escenario | Resultado esperado | Cubre |
|----|-----------|--------------------|-------|
| **C1-S01** | Prorrateo de luz de S/ 300.00 con consumos 12, 18 y 30. | Cuotas de S/ 60.00, 90.00 y 150.00; suma S/ 300.00. | C1-RF-39, C1-F-03 |
| **C1-S02** | Prorrateos de S/ 125.00 (45, 61, 83) y S/ 100.00 (13, 17, 23). | 29.76 / 40.34 / **54.90** y 24.53 / 32.08 / **43.39**; ambas suman exacto. | C1-RN-52, C1-RNF-03 |
| **C1-S03** | Recibo de agua S/ 192.54 + alcantarillado S/ 89.76 con "2B" suspendida todo el período. | "2B" no recibe cuota; 1A 96.63, 1B 63.56, 2A 122.11; suma S/ 282.30. | C1-RF-39, C1-RN-53 |
| **C1-S04** | Recibo de gas de S/ 47.00 del suministro propio de "3B". | Una cuota de S/ 47.00 a "3B" sin lecturas. | C1-RF-58 |
| **C1-S05** | Voucher sin cuota elegida; luego aplicado a "1A · Alquiler · 2026-01" y verificado; otro rechazado. | Sin cuota no se guarda; el verificado deja la cuota Pagada; el rechazado no cambia nada. | C1-RF-28, C1-RF-29 |
| **C1-S06** | Mismo archivo de voucher subido para dos períodos. | Aviso con fecha y referencia anterior; continúa solo con motivo auditado. | C1-RF-30 |
| **C1-S07** | Cuota de S/ 1,800.00 vencida el 30/10 con abono de S/ 500.00 el 03/11; ronda del 06/11. | Saldo S/ 1,300.00, 7 días, marca Morosa, alerta al Analista y al Dueño. | C1-RF-33/57, C1-RF-59, C1-F-02 |
| **C1-S08** | Acuerdo de pago registrado al día 5; luego una fecha prometida sin abono. | Al día 7 no hay propuesta; al incumplir, el acuerdo pasa a Incumplido y la cuota vuelve a evaluarse. | C1-RF-67, C1-RN-60 |
| **C1-S09** | Propuesta de incobrable al día 7 sin acuerdo; el Dueño declara y el Analista intenta decidir otra. | Cuota Anulada con motivo, conserva el abono, se registra la suspensión; el Analista recibe HTTP 403. | C1-RF-53, C1-RF-68, C1-RN-47 |
| **C1-S10** | El Analista abre la lista semanal, el reporte de cobranza, el rendimiento y el tablero. | Montos individuales sin totales; rendimiento y tablero con HTTP 403. | C1-RF-32, 49, 46, 63; NUC-RN-30 |
| **C1-S11** | Contrato nuevo de "2A" que se traslapa con el vigente. | Rechazado; uno que empieza al terminar el vigente se acepta. | C1-RF-24, C1-I-02 |
| **C1-S12** | Agregar "Mantenimiento" a un contrato de cochera. | Rechazado por el tipo de unidad; aceptado en un departamento. | C1-RF-60 |
| **C1-S13** | Rotación de limpieza con 4 departamentos y una cochera; turno de "2A" Incumplido con reemplazo. | Orden 1A, 1B, 2A, 2B, 1A sin la cochera; cuota de S/ 40.00 a "2A"; un segundo reemplazo se rechaza. | C1-RF-43, C1-RN-62 |
| **C1-S14** | Rendimiento de "1A" y "2B", comparación con 5.75 % y mejora de S/ 50,000.00. | 1A: 0.46 % mensual, 5.56 % anual, −0.19 pp; agregado 5.63 %; recuperación de 17.86 a 19.64 años sin cambiar el rendimiento. | C1-RF-44, 46, 54; C1-F-04 a C1-F-07, C1-F-12 |
| **C1-S15** | Tablero con 10 de 11 unidades ocupadas y luego una en mantenimiento. | 90.91 % y luego 90.00 %, en rojo, con la lista de libres. | C1-RF-62, C1-F-08 |
| **C1-S16** | Cierre de octubre con un prorrateo sin emitir y una cuota vencida; luego cobro en diciembre de esa cuota declarada incobrable. | Cierre rechazado con 2 pendientes; procede de forma definitiva tras resolverlos; en diciembre solo el Dueño registra "Recuperación de incobrable" en el mes abierto sin reabrir octubre (Analista recibe HTTP 403). | C1-RF-47, C1-RN-48 |
| **C1-S17** | Importación del Excel con "SEGUNDO PISO A", "30 de cada Mes", columna sin encabezado y una fila sin DNI. | Vista previa con 2A piso 2, día 30, teléfono, febrero pendiente; la fila sin DNI bloquea la confirmación. | C1-RF-50, C1-RF-71 |
| **C1-S18** | Subir la copia del DNI sin consentimiento y leerla con un cargo sin permiso. | Carga rechazada; lectura con HTTP 403; la descarga autorizada queda auditada. | C1-RF-23, C1-RNF-01 |

---

## Apéndice D. Parámetros configurables y valores del piloto

Capa 5 (configuración del negocio). Se listan **solo como referencia**: los valores viven en `K9` con vigencia (`NUC-RF-11`) o en la plantilla, nunca en el código (`NUC-RNF-12`).

| Parámetro | Valor del piloto | Origen |
|-----------|------------------|--------|
| Días de atraso para la alerta al Analista / al Dueño | 7 / 7 | [CONFIRMADO] P7; Ronda 2 C1-Q-56 |
| Canales de la alerta de morosidad | Bandeja + correo | [CONFIRMADO] P7 |
| Umbral de la marca Morosa y de la propuesta de incobrable | 7 días desde el vencimiento original | [CONFIRMADO] P12; ⚙ C1-Q-60 |
| Día de la lista semanal | Lunes | [PROPUESTO] |
| Día de lectura de medidores | 5 de cada mes | [CONFIRMADO — Excel cliente] |
| Vencimiento de las cuotas de servicios | 7 días después de emitidas | [PROPUESTO] E.3-3 |
| Tasa y tope de depreciación | 1 % por año, tope 50 % | [CONFIRMADO] P11; ⚙ C1-Q-64 |
| Tasa de impuesto a la renta del alquiler | 5 % del alquiler | Análisis B1 (validar con contador) |
| Tasa media de plazo fijo | La ingresa el analista (ej. 5.75 %) | [CONFIRMADO] C1-RN-49 |
| Cuota de mantenimiento | S/ 185.00 fija por contrato | Ejemplo de la reunión; ⚙ C1-Q-33 |
| Cargo por reemplazo de limpieza | S/ 40.00 | Ejemplo de la reunión; ⚙ C1-Q-35 |
| Frecuencia y duración del turno de limpieza | Semanal, 6 días | ⚙ C1-Q-35 |
| Umbral de aprobación de egresos del Analista | S/ 0.00 (todos) | ⚙ C1-Q-36 |
| Avisos de renovación | 60 y 30 días antes | ⚙ C1-Q-29 |
| Pesos y umbrales del semáforo | 50 / 30 / 20; Verde ≥ 80, Amarillo 50–79, Rojo < 50 | ⚙ C1-Q-25 |
| Factor de atraso y ventana del semáforo | 5 puntos por día; 24 meses | [PROPUESTO] E.3-6 |
| Meta mensual automática | Sí, según C1-F-10 | ⚙ C1-Q-59 |
| Cierre exige recibos pagados al proveedor | Sí (desactivable) | [PROPUESTO] E.2-4 |
| Medios de pago | Yape, Plin, Transferencia, Efectivo | ⚙ C1-Q-12 |
| Unidades | 8 departamentos, 2 cocheras, 1 puesto; se cargan las del Excel | [CONFIRMADO] C1-Q-58; ⚙ C1-Q-73 |
| Moneda base y zona horaria | PEN; America/Lima | [INFERIDO]; NUC |

---

## Apéndice E. Preguntas abiertas, defaults y puntos por alinear

### E.1 Preguntas del clúster y cómo quedan en este SRS

| ID | Pregunta | Tratamiento en el SRS |
|----|----------|-----------------------|
| C1-Q-73 ⭐ | ¿8 o 9 departamentos? ¿El puesto de mercado paga servicios o mantenimiento? | ⚙ Se cargan las unidades del Excel; el puesto paga solo alquiler (tipo "puesto" sin servicios). Se confirma al migrar datos. |
| C1-Q-12 | Medios de pago y depósito de garantía | ⚙ Catálogo Yape, Plin, Transferencia, Efectivo; garantía como fondo de terceros (C1-RN-31). |
| C1-Q-17 | ¿Rendimiento sobre lo cobrado o lo pactado? | ⚙ Principal con el alquiler vigente (B1-bis); columna opcional con lo cobrado (C1-RF-46). |
| C1-Q-25 | Criterios y pesos del semáforo | ⚙ 50/30/20 y umbrales 80/50 (C1-F-09); factor de atraso y fórmula de deuda [PROPUESTO]. |
| C1-Q-29 | Renovación y días de aviso | ⚙ Contrato nuevo vinculado (MCR-RF-08); avisos a 60 y 30 días (ver E.2-11). |
| C1-Q-33 | Conceptos y forma del mantenimiento | ⚙ Concepto fijo por contrato; el reparto variable queda [PENDIENTE C1-Q-33]. |
| C1-Q-35 | Frecuencia del rol de limpieza y monto del reemplazo | ⚙ Semanal y S/ 40.00, configurables por inmueble. |
| C1-Q-36 | Qué gastos requieren aprobación | ⚙ Todos los del Analista (umbral S/ 0.00). |
| C1-Q-40 | Definición de la vacancia | [PENDIENTE C1-Q-40]: no se resta; se muestra como dato informativo (decisión de equipo del tablero maestro). |
| C1-Q-57 | ¿El autovalúo solo se archiva? | ⚙ Se archiva y se registra su monto para el rendimiento neto (C1-RF-55). |
| C1-Q-66 | Frecuencia del estudio de mercado | ⚙ Bajo demanda, con vigencia e historial (C1-RF-64). |
| C1-Q-10, C1-Q-11, C1-Q-14 | Valor por unidad, co-inquilinos, saludo | ⚙ Valor por unidad (C1-F-04); titular pagador + co-ocupantes (MCR-RN-01); plantilla de correo editable. |
| C1-Q-28, 34, 59, 60, 64, 65, 69, 70, 71 | Defaults de la Ronda 2 | ⚙ Aplicados en las secciones indicadas por cada requerimiento. |
| C1-Q-30 | Acceso del inquilino | Etapa 3 (C1-RF-83). |

### E.2 Puntos pendientes de alinear con `SRS-NUC-01` y `SRS-MCR-01`

No se resuelven aquí. Cada uno lleva la propuesta de este SRS.

| # | Punto | Propuesta |
|:-:|-------|-----------|
| 1 | El núcleo permite `Pendiente → Anulada` solo "sin pagos aplicados", pero una cuota incobrable puede tener abonos (C1-S09). | Que el incobrable dé de baja **el saldo** y conserve las aplicaciones; habilitar `Parcial → Anulada` y `Vencida → Anulada` con saldo dado de baja auditado. |
| 2 | No hay permiso para declarar incobrable. | Declarar `c1.decidir_incobrable` (D2), asignado solo al Dueño. |
| 3 | El ejemplo YAML del núcleo pone `c1.cuotas_emitidas` en el `E3` del paquete, que repite `mcr.cuotas_del_periodo_emitidas`. | Dejarlo solo en el motor y quitarlo del ejemplo del núcleo. |
| 4 | `c1.servicios_pagados` del ejemplo del núcleo no coincide con C1-P-10, que habla de "servicios totalmente prorrateados"; C1-RF-47 sí dice "servicios pagados". | Confirmar si se refiere al pago del recibo al proveedor (C1-RF-41). Mientras tanto se implementa así y desactivable por parámetro. |
| 5 | `obligacion.vencida` se emite el día 0, pero la marca Morosa y la propuesta de incobrable son del día 7. | Que el día 7 lo resuelva el trabajo `E6 c1.evaluar_morosidad` (como se especifica) y no un evento; o que el núcleo emita `obligacion.vencida` con `dias_atraso` en el payload para cada `ReglaAlerta`. |
| ~~6~~ | **Reapertura y base caja (Resuelto).** En un P&L de caja (`NUC-D-10`), el cobro en diciembre de un incobrable de octubre es ingreso de diciembre. | **Alineado con `SRS-NUC-01` (`NUC-Q-35` cerrada):** el mes cerrado nunca se reabre; solo el Dueño registra "Recuperación de incobrable" en el período abierto actual enlazada vía `RefRegistro` a la cuota `Anulada` original (`C1-RF-47`, `C1-RN-48`). |
| 7 | La clase `Contacto` del núcleo no tiene teléfono ni correo, aunque K7 envía correos a contrapartes. | Agregar `telefono` y `correo` como campos base del contacto en `FIN-07`. |
| 8 | `NUC-RN-30` prohíbe toda suma al operador; el resumen de servicios y el estado de cuenta muestran el total de **un** inquilino. | Aclarar en el núcleo que una suma limitada a una sola contraparte es un monto individual (C1-RN-57). |
| 9 | La tarjeta del tablero compara "cobrado del mes" (todos los ingresos, incluidos los servicios que solo se trasladan) contra una meta de alquileres. | Que la plantilla pueda declarar qué categorías cuentan contra el objetivo (en C1: "Alquiler"). |
| 10 | El ejemplo YAML del núcleo pone `c1.recordatorio_lecturas` el día 25, pero la lectura va del 5 al 5. | Día 5 por parámetro (como en 7.4). |
| 11 | `MCR-RF-07` admite un solo `dias_aviso_renovacion` y el default del piloto son dos avisos (60 y 30). | Que el motor acepte una lista de días. |
| 12 | El ciclo de `Obligacion` del núcleo pasa de `Vencida` a `Parcial` con un abono, y se pierde que la cuota está vencida. | Mantener `Vencida` mientras haya saldo vencido y mostrar el abono como marca (como hace C1 con "Con pago parcial"). |

### E.3 Supuestos y propuestas de este SRS que conviene validar

| # | Supuesto o propuesta | Dónde |
|:-:|----------------------|-------|
| 1 | El predial y los arbitrios del inmueble se reparten entre unidades por área. | C1-F-05 |
| 2 | El mantenimiento a cargo del dueño es un parámetro mensual por unidad (no se deriva aún de los egresos). | C1-F-05 |
| 3 | Las cuotas de servicios vencen 7 días después de emitidas. | C1-RF-39, Apéndice D |
| 4 | La importación crea como obligaciones solo las cuotas impagas; los meses pagados quedan como historial de solo lectura, sin movimientos en K4. | C1-RF-50 |
| 5 | Si la unidad estuvo libre, su parte del recibo no se cobra a nadie. Si cambia el inquilino a mitad del período, se cobra al titular vigente en `lectura_hasta`; la división por lectura de salida queda para una versión posterior. | C1-RN-61 |
| 6 | Factor de atraso 5, fórmula de deuda, ventana de 24 meses y rojo fijo por incobrable no recuperado. | C1-F-09 |
| 7 | Un prorrateo emitido con error se anula y se recalcula; las cuotas ya pagadas se corrigen con nota de crédito o devolución. | §4.4 |
| 8 | Saludo de los nacidos el 29 de febrero el 28 en años no bisiestos; conversión de HEIC a JPG. | C1-RF-48, C1-RNF-02 |
| 9 | Tras un "no es incobrable" del dueño no se vuelve a proponer automáticamente; un acuerdo incumplido sí vuelve a evaluarse. | C1-RF-53, C1-RF-67 |
| 10 | La lista semanal de cobros es genérica y podría subir al núcleo cuando otro clúster la necesite. | C1-RF-32 |
| 11 | En Etapa 1, la propuesta de incobrable llega como alerta con acción; la `SolicitudAprobacion` de K6 se usa desde Etapa 2, cuando el núcleo la habilita (`NUC-CU-17`). Igual, la suspensión (C1-RF-68) es de Etapa 2: en Etapa 1 la decisión de incobrable se registra sin la suspensión. | C1-RF-53, C1-RF-68 |
