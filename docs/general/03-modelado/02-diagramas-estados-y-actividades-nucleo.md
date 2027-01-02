# Diagramas de Estados y de Actividades — Núcleo SaaS y Motor de Cobro Recurrente

| Atributo | Valor |
|----------|-------|
| **Documento** | `MOD-NUC-02` |
| **Versión** | 1.0 |
| **Fecha** | 2026-12-31 |
| **Issue** | `FIN-7` |
| **Alcance** | Ciclos de vida de las entidades con estado y flujos principales del núcleo (`nuc_`) y del motor (`mcr_`) |
| **Fuentes normativas** | [SRS del Núcleo](../02-srs/01-srs-nucleo-saas.md) §3.2 (diagramas de estado y casos de uso) y [Especificación del Motor](../02-srs/02-especificacion-motor-cobro-recurrente.md) §3.1, §5.2 |
| **Documento complementario** | [01. Modelo de dominio y ERD](01-modelo-dominio-y-erd-nucleo.md) |

---

## Índice

1. [Cómo leer este documento](#1-cómo-leer-este-documento)
2. [Diagramas de estados](#2-diagramas-de-estados)
3. [Diagramas de actividades](#3-diagramas-de-actividades)
4. [Resumen: qué tabla guarda cada estado](#4-resumen-qué-tabla-guarda-cada-estado)

---

## 1. Cómo leer este documento

- **Diagrama de estados:** muestra por qué estados pasa **una** entidad y qué evento la hace cambiar. El estado se guarda
  en la columna `estado` de su tabla ([documento 01](01-modelo-dominio-y-erd-nucleo.md)).
- **Diagrama de actividades:** muestra los **pasos de un proceso** que recorre varias tablas, con sus decisiones. Mermaid
  no tiene un tipo "actividad", así que se dibujan con `flowchart`: rombos para decisiones y rectángulos para acciones.
- **Origen de cada diagrama:**
  - *Tomado del SRS:* el diagrama ya existe en el SRS y se reproduce aquí con la tabla que guarda el estado.
  - `[PROPUESTO]`: el SRS nombra los estados en un caso de uso o un invariante, pero no dibuja el diagrama; se arma aquí y
    debe validarse en la revisión.
- **Estados terminales:** una entidad en estado terminal ya no cambia. Así se cumple `NUC-RN-01`: lo que deja de valer
  se anula o se cierra, no se borra.

---

## 2. Diagramas de estados

### 2.1 `nuc_negocio` — ciclo de vida del negocio

*Tomado del SRS núcleo §3.2.1 (`NUC-CU-02`).*

```mermaid
stateDiagram-v2
    [*] --> EnConfiguracion: "NUC-CU-02 inicia alta"
    EnConfiguracion --> Activo: "Plantilla, moneda y período inicial válidos (NUC-EV-01)"
    Activo --> Suspendido: "Suspensión administrativa o falta de pago SaaS"
    Suspendido --> Activo: "Reactivación autorizada"
    Activo --> DadoDeBaja: "NUC-P-18 solicitud de baja tras exportación"
    Suspendido --> DadoDeBaja: "Baja definitiva"
    DadoDeBaja --> [*]: "Conserva datos tributarios 10 años (NUC-RN-29)"
```

| Estado | Qué se puede hacer |
|--------|--------------------|
| `EnConfiguracion` | Solo administración y soporte cargan parámetros y la migración de Excel; la operación diaria está bloqueada. |
| `Activo` | Operación completa según permisos; el planificador diario incluye al negocio. |
| `Suspendido` | Solo lectura y exportación para el Dueño; no admite cobros ni movimientos y pausa la generación automática. |
| `DadoDeBaja` | Terminal. Los datos tributarios se conservan bloqueados hasta `conservar_hasta`. |

### 2.2 `nuc_obligacion` — ciclo de vida de una deuda

*Tomado del SRS núcleo §3.2.4.*

```mermaid
stateDiagram-v2
    [*] --> Pendiente: "Emisión manual o E1 (NUC-EV-04)"
    Pendiente --> Parcial: "Pago verificado con 0 < aplicado < monto"
    Pendiente --> Vencida: "vence_en superado sin pago total (NUC-EV-06)"
    Pendiente --> Pagada: "Pago verificado deja saldo = 0 (NUC-EV-07)"
    Pendiente --> Anulada: "Anulación auditada sin pagos aplicados"
    Parcial --> Vencida: "vence_en superado con saldo > 0"
    Parcial --> Pagada: "Saldo llega a cero (NUC-EV-07)"
    Vencida --> Parcial: "Pago parcial verificado"
    Vencida --> Pagada: "Liquidación total del saldo"
    Vencida --> Anulada: "Baja definitiva (ej. incobrable por Dueño; estado terminal)"
    Pagada --> [*]
    Anulada --> [*]
```

**Regla del modelo:** el estado y el `saldo` solo cambian cuando se **verifica** un pago (`NUC-I-04`); un pago
`PorVerificar` no reduce el saldo. `saldo` nunca baja de cero (`NUC-I-03`).

### 2.3 `nuc_pago` — ciclo de vida de un pago

*Tomado del SRS núcleo §3.2.4.*

```mermaid
stateDiagram-v2
    [*] --> PorVerificar: "NUC-CU-09 Pago + comprobante registrados"
    PorVerificar --> Verificado: "Lote aprobado + inserta Movimiento (NUC-EV-09)"
    PorVerificar --> Rechazado: "Comprobante inválido (NUC-EV-10)"
    Verificado --> Revertido: "Reversa en período abierto con Movimiento compensatorio (NUC-EV-10)"
    Rechazado --> [*]
    Revertido --> [*]
```

**Regla del modelo:** `Revertido` no borra el movimiento original: inserta otro movimiento con `revierte_a`
(`NUC-I-06`) y solo es posible si el período sigue `Abierto` (`NUC-I-05`).

### 2.4 `nuc_lote_verificacion` — aprobación humana de pagos `[PROPUESTO]`

*Estados derivados de `NUC-CU-10` y `E4`; el SRS no dibuja el diagrama.*

```mermaid
stateDiagram-v2
    [*] --> PorVerificar: "Se agrupan pagos por_pago o por_cierre_de_caja"
    PorVerificar --> Verificado: "Verificador con finanzas.verificar_pago aprueba (NUC-I-15)"
    PorVerificar --> Rechazado: "Verificador rechaza el comprobante o el arqueo"
    Verificado --> [*]
    Rechazado --> [*]
```

Al pasar a `Verificado`, el lote cambia a `Verificado` todos sus pagos e inserta sus movimientos en la misma transacción.

### 2.5 `nuc_periodo` — mes contable

*Tomado del SRS núcleo §3.2.4 (`NUC-CU-14`).*

```mermaid
stateDiagram-v2
    [*] --> Abierto: "Apertura mensual del negocio"
    Abierto --> EnCierre: "Dueño inicia cierre"
    EnCierre --> Abierto: "Falla condición núcleo o E3"
    EnCierre --> Cerrado: "Todas las condiciones pasan (NUC-I-11; definitivo)"
    Cerrado --> [*]
```

**Regla del modelo:** un período `Cerrado` no se reabre (`NUC-RN-11`). Si se cobra una deuda de un mes cerrado, el
movimiento entra en el período abierto actual.

### 2.6 `nuc_tarea` — encargo entre personas

*Tomado del SRS núcleo §3.2.6.*

```mermaid
stateDiagram-v2
    [*] --> Pendiente: "Asignación creada"
    Pendiente --> EnCurso: "Responsable inicia ejecución"
    EnCurso --> PorAprobar: "Responsable marca completada (evidencia opcional)"
    PorAprobar --> EnCurso: "Asignador o Dueño devuelve/rechaza con comentario"
    PorAprobar --> Cerrada: "Asignador o Dueño aprueba (NUC-I-09, NUC-RN-28)"
    Pendiente --> Cancelada: "Asignador o Dueño anula tarea"
    EnCurso --> Cancelada: "Asignador o Dueño anula tarea"
    PorAprobar --> Cancelada: "Asignador o Dueño cancela antes de cerrar"
    Cerrada --> [*]
    Cancelada --> [*]
```

### 2.7 `nuc_solicitud_aprobacion` — permiso del Dueño

*Tomado del SRS núcleo §3.2.6 (`NUC-CU-11`).*

```mermaid
stateDiagram-v2
    [*] --> Pendiente: "ReglaAprobacion disparada"
    Pendiente --> Aprobada: "Aprobador (!= solicitante, NUC-I-10) autoriza"
    Pendiente --> Rechazada: "Aprobador rechaza con motivo"
    Pendiente --> Retirada: "Solicitante retira antes de resolución"
    Aprobada --> [*]
    Rechazada --> [*]
    Retirada --> [*]
```

### 2.8 `nuc_alerta` — aviso

*Tomado del SRS núcleo §3.2.7 (`NUC-CU-19`).*

```mermaid
stateDiagram-v2
    [*] --> Abierta: "ReglaAlerta o evento disparado"
    Abierta --> Vista: "Destinatario abre la alerta"
    Abierta --> Escalada: "Transcurre escalar_tras sin atención (NUC-EV-14)"
    Vista --> Escalada: "Transcurre escalar_tras sin resolución"
    Abierta --> Atendida: "Usuario marca atendida o evento resolutorio"
    Vista --> Atendida: "Usuario marca atendida o evento resolutorio"
    Escalada --> Atendida: "Dueño o responsable resuelve"
    Atendida --> [*]
```

### 2.9 `nuc_notificacion` — envío por un canal `[PROPUESTO]`

*Estados derivados de `NUC-CU-21`; el SRS no dibuja el diagrama.*

```mermaid
stateDiagram-v2
    [*] --> Pendiente: "Se crea por cada canal configurado"
    Pendiente --> Enviada: "El adaptador confirma la entrega"
    Pendiente --> Pendiente: "Falla temporal: intentos + 1 y reintento"
    Pendiente --> Fallida: "Se agotan los reintentos (la alerta sigue visible en app)"
    Enviada --> [*]
    Fallida --> [*]
```

### 2.10 `nuc_acceso_soporte` — acceso temporal de soporte `[PROPUESTO]`

*Estados derivados de `NUC-CU-05` y `NUC-I-13`; se calculan con `hasta` y `revocado_en`, no se guardan en una columna.*

```mermaid
stateDiagram-v2
    [*] --> Vigente: "Dueño autoriza con motivo y fecha hasta"
    Vigente --> Expirado: "Se alcanza la fecha hasta"
    Vigente --> Revocado: "Dueño revoca antes de tiempo"
    Expirado --> [*]
    Revocado --> [*]
```

### 2.11 `nuc_outbox_evento` — despacho de eventos `[PROPUESTO]`

*Estados derivados de `E5` y `NUC-RNF-09`.*

```mermaid
stateDiagram-v2
    [*] --> Pendiente: "Se guarda en la misma transacción que el cambio"
    Pendiente --> Despachado: "El despachador lo entrega a los suscriptores"
    Pendiente --> Pendiente: "Falla temporal: reintento"
    Pendiente --> Fallido: "Se agotan los reintentos (queda para revisión)"
    Despachado --> [*]
```

### 2.12 `mcr_contrato_recurrente` — ciclo de vida del contrato

*Tomado de la especificación del motor §3.1.*

```mermaid
stateDiagram-v2
    [*] --> Borrador: "Alta inicial del contrato"
    Borrador --> Vigente: "Activar contrato (tiene titular_pagador + tarifa inicial)"
    Borrador --> Cancelado: "Anulado antes de iniciar vigencia"
    Vigente --> PorVencer: "Faltan <= dias_aviso_renovacion para fecha_fin (E6)"
    Vigente --> Rescindido: "Terminación anticipada autorizada (cesa emisión)"
    PorVencer --> Renovado: "Se crea contrato sucesor o adenda de extensión"
    PorVencer --> Finalizado: "Llega a fecha_fin sin renovación"
    PorVencer --> Rescindido: "Terminación anticipada autorizada"
    Renovado --> [*]
    Finalizado --> [*]
    Rescindido --> [*]
    Cancelado --> [*]
```

| Estado | Emite obligaciones | Admite nueva tarifa futura |
|--------|:------------------:|:--------------------------:|
| `Borrador` | No | Sí |
| `Vigente` | Sí | Sí |
| `PorVencer` | Sí | Sí |
| `Renovado`, `Finalizado`, `Rescindido`, `Cancelado` | No | No (terminales, solo lectura) |

---

## 3. Diagramas de actividades

### 3.1 Alta de un negocio con plantilla y módulos (`NUC-CU-02`)

*Tablas: `nuc_negocio`, `nuc_plantilla`, `nuc_activacion`, `nuc_periodo`, `nuc_outbox_evento`.*

```mermaid
flowchart TD
    A(["Inicio: Administrador elige la organización"]) --> B["Ingresa nombre, moneda base y plantilla"]
    B --> C["Crea nuc_negocio en EnConfiguracion"]
    C --> D{"¿Los módulos requeridos y sus dependencias están publicados?"}
    D -- No --> E["Rechaza la activación con el detalle de lo que falta"]
    E --> B
    D -- Sí --> F["Inserta una nuc_activacion por módulo y versión"]
    F --> G["Carga parámetros iniciales y migración de Excel"]
    G --> H["Crea el primer nuc_periodo Abierto"]
    H --> I["Pasa el negocio a Activo"]
    I --> J["Guarda NUC-EV-01 negocio.activado en nuc_outbox_evento"]
    J --> K(["Fin"])
```

### 3.2 Registro y verificación de un pago (`NUC-CU-09` y `NUC-CU-10`)

*Tablas: `nuc_pago`, `nuc_documento`, `nuc_comprobante_pago`, `nuc_aplicacion`, `nuc_lote_verificacion`,
`nuc_movimiento`, `nuc_obligacion`, `nuc_outbox_evento`.*

```mermaid
flowchart TD
    A(["Inicio: el inquilino envía su voucher"]) --> B["Analista sube el voucher a nuc_documento y se calcula su hash"]
    B --> C{"¿El hash ya existe en la organización?"}
    C -- Sí --> D["Advierte posible duplicado (no bloquea)"]
    C -- No --> E["Registra nuc_pago PorVerificar con cuenta, monto y tipo_imputacion; la moneda es la de la cuenta (MOD-D-12)"]
    D --> E
    E --> F{"¿Tipo de imputación?"}
    F -- aplicacion_obligaciones --> G["Inserta nuc_aplicacion por cada deuda de la misma moneda; la suma no supera el monto (NUC-I-02)"]
    F -- cobro_directo --> H["Exige categoría y centro de costo en el pago"]
    F -- saldo_a_favor --> I["Deja el monto como crédito pendiente"]
    G --> J["Agrupa el pago en un nuc_lote_verificacion"]
    H --> J
    I --> J
    J --> K{"¿El verificador es distinto de quien registró? (NUC-I-15)"}
    K -- No, y no hay autoverificación --> L["Bloquea la verificación"]
    K -- Sí --> M{"¿El período está Abierto? (NUC-I-05)"}
    M -- No --> N["Rechaza: registrar en el período abierto actual"]
    M -- Sí --> O{"¿El comprobante es válido?"}
    O -- No --> P["Pago y lote pasan a Rechazado; no nace movimiento"]
    O -- Sí --> Q["Pago y lote pasan a Verificado"]
    Q --> R["Inserta un nuc_movimiento por aplicación (o uno por el cobro directo)"]
    R --> S["Reduce el saldo de cada nuc_obligacion: Parcial o Pagada"]
    S --> T["Guarda pago.verificado y obligacion.pagada en nuc_outbox_evento"]
    T --> U(["Fin"])
    P --> U
```

### 3.3 Ronda diaria y emisión periódica de cuotas (`NUC-CU-20` y `MCR-RF-05`)

*Tablas: `nuc_trabajo_programado`, `mcr_concepto_recurrente`, `mcr_tarifa_vigencia`, `mcr_registro_emision_periodo`,
`nuc_obligacion`, `nuc_alerta`, `nuc_notificacion`.*

```mermaid
flowchart TD
    A(["Inicio: planificador 06:00, por cada negocio Activo"]) --> B["SET LOCAL app.organizacion_id de esa organización"]
    B --> C{"¿Ya existe nuc_trabajo_programado de hoy para este trabajo?"}
    C -- Sí --> Z(["Fin: no repite"])
    C -- No --> D["Lista los conceptos activos de contratos Vigente o PorVencer"]
    D --> E{"¿El concepto ya tiene mcr_registro_emision_periodo para este período?"}
    E -- Sí --> D
    E -- No --> F["Resuelve la última mcr_tarifa_vigencia con vigente_desde <= inicio del período"]
    F --> G["Calcula vence_en con la regla de mes corto (MCR-RN-04)"]
    G --> H["Crea nuc_obligacion a nombre del titular_pagador"]
    H --> I["Inserta mcr_registro_emision_periodo (UNIQUE concepto_id, periodo)"]
    I --> D
    D --> J["Ejecuta trabajos E6: contratos por vencer e incrementos programados"]
    J --> K["Evalúa deudas por vencer y vencidas según nuc_regla_alerta"]
    K --> L["Crea nuc_alerta y una nuc_notificacion por canal"]
    L --> M["Registra el resultado en nuc_trabajo_programado"]
    M --> Z2(["Fin"])
```

### 3.4 Cambio de tarifa de un contrato (`MCR-RF-03` y `MCR-RF-04`)

*Tablas: `mcr_tarifa_vigencia`, `mcr_regla_incremento_programado`, `nuc_documento`, `nuc_registro_auditoria`.*

```mermaid
flowchart TD
    A(["Inicio: se pacta un nuevo monto o llega un incremento programado"]) --> B{"¿El contrato está Vigente o PorVencer?"}
    B -- No --> X["No admite nueva tarifa (estado terminal)"]
    B -- Sí --> C["Define monto, moneda, vigente_desde y motivo"]
    C --> D{"¿Ya existe una tarifa con ese vigente_desde? (MCR-I-01)"}
    D -- Sí --> E["Rechaza: elegir otra fecha de vigencia"]
    D -- No --> F["Adjunta el documento de sustento (opcional) en nuc_documento"]
    F --> G["INSERTA una nueva fila en mcr_tarifa_vigencia"]
    G --> H["Las tarifas y cuotas anteriores quedan intactas (MCR-I-02)"]
    H --> I["Registra el cambio en nuc_registro_auditoria"]
    I --> J(["Fin: desde vigente_desde se emiten cuotas con el nuevo monto"])
```

### 3.5 Fondo de terceros: garantía recibida y devuelta (`NUC-CU-13` y `MCR-RF-09`)

*Tablas: `mcr_garantia_vinculada`, `nuc_fondo_terceros`, `nuc_movimiento`.*

```mermaid
flowchart TD
    A(["Inicio: el inquilino entrega la garantía"]) --> B["Se verifica el pago como cualquier otro"]
    B --> C["Crea nuc_fondo_terceros con el contacto dueño del dinero"]
    C --> D["Inserta nuc_movimiento clase fondo_terceros, categoria_id NULL"]
    D --> E["Enlaza mcr_garantia_vinculada con el fondo"]
    E --> F["El P&L no lo cuenta: solo suma clases ingreso y egreso"]
    F --> G{"¿El contrato termina?"}
    G -- No --> F
    G -- Sí --> H{"¿Hay deudas pendientes del inquilino?"}
    H -- Sí --> I["Aplica parte del fondo a la deuda con asiento documentado"]
    H -- No --> J["Devuelve el saldo con nuc_movimiento fondo_terceros negativo"]
    I --> J
    J --> K{"¿saldo_disponible >= 0?"}
    K -- No --> L["Rechaza: no se puede devolver más de lo recibido"]
    K -- Sí --> M(["Fin"])
```

### 3.6 Cierre mensual del período (`NUC-CU-14`)

*Tablas: `nuc_periodo`, `nuc_pago`, `mcr_registro_emision_periodo` (condición `E3` del motor),
`nuc_registro_auditoria`, `nuc_outbox_evento`.*

```mermaid
flowchart TD
    A(["Inicio: el Dueño pide cerrar YYYY-MM"]) --> B["El período pasa a EnCierre"]
    B --> C{"¿Quedan pagos PorVerificar del mes?"}
    C -- Sí --> R["Vuelve a Abierto con la lista de pendientes"]
    C -- No --> D{"¿Pasan todas las condiciones E3 de los módulos activos?"}
    D -- No --> R
    D -- Sí --> E["El período pasa a Cerrado (definitivo)"]
    E --> F["Registra el cierre en nuc_registro_auditoria"]
    F --> G["Guarda NUC-EV-13 periodo.cerrado en nuc_outbox_evento"]
    G --> H(["Fin"])
    R --> I(["Fin: el Dueño corrige y vuelve a intentar"])
```

La condición `E3` del motor (`mcr.cuotas_del_periodo_emitidas`) verifica que ningún contrato vigente del mes quede sin
su `mcr_registro_emision_periodo` (SRS motor §5.1).

### 3.7 Egreso con aprobación del Dueño (`NUC-CU-11`)

*Tablas: `nuc_regla_aprobacion`, `nuc_solicitud_aprobacion`, `nuc_obligacion` o `nuc_pago`, `nuc_movimiento`.*

```mermaid
flowchart TD
    A(["Inicio: el operador registra un gasto con monto, categoría y sustento"]) --> B{"¿Alguna nuc_regla_aprobacion aplica?"}
    B -- No --> F["K4 registra la obligación o el pago del egreso"]
    B -- Sí --> C["Crea nuc_solicitud_aprobacion Pendiente"]
    C --> D{"¿El aprobador, distinto del solicitante, aprueba?"}
    D -- Rechaza --> E(["Fin: Rechazada con motivo"])
    D -- Aprueba --> F
    F --> G["Sigue el flujo normal de verificación y nace el nuc_movimiento"]
    G --> H(["Fin"])
```

---

## 4. Resumen: qué tabla guarda cada estado

| Tabla | Columna | Estados | Terminales | Origen del diagrama |
|-------|---------|---------|------------|---------------------|
| `nuc_negocio` | `estado` | EnConfiguracion, Activo, Suspendido, DadoDeBaja | DadoDeBaja | SRS núcleo §3.2.1 |
| `nuc_obligacion` | `estado` | Pendiente, Parcial, Vencida, Pagada, Anulada | Pagada, Anulada | SRS núcleo §3.2.4 |
| `nuc_pago` | `estado` | PorVerificar, Verificado, Rechazado, Revertido | Rechazado, Revertido | SRS núcleo §3.2.4 |
| `nuc_lote_verificacion` | `estado` | PorVerificar, Verificado, Rechazado | Verificado, Rechazado | `[PROPUESTO]` desde `NUC-CU-10` |
| `nuc_periodo` | `estado` | Abierto, EnCierre, Cerrado | Cerrado | SRS núcleo §3.2.4 |
| `nuc_tarea` | `estado` | Pendiente, EnCurso, PorAprobar, Cerrada, Cancelada | Cerrada, Cancelada | SRS núcleo §3.2.6 |
| `nuc_solicitud_aprobacion` | `estado` | Pendiente, Aprobada, Rechazada, Retirada | Aprobada, Rechazada, Retirada | SRS núcleo §3.2.6 |
| `nuc_alerta` | `estado` | Abierta, Vista, Escalada, Atendida | Atendida | SRS núcleo §3.2.7 |
| `nuc_notificacion` | `estado` | Pendiente, Enviada, Fallida | Enviada, Fallida | `[PROPUESTO]` desde `NUC-CU-21` |
| `nuc_acceso_soporte` | calculado (`hasta`, `revocado_en`) | Vigente, Expirado, Revocado | Expirado, Revocado | `[PROPUESTO]` desde `NUC-CU-05` |
| `nuc_outbox_evento` | `estado` | Pendiente, Despachado, Fallido | Despachado | `[PROPUESTO]` desde `E5` |
| `mcr_contrato_recurrente` | `estado` | Borrador, Vigente, PorVencer, Renovado, Finalizado, Rescindido, Cancelado | Renovado, Finalizado, Rescindido, Cancelado | SRS motor §3.1 |
