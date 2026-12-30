# Especificación de Requerimientos de Software (SRS) v1.0 — Módulo Complementario de Inversiones y Liquidez (`INV`)

| Atributo | Valor |
|----------|-------|
| **Código de documento** | `SRS-INV-01` |
| **Versión** | `1.0` |
| **Fecha** | 2026-11-30 |
| **Issue asociada** | `FIN-06` |
| **Estado** | Aprobado para diseño de detalle (sujeto a las validaciones tributarias y confirmaciones acotadas del Apéndice D) |
| **Estándar de referencia** | Adaptado de IEEE Std 830 / ISO/IEC/IEEE 29148, con la misma estructura del [SRS del Núcleo](../../../general/02-srs/01-srs-nucleo-saas.md) |
| **Ámbito** | **Módulo extra activable** (`modulos/inversiones-y-liquidez`, tablas `inv_`). Especifica **solo** lo propio del módulo; todo lo transversal se hereda del núcleo |
| **Dependencias** | **Capa 1 (`NUC`)**: `K1`, `K2`, `K5`, `K7`, `K8`, `K9`. **No** depende de motores ni de paquetes de clúster |
| **Fuentes consolidadas** | [Análisis del módulo](../01-analisis-negocio/00-README.md), [pólizas reales y Excel del piloto](../../../clientes/cliente-piloto/03-configuracion-y-datos.md), [cierre de la ronda 2](../../../clientes/cliente-piloto/05-cuestionario-ronda2-cierre.md) y respuestas del 30/Nov/2026 |

---

## Tabla de contenido

- [1. Introducción](#1-introducción)
- [2. Descripción General](#2-descripción-general)
- [3. Requerimientos Específicos](#3-requerimientos-específicos)
  - [3.1 Interfaces Externas e Internas (Puntos de Extensión)](#31-interfaces-externas-e-internas-puntos-de-extensión)
  - [3.2 Requerimientos Funcionales por Subcontexto (`M1` a `M7`)](#32-requerimientos-funcionales-por-subcontexto-m1-a-m7)
  - [3.3 Requerimientos No Funcionales (`INV-RNF-01` a `INV-RNF-08`)](#33-requerimientos-no-funcionales-inv-rnf-01-a-inv-rnf-08)
  - [3.4 Restricciones de Diseño y Reglas Arquitectónicas](#34-restricciones-de-diseño-y-reglas-arquitectónicas)
  - [3.5 Atributos Lógicos de Datos y Cumplimiento de Privacidad](#35-atributos-lógicos-de-datos-y-cumplimiento-de-privacidad)
- [Apéndice A. Modelo de Dominio Conceptual, Decisiones, Reglas, Cálculos, Invariantes y Glosario](#apéndice-a-modelo-de-dominio-conceptual-decisiones-reglas-cálculos-invariantes-y-glosario)
- [Apéndice B. Matriz de Trazabilidad](#apéndice-b-matriz-de-trazabilidad)
- [Apéndice C. Escenarios de Validación y Criterios de Aceptación](#apéndice-c-escenarios-de-validación-y-criterios-de-aceptación)
- [Apéndice D. Resolución de Inconsistencias y Temas Pendientes Acotados](#apéndice-d-resolución-de-inconsistencias-y-temas-pendientes-acotados)

---

## 1. Introducción

### 1.1 Propósito

Este documento establece la especificación normativa **v1.0** de los requerimientos funcionales, no funcionales, cálculos,
interfaces con el núcleo, invariantes y restricciones del **Módulo Complementario de Inversiones y Liquidez (`INV`)**.

Está dirigido a:
- **Equipo de ingeniería**, como contrato de implementación de `modulos/inversiones-y-liquidez` y de sus pruebas automatizadas.
- **Equipo de QA**, como línea base para verificar los cálculos financieros (`INV-C1` a `INV-C6`) contra las pólizas reales del piloto.
- **Contador o asesor tributario**, que debe confirmar que el resumen anual le sirve para preparar la declaración (Apéndice D).

Este SRS **no repite** lo que ya especifica el [SRS del Núcleo](../../../general/02-srs/01-srs-nucleo-saas.md) (`SRS-NUC-01`):
autenticación, RBAC, aislamiento multi-tenant, auditoría, documentos, alertas, notificaciones, despliegue y RNF transversales.
Cuando un requerimiento de este módulo depende de uno del núcleo, lo **referencia**.

### 1.2 Alcance del módulo

El módulo permite al **Dueño** registrar y analizar **su propio dinero invertido** (no la caja operativa de sus negocios),
repartido en tres tipos de instrumento:

1. **Cuentas bancarias de ahorro** con tasa (TEA), actualizadas con un **saldo mensual**.
2. **Depósitos a plazo fijo** con TEA, apertura y vencimiento (convención de **360 días**) y **alerta de vencimiento**.
3. **Operaciones en la Bolsa de Valores de Lima (BVL)**: compras y ventas registradas **desde la póliza** de la SAB, con el
   desglose de comisión SAB, comisión BVL, contribución CAVALI, comisión SMV, fondo de liquidación, fondo de garantía e IGV.

Sobre ese registro, el módulo calcula el **rendimiento** de cada instrumento, un **ranking de rentabilidad** y la ganancia
**mensual y anual realizada**. Además arma un **resumen anual** de ventas, dividendos e intereses para la declaración, y
guarda los **impuestos que el Dueño pagó** (retenciones de CAVALI y pago anual a SUNAT) con un historial de 10 años. El
módulo **no calcula** el impuesto a la renta. Todo se presenta **por separado en soles y en dólares** (sin consolidar).

#### Objetivos del módulo (`OE-INV`)

| ID | Objetivo | Subcontextos |
|----|----------|--------------|
| `OE-INV-01` | Ver de un vistazo cuánto hay en cada instrumento y cuánto rinde (%) | `M2`, `M3`, `M4`, `M6` |
| `OE-INV-02` | Ordenar los instrumentos por rentabilidad para decidir dónde mover el dinero | `M6` |
| `OE-INV-03` | Alertar los vencimientos de plazos fijos | `M3` |
| `OE-INV-04` | Resumir las ganancias del año para la declaración y guardar los impuestos pagados durante 10 años | `M7` |
| `OE-INV-05` | Ofrecer una tasa de referencia a otros módulos *(futuro: el Clúster 1 ya no la consume, `C1-RN-49`)* | `M6` |

#### Cinco principios del módulo

1. **Solo lo realizado cuenta:** no se muestra ganancia "en papel" de acciones no vendidas (`INV-RN-34`).
2. **La póliza manda:** la persona copia de la póliza los costos variables y el sistema calcula los fijos, pero todo se puede corregir para que coincida con la póliza (`INV-RN-35`).
3. **Monedas separadas:** ninguna suma mezcla soles y dólares (`INV-RN-36`), ni siquiera el resumen anual (`INV-RN-48`). El módulo no usa tipo de cambio.
4. **Informa, no decide ni declara:** el módulo no recomienda inversiones, no calcula el impuesto a la renta y no presenta declaraciones ante SUNAT; registra lo que el Dueño pagó (`INV-RN-30`, `NUC-RN-26`).
5. **Registro manual y trazable:** no hay conexión con bancos ni brókers en las etapas 1–2; toda corrección queda auditada y nada se borra (`NUC-RN-01`).

### 1.3 Exclusiones explícitas

| Elemento | Destino | Justificación |
|----------|---------|---------------|
| Caja operativa de los negocios (cobros, egresos, cuentas de tesorería, P&L) | **Núcleo `K4`** | El módulo registra inversiones del dueño; **no** crea `Movimiento`s en `K4` (`INV-D-03`). |
| Importación automática desde bancos o brókers y cotizaciones en línea (`INV-RF-86`) | **Futuro (W)** | No suele haber APIs públicas; el registro es manual. |
| Valorización de la cartera abierta a precio de mercado | **Descartado** | El cliente no quiere ver ganancia no realizada (`INV-Q-23`, `INV-RN-34`). |
| Consumo de la tasa ponderada por el Clúster 1 (`C1-P-09`) | **Descartado en etapa 2** | C1 compara con una tasa media que ingresa el analista (`C1-RN-49`). Aquí solo se define el contrato (`INV-RF-69`). |
| Total consolidado en una sola moneda | **Descartado** | El cliente prefiere ver S/ y US$ por separado (`INV-Q-20`, 30/Nov/2026). |
| Registro de movimientos bancarios (depósitos y retiros) | **Descartado** | Solo se actualiza el saldo cada mes (`INV-Q-22`, 30/Nov/2026). |
| Cálculo o estimación del impuesto a la renta por venta de acciones | **Descartado** (29/Dic/2026) | Depende de la ley vigente, de las retenciones de CAVALI y del criterio del contador. El sistema solo resume los resultados y guarda lo pagado (`INV-RF-67`, `INV-RF-76`). |
| Declaración y pago del impuesto ante SUNAT | **Fuera de alcance** (`NUC-RN-26`) | Declara el Dueño o su contador. |
| Tarifario por SAB con cálculo automático de las comisiones variables (`INV-RF-75`) | **Futuro (W)** | Los costos variables se copian de la póliza; el tarifario solo valdría la pena para clientes con muchas operaciones. |
| Recomendaciones de inversión | **Fuera de alcance** | El sistema ordena e informa; decide el dueño. |
| Derivados, fondos mutuos, bonos, criptoactivos y bolsas extranjeras | **Fuera de alcance v1.0** | No los usa el piloto; se evaluarán si un cliente los pide. |

### 1.4 Definiciones, convenciones de origen y esquema de identificadores

**Marcas de origen:** se usan las mismas del núcleo (`[CONFIRMADO]`, `[CONFIRMADO — PPT cliente]`, `[EQUIPO]`, `[INFERIDO]`,
`[PROPUESTO]`), más `[INVESTIGADO]` para datos tomados de fuentes públicas (tarifarios de SAB, normas) que requieren validación.

**Prefijos normativos de este documento:**
- `INV-RF-XX`: requerimiento funcional (se conserva la numeración del análisis: `60`–`75` y `86`).
- `INV-RNF-XX`: requerimiento no funcional propio del módulo.
- `INV-RN-XX`: regla de negocio (se conserva la numeración del análisis: `17`, `30`–`39`, y nuevas desde `40`).
- `INV-C1` a `INV-C6`: cálculos normativos.
- `INV-I-XX`: invariante del módulo (no confundir con `NUC-I-XX`).
- `INV-D-XX`: decisión estructural del módulo.
- `INV-CU-XX`: caso de uso del módulo.
- `INV-EV-XX`: evento de dominio emitido por el módulo.
- `INV-S-XX`: escenario de validación.
- `INV-Q-XX`: pregunta abierta o decisión trazada.
- `M1`–`M7`: subcontextos internos del módulo.

**Convenciones numéricas:** importes con 2 decimales y redondeo `HALF_UP` por concepto (`NUC-RNF-10`); tasas en porcentaje
con hasta 5 decimales (por ejemplo, `0.04095 %`); fechas `DD/MM/YYYY` en pantalla.

### 1.5 Referencias

- [SRS del Núcleo SaaS Transversal (`SRS-NUC-01`)](../../../general/02-srs/01-srs-nucleo-saas.md)
- [01. Contexto y objetivos](../01-analisis-negocio/01-contexto-y-objetivos.md)
- [02. Dominio](../01-analisis-negocio/02-dominio.md)
- [03. Actores, roles y privilegios](../01-analisis-negocio/03-actores-roles-privilegios.md)
- [04. Procesos de negocio](../01-analisis-negocio/04-procesos-de-negocio.md)
- [05. Reglas de negocio y cálculos](../01-analisis-negocio/05-reglas-de-negocio-y-calculos.md)
- [06. Requerimientos preliminares](../01-analisis-negocio/06-requerimientos-preliminares.md)
- [07. Fases y alcance](../01-analisis-negocio/07-fases-y-alcance.md)
- [08. Preguntas abiertas](../01-analisis-negocio/08-preguntas-abiertas.md)
- [09. Glosario](../01-analisis-negocio/09-glosario.md)
- [Configuración y datos del piloto, §3.2.4 Póliza de la BVL](../../../clientes/cliente-piloto/03-configuracion-y-datos.md#324-póliza-de-la-bvl)
- [Reglas del Clúster 1 (`C1-RN-49`, comparación con tasa media)](../../../clusters/cluster-1-activos-alquileres-espacios/01-analisis-negocio/05-reglas-de-negocio-y-calculos.md)

---

## 2. Descripción General

### 2.1 Perspectiva del producto: ubicación en las 5 capas

El módulo es **código activable** que consume el núcleo por sus contratos públicos. No es un clúster (no vende nada a
clientes) ni un motor (no lo reutilizan los clústeres): es un complemento que **cualquier dueño** puede activar, sin importar
el rubro de sus negocios (`NUC-Q-01`).

```mermaid
flowchart TB
    L4["Capa 4 · Plantillas de vertical\n(ej. 1.1-inmobiliaria permite el módulo extra)"]
    L3["Capa 3 · Paquetes de clúster\n(c1-activos, ...)"]
    L2["Capa 2 · Motores\n(cobro-recurrente, ...)"]
    INV["MÓDULO EXTRA · Inversiones y Liquidez\nmodulos/inversiones-y-liquidez · tablas inv_"]
    L1["Capa 1 · NÚCLEO\nK1 Plataforma · K2 Identidad · K5 Documentos\nK7 Alertas · K8 Tablero · K9 Configuración y Auditoría"]

    L4 -->|"modulos_extra_permitidos"| INV
    L3 --> L1
    L2 --> L1
    INV -->|"E2, E5, E6, D1–D4"| L1
    INV -.-|"sin dependencia"| L3
    INV -.-|"sin dependencia"| L2
```

| Criterio | Núcleo (`K4 Finanzas`) | Este módulo (`INV`) |
|----------|------------------------|---------------------|
| Qué registra | La caja **operativa** de un negocio: cobros, pagos, egresos, cuentas de tesorería, P&L | El **portafolio personal** del dueño: cuentas de ahorro, plazos fijos, acciones |
| Fuente de verdad | `Movimiento` verificado | Saldos mensuales, depósitos y operaciones de póliza (`inv_`) |
| Entra al P&L de los negocios | Sí | **No** (`INV-D-03`) |
| Quién lo ve | Dueño (totales) y analista (montos individuales) | **Solo el Dueño** por defecto (`INV-RN-40`) |

### 2.2 Contexto del sistema (C4 Nivel 1 del módulo)

```mermaid
flowchart LR
    D["Dueño\nRegistra pólizas, saldos, depósitos e impuestos pagados\nConsulta ranking y resumen anual"]
    CONT["Contador\n(fuera del sistema)\nRecibe el resumen anual exportado"]
    PL["Planificador diario\n(núcleo K7)"]

    SYS["Módulo Inversiones y Liquidez\n(dentro del monolito modular)"]

    subgraph Fuentes["Fuentes externas sin integración (registro manual)"]
        SAB["SAB / bróker\nEmite pólizas PDF"]
        BANCO["Bancos y cajas\nEstados de cuenta y constancias de plazo fijo"]
        BVL["BVL\nPrecios de cierre y estados financieros de emisores"]
        TRIB["CAVALI y SUNAT\nConstancias de retención y de pago del impuesto"]
    end

    D --> SYS
    PL --> SYS
    SYS -->|"PDF / Excel"| CONT
    SAB -. "el dueño transcribe y adjunta" .-> D
    BANCO -. "el dueño transcribe" .-> D
    BVL -. "el dueño transcribe" .-> D
    TRIB -. "el dueño transcribe y adjunta" .-> D
```

### 2.3 Dónde vive el módulo: Organización y Negocio

El núcleo activa módulos **por negocio** (`NUC-D-01`), mientras que el análisis pedía activarlo "por organización"
(`INV-RF-68`). Se concilian así (`INV-D-02`):

- La activación crea (o reutiliza) un **`Negocio` dedicado de tipo "Inversiones"** dentro de la organización, con la plantilla
  mínima `inv-portafolio`. Ese negocio aparece como **una tarjeta más** en el Holding View (`NUC-RF-05`), tal como muestra el
  [diagrama de fronteras del núcleo](../../../general/02-srs/01-srs-nucleo-saas.md#23-las-dos-fronteras-organización-y-negocio).
- Por defecto hay **un solo** negocio de inversiones por organización. Si un dueño necesita separar portafolios (por ejemplo,
  persona natural y empresa), puede activar un segundo negocio de inversiones [PROPUESTO].
- Todas las tablas `inv_` llevan `organizacion_id` y `negocio_id` y quedan bajo RLS (`NUC-RNF-14`).
- El negocio de inversiones **no** emite obligaciones ni pagos y **no** bloquea el cierre mensual de otros negocios (`NUC-D-12`).

### 2.4 Los 7 subcontextos del módulo (`M1` a `M7`)

| Código | Subcontexto | Etapa | Conceptos principales |
|:------:|-------------|:-----:|------------------------|
| **`M1`** | Activación y configuración | E2 | Activación, `ParametroInv` (en `K9`), moneda por registro |
| **`M2`** | Cuentas de ahorro | E2 | `EntidadFinanciera`, `CuentaAhorro`, `SaldoMensual` |
| **`M3`** | Depósitos a plazo fijo | E2 | `DepositoPlazo` (con renovaciones) |
| **`M4`** | Bolsa (BVL) | E2 | `SAB`, `Valor`, `OperacionBursatil`, `CostoOperacion`, `Posicion`, `PrecioCierre` |
| **`M5`** | Rentas e información de emisores | E2 | `Dividendo`, `EbitdaTrimestral` |
| **`M6`** | Cartera y análisis | E2 | Resumen por moneda, ranking, resultados mensuales y anuales, tasa publicada |
| **`M7`** | Resumen anual e impuestos pagados | E2 | Resumen anual por moneda, `ImpuestoPagado`, historial de 10 años |

#### Dependencias entre subcontextos (acíclicas)

```mermaid
flowchart TB
    M1["M1 Activación y configuración"]
    M2["M2 Cuentas de ahorro"]
    M3["M3 Depósitos a plazo"]
    M4["M4 Bolsa (BVL)"]
    M5["M5 Rentas y emisores"]
    M6["M6 Cartera y análisis"]
    M7["M7 Resumen anual e impuestos"]

    M2 --> M1
    M3 --> M1
    M4 --> M1
    M5 --> M4
    M6 --> M2
    M6 --> M3
    M6 --> M4
    M6 --> M5
    M7 --> M4
    M7 --> M5
```

*Regla:* `M6` y `M7` solo **leen** los registros de `M2`–`M5`; nunca los modifican. Los resultados de `M6` y el resumen
anual de `M7` se recalculan desde los registros (no se guardan totales editables). Lo único que `M7` registra son los
impuestos pagados, que ingresa el Dueño.

### 2.5 Actores, roles y matriz de privilegios

| Actor | Responsabilidad en el módulo |
|-------|------------------------------|
| **Dueño** | Usuario principal: registra cuentas, saldos, depósitos, pólizas, dividendos, EBITDA, precios e impuestos pagados; consulta resumen, ranking, resumen anual e historial; configura parámetros. |
| **Analista / Operador** | **Sin acceso por defecto** (`INV-RN-40`). Si el dueño le delega la digitación, solo puede **registrar** pólizas y saldos, nunca ver totales, rendimientos ni ranking (`NUC-RN-12`, `NUC-RN-30`) [PROPUESTO → `INV-Q-49`]. |
| **Soporte humano** | Solo lectura con `AccesoSoporte` vigente (`NUC-I-13`); no registra ni corrige operaciones. |
| **Planificador diario** | Ejecuta la revisión de vencimientos de plazos fijos (`E6`). |
| **Contador** | Externo; recibe el resumen anual exportado. No inicia sesión en las etapas 1–2. |

#### Permisos declarados por el módulo (`D2`)

Leyenda: `SI` permitido · `NO` prohibido · `CONF` configurable por el Dueño · `AUT` solo lectura con `AccesoSoporte`.

| Permiso | Dueño | Analista | Soporte |
|---------|:-----:|:--------:|:-------:|
| `inv.registrar_instrumentos` (cuentas, saldos, depósitos) | `SI` | `CONF` (`NO` por defecto) | `NO` |
| `inv.registrar_operaciones` (pólizas, dividendos, EBITDA, precios) | `SI` | `CONF` (`NO` por defecto) | `NO` |
| `inv.anular_registros` | `SI` | `NO` | `NO` |
| `inv.registrar_impuestos` (retenciones y pagos a SUNAT) | `SI` | `NO` | `NO` |
| `inv.ver_cartera` (totales, rendimientos, ranking, resultados) | `SI` | **`NO` (invariante, `INV-I-08`)** | `AUT` |
| `inv.ver_resumen_anual` (resumen anual e historial de impuestos) | `SI` | **`NO`** | `AUT` |

> Un analista con `inv.registrar_operaciones` ve los campos de la póliza que está digitando (son montos individuales), pero
> la API **no** le devuelve la ganancia de la operación, el costo promedio de la posición ni ningún rendimiento.

### 2.6 Modelo de despliegue y componentes

El módulo **hereda** el despliegue del núcleo ([SRS-NUC-01 §2.6](../../../general/02-srs/01-srs-nucleo-saas.md#26-modelo-de-despliegue-y-operación-ronda-2)):
mismo backend, misma base PostgreSQL con RLS y mismo planificador, en servidores operados por el equipo. No agrega servicios
externos. Organización interna:

```mermaid
flowchart TB
    UI["UI del módulo (dentro de la interfaz web única)"]
    API["API inv/* (sesión + permisos D2 en servidor)"]
    REG["Registro\nM2 cuentas · M3 depósitos · M4 pólizas · M5 rentas"]
    CALC["Calculadora financiera pura\nINV-C1..C6 (sin acceso a BD)"]
    ANA["Análisis y reportes\nM6 cartera · M7 resumen anual e impuestos"]
    NUC["Núcleo: K5 Documentos · K7 Alertas · K8 Tablero · K9 Parámetros y Auditoría"]
    PG["PostgreSQL + RLS (tablas inv_)"]

    UI --> API
    API --> REG
    API --> ANA
    REG --> CALC
    ANA --> CALC
    REG --> NUC
    ANA --> NUC
    REG --> PG
    ANA --> PG
```

*La calculadora (`INV-C1` a `INV-C6`) es una librería de funciones puras con entradas y salidas decimales, para poder
probarla al céntimo con las pólizas reales (`INV-RNF-08`).*

### 2.7 Restricciones, suposiciones y plan incremental

**Restricciones:**
- Se construye en la **etapa 2**, después de los incrementos 1–3 del núcleo (`K1`, `K2`, `K5`, `K7`, `K9`). La tarjeta del tablero necesita `K8` (incremento 5 del núcleo).
- Registro 100 % manual; no hay presupuesto para fuentes de precios ni APIs de brókers.

**Suposiciones:**
- El piloto opera en la BVL con una sola SAB, en soles; tiene cuentas y depósitos en soles y en dólares.
- Las tasas fijas (SMV, fondo de garantía, IGV) son las de las pólizas reales del piloto (Apéndice A.4, `INV-C3`); las comisiones variables las copia la persona de cada póliza.
- El módulo no calcula impuestos: el resumen anual (`INV-C6`) solo ordena los resultados para la declaración, y el Dueño registra lo que pagó. Las ventas en dólares se informan en dólares; la conversión a soles la hace el contador (`INV-Q-43`).

**Plan de 3 incrementos del módulo:**
1. **Incremento INV-1 (registro):** `M1`, `M2`, `M3`, `M4` (pólizas con costos variables ingresados y fijos calculados), adjunto de póliza en `K5`, alerta de vencimiento de plazo fijo.
2. **Incremento INV-2 (cálculo y análisis):** posiciones a costo promedio, `M5`, `M6` (resumen, ranking, resultados), alerta de ±5 % con precio manual, tarjeta `E2`.
3. **Incremento INV-3 (resumen anual):** `M7`: resumen anual exportable, registro de impuestos pagados e historial de 10 años.

---

## 3. Requerimientos Específicos

### 3.1 Interfaces Externas e Internas (Puntos de Extensión)

#### 3.1.1 Interfaces de usuario

Se heredan las reglas de idioma, formato y diseño responsivo del núcleo (`NUC-RNF-06`, `NUC-RNF-07`). Además:
- **Formulario de póliza:** sigue **el mismo orden que la póliza** de la SAB. Arriba, los datos de la operación (tipo,
  fecha de operación, fecha de liquidación, modalidad, mercado, cantidad, valor, precio unitario e importe). Abajo, los
  conceptos: la persona **escribe** los variables (comisión SAB, comisión BVL, contribución CAVALI, fondo de liquidación) y
  el sistema **calcula** los fijos (comisión SMV, fondo de garantía, IGV), mostrando el % aplicado y dejando corregirlos.
  Al final se compara el importe neto calculado con el de la póliza (`INV-RF-63`).
- **Moneda siempre visible:** todo importe se muestra con su símbolo (`S/` o `US$`); las tablas de resumen y ranking tienen
  **una sección por moneda** (`INV-RN-36`).
- **Rendimiento anual con sus días:** todo % anualizado se muestra junto a los días de la operación (por ejemplo, `27.46 % anual · 90 días`).
- **Sin ganancia en papel:** las posiciones abiertas muestran cantidad y costo, nunca valor de mercado ni ganancia estimada (`INV-RN-34`).

#### 3.1.2 Interfaces de hardware

No se requiere hardware propio. Basta un navegador; la cámara del celular sirve para fotografiar la póliza y adjuntarla.

#### 3.1.3 Interfaces de software externo

| Sistema externo | Uso | Etapa | Requerimiento |
|-----------------|-----|:-----:|---------------|
| Bancos, cajas y SAB | **Ninguna integración.** El dueño transcribe los datos y adjunta el PDF o la foto. | E2 | `INV-RF-60`, `61`, `63` |
| Fuentes de precios de bolsa | **Ninguna integración.** El dueño ingresa el precio de cierre a mano. | E2 | `INV-RF-72` |
| Importación automática de bancos/brókers y precios en línea | Adaptador futuro | Futuro | `INV-RF-86` |

#### 3.1.4 Interfaces de comunicaciones

Se heredan del núcleo (HTTPS, sesiones seguras, resolución de `organizacion_id` y `negocio_id` en el middleware). El módulo
no abre comunicaciones propias.

#### 3.1.5 Interfaces internas: contratos con el núcleo, declaraciones y eventos

##### Puntos de extensión implementados (`E1`–`E7`)

| Punto | ¿Lo usa? | Qué entrega el módulo | Qué hace el núcleo |
|:-----:|:--------:|-----------------------|--------------------|
| `E1` Generador de obligaciones | **No** | — | El módulo no crea obligaciones ni pagos (`INV-D-03`). |
| `E2` Indicador del tablero | **Sí** | `inv.indicador_cartera(negocio_id, periodo)` → por cada moneda: rendimiento ponderado anual de renta fija y rendimiento anual realizado de bolsa (`INV-C5`) | Muestra la tarjeta del negocio de inversiones en el Holding View, solo al Dueño (`NUC-RF-05`). |
| `E3` Condiciones de cierre | **No** | Lista vacía | El negocio de inversiones cierra su período sin condiciones propias. |
| `E4` Política de verificación | **No aplica** | — | No hay pagos que verificar. |
| `E5` Suscripción a eventos | **Sí** | Escucha `modulo.activado` (`NUC-EV-02`) | Al activarse, el módulo carga sus parámetros por defecto en `K9` y sus reglas de alerta en `K7`. |
| `E6` Tareas programadas | **Sí** | `inv.revisar_vencimientos` (diario) | El planificador lo ejecuta por cada negocio de inversiones activo; emite `INV-EV-01` / `INV-EV-02`. |
| `E7` Criterios de calificación | **No aplica** | — | El módulo no tiene contrapartes que calificar. |

##### Declaraciones estáticas (`D1` a `D4`)

- **`D1` Tipos de registro:** `inv.entidad`, `inv.cuenta`, `inv.saldo_mensual`, `inv.deposito_plazo`, `inv.sab`, `inv.valor`, `inv.operacion`, `inv.dividendo`, `inv.ebitda`, `inv.precio_cierre`, `inv.impuesto_pagado`. Permiten adjuntar documentos (`K5`) y anclar alertas (`K7`) y auditoría (`K9`).
- **`D2` Permisos:** los de la tabla de §2.5, todos asignados al cargo `Dueño` en la plantilla `inv-portafolio`.
- **`D3` Menús y vocabulario:** menú "Inversiones" con Resumen, Cuentas, Plazos fijos, Bolsa, Rentas y Resumen anual e impuestos; término único **"Dividendos"** en la UI (el cliente dice "utilidades"; se muestra como ayuda contextual) [PROPUESTO].
- **`D4` Datos sensibles:** número de cuenta bancaria, número de cuenta CAVALI y código de cliente de la SAB se cifran en reposo y solo se muestran enmascarados (`NUC-RNF-21`). Las pólizas adjuntas son documentos de acceso restringido a `inv.registrar_operaciones`, y las constancias de impuestos a `inv.registrar_impuestos`.

##### Eventos emitidos por el módulo (`INV-EV-01` a `INV-EV-06`)

Con el mismo sobre estándar que los eventos del núcleo, siempre después del `COMMIT`:

| ID | Evento | Momento de emisión | Consumidor |
|----|--------|--------------------|-----------|
| `INV-EV-01` | `inv.plazo_fijo.por_vencer` | Faltan `inv.dias_alerta_plazo_fijo` días para el vencimiento de un depósito `Vigente` | `K7` → alerta al Dueño |
| `INV-EV-02` | `inv.plazo_fijo.vencido` | Llega la fecha de vencimiento sin que el depósito se haya renovado o liquidado | `K7` → alerta al Dueño |
| `INV-EV-03` | `inv.operacion.registrada` | Se guarda una compra o venta | Recalcula la posición (`M4`) |
| `INV-EV-04` | `inv.operacion.anulada` | Se anula una compra o venta | Recalcula la posición (`M4`) |
| `INV-EV-05` | `inv.precio.variacion_umbral` | Un precio de cierre ingresado varía ±`inv.umbral_variacion_precio` respecto al precio de referencia | `K7` → alerta al Dueño (correo y bandeja; SMS en etapa 3) |
| `INV-EV-06` | `inv.tasa_ponderada.actualizada` | Cambia la tasa ponderada de alguna moneda | **Futuro** (`INV-RF-69`); sin consumidores en etapa 2 |

##### Declaración normativa del módulo

```yaml
# Módulo extra: declara capacidades técnicas en código
modulo: inversiones-y-liquidez
tipo: modulo_extra
version: 1.0.0
requiere_nucleo: ">=1.0.0"
dependencias_motores: []
declaraciones_d1_tipos: ["inv.entidad", "inv.cuenta", "inv.saldo_mensual", "inv.deposito_plazo", "inv.sab",
                         "inv.valor", "inv.operacion", "inv.dividendo", "inv.ebitda", "inv.precio_cierre",
                         "inv.impuesto_pagado"]
extensiones_e1_generadores: []
extension_e2_tablero: "inv.indicador_cartera"
extension_e3_cierre: []
extension_e5_eventos: ["modulo.activado"]
extension_e6_trabajos: [{ codigo: "inv.revisar_vencimientos", frecuencia: "diaria" }]
datos_sensibles_d4: ["inv.cuenta.numero", "inv.sab.codigo_cliente", "inv.sab.cuenta_cavali"]
```

```yaml
# Plantilla mínima del negocio de inversiones
plantilla: "inv-portafolio"
version: "1.0.0"
modulos: ["inversiones-y-liquidez"]
vocabulario:
  negocio: "Inversiones"
cargos_por_defecto:
  Dueño: ["*"]
  Analista: []            # sin acceso por defecto (INV-RN-40)
parametros_por_defecto:   # se guardan en K9 con vigente_desde (NUC-RF-11)
  inv.igv_tasa: 0.18                       # costos fijos de la póliza (INV-C3)
  inv.smv_tasa: 0.000135
  inv.fondo_garantia_tasa: 0.000075
  inv.base_dias_plazo_fijo: 360
  inv.base_dias_anualizacion: 365
  inv.dias_alerta_plazo_fijo: 7            # [PROPUESTO]
  inv.umbral_variacion_precio: 0.05        # [CONFIRMADO — PPT]
reglas_alerta_por_defecto:
  - { evento: "inv.plazo_fijo.por_vencer", canales: ["app", "correo"], destinatario: "Dueño" }
  - { evento: "inv.plazo_fijo.vencido", canales: ["app", "correo"], destinatario: "Dueño" }
  - { evento: "inv.precio.variacion_umbral", canales: ["app", "correo"], destinatario: "Dueño" }
```

**Prohibiciones arquitectónicas** (además de las del núcleo):
1. El módulo **no** escribe en tablas `nuc_*` salvo por los servicios públicos de `K5`, `K7` y `K9`; en particular, no crea `Movimiento`s.
2. Ningún clúster ni motor lee tablas `inv_*`. La única salida hacia otros módulos es la consulta publicada de `INV-RF-69` (futuro).
3. Los cálculos `INV-C1` a `INV-C6` no leen parámetros "en duro": los reciben de `K9` según la fecha de la operación.

---

### 3.2 Requerimientos Funcionales por Subcontexto (`M1` a `M7`)

#### 3.2.1 `M1` — Activación y configuración

**Responsabilidad:** activar el módulo en la organización, cargar parámetros y garantizar la regla de monedas.

##### Casos de uso de `M1`

- **`INV-CU-01`: Activar el módulo de inversiones**
  - *Actor principal:* Administrador de plataforma (a pedido del Dueño).
  - *Precondición:* La organización está activa y su suscripción incluye el módulo.
  - *Flujo principal:* (1) Se crea el negocio "Inversiones" con la plantilla `inv-portafolio` (`NUC-CU-02`). (2) El núcleo activa el módulo y emite `modulo.activado`. (3) El módulo carga sus parámetros por defecto en `K9` y sus reglas de alerta en `K7`. (4) La tarjeta aparece en el Holding View del Dueño.
  - *Postcondición:* Negocio de inversiones `Activo`, sin registros.

##### Requerimientos funcionales de `M1`

```text
ID:            INV-RF-68
Nombre:        Activación del módulo por organización con tarjeta propia en el tablero
Subcontexto:   M1 Activación y configuración
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] NUC-Q-01; [EQUIPO] INV-D-02
Descripción:   El sistema debe permitir activar el módulo en una organización creando un negocio
               dedicado "Inversiones" (plantilla inv-portafolio), cargar los parámetros por defecto
               en K9 con su vigencia y mostrar una tarjeta del negocio en el Holding View (E2).
Reglas:        INV-RN-40, NUC-RN-24
Invariantes:   NUC-I-01, INV-I-08
Casos de uso:  INV-CU-01
Criterio de aceptación:
  Dada una organización con un negocio inmobiliario activo,
  cuando se activa el módulo de inversiones,
  entonces existe un segundo negocio "Inversiones" con los 7 parámetros por defecto en K9,
  el Dueño ve su tarjeta en el Holding View y el Analista no ve el menú "Inversiones".
```

```text
ID:            INV-RF-74
Nombre:        Moneda obligatoria por registro y presentación separada por moneda
Subcontexto:   M1 Activación y configuración (regla transversal del módulo)
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO — P14, INV-Q-20 (30/Nov/2026)]
Descripción:   Toda cuenta, depósito, operación y dividendo debe guardar su moneda (PEN o USD).
               Ningún total, promedio ponderado ni ranking suma montos de distinta moneda: se
               presentan en secciones separadas. El módulo no pide ni guarda tipo de cambio: las
               operaciones en USD se quedan en USD, también en el resumen anual (INV-RN-48).
Reglas:        INV-RN-33, INV-RN-36, INV-RN-48
Invariantes:   INV-I-03
Casos de uso:  INV-CU-02, INV-CU-03, INV-CU-05, INV-CU-10
Criterio de aceptación:
  Dado un portafolio con S/ 150,000.00 en renta fija y US$ 20,000.00 en un plazo fijo,
  cuando el Dueño abre el resumen,
  entonces ve una sección "Soles" con S/ 150,000.00 y otra "Dólares" con US$ 20,000.00,
  y en ninguna parte aparece una suma de ambas.
```

---

#### 3.2.2 `M2` — Cuentas de ahorro

**Responsabilidad:** registrar cuentas de ahorro con rendimiento y su saldo de cada mes.

##### Caso de uso de `M2`

- **`INV-CU-02`: Registrar una cuenta y actualizar su saldo mensual**
  - *Actor principal:* Dueño (o Analista delegado sin ver totales).
  - *Flujo principal:* (1) Registra la entidad (banco o caja), tipo de cuenta, moneda, número (enmascarado, `D4`) y TEA vigente. (2) Cada mes ingresa el **saldo** a una fecha de corte. (3) Si la TEA cambia, registra la nueva TEA con fecha de vigencia (no se sobrescribe).
  - *Excepción:* Si ya existe un saldo para ese mes, el sistema pide confirmar que lo **reemplaza**; guarda el anterior en auditoría.

##### Requerimientos funcionales de `M2`

```text
ID:            INV-RF-60
Nombre:        Registro de cuentas de ahorro con saldo mensual y TEA con vigencia
Subcontexto:   M2 Cuentas de ahorro
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] P14, INV-Q-22 (30/Nov/2026)
Descripción:   Registrar cuentas de ahorro (entidad, tipo, moneda, número enmascarado, TEA) y
               actualizar su saldo una vez al mes, sin registrar depósitos ni retiros. La TEA se
               guarda con vigente_desde. El sistema muestra para cada cuenta el último saldo, la TEA
               vigente y el interés anual estimado (INV-C1), y conserva el historial de saldos.
Reglas:        INV-RN-33, INV-RN-37, NUC-RN-01
Cálculos:      INV-C1
Invariantes:   INV-I-03, INV-I-06
Casos de uso:  INV-CU-02
Criterio de aceptación:
  Dada una cuenta en soles con TEA 5 % y saldos de S/ 48,000.00 (octubre) y S/ 50,000.00 (noviembre),
  cuando el Dueño abre la cuenta,
  entonces ve el saldo de noviembre S/ 50,000.00, la TEA 5.00 % y un interés anual estimado de S/ 2,500.00,
  y el historial conserva ambos saldos.
```

---

#### 3.2.3 `M3` — Depósitos a plazo fijo

**Responsabilidad:** registrar depósitos, calcular su interés con la convención de 360 días y avisar su vencimiento.

##### Caso de uso de `M3`

- **`INV-CU-03`: Registrar, renovar o liquidar un plazo fijo**
  - *Actor principal:* Dueño.
  - *Flujo principal:* (1) Registra entidad, moneda, monto, TEA, fecha de apertura y fecha de vencimiento; puede adjuntar la constancia (`K5`). (2) El sistema calcula los días y el interés esperado (`INV-C2`). (3) Al vencer, el Dueño elige **liquidar** (ingresa el interés realmente pagado, que por defecto es el esperado) o **renovar** (se crea un nuevo depósito enlazado, con monto y tasa nuevos).
  - *Flujo alterno:* **Cancelación anticipada:** el Dueño registra la fecha y el interés efectivamente pagado (puede ser menor por penalidad).

##### Ciclo de vida de `DepositoPlazo`

```mermaid
stateDiagram-v2
    [*] --> Vigente: "INV-CU-03 registro"
    Vigente --> PorVencer: "Faltan N días (INV-EV-01)"
    PorVencer --> Vencido: "Llega la fecha sin acción (INV-EV-02)"
    Vigente --> Cancelado: "Retiro anticipado"
    PorVencer --> Liquidado: "Dueño liquida"
    Vencido --> Liquidado: "Dueño liquida"
    PorVencer --> Renovado: "Dueño renueva → nace depósito nuevo"
    Vencido --> Renovado: "Dueño renueva → nace depósito nuevo"
    Liquidado --> [*]
    Renovado --> [*]
    Cancelado --> [*]
```

| Estado | Significado |
|--------|-------------|
| `Vigente` | Cuenta para el resumen y el rendimiento ponderado. |
| `PorVencer` | Igual que `Vigente`, con alerta activa. |
| `Vencido` | El dinero ya está disponible pero el Dueño no registró qué hizo; la alerta sigue activa. |
| `Liquidado` / `Cancelado` | Cerrado: su interés realizado entra en los resultados del mes de cierre (`INV-RF-70`). |
| `Renovado` | Cerrado y enlazado con el depósito nuevo (`INV-I-07`). |

##### Requerimientos funcionales de `M3`

```text
ID:            INV-RF-61
Nombre:        Registro de depósitos a plazo fijo con interés esperado (base 360)
Subcontexto:   M3 Depósitos a plazo fijo
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] reunión 1; [INFERIDO] convención de 360 días de la banca peruana
Descripción:   Registrar depósitos (entidad, moneda, monto, TEA, apertura, vencimiento), calcular
               los días y el interés esperado con INV-C2, y gestionar su ciclo de vida (liquidar,
               renovar o cancelar), guardando el interés realmente pagado al cerrar.
Reglas:        INV-RN-33, INV-RN-41
Cálculos:      INV-C2
Invariantes:   INV-I-03, INV-I-07
Casos de uso:  INV-CU-03
Criterio de aceptación:
  Dado un depósito de S/ 100,000.00 al 7 % TEA abierto el 01/06/2026 con vencimiento el 28/11/2026 (180 días),
  cuando se registra,
  entonces el sistema muestra 180 días y un interés esperado de S/ 3,440.80.
```

```text
ID:            INV-RF-62
Nombre:        Alerta de vencimiento de plazo fijo
Subcontexto:   M3 Depósitos a plazo fijo
Prioridad:     S          Etapa: 2
Origen:        [INFERIDO] reunión 1; OE-INV-03
Descripción:   El trabajo diario inv.revisar_vencimientos (E6) debe emitir INV-EV-01 cuando falten
               inv.dias_alerta_plazo_fijo días (7 por defecto) para el vencimiento, e INV-EV-02 el
               día del vencimiento si el depósito no se liquidó ni renovó. K7 notifica al Dueño por
               bandeja y correo. La ejecución es idempotente.
Reglas:        INV-RN-41, NUC-RN-25
Invariantes:   NUC-RNF-09 (idempotencia)
Casos de uso:  INV-CU-03
Criterio de aceptación:
  Dado un depósito vigente que vence el 10/12/2026 y el parámetro de 7 días,
  cuando el planificador corre tres veces el 03/12/2026,
  entonces se genera exactamente una alerta "por vencer" para el Dueño, y ninguna para el Analista.
```

---

#### 3.2.4 `M4` — Bolsa (BVL)

**Responsabilidad:** registrar compras y ventas desde la póliza, calcular los costos fijos, calcular la posición a costo
promedio y emitir la alerta de variación de precio.

##### Casos de uso de `M4`

- ~~**`INV-CU-04`: Configurar el tarifario de una SAB**~~ → **Pasa a futuro** con `INV-RF-75` (29/Dic/2026): los costos variables se copian de la póliza.
- **`INV-CU-05`: Registrar una compra o venta desde la póliza**
  - *Actor principal:* Dueño (o Analista delegado).
  - *Flujo principal:* (1) Copia los datos de la operación: tipo (compra o venta), SAB, fecha de operación, fecha de liquidación, modalidad (por ejemplo, "Rueda simple"), mercado (BVL), valor (nemónico), cantidad y precio unitario; el sistema calcula el importe (cantidad × precio) para compararlo con el de la póliza. (2) **Escribe** los costos variables que figuran en la póliza: comisión SAB, comisión BVL, contribución CAVALI y fondo de liquidación. (3) El sistema **calcula** los costos fijos con los parámetros vigentes en la fecha de operación: comisión SMV, fondo de garantía e IGV (`INV-C3`). (4) El usuario los compara con la póliza y **corrige** los que difieran. (5) Copia el importe neto de la póliza; si no coincide con el calculado, el sistema no deja guardar. (6) Adjunta la póliza (`K5`). (7) Guarda; se emite `INV-EV-03` y se recalcula la posición.
  - *Excepción:* Una venta de más acciones de las que hay en cartera se rechaza (`INV-I-01`).
- **`INV-CU-06`: Anular una operación**
  - *Actor principal:* Dueño.
  - *Flujo principal:* Indica el motivo; la operación pasa a `Anulada` (no se borra), se emite `INV-EV-04`, se recalcula la posición y queda en auditoría. Para corregir, se anula y se registra de nuevo.
  - *Restricción:* No se puede anular una compra si las ventas posteriores dejarían la posición negativa; primero se anulan esas ventas.
- **`INV-CU-08`: Registrar un precio de cierre y recibir la alerta de ±5 %**
  - *Actor principal:* Dueño.
  - *Flujo principal:* Ingresa el precio de cierre de un valor en cartera a una fecha. Si la variación frente al precio de referencia supera el umbral, se emite `INV-EV-05`. El precio **no** se usa para valorizar la cartera.

##### Diagrama de secuencia: registro de una operación desde la póliza

```mermaid
sequenceDiagram
    actor D as Dueño
    participant UI as UI inv
    participant API as API inv
    participant CALC as Calculadora INV-C3
    participant K9 as K9 Parámetros
    participant K5 as K5 Documentos
    participant BD as inv_ (PostgreSQL)

    D->>UI: Datos de la operación (tipo, fechas, modalidad, valor, cantidad, precio)
    D->>UI: Costos variables de la póliza (SAB, BVL, CAVALI, fondo de liquidación)
    UI->>API: Calcular costos fijos
    API->>K9: Tasas SMV, fondo de garantía e IGV vigentes en la fecha
    API->>CALC: Importe + costos variables + tasas fijas
    CALC-->>UI: SMV, fondo de garantía, subtotal, IGV e importe neto
    D->>UI: Corrige los fijos que difieran e ingresa el importe neto de la póliza
    UI->>API: Guardar operación + póliza adjunta
    API->>CALC: Validar aritmética (INV-I-02) y posición (INV-I-01)
    API->>K5: Guardar PDF de la póliza (RefRegistro inv.operacion)
    API->>BD: Insertar operación, costos y tasas fijas usadas
    API-->>D: Operación registrada (INV-EV-03 post-commit)
```

##### Ciclo de vida de `OperacionBursatil`

| Estado | Transición | Efecto |
|--------|-----------|--------|
| `Registrada` | Al guardar | Cuenta para la posición, los resultados y el resumen anual. |
| `Anulada` | `INV-CU-06`, con motivo | Deja de contar; se conserva con su motivo y en auditoría (`NUC-RN-01`). |

##### Requerimientos funcionales de `M4`

```text
ID:            INV-RF-63
Nombre:        Registro de compras y ventas con los costos de la póliza
Subcontexto:   M4 Bolsa
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] reunión 1, pólizas reales (30/Nov y 29/Dic/2026), INV-Q-27;
               [EQUIPO] variables ingresados y fijos calculados (29/Dic/2026)
Descripción:   Registrar operaciones con los datos de la póliza: tipo, SAB, fecha de operación,
               fecha de liquidación, modalidad (p. ej. "Rueda simple"), mercado, moneda, valor,
               cantidad, precio unitario e importe. La persona escribe los costos variables
               (comisión SAB, comisión BVL, contribución CAVALI, fondo de liquidación) y el sistema
               calcula los fijos (comisión SMV, fondo de garantía e IGV) con los parámetros de K9
               vigentes en la fecha de operación; todos se pueden corregir. Se guarda el monto
               final de cada concepto y, en los fijos, también el calculado y la tasa usada. El
               importe neto debe coincidir con el de la póliza. La póliza se adjunta en K5.
Reglas:        INV-RN-35, INV-RN-38, INV-RN-39, INV-RN-42
Cálculos:      INV-C3
Invariantes:   INV-I-01, INV-I-02, INV-I-05
Casos de uso:  INV-CU-05, INV-CU-06
Criterio de aceptación:
  Dada la póliza real de venta del 09/01/2026 (4,000 acciones a 2.7800 = S/ 11,120.00),
  cuando el Dueño escribe SAB 47.82, BVL 2.34, CAVALI 5.00 y fondo de liquidación 0.00,
  entonces el sistema calcula SMV 1.50, fondo de garantía 0.83 e IGV 10.08, y el importe neto
  S/ 11,052.43 coincide con la póliza sin correcciones.
```

```text
ID:            INV-RF-73
Nombre:        Precio de bolsa y costo real por operación y por acción
Subcontexto:   M4 Bolsa
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO — PPT cliente]; INV-Q-41 (BV = Bolsa de Valores)
Descripción:   Mostrar en cada operación el precio de bolsa ("BV") y el precio real por acción
               (importe neto / cantidad), y en cada posición abierta la cantidad, el costo real
               total y el costo real promedio por acción (INV-C4 §posición), sin valor de mercado.
Reglas:        INV-RN-34, INV-RN-43
Cálculos:      INV-C3, INV-C4
Invariantes:   INV-I-04
Casos de uso:  INV-CU-05, INV-CU-10
Criterio de aceptación:
  Dada una compra de 1,000 acciones a 3.74 con importe neto S/ 3,766.64,
  cuando el Dueño abre la operación,
  entonces ve "Precio BV 3.7400 · Precio real 3.7666", y en la posición "1,000 acciones · costo S/ 3,766.64"
  sin ningún campo de valor de mercado ni ganancia estimada.
```

```text
ID:            INV-RF-72
Nombre:        Alerta de variación de precio de ±5 % con precio de cierre manual
Subcontexto:   M4 Bolsa
Prioridad:     S          Etapa: 2 (precio manual; SMS en etapa 3)
Origen:        [CONFIRMADO — PPT cliente]; defaults INV-Q-40 e INV-Q-44 (ronda 2)
Descripción:   Permitir ingresar el precio de cierre de un valor en cartera y, al guardarlo,
               comparar con el precio de referencia (por defecto, el precio de cierre anterior
               registrado; si no hay, el precio de bolsa promedio de compra). Si la variación
               absoluta es >= inv.umbral_variacion_precio, emitir INV-EV-05. La alerta solo informa
               el % de variación del precio; no muestra ganancia estimada.
Reglas:        INV-RN-34, INV-RN-44
Invariantes:   INV-I-04
Casos de uso:  INV-CU-08
Criterio de aceptación:
  Dado un valor en cartera con último cierre registrado 4.00 y umbral 5 %,
  cuando el Dueño registra un cierre de 3.78 (−5.50 %),
  entonces recibe una alerta "El precio de XXXX bajó 5.50 % (4.00 → 3.78)" por bandeja y correo;
  un cierre de 3.85 (−3.75 %) no genera alerta.
```

---

#### 3.2.5 `M5` — Rentas e información de emisores

**Responsabilidad:** registrar dividendos cobrados y el EBITDA trimestral de las empresas en las que invierte el Dueño.

##### Casos de uso de `M5`

- **`INV-CU-07`: Registrar un dividendo** — el Dueño elige el valor, la fecha de pago, la moneda, el monto bruto, la retención (si la hubo) y el monto neto cobrado; puede adjuntar la constancia.
- **`INV-CU-09`: Registrar el EBITDA trimestral de un emisor** — el Dueño elige el valor (emisor), año y trimestre, monto, moneda y fuente (por ejemplo, estados financieros publicados en la BVL).

##### Requerimientos funcionales de `M5`

```text
ID:            INV-RF-64
Nombre:        Registro de dividendos cobrados
Subcontexto:   M5 Rentas e información de emisores
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO] P13 (las "utilidades" suman al rendimiento)
Descripción:   Registrar dividendos por valor (fecha de pago, moneda, bruto, retención, neto).
               El monto NETO cobrado se suma a la ganancia de la acción según INV-C4 y a los
               resultados del mes (INV-RF-70); bruto, retención y neto se informan en el resumen anual.
Reglas:        INV-RN-32, INV-RN-33
Cálculos:      INV-C4
Invariantes:   INV-I-03
Casos de uso:  INV-CU-07
Criterio de aceptación:
  Dado un valor con 2,000 acciones en cartera,
  cuando el Dueño registra un dividendo neto de S/ 200.00,
  entonces el dividendo queda pendiente de atribución en la posición y aparece en los resultados del mes de pago.
```

```text
ID:            INV-RF-71
Nombre:        Registro del EBITDA trimestral de los emisores
Subcontexto:   M5 Rentas e información de emisores
Prioridad:     S          Etapa: 2
Origen:        [CONFIRMADO — PPT cliente]; default INV-Q-39 (ronda 2: EBITDA de las empresas donde invierte)
Descripción:   Registrar a mano el EBITDA trimestral de cada emisor (año, trimestre, monto, moneda,
               fuente) y mostrar su serie histórica por emisor. Es información de consulta: no
               entra en ningún cálculo de rendimiento.
Reglas:        INV-RN-33
Invariantes:   INV-I-03
Casos de uso:  INV-CU-09
Criterio de aceptación:
  Dado un emisor con EBITDA registrado para 1T, 2T y 3T de 2026,
  cuando el Dueño abre su ficha,
  entonces ve los tres trimestres en orden con su moneda, y no puede registrar dos veces el mismo trimestre.
```

---

#### 3.2.6 `M6` — Cartera y análisis

**Responsabilidad:** consolidar por moneda, ordenar por rentabilidad, calcular resultados realizados y publicar la tasa
ponderada (contrato futuro). **Todo `M6` exige `inv.ver_cartera`.**

##### Caso de uso de `M6`

- **`INV-CU-10`: Consultar resumen, ranking y resultados**
  - *Actor principal:* Dueño.
  - *Flujo principal:* (1) Abre "Resumen": por cada moneda ve el total por tipo de instrumento (cuentas a último saldo, plazos fijos vigentes a monto depositado, bolsa a costo), el rendimiento ponderado de renta fija y el rendimiento anual realizado de bolsa (`INV-C5`). (2) Abre "Ranking": instrumentos ordenados por % anual, con días. (3) Abre "Resultados": ganancia o pérdida realizada por mes y por año, desglosada por origen.
- **`INV-CU-11`: Consultar la tasa ponderada publicada** *(futuro, `INV-RF-69`)*.

##### Requerimientos funcionales de `M6`

```text
ID:            INV-RF-65
Nombre:        Ganancia y rendimiento por operación, por acción y total, anualizados con regla de tres
Subcontexto:   M6 Cartera y análisis
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] P13; defaults INV-Q-42 (con comisiones, base 365)
Descripción:   Para cada venta, calcular la ganancia o pérdida realizada (ingreso neto − costo
               promedio de las acciones vendidas + dividendos atribuidos), su rendimiento % y su
               equivalente anual con regla de tres, mostrando los días. Agregar por acción (valor)
               y total, por moneda.
Reglas:        INV-RN-31, INV-RN-32, INV-RN-34, INV-RN-43
Cálculos:      INV-C4
Invariantes:   INV-I-03, INV-I-04, INV-I-08
Casos de uso:  INV-CU-10
Criterio de aceptación:
  Dada una compra de 1,000 acciones (importe neto S/ 3,766.64) y su venta 90 días después
  (importe neto S/ 4,021.64), sin dividendos,
  cuando el Dueño consulta la operación,
  entonces ve ganancia S/ 255.00, rendimiento 6.77 % y "27.46 % anual · 90 días".
```

```text
ID:            INV-RF-66
Nombre:        Resumen de cartera por moneda y ranking de rentabilidad
Subcontexto:   M6 Cartera y análisis
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] P14, INV-Q-20 (30/Nov/2026); OE-INV-01, OE-INV-02
Descripción:   Mostrar, por cada moneda: total por tipo de instrumento, rendimiento ponderado de
               renta fija y rendimiento anual realizado de bolsa (INV-C5), y un ranking de
               instrumentos ordenado por % anual (cuentas por TEA, depósitos vigentes por TEA,
               valores por rendimiento anual realizado de los últimos 12 meses), con los días.
Reglas:        INV-RN-34, INV-RN-36, INV-RN-45
Cálculos:      INV-C1, INV-C2, INV-C4, INV-C5
Invariantes:   INV-I-03, INV-I-04, INV-I-08
Casos de uso:  INV-CU-10
Criterio de aceptación:
  Dada una cuenta de S/ 50,000.00 al 5 % y un plazo fijo de S/ 100,000.00 al 7 %,
  cuando el Dueño abre el resumen en soles,
  entonces ve renta fija S/ 150,000.00 con rendimiento ponderado 6.33 %, y el ranking muestra
  primero el plazo fijo (7.00 %) y luego la cuenta (5.00 %); un Analista recibe HTTP 403.
```

```text
ID:            INV-RF-70
Nombre:        Resultados realizados mensuales y anuales del módulo
Subcontexto:   M6 Cartera y análisis
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO — PPT cliente]
Descripción:   Mostrar por mes y por año, y por moneda, la ganancia o pérdida REALIZADA:
               (a) resultado de ventas de acciones SIN los dividendos atribuidos (y − x), para no
               contarlos dos veces, (b) dividendos netos cobrados en su mes de pago, (c) intereses de
               depósitos liquidados o cancelados en el período. Los intereses de cuentas de ahorro
               se muestran aparte como "estimados" (INV-C1), porque sin movimientos no se puede
               separar el interés de los depósitos y retiros.
Reglas:        INV-RN-34, INV-RN-36, INV-RN-37
Cálculos:      INV-C1, INV-C2, INV-C4
Invariantes:   INV-I-03, INV-I-04
Casos de uso:  INV-CU-10
Criterio de aceptación:
  Dado noviembre de 2026 con una venta de +S/ 174.55, un dividendo neto de S/ 200.00 y un plazo
  fijo liquidado con S/ 3,440.80 de interés,
  cuando el Dueño consulta noviembre en soles,
  entonces el resultado realizado es S/ 3,815.35 con su desglose, y el interés estimado de cuentas aparece en una línea separada.
```

```text
ID:            INV-RF-69
Nombre:        Contrato de publicación de la tasa ponderada hacia otros módulos (C1-P-09)
Subcontexto:   M6 Cartera y análisis
Prioridad:     W          Etapa: Futuro (se especifica el contrato; no se implementa en etapa 2)
Origen:        [EQUIPO] OE-INV-05; C1-RN-49 (C1 usa hoy una tasa media manual)
Descripción:   Definir la consulta de solo lectura
                 inv.tasa_ponderada(organizacion_id, moneda, fecha) ->
                   { tasa_anual_renta_fija, tasa_anual_bolsa_realizada_12m,
                     fecha_calculo, instrumentos_incluidos }
               y el evento INV-EV-06 inv.tasa_ponderada.actualizada. Reglas del contrato:
               (1) solo expone porcentajes, nunca montos (respeta NUC-RN-30 en el consumidor);
               (2) siempre por moneda, sin consolidar; (3) si el módulo no está activo, el
               consumidor recibe "no disponible" y usa su tasa manual (C1-RN-49); (4) el consumidor
               no lee tablas inv_. En etapa 2, C1-P-09 sigue usando la tasa media manual.
Reglas:        INV-RN-36, NUC-RN-24, NUC-RN-30
Cálculos:      INV-C5
Invariantes:   INV-I-03
Casos de uso:  INV-CU-11
Criterio de aceptación (cuando se implemente):
  Dado un portafolio con renta fija en soles al 6.33 % ponderado,
  cuando C1-P-09 consulta inv.tasa_ponderada(org, PEN, hoy),
  entonces recibe 6.33 % y la fecha de cálculo, sin ningún monto; con el módulo inactivo recibe "no disponible".
```

---

#### 3.2.7 `M7` — Resumen anual e impuestos pagados

**Responsabilidad:** ordenar los resultados realizados de cada año para la declaración y guardar los impuestos que el Dueño
pagó, con un historial de 10 años. **No calcula ni estima** el impuesto a la renta (`INV-RN-30`, `NUC-RN-26`): eso lo hacen
CAVALI (con la retención en cada venta) y el Dueño o su contador (en la declaración anual).

##### Casos de uso de `M7`

- **`INV-CU-12`: Consultar y exportar el resumen anual**
  - *Actor principal:* Dueño (`inv.ver_resumen_anual`).
  - *Flujo principal:* (1) Elige el año. (2) El sistema arma **una sección por moneda** (`INV-RN-48`). En cada una: (a) cada venta del año con su fecha, valor, cantidad, costo (promedio, con comisiones), ingreso neto y ganancia o pérdida, con enlace a la póliza; (b) total de ganancias, total de pérdidas y resultado neto de ventas; (c) dividendos cobrados (bruto, retención y neto); (d) intereses de depósitos liquidados o cancelados; (e) los impuestos pagados de ese año y el resultado de ventas después de impuestos (`INV-C6`). (3) Exporta a PDF y Excel con la leyenda "Resumen de apoyo para la declaración; no es una declaración".
- **`INV-CU-13`: Registrar un impuesto pagado**
  - *Actor principal:* Dueño (`inv.registrar_impuestos`).
  - *Flujo principal:* (1) Elige el año tributario al que corresponde y el tipo: **retención de CAVALI**, **pago de la declaración anual**, u **otro pago**; o **devolución / saldo a favor** si SUNAT le devolvió o le reconoció un saldo. (2) Ingresa fecha, moneda, monto y número de constancia o formulario, y adjunta la constancia (`K5`). (3) Guarda; el resumen anual y el historial se actualizan.
  - *Corrección:* un pago mal ingresado se anula con motivo (no se borra) y se registra de nuevo.
- **`INV-CU-14`: Consultar el historial de 10 años**
  - *Actor principal:* Dueño (`inv.ver_resumen_anual`).
  - *Flujo principal:* Ve una fila por año y moneda con el resultado neto de ventas, dividendos netos, intereses, impuestos pagados netos y resultado después de impuestos, con acceso al resumen de cada año.

##### Requerimientos funcionales de `M7`

```text
ID:            INV-RF-67
Nombre:        Resumen anual de inversiones para la declaración, por moneda
Subcontexto:   M7 Resumen anual e impuestos pagados
Prioridad:     M          Etapa: 2
Origen:        [CONFIRMADO] reunión 1 (el cliente calcula a mano sus ganancias de fin de año);
               [EQUIPO] resumen sin cálculo del impuesto y sin conversión de moneda (29/Dic/2026)
Descripción:   Generar por año y en una sección por moneda: el detalle de ventas realizadas con su
               costo, ingreso neto y resultado; los totales de ganancias, pérdidas y resultado neto;
               los dividendos (bruto, retención, neto); los intereses de depósitos cerrados; los
               impuestos pagados de ese año (INV-RF-76) y el resultado de ventas después de
               impuestos (INV-C6). El sistema NO calcula ni estima el impuesto. Exportar a PDF y
               Excel. La sección en dólares advierte que SUNAT exige soles y que el contador convierte.
Reglas:        INV-RN-30, INV-RN-34, INV-RN-48, NUC-RN-26
Cálculos:      INV-C4, INV-C6
Invariantes:   INV-I-03, INV-I-09
Casos de uso:  INV-CU-12, INV-CU-14
Criterio de aceptación:
  Dado 2026 con tres ventas en soles (+S/ 174.55, −S/ 300.00 y +S/ 2,000.00), un dividendo de
  S/ 210.53 bruto con S/ 10.53 de retención, y una venta en dólares de +US$ 300.00,
  cuando el Dueño abre el resumen 2026,
  entonces la sección "Soles" muestra ganancias S/ 2,174.55, pérdidas S/ 300.00, resultado neto
  S/ 1,874.55 y dividendo neto S/ 200.00; la sección "Dólares" muestra resultado neto US$ 300.00;
  ninguna parte suma ambas secciones ni muestra un impuesto calculado por el sistema.
```

```text
ID:            INV-RF-76
Nombre:        Registro de impuestos pagados con historial de 10 años
Subcontexto:   M7 Resumen anual e impuestos pagados
Prioridad:     M          Etapa: 2
Origen:        [EQUIPO] propuesta del 29/Dic/2026; [INVESTIGADO] CAVALI retiene el impuesto en cada
               venta en la BVL desde 2024 y se regulariza en la declaración anual
Descripción:   Permitir al Dueño registrar los impuestos efectivamente pagados por sus inversiones:
               año tributario, tipo (retención CAVALI, pago de declaración anual, otro pago,
               devolución o saldo a favor), fecha, moneda, monto, número de constancia o formulario
               y constancia adjunta. Mostrar por año el total pagado neto (pagos − devoluciones) y
               un historial por año y moneda. Los registros y sus constancias se conservan al menos
               10 años desde el cierre del año tributario (NUC-RNF-22); no se borran, se anulan.
Reglas:        INV-RN-49, NUC-RN-01, NUC-RN-29
Cálculos:      INV-C6
Invariantes:   INV-I-03, INV-I-09
Casos de uso:  INV-CU-13, INV-CU-14
Criterio de aceptación:
  Dado 2026 con retenciones de CAVALI por S/ 108.73 y un saldo a favor de S/ 15.00 reconocido en la
  declaración de 2027,
  cuando el Dueño registra ambos y abre el resumen 2026,
  entonces ve impuestos pagados netos S/ 93.73 y resultado de ventas después de impuestos S/ 1,780.82;
  y al intentar eliminar la constancia de la retención, el sistema solo permite anularla con motivo.
```

---

#### 3.2.8 Requerimientos futuros

```text
ID:            INV-RF-75
Nombre:        Tarifario por SAB para calcular también las comisiones variables
Prioridad:     W          Etapa: Futuro (29/Dic/2026: los costos variables se copian de la póliza)
Origen:        [INVESTIGADO] tarifarios públicos de SAB; pólizas reales del piloto
Descripción:   Mantener por cada SAB la tarifa de las comisiones variables (tasa, tramos por monto,
               modalidad, mínimo por moneda, afecto a IGV, vigente_desde) para proponerlas al
               registrar una operación. Solo se justifica para clientes con muchas operaciones;
               los montos propuestos seguirían siendo editables (INV-RN-35).
```

```text
ID:            INV-RF-86
Nombre:        Importación automática desde bancos o brókers y precios de bolsa en línea
Prioridad:     W          Etapa: Futuro
Origen:        [EQUIPO] 07-fases-y-alcance
Descripción:   Adaptador desacoplado para importar operaciones (por ejemplo, pólizas en PDF o
               archivos del bróker) y precios de cierre. Cualquier dato importado entra como
               propuesta que el Dueño confirma (mismo principio que NUC-RN-04). No forma parte
               de las etapas 1–2.
```

---

### 3.3 Requerimientos No Funcionales (`INV-RNF-01` a `INV-RNF-08`)

Se heredan **todos** los RNF del núcleo (`NUC-RNF-01` a `NUC-RNF-23`). Estos son los **adicionales** o más estrictos:

| ID | Requerimiento | Métrica objetiva | Método de verificación |
|----|---------------|------------------|------------------------|
| **`INV-RNF-01`** | **Precisión de tasas y precios:** montos `NUMERIC(14,2)`; tasas como fracción `NUMERIC(12,8)` (para representar `0.04095 % = 0.0004095`); precios de bolsa `NUMERIC(14,4)`; cantidades enteras. Redondeo `HALF_UP` a 2 decimales **por concepto** antes de sumar. | `0.00` de diferencia en los costos fijos calculados para la póliza de venta del piloto; ningún `float`. | Pruebas unitarias con las dos pólizas reales (`INV-S-01`, `INV-S-02`, `INV-S-03`). |
| **`INV-RNF-02`** | **Reproducibilidad:** cada operación conserva la tasa fija usada en cada concepto calculado; cambiar la tasa SMV, la del fondo de garantía o el IGV en `K9` no altera operaciones pasadas. | `100 %` de operaciones históricas idénticas tras cambiar un parámetro. | `INV-S-05`. |
| **`INV-RNF-03`** | **Ocultamiento para el operador:** ningún endpoint de `M6` o `M7` responde a usuarios sin `inv.ver_cartera` / `inv.ver_resumen_anual`, y los de registro no devuelven ganancias ni costos promedio. | `100 %` de endpoints `inv/*` cubiertos por pruebas con rol Analista (`HTTP 403` o campos ausentes). | `INV-S-09`. |
| **`INV-RNF-04`** | **Rendimiento:** resumen, ranking y resultados por moneda. | `p95 < 2 s` con 200 instrumentos y 5,000 operaciones por organización. | Prueba de carga con datos sintéticos. |
| **`INV-RNF-05`** | **Usabilidad del registro de pólizas:** formulario en el orden de la póliza; la persona solo escribe los datos de la operación y los 4 costos variables, y el sistema calcula el resto. | Registrar una operación desde la póliza en `<= 90 s` y `<= 3` pasos por un usuario entrenado. | Prueba cronometrada con el Dueño del piloto. |
| **`INV-RNF-06`** | **Auditoría específica:** se audita toda corrección de un costo calculado (valor calculado y final), toda anulación (de operaciones o de impuestos pagados), todo cambio de parámetro y todo reemplazo de saldo mensual. | `100 %` de esas acciones con registro `antes`/`después` en `K9`. | Pruebas de integración sobre `RegistroAuditoria`. |
| **`INV-RNF-07`** | **Retención de 10 años:** operaciones, pólizas adjuntas, dividendos, impuestos pagados y sus constancias se conservan al menos 10 años desde el cierre del año tributario (`conservar_hasta = 31/12 del año + 10`, `NUC-RNF-22`), aun si se da de baja el negocio de inversiones. | `0` borrados físicos antes de `conservar_hasta`; el historial muestra los 10 años completos. | Prueba de baja del negocio de inversiones y de intento de borrado (`INV-S-17`). |
| **`INV-RNF-08`** | **Cobertura de cálculos:** la calculadora `INV-C1`–`INV-C6` es una librería pura con pruebas de casos borde (costos fijos, redondeo, ventas parciales, dividendos, monedas, años sin ventas, devoluciones de impuestos). | Cobertura `>= 90 %` de la calculadora; todos los escenarios del Apéndice C en CI. | Pipeline CI. |

---

### 3.4 Restricciones de Diseño y Reglas Arquitectónicas

1. **Código y tablas propios:** todo el código vive en `modulos/inversiones-y-liquidez/` y todas las tablas usan el prefijo `inv_` con `organizacion_id` y `negocio_id` bajo `FORCE RLS` (`SRS-NUC-01 §3.4`).
2. **Sin `Movimiento`s en `K4`:** el módulo no usa `Obligacion`, `Pago` ni `Movimiento` del núcleo (`INV-D-03`). Si en el futuro se quisiera reflejar una transferencia desde una cuenta operativa hacia una inversión, se hará con un requerimiento nuevo y un evento, no escribiendo en `nuc_*`.
3. **Calculadora pura:** `INV-C1`–`INV-C6` no acceden a la base de datos ni a la hora del sistema; reciben fechas, tasas y parámetros como entrada.
4. **Origen de cada costo:** cada `CostoOperacion` guarda si fue **ingresado** (variable) o **calculado** (fijo); en los calculados guarda además la tasa usada y el monto calculado, junto al monto final.
5. **Vocabulario:** nombres en español (`inv_operacion_bursatil`, `inv_deposito_plazo`, ...). "Dividendo" es el término técnico; "utilidades" solo aparece como ayuda en la UI.

### 3.5 Atributos Lógicos de Datos y Cumplimiento de Privacidad

- **Datos sensibles (`D4`):** número de cuenta bancaria, código de cliente en la SAB y cuenta CAVALI se cifran en reposo y se muestran enmascarados (`****1234`).
- **Pólizas y constancias:** se guardan en `K5` con `RefRegistro(inv.operacion, id)`, `(inv.deposito_plazo, id)` o `(inv.impuesto_pagado, id)`, acceso restringido a quien tenga permisos de registro o de cartera.
- **Datos personales del piloto:** en el repositorio solo se documentan estructuras y montos de ejemplo; nunca nombres, documentos ni nemónicos reales del cliente.
- **Historial sin borrado:** saldos mensuales reemplazados, operaciones anuladas e impuestos pagados anulados se conservan (`NUC-RN-01`).
- **Exportación:** el módulo participa en la exportación completa de la organización (`NUC-RNF-20`) con sus tablas `inv_` y adjuntos.

---

## Apéndice A. Modelo de Dominio Conceptual, Decisiones, Reglas, Cálculos, Invariantes y Glosario

### A.1 Diagrama de clases conceptual del módulo

```mermaid
classDiagram
    direction LR
    class EntidadFinanciera {
      nombre
      tipo_entidad
    }
    class CuentaAhorro {
      moneda
      tipo_cuenta
      numero_enmascarado
      estado
    }
    class TeaVigencia {
      tea
      vigente_desde
    }
    class SaldoMensual {
      mes
      fecha_corte
      saldo
    }
    class DepositoPlazo {
      moneda
      monto
      tea
      fecha_apertura
      fecha_vencimiento
      estado
      interes_pagado
      renovado_desde_id
    }
    class Valor {
      nemonico
      emisor
      moneda
    }
    class OperacionBursatil {
      tipo_operacion
      modalidad
      mercado
      fecha_operacion
      fecha_liquidacion
      cantidad
      precio_bolsa
      moneda
      monto_negociado
      importe_neto
      estado
    }
    class CostoOperacion {
      concepto
      origen_ingresado_o_calculado
      tasa_aplicada
      afecto_igv
      monto_calculado
      monto_final
    }
    class Posicion {
      cantidad
      costo_total
      fecha_promedio
      dividendos_por_atribuir
    }
    class Dividendo {
      fecha_pago
      moneda
      bruto
      retencion
      neto
    }
    class EbitdaTrimestral {
      anio
      trimestre
      monto
      moneda
      fuente
    }
    class PrecioCierre {
      fecha
      precio
    }
    class ImpuestoPagado {
      anio_tributario
      tipo
      fecha
      moneda
      monto
      numero_constancia
      estado
      conservar_hasta
    }

    EntidadFinanciera "1" --> "*" CuentaAhorro
    CuentaAhorro "1" --> "*" TeaVigencia
    CuentaAhorro "1" --> "*" SaldoMensual
    EntidadFinanciera "1" --> "*" DepositoPlazo
    DepositoPlazo "0..1" --> "0..1" DepositoPlazo : renueva
    EntidadFinanciera "1" --> "*" OperacionBursatil : SAB
    Valor "1" --> "*" OperacionBursatil
    OperacionBursatil "1" --> "6..*" CostoOperacion
    Valor "1" --> "0..1" Posicion
    Valor "1" --> "*" Dividendo
    Valor "1" --> "*" EbitdaTrimestral
    Valor "1" --> "*" PrecioCierre
```

*`Posicion` y el resumen anual son proyecciones recalculables desde las operaciones `Registrada`s, los dividendos y los
depósitos (no se editan a mano). `ImpuestoPagado` es el único dato tributario que se ingresa; no tiene relación con una venta
concreta, solo con un año tributario.*

### A.2 Decisiones de diseño (`INV-D-01` a `INV-D-10`)

| ID | Decisión | Justificación |
|----|----------|---------------|
| `INV-D-01` | Es un **módulo extra**, no un clúster ni un motor | No vende a clientes y lo puede usar cualquier dueño (`NUC-Q-01`). |
| `INV-D-02` | Se activa creando un **negocio dedicado "Inversiones"** por organización | Concilia "activar por organización" (`INV-RF-68`) con la activación por negocio del núcleo (`NUC-D-01`) y le da su tarjeta en el Holding View. |
| `INV-D-03` | **Registro propio `inv_`** sin `Movimiento`s en `K4` | El portafolio del dueño no es caja operativa ni debe entrar al P&L de sus negocios; evita duplicar la cuenta de tesorería `inversion` del núcleo, que sigue sirviendo a los negocios operativos. |
| `INV-D-04` | Cuentas con **saldo mensual**, sin movimientos | Respuesta del cliente (`INV-Q-22`). |
| `INV-D-05` | Costos **variables ingresados** de la póliza y **fijos calculados**, todos editables | Las comisiones variables dependen de cada SAB, del monto y de mínimos; copiarlas evita mantener tarifarios (29/Dic/2026). Los fijos se calculan, pero la póliza puede diferir por redondeo (`INV-Q-46`). |
| `INV-D-06` | Posición a **costo promedio ponderado** por valor, con fecha promedio ponderada | Permite ventas parciales y varias compras; coincide con el método del cliente cuando hay una compra y una venta (a confirmar, `INV-Q-48`). |
| `INV-D-07` | **Sin valorización** de cartera; precios manuales solo para la alerta | El cliente no quiere ganancia en papel (`INV-RN-34`). |
| `INV-D-08` | **Monedas separadas en todo el módulo**, incluido el resumen anual; el módulo no guarda tipo de cambio | Respuesta del cliente (`INV-Q-20`) y decisión del equipo (29/Dic/2026): las operaciones en dólares se quedan en dólares; el contador convierte al declarar. |
| `INV-D-09` | Tasa ponderada como **consulta de solo lectura con porcentajes** | Contrato futuro sin acoplar a C1 (`INV-RF-69`). |
| `INV-D-10` | **Sin cálculo de impuestos:** resumen anual + registro de lo pagado con historial de 10 años | Decisión del equipo (29/Dic/2026). El impuesto lo retiene CAVALI en cada venta y se regulariza en la declaración; calcularlo exigiría seguir la ley, las retenciones y el criterio del contador, con riesgo de mostrar cifras equivocadas. |

### A.3 Reglas de negocio del módulo

| ID | Regla | Origen |
|----|-------|--------|
| `INV-RN-17` | El impuesto se paga **solo sobre ganancias**; si el resultado del año es pérdida, no se paga. *Informativa: el sistema no calcula el impuesto.* | `[CONFIRMADO]` |
| `INV-RN-30` | El sistema **no calcula ni declara** el impuesto a la renta: resume los resultados y registra lo que el Dueño pagó. | `[EQUIPO — 29/Dic/2026]` |
| `INV-RN-31` | El rendimiento de una operación se **anualiza con regla de tres** (lineal), base 365. | `[CONFIRMADO — P13]` |
| `INV-RN-32` | Los **dividendos** cobrados se suman a la ganancia de la acción. | `[CONFIRMADO — P13]` |
| `INV-RN-33` | Cada registro guarda su **moneda** y nunca se mezcla con otra. | `[CONFIRMADO — P14]` |
| `INV-RN-34` | **No** se muestra ganancia no realizada; solo cuenta lo **realizado**. | `[CONFIRMADO — P14]` |
| `INV-RN-35` | Los costos se registran **por concepto de la póliza**. La persona **escribe** los variables (comisión SAB, comisión BVL, contribución CAVALI, fondo de liquidación) y el sistema **calcula** los fijos (comisión SMV, fondo de garantía, IGV); todos se pueden corregir y vale la póliza. | `[CONFIRMADO — pólizas]` / `[EQUIPO — 29/Dic/2026]` |
| `INV-RN-36` | Totales, ponderados y ranking **por separado en S/ y US$**; sin total consolidado. | `[CONFIRMADO — INV-Q-20]` |
| `INV-RN-37` | Las cuentas de ahorro solo registran un **saldo por mes**. | `[CONFIRMADO — INV-Q-22]` |
| `INV-RN-38` | El **IGV** se aplica a SAB + BVL + CAVALI + fondo de garantía, **no** a la SMV; redondeo por concepto. | `[INFERIDO de pólizas → INV-Q-46]` |
| `INV-RN-39` | Algunos conceptos variables tienen **mínimo por póliza** (CAVALI: S/ 5); por eso se copian de la póliza y no se calculan. | `[CONFIRMADO — póliza de venta]` |
| `INV-RN-40` | El módulo es **exclusivo del Dueño** por defecto; una delegación al analista solo permite registrar, nunca ver resultados. | `[CONFIRMADO — 03-actores]` / `[PROPUESTO]` la delegación |
| `INV-RN-41` | Los plazos fijos usan la convención de **360 días** y el interés compuesto de la TEA. | `[INFERIDO]` |
| `INV-RN-42` | Una operación solo se guarda si su **importe neto** calculado coincide con el de la póliza. | `[EQUIPO]` |
| `INV-RN-43` | El costo de las acciones vendidas es el **costo promedio ponderado** de la posición (con costos); los días se cuentan desde la **fecha promedio ponderada** de compra. | `[PROPUESTO → INV-Q-48]` |
| `INV-RN-44` | La alerta de precio compara con el **cierre anterior registrado** (o con el precio de bolsa promedio de compra si no hay cierre previo) y solo informa la variación del precio. | `[PROPUESTO → INV-Q-47]` |
| `INV-RN-45` | El rendimiento de bolsa del ranking es el **realizado en los últimos 12 meses**; las posiciones abiertas no tienen rendimiento hasta venderse. | `[PROPUESTO]` |
| ~~`INV-RN-46`~~ | ~~En el reporte tributario, las ganancias y pérdidas se compensan; la deducción y la tasa vienen de `K9`.~~ **Descartada (29/Dic/2026):** el sistema no calcula el impuesto (`INV-D-10`). | — |
| ~~`INV-RN-47`~~ | ~~Marcar pérdidas posiblemente no deducibles por recompra en 30 días.~~ **Descartada (29/Dic/2026):** lo evalúa el contador. | — |
| `INV-RN-48` | El resumen anual se arma **por moneda**: las ventas en dólares se quedan en dólares y sus totales nunca se suman con los de soles. La conversión a soles para la declaración la hace el contador. | `[EQUIPO — 29/Dic/2026]` |
| `INV-RN-49` | Los **impuestos pagados** los ingresa el Dueño por año tributario (retención de CAVALI, pago de la declaración, otro pago, devolución o saldo a favor), con su constancia; se conservan al menos 10 años y solo se anulan, nunca se borran. | `[EQUIPO — 29/Dic/2026]` |

### A.4 Cálculos normativos (`INV-C1` a `INV-C6`)

Todas las fórmulas usan aritmética decimal exacta y redondeo `HALF_UP` a 2 decimales en los importes finales de cada concepto.
Los parámetros (tasas SMV, fondo de garantía e IGV, y bases de días) se leen de `K9` **vigentes en la fecha** de la operación.

#### `INV-C1` — Cuenta de ahorro

```
Interés anual estimado = último saldo mensual × TEA vigente
Rendimiento anual %    = TEA vigente
```
Ejemplo: S/ 50,000.00 × 5 % = **S/ 2,500.00** estimados al año. Es una estimación: no se registra como resultado realizado.

#### `INV-C2` — Depósito a plazo fijo (base 360)

```
Días                = fecha_vencimiento − fecha_apertura          (días calendario)
Interés esperado    = monto × ((1 + TEA)^(días / 360) − 1)
Rendimiento anual % = TEA
Interés realizado   = interés pagado por la entidad al liquidar (por defecto, el esperado)
```
Ejemplo: S/ 100,000.00 al 7 % por 180 días → 100,000 × (1.07^0.5 − 1) = **S/ 3,440.80**.

#### `INV-C3` — Costos de una operación bursátil (póliza)

```
Importe (monto negociado) = cantidad × precio unitario
Variables (los escribe la persona, copiados de la póliza):
    SAB, BVL, CAVALI, fondo de liquidación
Fijos (los calcula el sistema con las tasas de K9 vigentes en la fecha de operación; editables):
    SMV              = redondear(importe × inv.smv_tasa, 2)
    Fondo garantía   = redondear(importe × inv.fondo_garantia_tasa, 2)
    IGV              = redondear(inv.igv_tasa × (SAB + BVL + CAVALI + fondo garantía), 2)   (la SMV no lleva IGV)
Conceptos = SAB + BVL + CAVALI + fondo liquidación + SMV + fondo garantía
Compra:  subtotal = importe + Conceptos ;  importe neto (costo real)    = subtotal + IGV
Venta:   subtotal = importe − Conceptos ;  importe neto (ingreso neto)  = subtotal − IGV
Precio real por acción = importe neto / cantidad
```

**Clasificación de los conceptos de la póliza:**

| Concepto | Tipo | Quién lo pone | Valor en el piloto |
|----------|------|---------------|-------------------|
| Comisión SAB | Variable (cada SAB, tramos, mínimos) | La persona | 0.43 % |
| Comisión BVL | Variable (rango de tarifa) | La persona | 0.021 % |
| Contribución CAVALI | Variable (mínimo S/ 5 por póliza) | La persona | 0.04095 % |
| Fondo de liquidación | Variable / por confirmar | La persona | 0.00 |
| Comisión SMV | Fija, sin IGV | El sistema (`inv.smv_tasa`) | 0.0135 % |
| Fondo de garantía | Fija | El sistema (`inv.fondo_garantia_tasa`) | 0.0075 % |
| IGV | Fija | El sistema (`inv.igv_tasa`) | 18 % |

*Ninguno de estos conceptos es el impuesto a la renta: la "contribución CAVALI" es la comisión por liquidar la operación,
no la retención del impuesto (que CAVALI hace aparte y el Dueño registra en `INV-RF-76`).*

**Verificación con las pólizas reales del piloto:**

| | Importe | SAB | BVL | CAVALI | F. liq. | SMV | F. gar. | IGV | Importe neto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Venta 09/01/2026** — 4,000 × 2.7800 (póliza) | 11,120.00 | 47.82 | 2.34 | 5.00 | 0.00 | 1.50 | 0.83 | 10.08 | **11,052.43** |
| Venta: escritos por la persona / calculados | 11,120.00 | *47.82* | *2.34* | *5.00* | *0.00* | 1.50 | 0.83 | 10.08 | **11,052.43 ✓** |
| **Compra 27/10/2026** — 5,300 × 2.3400 (póliza) | 12,402.00 | 53.33 | 2.60 | 5.07 | 0.00 | 1.69 | 0.93 | 11.16 | **12,476.78** |
| Compra: escritos por la persona / calculados | 12,402.00 | *53.33* | *2.60* | *5.07* | *0.00* | 1.67 | 0.93 | 11.15 | 12,476.75 ⚠ |

*En la compra, la SMV calculada (1.67) y el IGV (11.15) difieren de la póliza (1.69 y 11.16): la persona corrige esos dos
montos y el importe neto coincide (`INV-RN-42`, escenario `INV-S-03`, `INV-Q-46`). Las dos pólizas no son una compra y su
venta: la venta es anterior y liquidó acciones compradas antes.*

#### `INV-C4` — Posición, resultado de una venta y rendimiento anualizado

**Posición** (por valor, recalculada desde las operaciones en orden de fecha):
```
Compra de q acciones con importe neto I en la fecha f:
    fecha_promedio  = (cantidad × fecha_promedio + q × f) / (cantidad + q)     (redondeada al día)
    cantidad        = cantidad + q
    costo_total     = costo_total + I
Dividendo neto N cobrado:   dividendos_por_atribuir = dividendos_por_atribuir + N
Venta de q acciones con ingreso neto y en la fecha f:
    p      = q / cantidad
    x      = redondear(costo_total × p, 2)                   (costo de las acciones vendidas)
    div    = redondear(dividendos_por_atribuir × p, 2)        (dividendos atribuidos)
    t      = f − fecha_promedio                               (días)
    cantidad, costo_total y dividendos_por_atribuir se reducen en la proporción p
```

**Resultado de la venta** (método del cliente, P13):
```
Ganancia              = y − x + div
Rendimiento %         = Ganancia / x × 100
Rendimiento anual %   = Rendimiento % × 365 / t            (regla de tres; t >= 1)
```

Ejemplo simple (una compra y una venta). Los costos variables se suponen con las tasas del piloto (SAB 0.43 %, BVL 0.021 %,
CAVALI con mínimo S/ 5); en la práctica la persona los copia de cada póliza:

| | Monto | SAB | BVL | CAVALI | SMV | F. gar. | IGV | Importe neto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Compra 1,000 × 3.74 | 3,740.00 | 16.08 | 0.79 | 5.00 | 0.50 | 0.28 | 3.99 | 3,766.64 |
| Venta 1,000 × 4.05 (90 días) | 4,050.00 | 17.42 | 0.85 | 5.00 | 0.55 | 0.30 | 4.24 | 4,021.64 |

Ganancia = 4,021.64 − 3,766.64 = **S/ 255.00** → 6.77 % → **27.46 % anual · 90 días**.

Ejemplo de venta parcial con dos compras:
- Compra A: 1,000 a 3.74 el 02/03/2026 → S/ 3,766.64. Compra B: 1,000 a 3.90 el 01/04/2026 → S/ 3,927.53.
- Posición: 2,000 acciones, costo S/ 7,694.17, fecha promedio 17/03/2026.
- Venta de 1,000 a 4.05 el 15/06/2026 → ingreso neto S/ 4,021.64; p = 0.5; x = S/ 3,847.09; t = 90 días.
- Ganancia = **S/ 174.55** → 4.54 % → **18.40 % anual**. Si se hubiera cobrado un dividendo neto de S/ 200.00 antes de la venta, se atribuyen S/ 100.00 → ganancia S/ 274.55 → 7.14 % → 28.94 % anual.
- Quedan 1,000 acciones con costo S/ 3,847.08.

#### `INV-C5` — Resumen y rendimientos ponderados (por moneda)

```
Para cada moneda m:
  Total cuentas        = Σ último saldo mensual de cuentas activas en m
  Total plazos fijos   = Σ monto de depósitos Vigente/PorVencer/Vencido en m
  Total bolsa (costo)  = Σ costo_total de posiciones abiertas en m
  Rend. ponderado renta fija %   = Σ (saldo_k × TEA_k) / (Total cuentas + Total plazos fijos)
  Rend. anual realizado bolsa %  = Σ (x_v × rend_anual_v) / Σ x_v   (ventas de los últimos 12 meses en m)
```
Ejemplo en soles: cuenta S/ 50,000.00 al 5 % + plazo fijo S/ 100,000.00 al 7 % → (2,500 + 7,000) / 150,000 = **6.33 %**.

La tarjeta `E2` del Holding View muestra, por moneda, el rendimiento ponderado de renta fija y el anual realizado de bolsa.

#### `INV-C6` — Resumen anual e impuestos pagados (por moneda)

```
Para cada año tributario a y cada moneda m (una sección por moneda; sin conversión, INV-RN-48):
  Ganancias_m          = Σ (y_v − x_v) de las ventas Registradas del año con resultado > 0
  Pérdidas_m           = Σ (y_v − x_v) de las ventas Registradas del año con resultado < 0
  Resultado ventas_m   = Ganancias_m + Pérdidas_m                    (sin dividendos atribuidos)
  Dividendos_m         = Σ bruto, Σ retención, Σ neto de los dividendos cobrados en el año
  Intereses_m          = Σ intereses realizados de depósitos liquidados en el año
  Impuestos pagados_m  = Σ pagos (retención CAVALI, pago de declaración, otros)
                         − Σ devoluciones / saldos a favor            (solo registros Vigentes de INV-RF-76)
  Resultado ventas después de impuestos_m = Resultado ventas_m − Impuestos pagados_m
Historial: una fila por año (últimos 10) con Resultado ventas, Dividendos netos, Intereses e Impuestos pagados, por moneda.
```

El sistema **no calcula** el impuesto: solo suma lo que el Dueño registró como pagado (`INV-D-10`, `INV-RN-30`).

Ejemplo 2026, sección **soles**:

| Concepto | Monto |
|----------|------:|
| Ventas con ganancia (+174.55, +2,000.00) | S/ 2,174.55 |
| Ventas con pérdida | −S/ 300.00 |
| **Resultado de ventas** | **S/ 1,874.55** |
| Dividendos (bruto 210.53 − retención 10.53) | S/ 200.00 neto |
| Retenciones de CAVALI registradas | S/ 108.73 |
| Saldo a favor de la declaración | −S/ 15.00 |
| **Impuestos pagados netos** | **S/ 93.73** |
| **Resultado de ventas después de impuestos** | **S/ 1,780.82** |

Sección **dólares**: una venta con resultado **+US$ 300.00** y sin impuestos registrados aún. Las dos secciones nunca se suman.

> Los montos de impuestos del ejemplo se registran a mano a partir de las constancias de CAVALI y de la declaración; el
> sistema no los deduce de las ventas. La conversión a soles y la compensación final para la declaración las hace el
> contador (`INV-Q-43`). Dónde ve el cliente sus retenciones y si su costo está registrado en CAVALI queda en `INV-Q-51`.

### A.5 Invariantes del módulo (`INV-I-01` a `INV-I-09`)

| ID | Invariante | Enforcement |
|----|------------|-------------|
| **`INV-I-01`** | La cantidad de una venta nunca supera la cantidad en cartera del valor a esa fecha (no hay ventas en corto). | Validación en servicio al registrar y al anular compras. |
| **`INV-I-02`** | Para toda operación: compra → importe neto = monto + Σ conceptos + IGV; venta → importe neto = monto − Σ conceptos − IGV; todo concepto `>= 0`. | Validación en servicio + `CHECK` en BD. |
| **`INV-I-03`** | Ninguna suma, promedio, ranking ni resumen (incluido `INV-C6`) agrega importes de monedas distintas; el módulo no convierte monedas. | Agrupación obligatoria por moneda en consultas + pruebas. |
| **`INV-I-04`** | Ninguna respuesta de la API ni pantalla contiene valor de mercado ni ganancia no realizada de una posición abierta. | Contrato de API sin esos campos + `INV-S-08`. |
| **`INV-I-05`** | Una operación registrada conserva sus montos finales y, en los costos calculados, la tasa usada; un cambio posterior de `K9` (SMV, fondo de garantía, IGV) no la altera. | Columnas `origen`, `tasa_aplicada`, `monto_calculado` en `inv_costo_operacion`; sin recálculo retroactivo. |
| **`INV-I-06`** | A lo más un saldo vigente por cuenta y mes; un reemplazo conserva el anterior en auditoría. | `UNIQUE (cuenta_id, mes)` sobre vigentes + auditoría. |
| **`INV-I-07`** | `fecha_vencimiento > fecha_apertura`; un depósito `Renovado` referencia exactamente a un depósito nuevo y viceversa. | `CHECK` + `UNIQUE (renovado_desde_id)`. |
| **`INV-I-08`** | Un usuario sin `inv.ver_cartera` nunca recibe totales, rendimientos, costos promedio, ganancias ni ranking (`NUC-RN-30`). | Permisos en servidor + `INV-S-09`. |
| **`INV-I-09`** | Un impuesto pagado nunca se borra: solo se anula con motivo, y se conserva con su constancia al menos 10 años desde el cierre de su año tributario. El resumen anual es recalculable y no se guarda. | Sin `DELETE` en `inv_impuesto_pagado`; `conservar_hasta` + `NUC-RNF-22`; `INV-S-17`. |

### A.6 Glosario mínimo del módulo

| Término | Definición normativa |
|---------|----------------------|
| **BV** | Precio de Bolsa de Valores de una acción, sin costos (`INV-Q-41`). |
| **Póliza** | Comprobante de la SAB por cada compra o venta, con el desglose de costos y el importe neto. |
| **Importe neto** | Total de la póliza: en la compra, lo que se paga; en la venta, lo que se recibe. |
| ~~**Tarifario de SAB**~~ | ~~Tasas, tramos y mínimos de cada concepto.~~ Pasa a futuro (`INV-RF-75`). |
| **Fecha de liquidación** | Día en que se entregan las acciones y el dinero (en la BVL, normalmente 2 días hábiles después de la operación). |
| **Rueda simple** | Modalidad normal de negociación de acciones al contado en la BVL; aparece en la póliza ("RUEDA SIMPLE (Nuevos Soles)"). |
| **Contribución CAVALI** | Comisión de CAVALI por liquidar y registrar la operación (en el piloto 0.04095 %, mínimo S/ 5). **No** es el impuesto a la renta. |
| **Retención CAVALI** | Impuesto a la renta (5 % de la ganancia) que CAVALI retiene en cada venta con ganancia y entrega a SUNAT; se regulariza en la declaración anual. Se registra como impuesto pagado. |
| **Impuesto pagado** | Monto que el Dueño registra por año tributario: retención CAVALI, pago de declaración, otro pago o devolución / saldo a favor. |
| **Resumen anual** | Resultados realizados del año por moneda (ventas, dividendos, intereses) junto con los impuestos pagados registrados. |
| **Posición** | Acciones de un valor en cartera, con su costo total y fecha promedio ponderados. |
| **Costo promedio ponderado** | Costo total de la posición dividido entre su cantidad; incluye los costos de compra. |
| **Resultado realizado** | Ganancia o pérdida de una venta, dividendos cobrados o intereses de depósitos cerrados. |
| **Renta fija** | En este módulo: cuentas de ahorro y depósitos a plazo fijo. |
| **Rentas de 2da categoría** | Categoría del impuesto a la renta peruano que incluye las ganancias de capital por venta de valores de personas naturales. |
| **Day trading** | Compra y venta del mismo valor en el mismo día; algunas tarifas son distintas. |

---

## Apéndice B. Matriz de Trazabilidad

| Objetivo | Subcontexto | Caso(s) de uso | Requerimiento(s) | Regla(s) | Cálculo(s) | Invariante(s) | Validación (Ap. C) |
|----------|-------------|----------------|------------------|----------|------------|---------------|--------------------|
| `OE-INV-01` | `M1` | `INV-CU-01` | `INV-RF-68`, `74` | `INV-RN-33`, `36`, `40` | — | `INV-I-03`, `08` | `INV-S-07`, `09`, `12` |
| `OE-INV-01` | `M2` | `INV-CU-02` | `INV-RF-60` | `INV-RN-33`, `37` | `INV-C1` | `INV-I-03`, `06` | `INV-S-13` |
| `OE-INV-01`, `03` | `M3` | `INV-CU-03` | `INV-RF-61`, `62` | `INV-RN-41` | `INV-C2` | `INV-I-07` | `INV-S-10`, `11` |
| `OE-INV-01` | `M4` | `INV-CU-05`, `06`, `08` | `INV-RF-63`, `72`, `73` | `INV-RN-34`, `35`, `38`, `39`, `42`, `43`, `44` | `INV-C3`, `INV-C4` | `INV-I-01`, `02`, `04`, `05` | `INV-S-01`..`06`, `08`, `14` |
| `OE-INV-01` | `M5` | `INV-CU-07`, `09` | `INV-RF-64`, `71` | `INV-RN-32` | `INV-C4` | `INV-I-03` | `INV-S-04` |
| `OE-INV-01`, `02` | `M6` | `INV-CU-10` | `INV-RF-65`, `66`, `70` | `INV-RN-31`, `34`, `36`, `45` | `INV-C1`, `C2`, `C4`, `C5` | `INV-I-03`, `04`, `08` | `INV-S-04`, `07`, `08`, `09`, `13` |
| `OE-INV-05` | `M6` | `INV-CU-11` | `INV-RF-69` | `INV-RN-36`, `NUC-RN-30` | `INV-C5` | `INV-I-03` | `INV-S-15` (futuro) |
| `OE-INV-04` | `M7` | `INV-CU-12`, `13`, `14` | `INV-RF-67`, `76` | `INV-RN-17`, `30`, `48`, `49` | `INV-C6` | `INV-I-03`, `09` | `INV-S-12`, `17` |
| — | Futuro | `INV-CU-04` | `INV-RF-75`, `86` | `NUC-RN-04` | — | — | — |

**Trazabilidad hacia el análisis:** todos los requerimientos `INV-RF-60` a `INV-RF-76` y `INV-RF-86` de
[06-requerimientos-preliminares.md](../01-analisis-negocio/06-requerimientos-preliminares.md) quedan especificados aquí; los
cálculos `INV-C1` a `INV-C6` de [05-reglas-de-negocio-y-calculos.md](../01-analisis-negocio/05-reglas-de-negocio-y-calculos.md)
se formalizan en el Apéndice A.4 (con `INV-C4` ampliado a posiciones y ventas parciales).

---

## Apéndice C. Escenarios de Validación y Criterios de Aceptación

| ID | Escenario | Resultado esperado verificable | Cubre |
|----|-----------|--------------------------------|-------|
| **`INV-S-01`** | **Póliza de venta real (09/01/2026):** importe S/ 11,120.00; la persona escribe SAB 47.82, BVL 2.34, CAVALI 5.00 y fondo de liquidación 0.00. | El sistema calcula SMV 1.50, F. gar. 0.83 e IGV 10.08 y el neto 11,052.43, idéntico a la póliza, sin correcciones. | `INV-RF-63`, `INV-C3`, `INV-RNF-01` |
| **`INV-S-02`** | **IGV sin SMV y mínimo de CAVALI:** misma venta; CAVALI escrito 5.00 (el 0.04095 % daría 4.55). | IGV = 18 % × (47.82 + 2.34 + 5.00 + 0.83) = 10.08; la SMV no entra en la base. | `INV-RN-38`, `INV-RN-39`, `INV-C3` |
| **`INV-S-03`** | **Corrección con la póliza (compra 27/10/2026):** importe S/ 12,402.00; variables escritos 53.33 / 2.60 / 5.07 / 0.00; el cálculo da SMV 1.67, IGV 11.15 y neto 12,476.75; la póliza dice 12,476.78. | No deja guardar hasta corregir SMV a 1.69 e IGV a 11.16; guarda el monto calculado y el final y audita la corrección. | `INV-RN-35`, `42`, `INV-I-02`, `INV-RNF-06` |
| **`INV-S-04`** | **Venta parcial con costo promedio y dividendo:** dos compras, dividendo de S/ 200.00 y venta de la mitad (ejemplo de `INV-C4`). | x = 3,847.09; div = 100.00; t = 90; ganancia 274.55; 28.94 % anual; quedan 1,000 acciones a 3,847.08. | `INV-RF-64`, `65`, `INV-RN-43` |
| **`INV-S-05`** | **Cambio de parámetro fijo:** se cambia `inv.smv_tasa` en `K9` con vigencia 01/01/2027. | Operaciones de 2026 sin cambios; operaciones de 2027 calculan la SMV con la nueva tasa. | `INV-RF-68`, `INV-I-05`, `INV-RNF-02` |
| **`INV-S-06`** | **Venta en corto:** intento de vender 1,500 acciones con 1,000 en cartera, o de anular la compra que respalda una venta. | Ambos rechazados con mensaje claro. | `INV-I-01` |
| **`INV-S-07`** | **Monedas separadas:** renta fija en S/ y en US$. | Dos secciones; ningún total mezclado; ranking por moneda. | `INV-RF-66`, `74`, `INV-I-03` |
| **`INV-S-08`** | **Sin ganancia en papel:** posición abierta con precio de cierre registrado mayor al costo. | Ninguna pantalla ni respuesta de la API muestra valor de mercado ni ganancia estimada. | `INV-RN-34`, `INV-I-04` |
| **`INV-S-09`** | **Analista delegado:** Analista con `inv.registrar_operaciones` registra una póliza y luego pide resumen, ranking, resumen anual e impuestos pagados y la ganancia de la operación. | Registro permitido; las demás consultas `HTTP 403` (sin `inv.ver_cartera` ni `inv.ver_resumen_anual`); la respuesta del registro no incluye ganancia ni costo promedio. | `INV-RN-40`, `INV-I-08`, `INV-RNF-03` |
| **`INV-S-10`** | **Interés de plazo fijo (360):** S/ 100,000.00 al 7 % por 180 días. | Interés esperado S/ 3,440.80. | `INV-RF-61`, `INV-C2` |
| **`INV-S-11`** | **Alerta idempotente de vencimiento:** el planificador corre tres veces el día de aviso. | Una sola alerta por depósito, al Dueño. | `INV-RF-62`, `NUC-RNF-09` |
| **`INV-S-12`** | **Resumen anual 2026:** ventas en soles +174.55, −300.00 y +2,000.00; dividendo bruto 210.53 (retención 10.53); impuestos registrados: retenciones CAVALI 108.73 y saldo a favor 15.00; una venta en dólares +US$ 300.00. | Sección soles: resultado de ventas S/ 1,874.55, dividendos netos S/ 200.00, impuestos pagados netos S/ 93.73, resultado después de impuestos S/ 1,780.82. Sección dólares: US$ 300.00 sin impuestos. Nunca se suman; el sistema no muestra ningún impuesto calculado. | `INV-RF-67`, `INV-RF-76`, `INV-RN-30`, `INV-RN-48`, `INV-I-03` |
| **`INV-S-13`** | **Saldo mensual reemplazado:** se ingresa dos veces el saldo de noviembre. | Pide confirmación, queda un solo saldo vigente y el anterior en auditoría. | `INV-RF-60`, `INV-I-06` |
| **`INV-S-14`** | **Alerta de ±5 %:** cierre anterior 4.00, nuevo cierre 3.78 y al día siguiente 3.85. | Alerta por −5.50 % (4.00 → 3.78); sin alerta para 3.85, que varía +1.85 % frente a 3.78. | `INV-RF-72`, `INV-RN-44` |
| **`INV-S-15`** | **Contrato de tasa (futuro):** C1 consulta la tasa con el módulo activo e inactivo. | Recibe porcentaje sin montos, o "no disponible". | `INV-RF-69` |
| **`INV-S-16`** | **Aislamiento:** usuario de otra organización consulta una operación `inv_`. | Hereda `S01` del núcleo: 0 filas y acceso auditado. | `NUC-RNF-14`, `NUC-I-01` |
| **`INV-S-17`** | **Impuesto pagado anulado y retención de 10 años:** el Dueño registra una retención CAVALI de 2026 con constancia, la anula por error de monto y la vuelve a registrar; luego intenta borrarla y da de baja el negocio de inversiones. | La anulada queda visible en el historial con motivo y no suma; no existe borrado; tras la baja, los registros y la constancia siguen hasta `conservar_hasta` = 31/12/2036; el historial muestra 10 años. | `INV-RF-76`, `INV-RN-49`, `INV-I-09`, `INV-RNF-07` |

---

## Apéndice D. Resolución de Inconsistencias y Temas Pendientes Acotados

### D.1 Inconsistencias del análisis resueltas en este SRS

| # | Inconsistencia | Resolución en el SRS v1.0 |
|:-:|----------------|---------------------------|
| **1** | El issue pide INV-RF-60 a 69 y 86, pero el análisis tiene además INV-RF-70 a 75 (pedidos del cliente en la PPT y en la ronda 2). | Se especifican **todos** (`60`–`74`, el nuevo `76` y, como futuros, `75` y `86`) para no dejar fuera lo confirmado por el cliente. |
| **2** | El issue pide un "contrato de publicación de tasa ponderada hacia C1-P-09", pero C1 ya no la usa (`C1-RN-49`) e `INV-RF-69` es W/Futuro. | Se especifica el **contrato** (consulta, evento y reglas) como futuro; C1-P-09 sigue con la tasa manual en etapa 2 (`INV-D-09`). |
| **3** | `INV-RF-68` dice "activar por organización"; el núcleo activa módulos por negocio (`NUC-D-01`). | Negocio dedicado "Inversiones" por organización (`INV-D-02`). |
| **4** | El análisis dice que el módulo "no se mezcla con Finanzas", pero el núcleo tiene un tipo de cuenta `inversion` en `K4`. | El módulo no usa `K4` (`INV-D-03`); la cuenta `inversion` del núcleo queda para negocios operativos. |
| **5** | El dominio (§2.3) y `INV-C5` hablaban de un "total" único; el cliente pidió S/ y US$ por separado. | Todo por moneda (`INV-RN-36`, `INV-I-03`). |
| **6** | `NUC-Q-39` propone para la tarjeta un "rendimiento ponderado" único. | La tarjeta `E2` muestra un valor **por moneda** (`INV-C5`). Se debe ajustar el default de `NUC-Q-39` en el SRS del núcleo. |
| **7** | `07-fases` decía "se valoriza con el último precio ingresado", contra `INV-RN-34`. | No hay valorización; el precio manual solo dispara la alerta (`INV-D-07`). |
| **8** | `04-procesos` decía que C1-P-09 usa la tasa ponderada. | Superado por `C1-RN-49`; ver punto 2. |
| **9** | `INV-C4` solo cubría una compra y una venta ("compro a x, vendo a y"). | Se agrega la posición a costo promedio con fecha promedio y atribución proporcional de dividendos (`INV-RN-43`); en el caso simple da el mismo resultado que el método del cliente. |
| **10** | El ejemplo de la reunión (costo real 3.84 sobre 3.74, ~2.7 %) no coincide con las pólizas reales (~0.6 %). | Se reemplaza por ejemplos calculados con las tasas de las pólizas reales (`INV-C4`); el de la reunión queda solo como ilustración en el análisis. |
| **11** | El ranking incluía "bolsa" sin decir con qué rendimiento, si no se valoriza. | Bolsa entra con su rendimiento anual **realizado** de los últimos 12 meses (`INV-RN-45`). |
| **12** | El análisis presentaba las dos pólizas del piloto como compra y venta de la misma posición (pérdida de −S/ 1,424.35). | La venta (09/01/2026) es **anterior** a la compra (27/10/2026): no son un par. Se usan solo para verificar los costos (`INV-C3`); el ejemplo de resultado se rehízo (`INV-C6`). |
| **13** | El análisis proponía un reporte tributario con impuesto estimado (tasa 5 %, deducción en UIT, pérdidas por recompra). | **Decisión del equipo (29/Dic/2026):** no se calcula el impuesto; resumen anual + registro de impuestos pagados con historial de 10 años (`INV-D-10`, `INV-RF-67`, `INV-RF-76`). |
| **14** | El análisis proponía un tarifario por SAB que propone todos los costos. | **Decisión del equipo (29/Dic/2026):** los costos variables se copian de la póliza y los fijos se calculan (`INV-D-05`); el tarifario pasa a futuro (`INV-RF-75`, W). |

### D.2 Puntos acotados pendientes *(no bloquean el incremento INV-1)*

| ID | Punto por confirmar | Default aplicado en el SRS v1.0 | Cuándo y con quién |
|----|---------------------|---------------------------------|--------------------|
| ~~`INV-Q-43`~~ | ~~Tipo de cambio para expresar en soles las operaciones en dólares en el reporte tributario.~~ | **Resuelta por el equipo (29/Dic/2026):** las operaciones en dólares se quedan en dólares (`INV-RN-48`); el contador convierte al declarar. | Confirmar con el contador que la sección en dólares del resumen anual le sirve tal cual. |
| **`INV-Q-45`** | Mínimo de la comisión SAB del piloto, tramos y si hace day trading. | **Ya no bloquea:** los costos variables se copian de la póliza (`INV-D-05`). Solo sirve para el tarifario futuro (`INV-RF-75`). | Cliente, cuando se priorice `INV-RF-75`. |
| **`INV-Q-46`** | Diferencias de 1–2 céntimos en la póliza de compra; significado de "0-.02745 %" y del fondo de liquidación. | Redondeo por concepto; corrección manual con la póliza. | Cliente o su SAB. |
| **`INV-Q-47`** | Precio de referencia de la alerta de ±5 %: cierre anterior registrado o precio de compra. | Cierre anterior; si no hay, precio de bolsa promedio de compra (`INV-RN-44`). | Cliente, al validar el prototipo. |
| **`INV-Q-48`** | Confirmar el costo promedio ponderado y la atribución proporcional de dividendos en ventas parciales. | `INV-RN-43`. | Cliente (con un ejemplo de dos compras) y contador. |
| **`INV-Q-49`** | ¿El Dueño delegará la digitación de pólizas o saldos al analista? | Sin acceso por defecto; permiso `CONF` de solo registro. | Cliente. |
| ~~`INV-Q-50`~~ | ~~Tratamiento tributario: tasa efectiva, deducción anual en UIT, pérdidas por recompra en 30 días y costo computable.~~ | **Descartada (29/Dic/2026):** el sistema no calcula el impuesto (`INV-D-10`). | — |
| **`INV-Q-51`** | ¿Dónde ve el cliente las retenciones que le hace CAVALI y sus constancias? ¿Tiene registrado en CAVALI el costo de sus acciones (si no, CAVALI retiene sobre el precio total)? | El Dueño registra a mano cada retención o un total por año (`INV-RF-76`); el módulo no se conecta con CAVALI. | Cliente, antes de liberar `INV-RF-76`. |
| **`NUC-Q-39`** | Métrica de la tarjeta de inversiones en el Holding View. | Rendimiento ponderado de renta fija y anual realizado de bolsa, **por moneda**. | Cliente, al iniciar la etapa 2. |
