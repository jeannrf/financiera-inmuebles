# Diccionario Semántico-Ontológico de Atributos — Núcleo SaaS y Motor de Cobro Recurrente

| Atributo | Valor |
|----------|-------|
| **Documento** | `MOD-NUC-03` |
| **Versión** | 1.0 |
| **Fecha** | 2027-01-02 |
| **Issue** | `FIN-7` — Diseño del Modelo Conceptual y ERD del Núcleo SaaS y Motores |
| **Alcance** | Significado de cada atributo de las tablas `nuc_` y `mcr_` dibujadas en el [doc 01](01-modelo-dominio-y-erd-nucleo.md) |
| **Fuente metodológica** | Reyna, T. *Modelado de Datos con Robustez y Estabilidad*. Universidad Nacional de Ingeniería (UNI). Solo se usan las partes que aplican a este modelo (ver §1.2). |
| **Documentos complementarios** | [01. Modelo de dominio y ERD](01-modelo-dominio-y-erd-nucleo.md) · [02. Diagramas de estados y actividades](02-diagramas-estados-y-actividades-nucleo.md) |

---

## Índice

1. [Para qué sirve este documento](#1-para-qué-sirve-este-documento)
2. [Taxonomía: qué clase de cosa es cada tabla](#2-taxonomía-qué-clase-de-cosa-es-cada-tabla)
3. [Atributos transversales](#3-atributos-transversales)
4. [Diccionario por contexto](#4-diccionario-por-contexto)
5. [Reglas de consistencia semántica](#5-reglas-de-consistencia-semántica)
6. [Hallazgos del análisis y su efecto en el modelo](#6-hallazgos-del-análisis-y-su-efecto-en-el-modelo)

---

## 1. Para qué sirve este documento

El ERD del [doc 01](01-modelo-dominio-y-erd-nucleo.md) dice **qué columnas hay**. Este documento dice **qué significa
cada una**, para que el equipo, el cliente y quien programe entiendan lo mismo al leer `saldo`, `monto` o `moneda`. Un
modelo es **estable** cuando sus significados no cambian aunque cambien los datos; es **robusto** cuando ninguna
combinación de datos lo deja en un estado sin sentido. Las dos cosas salen de definir bien cada atributo.

### 1.1 Método: semántica → ontología → taxonomía

Se sigue la secuencia del libro:

1. **Semántica.** Para cada atributo se fija la tríada **objeto real – atributo – significado**. Ejemplo: el objeto
   real es *el dinero que hay en la cuenta BCP del negocio*, el atributo es `saldo` y el significado es *cuántos soles
   hay hoy en esa cuenta*.
2. **Ontología.** Se dice qué representa el atributo **en el negocio del cliente** y cómo se relaciona con otros
   conceptos: de dónde sale, qué regla lo gobierna y qué otro atributo depende de él.
3. **Taxonomía.** Con los significados claros, se clasifica cada tabla por la clase de cosa que guarda (§2).

Las plantillas de rubro cambian la **palabra** pero no el **significado**. `nuc_contacto` se muestra como "Inquilino" en
`1.1-inmobiliaria` y como "Cliente" en otro rubro, y en los dos casos es la misma persona. Por eso el diccionario
define el significado una sola vez, en el vocabulario del núcleo.

### 1.2 Qué se tomó del libro y qué no

| Concepto del libro | Qué dice | Dónde se aplica aquí |
|--------------------|----------|----------------------|
| Tríada semántica | Todo atributo une un objeto real con un significado. | Columna **SEMÁNTICA** del diccionario (§4). |
| Diccionario semántico-ontológico | Columnas ATRIBUTO, NATURALEZA, FORMATO, VALORES, SEMÁNTICA y ONTOLOGÍA. | Formato de todas las tablas de §3 y §4. |
| Naturaleza del atributo | Códigos, nombres, montos, numéricos, fechas, indicadores. | Columna **NAT.** (leyenda en §1.3). |
| Valores implícitos, explícitos y difusos | Un dominio se da por regla, por lista cerrada o por rango. | Columna **VALORES**. |
| Catálogo y parque | El catálogo define los tipos y el parque guarda las existencias. | §2.1. |
| Entidades normativas, ejecutivas y pasivas | Políticas y reglas; transacciones y eventos; productos, personas, personajes, canales e instrumentos. | §2.2. |
| Entidad cuenta: identificador, controlador y sintetizador | Una cuenta se identifica, controla un saldo y resume su situación en un estado. | §2.3 (`nuc_cuenta`, `nuc_obligacion`, `nuc_fondo_terceros`, `mcr_contrato_recurrente`). |
| Atributo estático y atributo dinámico | El dinámico cambia con cada evento: *valor actual = valor anterior + valor del evento*. | §3.4 (saldos). |
| Evento programado y evento ejecutado | Lo que debe pasar y lo que pasó se guardan por separado. | §2.4 (obligación ↔ pago). |
| Evento creador (*ticket*) | Un evento nace de tipo de servicio + evento de creación + fecha. | §2.4 (`mcr_registro_emision_periodo`). |
| Persona y personaje | La persona existe una vez; los papeles que cumple son personajes. | §2.5. |
| Políticas como relación "APLICA" | Una política dice qué combinaciones están permitidas. | §2.6. |
| Balance semántico | El significado de una entidad es la suma del significado de sus atributos; ni sobra ni falta ninguno. | §5 y hallazgos de §6. |
| Dependencia funcional semántica | Un atributo depende del significado de otro; de ahí salen las formas normales. | §3.3 (la moneda depende de la cuenta). |
| Identificador de una relación | Es la concatenación de los identificadores de las entidades que une. | §2.6 y `UNIQUE` del doc 01. |
| Unidad de medida | Un valor numérico solo tiene significado junto con su unidad. | **§3.3: la moneda es la unidad del monto.** |

**Lo que no se tomó:**

- La nomenclatura de abreviaturas del libro (`CTA-`, `TAB-` y similares). Se mantienen los prefijos del repositorio
  (`nuc_`, `mcr_`) para no contradecir el SRS ni el doc 01.
- La capacidad multimoneda con conversión que el libro describe para su metamodelo. Aquí solo se toma la idea de la
  **moneda como unidad**. El equipo decidió que el modelo **no convierte** (`MOD-D-12`).
- Los ejemplos propios del libro fuera de este dominio (otros rubros y productos). Solo se usa el método.

### 1.3 Cómo leer el diccionario

| Código NAT. | Naturaleza | Ejemplos |
|:-----------:|------------|----------|
| `CD` | **Código**: identifica algo, no se suma ni se lee como texto libre. | `id`, toda FK, `codigo`, `hash_sha256` |
| `NO` | **Nombre o descripción**: texto para personas. Los `JSONB` descriptivos también entran aquí. | `nombre`, `motivo`, `campos_adicionales` |
| `MT` | **Monto**: cantidad de dinero. **Siempre va con su moneda** (§3.3). | `monto`, `saldo`, `monto_desde` |
| `NU` | **Numérico** que no es dinero: cuenta, días, porcentaje, puntaje. | `intentos`, `dia_vencimiento`, `valor` |
| `FF` | **Fecha o fecha y hora**. | `vence_en`, `vigente_desde`, `creado_en` |
| `IN` | **Indicador o estado**: responde "¿en qué situación está?". | `estado`, `activo`, `sensible` |

| Tipo de valor | Cómo se escribe | Ejemplo |
|---------------|-----------------|---------|
| **Explícito** (lista cerrada) | `Exp:` y la lista | `Exp: PEN, USD` |
| **Implícito** (regla) | `Imp:` y la regla | `Imp: > 0` |
| **Difuso** (rango) | `Dif:` y el rango | `Dif: 1 a 31` |

**Regla para no repetir:** toda FK `<algo>_id` es `CD`, formato `UUID`, y su semántica es "identifica el `<algo>` al que
pertenece o al que apunta este registro". En §4 solo se listan las FK cuya ontología dice algo más que eso.

---

## 2. Taxonomía: qué clase de cosa es cada tabla

### 2.1 Catálogo y parque

El **catálogo** define **qué puede existir** (tipos, reglas, listas). El **parque** guarda **lo que existe** (este
contrato, este pago). Un error en el catálogo afecta a todo el parque que lo usa, por eso el catálogo cambia por
versión o por vigencia y nunca se corrige en el lugar.

| Catálogo global (lo publica el equipo) | Catálogo del cliente (lo ajusta el Dueño) | Parque (existencias del día a día) |
|-----------------------------------------|--------------------------------------------|-------------------------------------|
| `nuc_modulo`, `nuc_version_modulo`, `nuc_plantilla`, `nuc_permiso` | `nuc_cargo`, `nuc_cargo_permiso`, `nuc_categoria`, `nuc_centro_costo`, `nuc_parametro`, `nuc_regla_alerta`, `nuc_regla_aprobacion` | Todas las demás: organización, negocios, contactos, cuentas, períodos, obligaciones, pagos, movimientos, contratos, tarifas, documentos, tareas, alertas, registros técnicos |

La relación entre los dos es siempre una FK del parque al catálogo: un `nuc_movimiento` apunta a una `nuc_categoria`,
una `nuc_membresia` a un `nuc_cargo`, una `nuc_activacion` a una `nuc_version_modulo`.

### 2.2 Normativas, ejecutivas y pasivas

| Rol | Qué guarda | Tablas |
|-----|------------|--------|
| **Normativa** | Políticas, reglas y parámetros que dicen **qué se permite** y **cuánto vale**. | `nuc_parametro`, `nuc_regla_alerta`, `nuc_regla_aprobacion`, `nuc_cargo_permiso`, `nuc_activacion`, `nuc_membresia_negocio`, `nuc_suscripcion`, `nuc_plantilla`, `mcr_tarifa_vigencia`, `mcr_regla_incremento_programado` |
| **Ejecutiva: evento** | **Algo que pasó o debe pasar**, con su fecha. | `nuc_obligacion`, `nuc_pago`, `nuc_aplicacion`, `nuc_lote_verificacion`, `nuc_movimiento`, `nuc_solicitud_aprobacion`, `nuc_tarea`, `nuc_mensaje`, `nuc_alerta`, `nuc_notificacion`, `nuc_trabajo_programado`, `nuc_acceso_soporte`, `nuc_registro_auditoria`, `nuc_outbox_evento`, `mcr_registro_emision_periodo` |
| **Ejecutiva: transacción** | El **tipo** de evento. | No tiene tabla propia: son listas explícitas en la columna del evento (`nuc_movimiento.clase`, `nuc_pago.tipo_imputacion`, `nuc_outbox_evento.evento_tipo`, `nuc_trabajo_programado.codigo_trabajo`). |
| **Pasiva: persona** | Quien existe una sola vez. | `nuc_contacto`, `nuc_usuario`, `nuc_organizacion` |
| **Pasiva: personaje** | El papel que cumple una persona. | `nuc_papel_contacto`, `mcr_participante_contrato`, `nuc_membresia` |
| **Pasiva: producto** | Lo que se ofrece o se contrata. | `nuc_modulo`, `nuc_version_modulo`; `mcr_concepto_recurrente` (el servicio pactado en un contrato) |
| **Pasiva: cuenta** | Lo que controla un saldo (§2.3). | `nuc_cuenta`, `nuc_fondo_terceros`, `mcr_contrato_recurrente` (cuenta del servicio contratado) |
| **Pasiva: unidad e instrumento** | Dónde se organiza o se prueba lo que pasa. | `nuc_negocio`, `nuc_periodo`, `nuc_centro_costo`, `nuc_categoria`, `nuc_documento`, `nuc_comprobante_pago`, `nuc_calificacion_pago`, `mcr_garantia_vinculada` |

Los **canales** y los **instrumentos de pago** no tienen tabla: son listas explícitas (`nuc_notificacion.canal`,
`nuc_pago.medio`). Se vuelven tabla solo si un cliente necesita agregar los suyos.

### 2.3 Cuentas: identificador, controlador y sintetizador

El libro describe toda cuenta con tres bloques. Cuatro tablas del modelo tienen esa forma:

| Tabla | Identificador (quién es) | Controlador (cuánto) | Sintetizador (cómo está) |
|-------|--------------------------|----------------------|--------------------------|
| `nuc_cuenta` | `id`, `nombre`, `tipo`, **`moneda`** | Saldo = Σ `nuc_movimiento.monto` de la cuenta. Se calcula, no se guarda. | `activo` |
| `nuc_obligacion` | `id`, `contacto_id`, `concepto`, `sentido`, **`moneda`**, `vence_en` | `monto` (lo pactado) y `saldo` (lo que falta) | `estado`: `Pendiente`, `Parcial`, `Vencida`, `Pagada`, `Anulada` |
| `nuc_fondo_terceros` | `id`, `contacto_id` (dueño del dinero), `concepto`, **`moneda`** | `saldo_disponible` | Se deduce del saldo: con saldo o agotado |
| `mcr_contrato_recurrente` | `id`, `codigo`, `objeto_ref_*`, **`moneda`**, fechas | Lo que el contrato debe = Σ `saldo` de sus obligaciones en `K4`. Se calcula. | `estado`: `Borrador` … `Cancelado` |

En las cuatro, **la moneda está en el bloque identificador**. La moneda no es un dato más de la cuenta: dice en qué
unidad se mide todo su controlador. Por eso no se puede cambiar. Una cuenta que pasara de soles a dólares sería otra
cuenta, y su saldo anterior perdería el significado (§3.3).

### 2.4 Eventos programados, ejecutados y creadores

```mermaid
flowchart LR
    T["mcr_tarifa_vigencia<br/>(normativa: cuánto vale)"] --> E["mcr_registro_emision_periodo<br/>(evento creador: ticket)"]
    C["mcr_concepto_recurrente<br/>(producto contratado)"] --> E
    E --> O["nuc_obligacion<br/>(evento programado)"]
    P["nuc_pago<br/>(evento ejecutado)"] --> A["nuc_aplicacion<br/>(une programado y ejecutado)"]
    O --> A
    A --> M["nuc_movimiento<br/>(efecto en la cuenta)"]
```

- **Evento creador (*ticket*).** El libro forma el ticket con **tipo de servicio + evento de creación + fecha**. Aquí
  eso es `concepto_id` + la ronda de emisión + `periodo`, y por eso `UNIQUE (concepto_id, periodo)` es su
  identificador semántico. Si la ronda corre dos veces, el ticket ya existe y no se duplica la cuota (`MCR-I-03`).
- **Evento programado.** `nuc_obligacion` dice **lo que debe pasar**: cuánto, en qué moneda y para cuándo.
- **Evento ejecutado.** `nuc_pago` dice **lo que pasó**: cuánto entró, en qué cuenta y cuándo.
- **Unión.** `nuc_aplicacion` dice qué parte de lo ejecutado cumple qué parte de lo programado. Solo puede unir eventos
  de la **misma moneda**: un pago en dólares no cumple una deuda pactada en soles.

### 2.5 Persona y personaje

Una persona real se registra **una sola vez** por su documento (`nuc_contacto`, único por tipo y número de documento).
Lo que hace en el negocio son **personajes**:

| Persona | Personajes que puede tener | Dónde se guarda |
|---------|----------------------------|-----------------|
| `nuc_contacto` | cliente, proveedor, empleado | `nuc_papel_contacto` |
| `nuc_contacto` | titular pagador, co-ocupante, fiador o garante de un contrato | `mcr_participante_contrato` (con vigencia) |
| `nuc_usuario` | Dueño, Administrador, Analista… en una organización | `nuc_membresia` + `nuc_cargo` |

Así la misma persona puede ser inquilina en un contrato y fiadora en otro sin duplicarse, y su calificación de pago
(`nuc_calificacion_pago`) se calcula sobre la persona, no sobre cada papel.

### 2.6 Políticas "APLICA" e identificadores de relación

Una política "APLICA" dice qué combinaciones de dos cosas están permitidas. Su identificador es la concatenación de los
identificadores que une, y eso es exactamente el `UNIQUE` del doc 01:

| Política | Qué combina | Identificador (concatenación) |
|----------|-------------|-------------------------------|
| `nuc_cargo_permiso` | qué permisos **aplican** a un cargo | `cargo_id` + `permiso_codigo` |
| `nuc_membresia_negocio` | a qué negocios **aplica** una membresía | `membresia_id` + `negocio_id` |
| `nuc_activacion` | qué módulo **aplica** a un negocio | `negocio_id` + `modulo_codigo` |
| `nuc_aplicacion` | qué pago **aplica** a qué deuda | `pago_id` + `obligacion_id` |
| `mcr_tarifa_vigencia` | qué monto **aplica** a un concepto desde una fecha | `concepto_id` + `vigente_desde` |
| `nuc_periodo` | qué mes **aplica** a un negocio | `negocio_id` + `anio` + `mes` |
| Cuenta ↔ moneda | qué moneda **aplica** a una cuenta | Una sola por cuenta: `nuc_cuenta.moneda` fija (`MOD-D-12`) |

---

## 3. Atributos transversales

Se definen una vez y valen para toda tabla que los tenga.

### 3.1 Identidad y pertenencia

| ATRIBUTO | NAT. | FORMATO | VALORES | SEMÁNTICA | ONTOLOGÍA (NEGOCIO) |
|----------|:----:|---------|---------|-----------|---------------------|
| `id` | `CD` | `UUID` | `Imp:` único y generado por el sistema | Identifica el registro para siempre. | No tiene significado de negocio a propósito: así nunca hay que cambiarlo. El significado vive en los identificadores semánticos (`UNIQUE`) de §2.6. |
| `codigo` (catálogos globales) | `CD` | `VARCHAR` | `Imp:` único | Identifica una pieza del software con un nombre legible (`mcr`, `finanzas.ver_totales`). | Lo escribe el equipo y lo usan los módulos en su manifiesto; por eso es legible y no un UUID. |
| `organizacion_id` | `CD` | `UUID NOT NULL` | `Imp:` = `app.organizacion_id` de la sesión | Dice de qué cliente del SaaS es el registro. | Es la frontera absoluta: nada cruza de una organización a otra (`NUC-RN-20`). La política RLS compara esta columna. |
| `negocio_id` | `CD` | `UUID NOT NULL` | `Imp:` negocio de la misma organización | Dice a qué actividad económica pertenece el registro. | Cada negocio tiene su calendario y sus cuentas; un negocio atrasado no bloquea a otro (`NUC-D-12`). |
| `ref_tipo` + `ref_id` | `CD` | `VARCHAR` + `UUID` | `Exp:` tipos del catálogo `D1` (`mcr.contrato`, `c1.unidad`, `nuc.tarea`…) | Apunta a un registro de **otra capa** sin FK física. | Permite que el núcleo se relacione con motores y clústeres sin conocerlos (`NUC-D-13`). El servidor valida que el destino exista. |

### 3.2 Tiempo, vigencia y autoría

| ATRIBUTO | NAT. | FORMATO | VALORES | SEMÁNTICA | ONTOLOGÍA (NEGOCIO) |
|----------|:----:|---------|---------|-----------|---------------------|
| `creado_en` | `FF` | `TIMESTAMPTZ` | `Imp:` lo pone el servidor | Cuándo se registró el dato en el sistema. | No es cuándo pasó el hecho: eso es `fecha_operacion` o `vence_en`. La diferencia importa para auditar registros tardíos. |
| `creado_por` | `CD` | `UUID FK → nuc_usuario` | `Imp:` usuario de la sesión | Quién registró el dato. | Base de la segregación de funciones: quien registra no verifica (`NUC-I-15`). |
| `vigente_desde` | `FF` | `DATE` | `Imp:` no se repite para la misma cosa | Desde qué día manda este valor. | Es la forma de cambiar un **atributo estático** sin borrar su historia: el valor nuevo es una fila nueva (`NUC-RN-01`). El valor de un día es la última fila con `vigente_desde` ≤ ese día. |
| `vigente_hasta` | `FF` | `DATE` nulo | `Imp:` nulo = sigue vigente; si no, ≥ `vigente_desde` | Hasta qué día mandó el valor. | Solo se usa donde la vigencia se cierra (suscripción, participante); las tarifas no lo necesitan porque la siguiente fila cierra la anterior. |
| `estado` | `IN` | `VARCHAR` | `Exp:` lista propia de cada tabla (§4) | En qué etapa de su ciclo de vida está el registro. | Cada lista y sus transiciones están en el [doc 02](02-diagramas-estados-y-actividades-nucleo.md). Los estados terminales (`Cerrado`, `Pagada`, `Anulada`…) no vuelven atrás. |
| `activo` | `IN` | `BOOLEAN` | `Exp:` verdadero o falso | Si el registro se puede usar en operaciones nuevas. | Desactivar no borra: el registro sigue explicando la historia que lo usó. |

### 3.3 Moneda: la unidad de medida del monto

| ATRIBUTO | NAT. | FORMATO | VALORES | SEMÁNTICA | ONTOLOGÍA (NEGOCIO) |
|----------|:----:|---------|---------|-----------|---------------------|
| `monto` (y todo `MT`) | `MT` | `NUMERIC(14,2)` | `Imp:` > 0, salvo `nuc_movimiento.monto`, que lleva signo | Cuánto dinero, **medido en la `moneda` de su registro**. | Nunca se lee solo. `100.00` no es un hecho del negocio; `100.00 PEN` sí. |
| `moneda` | `CD` | `VARCHAR(3)` ISO 4217 | `Exp:` `PEN`, `USD` | **La unidad de medida** del monto. | Se fija en la cuenta o en el contrato y se hereda sin cambiar por toda la cadena (§2.4). |

**Semántica.** En el libro, una cantidad tiene significado solo junto con su **unidad de medida**, igual que `100` no
dice nada sin saber si son metros o kilos. El monto es la cantidad y la moneda es su unidad. De ahí salen tres reglas:

1. **Todo monto lleva su moneda**, en la misma fila o deducible sin ambigüedad de una fila de la que depende. Si no,
   falta un atributo y se rompe el **balance semántico** de la entidad. Esto encontró dos huecos (§6, `MOD-D-13`).
2. **Solo se suman montos de la misma unidad.** Un saldo, un total del tablero o un P&L que sumara soles con dólares no
   mediría nada. Por eso todo total sale **por moneda**.
3. **Una cuenta controla una sola unidad.** Su saldo es una suma de movimientos (§3.4), y esa suma solo tiene sentido si
   todos los movimientos están en la misma moneda. Por eso soles y dólares **no pueden entrar a una misma cuenta**.

**Ontología: por qué no hay tipo de cambio.** Un tipo de cambio no describe el dinero de la cuenta. Describe **otro
objeto real**: la cotización de un mercado en una fecha. Guardarlo dentro de un pago mezclaría en una fila atributos de
dos objetos distintos. Además ese valor varía cada día: un total convertido cambiaría según la fecha que se elija,
aunque no haya pasado nada en el negocio. Eso es justo lo contrario de un modelo **estable**. La decisión del equipo
(`MOD-D-12`) coincide con este análisis: el modelo no guarda tipo de cambio y nunca convierte.

**Dependencia funcional.** En `nuc_pago` y `nuc_movimiento`, la `moneda` depende de `cuenta_id` (cuenta → moneda). En
rigor es una dependencia transitiva, y la 3FN pediría guardarla solo en la cuenta. Se guarda de todos modos, a
propósito, por tres razones:

- La copia **no se puede desactualizar**: `nuc_cuenta.moneda` no cambia nunca y los movimientos no se editan. La
  anomalía de actualización que la 3FN previene no puede ocurrir.
- Cada registro inmutable se lee solo, sin unir tablas, durante los 10 años de conservación.
- Los totales por moneda se indexan directo (`GROUP BY moneda`).

Un trigger verifica en cada inserción que la copia coincida con la cuenta. En cambio `nuc_aplicacion.monto_aplicado` y
`mcr_registro_emision_periodo.monto_emitido` no llevan columna `moneda`: la primera la deduce de su pago y su
obligación, que deben coincidir, y la segunda de su tarifa.

### 3.4 Atributos dinámicos: los saldos

El libro distingue los atributos **estáticos** (describen y casi no cambian) de los **dinámicos** (cambian con cada
evento), y da la regla de los dinámicos: **valor actual = valor anterior + valor del evento**. En este modelo:

| Atributo dinámico | Regla | Evento que lo cambia | Condición de unidad |
|-------------------|-------|----------------------|---------------------|
| Saldo de `nuc_cuenta` (calculado) | saldo = saldo anterior + `movimiento.monto` (con signo) | `nuc_movimiento` | `movimiento.moneda = cuenta.moneda` |
| `nuc_obligacion.saldo` | saldo = saldo anterior − `aplicacion.monto_aplicado` | `nuc_aplicacion` verificada (y su reversa, que lo devuelve) | `pago.moneda = obligacion.moneda` |
| `nuc_fondo_terceros.saldo_disponible` | saldo = saldo anterior ± `movimiento.monto` de clase `fondo_terceros` | Recepción, devolución o aplicación del fondo | `fondo.moneda = cuenta.moneda` |
| `nuc_calificacion_pago.puntaje` | Se recalcula desde el historial de pagos | Pago verificado u obligación vencida | — (no es dinero) |

La última columna es la clave: **la suma "anterior + evento" solo tiene sentido si los dos están en la misma unidad**.
Esa es la razón semántica de los triggers de moneda del doc 01 (§5.5).

Los atributos **estáticos** que sí cambian (tarifa, parámetro, plan, papel en un contrato) no se sobrescriben: cambian
por **vigencia** (§3.2), y así la historia se conserva sin perder el significado del pasado.

---

## 4. Diccionario por contexto

Se listan los atributos propios de cada tabla. Los de §3 (`id`, `organizacion_id`, `negocio_id`, `ref_tipo`/`ref_id`,
`creado_en`, `creado_por`, `vigente_desde`/`vigente_hasta`, `activo`) y las FK simples no se repiten.

### 4.1 `K1` — Plataforma y catálogo

| ATRIBUTO | NAT. | FORMATO | VALORES | SEMÁNTICA | ONTOLOGÍA (NEGOCIO) |
|----------|:----:|---------|---------|-----------|---------------------|
| `nuc_organizacion.nombre` | `NO` | `VARCHAR` | `Imp:` obligatorio | Nombre con el que el cliente contrata el SaaS. | No es un contacto del directorio: es quien paga el SaaS y dueño de todos los datos. |
| `nuc_organizacion.estado` | `IN` | `VARCHAR` | `Exp:` `Activa`, `Suspendida`, `DadaDeBaja` | Si el cliente puede operar. | Suspender o dar de baja bloquea el uso, no borra datos. **No tiene moneda propia** (`MOD-D-12`). |
| `nuc_suscripcion.plan` | `CD` | `VARCHAR` | `Exp:` `fundador`, `regular` | Qué plan del SaaS tiene contratado. | Norma comercial del SaaS; cambia por vigencia, sin sobrescribir el plan anterior. |
| `nuc_negocio.nombre` | `NO` | `VARCHAR` | `Imp:` obligatorio | Nombre de la actividad económica. | Ej.: "Alquileres", "Bodega". Un dueño puede tener varios. |
| `nuc_negocio.moneda_base` | `CD` | `VARCHAR(3)` | `Exp:` `PEN`, `USD` | Moneda que se propone por defecto al crear cuentas, contratos y tarifas. | **No es la unidad de ningún total y no sirve para convertir** (`MOD-D-12`). Un negocio puede tener cuentas en las dos monedas, y cada una mide en la suya. |
| `nuc_negocio.zona_horaria` | `CD` | `VARCHAR` (IANA) | `Exp:` zonas IANA; hoy `America/Lima` | El reloj del negocio. | Define cuándo empieza el día y el mes: vencimientos, emisión de cuotas y cierre. |
| `nuc_negocio.plantilla_id` | `CD` | `UUID` nulo | `Imp:` versión publicada o nulo | Qué configuración de rubro usa. | Cambia palabras, campos extra y cargos base; no cambia significados (§1.1). |
| `nuc_negocio.estado` | `IN` | `VARCHAR` | `Exp:` `EnConfiguracion`, `Activo`, `Suspendido`, `DadoDeBaja` | En qué etapa está el negocio. | Solo un negocio `Activo` registra operaciones. |
| `nuc_modulo.tipo` | `CD` | `VARCHAR` | `Exp:` `motor`, `paquete`, `modulo_extra` | A qué capa pertenece la pieza. | Capa 2, Capa 3 o módulo extra. Cada capa se relaciona con el núcleo solo por `RefRegistro`. |
| `nuc_version_modulo.version` | `CD` | `VARCHAR` semver | `Imp:` única por módulo | Qué versión del software se publicó. | Permite activar una versión concreta y revertir. |
| `nuc_version_modulo.estado` | `IN` | `VARCHAR` | `Exp:` `Publicada`, `Retirada` | Si se puede activar. | Retirar no afecta a los negocios que ya la usan hasta que migren. |
| `nuc_plantilla.codigo` + `version` | `CD` | `VARCHAR` | `Imp:` únicos juntos; ej. `1.1-inmobiliaria` | Identifica una configuración de rubro y su versión. | Catálogo global: la publica el equipo. |
| `nuc_plantilla.vocabulario` | `NO` | `JSONB` | `Imp:` término del núcleo → término del rubro | Cómo se llama cada concepto en el rubro. | Sinonimia controlada: "Contacto" se muestra como "Inquilino", pero sigue siendo `nuc_contacto`. |
| `nuc_activacion.activado_en` / `desactivado_en` | `FF` | `TIMESTAMPTZ` | `Imp:` `desactivado_en` nulo = activo | Desde y hasta cuándo un módulo rige en un negocio. | Política "APLICA" módulo × negocio (§2.6). |

### 4.2 `K2` — Identidad y acceso

| ATRIBUTO | NAT. | FORMATO | VALORES | SEMÁNTICA | ONTOLOGÍA (NEGOCIO) |
|----------|:----:|---------|---------|-----------|---------------------|
| `nuc_usuario.correo` | `CD` | `VARCHAR` | `Imp:` único global | Identifica el login de una persona. | Identidad global: un usuario, varias organizaciones, sin duplicar su cuenta (`NUC-D-02`). |
| `nuc_usuario.password_hash` | `CD` | `VARCHAR` | `Imp:` hash, nunca la contraseña | Prueba de la contraseña. | El sistema nunca conoce la contraseña. |
| `nuc_cargo.nombre` | `NO` | `VARCHAR` | `Imp:` único por organización | Nombre del puesto: Dueño, Administrador, Analista. | **Tipo de personaje** interno: define qué puede hacer quien lo ocupa. |
| `nuc_cargo.origen` | `CD` | `VARCHAR` | `Exp:` `plantilla`, `personalizado` | De dónde salió el cargo. | Los de plantilla vienen con el rubro; el Dueño puede ajustarlos o crear otros. |
| `nuc_permiso.codigo` | `CD` | `VARCHAR` | `Imp:` único; ej. `finanzas.ver_totales` | Una acción que se puede permitir. | Lo declara cada módulo en su manifiesto `D2`. |
| `nuc_membresia.alcance` | `CD` | `VARCHAR` | `Exp:` `organizacion`, `negocios` | Dónde trabaja el usuario. | Si es `negocios`, la lista está en `nuc_membresia_negocio`. La membresía es el **personaje** del usuario en la organización. |
| `nuc_acceso_soporte.desde` / `hasta` | `FF` | `TIMESTAMPTZ` | `Imp:` `hasta` obligatorio y posterior a `desde` | Ventana en que el equipo de soporte puede ver datos del cliente. | Es la única excepción a la frontera de la organización, y siempre tiene fin. |
| `nuc_acceso_soporte.motivo` | `NO` | `VARCHAR` | `Imp:` obligatorio | Para qué se pidió el acceso. | Lo autoriza el Dueño (`autorizado_por`) y queda auditado. |
| `nuc_acceso_soporte.revocado_en` | `FF` | `TIMESTAMPTZ` nulo | `Imp:` nulo = no revocado | Si el Dueño cortó el acceso antes de tiempo. | El acceso termina en lo que ocurra primero, `hasta` o `revocado_en`. |

### 4.3 `K3` — Directorio

| ATRIBUTO | NAT. | FORMATO | VALORES | SEMÁNTICA | ONTOLOGÍA (NEGOCIO) |
|----------|:----:|---------|---------|-----------|---------------------|
| `nuc_contacto.tipo_persona` | `CD` | `VARCHAR` | `Exp:` `natural`, `juridica` | Si es una persona o una empresa. | Define qué documento corresponde. |
| `nuc_contacto.tipo_documento` + `numero_documento` | `CD` | `VARCHAR` | `Exp:` `DNI`, `RUC`, `CE`; `Imp:` únicos juntos por organización | **Identificador semántico de la persona.** | Una persona real existe una sola vez por organización (§2.5). |
| `nuc_contacto.nombre_completo` | `NO` | `VARCHAR` | `Imp:` obligatorio | Cómo se llama la persona o empresa. | Dato personal: solo lo ve la organización dueña (`NUC-RN-20`). |
| `nuc_contacto.campos_adicionales` | `NO` | `JSONB` | `Imp:` válido según el JSON Schema de la plantilla | Datos propios del rubro. | El núcleo no los interpreta; los define la plantilla. |
| `nuc_papel_contacto.papel` | `CD` | `VARCHAR` | `Exp:` `cliente`, `proveedor`, `empleado` | Qué papel cumple la persona en un negocio. | **Personaje**: una misma persona puede tener varios papeles. |
| `nuc_calificacion_pago.puntaje` | `NU` | numérico | `Imp:` calculado, no se digita | Qué tan puntual paga la persona. | **Sintetizador dinámico** de la persona: se recalcula con cada pago u obligación vencida (§3.4). |
| `nuc_calificacion_pago.nivel` | `IN` | `VARCHAR` | `Exp:` niveles del SRS | El puntaje resumido en una palabra. | Sirve para decidir, por ejemplo, si se pide garantía. |
| `nuc_calificacion_pago.calculado_en` | `FF` | `TIMESTAMPTZ` | `Imp:` lo pone el servidor | A qué momento corresponde la calificación. | Una calificación sin fecha no dice si está al día. |

### 4.4 `K4` — Finanzas

| ATRIBUTO | NAT. | FORMATO | VALORES | SEMÁNTICA | ONTOLOGÍA (NEGOCIO) |
|----------|:----:|---------|---------|-----------|---------------------|
| `nuc_categoria.tipo` | `CD` | `VARCHAR` | `Exp:` `ingreso`, `egreso` | Si la categoría clasifica ingresos o egresos. | Taxonomía del P&L. Solo la usan los movimientos de clase `ingreso` o `egreso`. |
| `nuc_categoria.nombre` | `NO` | `VARCHAR` | `Imp:` obligatorio | Rubro contable que ve el dueño. | Ej.: "Alquileres", "Mantenimiento", "Arbitrios". |
| `nuc_centro_costo.ref_tipo` + `ref_id` | `CD` | `VARCHAR` + `UUID` | `Exp:` `c1.departamento`, `mcr.contrato`…; únicos por negocio | A qué unidad se carga el dinero. | El núcleo no sabe qué es un departamento: solo lo señala. |
| `nuc_cuenta.tipo` | `CD` | `VARCHAR` | `Exp:` `caja`, `banco`, `billetera`, `inversion` | Dónde está físicamente el dinero. | Instrumento donde el negocio guarda el dinero. |
| `nuc_cuenta.moneda` | `CD` | `VARCHAR(3)` | `Exp:` `PEN`, `USD`; **no cambia** | **La unidad en que se mide todo lo que entra y sale de la cuenta.** | Parte del bloque identificador (§2.3). Soles y dólares no entran a la misma cuenta (`MOD-D-12`). |
| `nuc_periodo.anio` + `mes` | `NU` | `SMALLINT` | `Dif:` `mes` de 1 a 12; únicos por negocio | Qué mes contable es. | Cada negocio lleva su propio calendario (`NUC-D-12`). |
| `nuc_periodo.estado` | `IN` | `VARCHAR` | `Exp:` `Abierto`, `EnCierre`, `Cerrado` | Si el mes acepta movimientos. | `Cerrado` es definitivo (`NUC-I-11`). |
| `nuc_obligacion.sentido` | `CD` | `VARCHAR` | `Exp:` `por_cobrar`, `por_pagar` | Quién le debe a quién. | Una sola tabla para los dos sentidos (`NUC-D-04`). |
| `nuc_obligacion.concepto` | `NO` | `VARCHAR` | `Imp:` obligatorio | Por qué se debe. | Ej.: "Alquiler marzo". |
| `nuc_obligacion.monto` | `MT` | `NUMERIC(14,2)` | `Imp:` > 0 | Cuánto se pactó, en la moneda de la obligación. | **Evento programado** (§2.4): no cambia. Un ajuste es otra obligación o una anulación. |
| `nuc_obligacion.saldo` | `MT` | `NUMERIC(14,2)` | `Dif:` de 0 a `monto` | Cuánto falta pagar. | **Atributo dinámico**: baja con cada aplicación de la misma moneda (§3.4). |
| `nuc_obligacion.moneda` | `CD` | `VARCHAR(3)` | `Exp:` `PEN`, `USD` | Unidad de `monto` y `saldo`. | La hereda de la tarifa si la generó el motor; si es manual, la elige quien la registra. Solo la pagan pagos de esa moneda. |
| `nuc_obligacion.vence_en` | `FF` | `DATE` | `Imp:` obligatorio | Hasta qué día se puede pagar sin atraso. | Lo usan las alertas y la calificación de pago. |
| `nuc_obligacion.estado` | `IN` | `VARCHAR` | `Exp:` `Pendiente`, `Parcial`, `Vencida`, `Pagada`, `Anulada` | En qué situación está la deuda. | **Sintetizador**: se deduce del saldo y de la fecha. |
| `nuc_obligacion.origen` | `CD` | `VARCHAR` | `Exp:` `manual`, `generador E1` | Quién creó la deuda. | Si viene del motor, `ref_tipo = 'mcr.contrato'` dice de qué contrato. |
| `nuc_lote_verificacion.politica` | `CD` | `VARCHAR` | `Exp:` `por_pago`, `por_cierre_de_caja` | Cómo se revisan los pagos. | Uno por uno (alquileres) o por cierre de caja (alto volumen). |
| `nuc_lote_verificacion.monto_declarado` | `MT` | `NUMERIC(14,2)` nulo | `Imp:` ≥ 0, opcional | Cuánto dijo haber contado la persona en el arqueo ciego. | Se compara con la suma registrada, **en la misma moneda**. |
| `nuc_lote_verificacion.moneda` `[PROPUESTO]` | `CD` | `VARCHAR(3)` | `Exp:` `PEN`, `USD` | Unidad de `monto_declarado` y de todos los pagos del lote. | Sin ella, el arqueo compararía cantidades sin unidad (`MOD-D-13`). |
| `nuc_pago.sentido` | `CD` | `VARCHAR` | `Exp:` `recibido`, `entregado` | Si el dinero entró o salió. | Se corresponde con el `sentido` de las obligaciones que paga. |
| `nuc_pago.tipo_imputacion` | `CD` | `VARCHAR` | `Exp:` `aplicacion_obligaciones`, `cobro_directo`, `saldo_a_favor` | A qué se destina el pago. | Tipo de transacción (§2.2): paga deudas, es una venta al contado o queda como crédito. |
| `nuc_pago.monto` | `MT` | `NUMERIC(14,2)` | `Imp:` > 0 | Cuánto dinero dice el comprobante. | **Evento ejecutado** (§2.4). |
| `nuc_pago.moneda` | `CD` | `VARCHAR(3)` | `Imp:` = moneda de la cuenta | Unidad del monto. | Copia controlada de `nuc_cuenta.moneda` (§3.3). |
| `nuc_pago.medio` | `CD` | `VARCHAR` | `Exp:` lista cerrada de medios | Cómo se pagó. | **Instrumento de pago** (§2.2). No cambia la moneda. |
| `nuc_pago.fecha_operacion` | `FF` | `DATE` | `Imp:` ≤ hoy | Cuándo se hizo el pago según el comprobante. | Distinta de `creado_en`: un voucher se puede registrar días después. |
| `nuc_pago.estado` | `IN` | `VARCHAR` | `Exp:` `PorVerificar`, `Verificado`, `Rechazado`, `Revertido` | Si el pago ya cuenta. | Solo `Verificado` genera movimientos (`NUC-I-04`). |
| `nuc_pago.registrado_por` | `CD` | `UUID` | `Imp:` usuario de la sesión | Quién registró el pago. | Se compara con quien verifica (`NUC-I-15`). |
| `nuc_aplicacion.monto_aplicado` | `MT` | `NUMERIC(14,2)` | `Imp:` > 0; Σ por pago ≤ `pago.monto` | Qué parte del pago cubre esta deuda. | Su unidad es la del pago y la de la obligación, que deben coincidir. |
| `nuc_comprobante_pago.nro_operacion` | `CD` | `VARCHAR` | `Imp:` el del banco o billetera | Número de la operación en el voucher. | Sirve para conciliar con el extracto. |
| `nuc_comprobante_pago.hash_sha256` | `CD` | `VARCHAR(64)` | `Imp:` calculado del archivo | Huella del archivo. | Si se repite, advierte un voucher posiblemente duplicado; no bloquea. |
| `nuc_movimiento.clase` | `CD` | `VARCHAR` | `Exp:` `ingreso`, `egreso`, `transferencia`, `fondo_terceros`, `saldo_a_favor` | Qué clase de dinero se mueve. | **Taxonomía del dinero**: solo `ingreso` y `egreso` son del dueño y entran al P&L (`NUC-RN-27`). |
| `nuc_movimiento.monto` | `MT` | `NUMERIC(14,2)` con signo | `Imp:` ≠ 0; + entra, − sale | Cuánto cambió el saldo de la cuenta. | Es el "valor del evento" de §3.4. |
| `nuc_movimiento.moneda` | `CD` | `VARCHAR(3)` | `Imp:` = moneda de la cuenta | Unidad del monto. | Copia controlada (§3.3). |
| `nuc_movimiento.transferencia_par_id` | `CD` | `UUID` nulo | `Imp:` el otro lado, **misma moneda** | El movimiento de la otra cuenta. | Los dos lados suman `0.00`; no hay transferencia S/ ↔ US$. |
| `nuc_movimiento.revierte_a` | `CD` | `UUID` nulo | `Imp:` a lo más una reversa por movimiento | Qué movimiento anula este. | Corregir es agregar, no editar (`NUC-RN-01`). |
| `nuc_movimiento.fecha_operacion` | `FF` | `DATE` | `Imp:` dentro de un período `Abierto` | Cuándo pasó el movimiento. | Lo ubica en el mes contable. |
| `nuc_fondo_terceros.concepto` | `CD` | `VARCHAR` | `Exp:` `garantia`, `prima`, `suplido` | Qué clase de dinero ajeno se custodia. | Dinero en la cuenta que no es del dueño (`NUC-D-09`). |
| `nuc_fondo_terceros.contacto_id` | `CD` | `UUID` | `Imp:` contacto de la organización | De quién es el dinero. | Se devuelve a esa persona o se aplica a su deuda. |
| `nuc_fondo_terceros.moneda` | `CD` | `VARCHAR(3)` | `Imp:` = moneda de la cuenta que lo custodia | Unidad del saldo del fondo. | Una garantía recibida en dólares se devuelve en dólares. |
| `nuc_fondo_terceros.saldo_disponible` | `MT` | `NUMERIC(14,2)` | `Imp:` ≥ 0 | Cuánto del fondo queda. | **Controlador** de la cuenta del fondo (§2.3). |

### 4.5 `K5` Documentos, `K6` Colaboración y `K7` Alertas

| ATRIBUTO | NAT. | FORMATO | VALORES | SEMÁNTICA | ONTOLOGÍA (NEGOCIO) |
|----------|:----:|---------|---------|-----------|---------------------|
| `nuc_documento.tipo_documento` | `CD` | `VARCHAR` | `Exp:` tipos de la plantilla | Qué clase de documento es. | Ej.: contrato, voucher, recibo. |
| `nuc_documento.archivo_ruta` | `CD` | `VARCHAR` | `Imp:` ruta en el almacenamiento | Dónde está el archivo. | El archivo no se reemplaza: una versión nueva es otro documento. |
| `nuc_documento.hash_sha256` | `CD` | `VARCHAR(64)` | `Imp:` calculado | Huella del archivo. | Prueba que el archivo no cambió. |
| `nuc_documento.periodo` | `FF` | `YYYY-MM` | `Imp:` mes válido | A qué mes corresponde. | Ordena los documentos por mes contable. |
| `nuc_documento.sensible` | `IN` | `BOOLEAN` | `Exp:` verdadero o falso | Si tiene datos que requieren permiso especial. | Ej.: copia de DNI. |
| `nuc_documento.conservar_hasta` | `FF` | `DATE` | `Imp:` al menos 10 años | Hasta cuándo se debe guardar. | Nada se borra antes de esa fecha. |
| `nuc_tarea.titulo` | `NO` | `VARCHAR` | `Imp:` obligatorio | Qué hay que hacer. | Evento de colaboración entre personas. |
| `nuc_tarea.vence_en` | `FF` | `DATE` | `Imp:` opcional | Para cuándo. | Puede generar alertas. |
| `nuc_tarea.estado` | `IN` | `VARCHAR` | `Exp:` `Pendiente`, `EnCurso`, `PorAprobar`, `Cerrada`, `Cancelada` | En qué va la tarea. | Ciclo en el doc 02. |
| `nuc_regla_aprobacion.tipo_operacion` | `CD` | `VARCHAR` | `Exp:` operaciones que admiten aprobación | Qué operación requiere visto bueno. | Norma: "toda operación X desde tal monto la aprueba tal cargo". |
| `nuc_regla_aprobacion.monto_desde` | `MT` | `NUMERIC(14,2)` | `Imp:` ≥ 0 | Desde qué monto se exige aprobación. | Un umbral en soles no vale para dólares: cada moneda tiene su umbral. |
| `nuc_regla_aprobacion.moneda` `[PROPUESTO]` | `CD` | `VARCHAR(3)` | `Exp:` `PEN`, `USD` | Unidad de `monto_desde`. | Sin ella el umbral no tiene unidad (`MOD-D-13`). |
| `nuc_solicitud_aprobacion.monto` + `moneda` | `MT` + `CD` | `NUMERIC(14,2)` + `VARCHAR(3)` | `Imp:` los de la operación | Cuánto se quiere aprobar y en qué moneda. | Se compara con reglas de su misma moneda. |
| `nuc_solicitud_aprobacion.estado` | `IN` | `VARCHAR` | `Exp:` `Pendiente`, `Aprobada`, `Rechazada`, `Retirada` | Cómo va la solicitud. | Mientras está `Pendiente`, la operación no se ejecuta. |
| `nuc_solicitud_aprobacion.motivo_resolucion` | `NO` | `VARCHAR` | `Imp:` obligatorio al rechazar | Por qué se aprobó o rechazó. | Queda como huella de la decisión. |
| `nuc_mensaje.texto` | `NO` | `TEXT` | `Imp:` obligatorio | Lo que se escribió. | Conversación pegada a un registro (`ref_tipo`/`ref_id`). |
| `nuc_mensaje.leido_por` | `CD` | lista de `UUID` | `Imp:` usuarios de la organización | Quién ya lo leyó. | Evita avisar dos veces. |
| `nuc_regla_alerta.evento_o_condicion` | `CD` | `VARCHAR` | `Exp:` ej. `obligacion.por_vencer` | Qué dispara la alerta. | Norma que convierte un hecho en aviso. |
| `nuc_regla_alerta.dias_umbral` | `NU` | `SMALLINT` | `Imp:` ≥ 0 | Con cuántos días de anticipación o atraso. | Ej.: 3 días antes del vencimiento. |
| `nuc_regla_alerta.canales` | `CD` | lista | `Exp:` `app`, `correo`, `whatsapp` | Por dónde avisar. | **Canales** (§2.2). |
| `nuc_regla_alerta.escalar_tras` | `NU` | `SMALLINT` (días) | `Imp:` ≥ 0 | Cuándo avisar al superior si nadie atiende. | Evita que una alerta quede olvidada. |
| `nuc_alerta.fecha_generacion` | `FF` | `DATE` | `Imp:` única con regla y registro | Qué día nació la alerta. | Una sola alerta por regla, registro y día. |
| `nuc_alerta.severidad` | `IN` | `VARCHAR` | `Exp:` niveles del SRS | Qué tan urgente es. | Ordena la bandeja. |
| `nuc_alerta.estado` | `IN` | `VARCHAR` | `Exp:` `Abierta`, `Vista`, `Escalada`, `Atendida` | Si alguien la atendió. | Ciclo en el doc 02. |
| `nuc_notificacion.canal` | `CD` | `VARCHAR` | `Exp:` `app`, `correo`, `sms`, `whatsapp` | Por dónde salió el aviso. | Una alerta puede dar varias notificaciones. |
| `nuc_notificacion.estado` + `intentos` | `IN` + `NU` | `VARCHAR` + `SMALLINT` | `Exp:` `Pendiente`, `Enviada`, `Fallida`; `Imp:` ≥ 0 | Si el aviso llegó y cuántas veces se intentó. | Permite reintentar sin duplicar. |
| `nuc_trabajo_programado.codigo_trabajo` | `CD` | `VARCHAR` | `Exp:` ej. `mcr.emision_periodica` | Qué proceso automático corre. | Tipo de transacción del sistema. |
| `nuc_trabajo_programado.fecha_ejecucion` | `FF` | `DATE` | `Imp:` única con negocio y código | Qué día debía correr. | Una ronda por día y negocio: la base de la idempotencia. |
| `nuc_trabajo_programado.resultado` | `NO` | `TEXT` o `JSONB` | `Imp:` resumen | Qué hizo la ronda. | Ej.: cuántas cuotas emitió. |

### 4.6 `K9` — Configuración, auditoría y bus de eventos

| ATRIBUTO | NAT. | FORMATO | VALORES | SEMÁNTICA | ONTOLOGÍA (NEGOCIO) |
|----------|:----:|---------|---------|-----------|---------------------|
| `nuc_parametro.ambito` | `CD` | `VARCHAR` | `Exp:` `plataforma`, `organizacion`, `negocio` | A quién aplica el parámetro. | `plataforma` lo leen todos (ej. IGV) y no lleva `organizacion_id`. |
| `nuc_parametro.clave` | `CD` | `VARCHAR` | `Exp:` ej. `igv_tasa`, `inv.smv_tasa`, `meta_mensual` | Qué valor se configura. | Si el valor es dinero, la clave debe decir la moneda (§6, hallazgo H-03). |
| `nuc_parametro.valor` | `NU` o `MT` | según la clave | `Imp:` según la clave | El valor configurado. | Cambia por vigencia: el valor nuevo es otra fila. |
| `nuc_registro_auditoria.accion` | `CD` | `VARCHAR` | `Exp:` acciones auditables | Qué se hizo. | Evento técnico: quién, qué, cuándo y sobre qué. |
| `nuc_registro_auditoria.antes` / `despues` | `NO` | `JSONB` | `Imp:` foto del registro | Cómo estaba y cómo quedó. | Permite reconstruir cualquier cambio. |
| `nuc_registro_auditoria.fecha` | `FF` | `TIMESTAMPTZ` | `Imp:` lo pone el servidor | Cuándo se hizo. | — |
| `nuc_outbox_evento.evento_tipo` | `CD` | `VARCHAR` | `Exp:` ej. `pago.verificado`, `obligacion.pagada` | Qué hecho se anuncia a otras capas. | Se guarda en la misma transacción que el hecho, así nunca se pierde. |
| `nuc_outbox_evento.payload` | `NO` | `JSONB` | `Imp:` datos del hecho | Lo que necesitan saber los suscriptores. | Si lleva montos, lleva también su moneda. |
| `nuc_outbox_evento.estado` + `intentos` | `IN` + `NU` | `VARCHAR` + `SMALLINT` | `Exp:` `Pendiente`, `Despachado`, `Fallido` | Si el aviso ya salió. | Reintentos sin duplicar. |

### 4.7 Motor de Contratos y Cobro Recurrente (`mcr_`)

| ATRIBUTO | NAT. | FORMATO | VALORES | SEMÁNTICA | ONTOLOGÍA (NEGOCIO) |
|----------|:----:|---------|---------|-----------|---------------------|
| `mcr_contrato_recurrente.codigo` | `CD` | `VARCHAR` | `Imp:` único por negocio | Cómo se identifica el contrato ante las personas. | **Cuenta del servicio contratado** (§2.3). |
| `mcr_contrato_recurrente.objeto_ref_tipo` + `objeto_ref_id` | `CD` | `VARCHAR` + `UUID` | `Exp:` ej. `c1.unidad` | Qué se alquila o se presta. | El motor no sabe qué es un departamento: lo señala por `RefRegistro`. |
| `mcr_contrato_recurrente.moneda` | `CD` | `VARCHAR(3)` | `Exp:` `PEN`, `USD` | **Unidad de todo el contrato.** | La heredan tarifas, garantías y cuotas. Un contrato en dólares genera deudas en dólares. |
| `mcr_contrato_recurrente.fecha_inicio` / `fecha_fin` | `FF` | `DATE` | `Imp:` `fecha_fin` nula = continuo; si no, posterior al inicio | Cuándo rige el contrato. | Sin `fecha_fin`, el contrato sigue hasta que alguien lo cierre. |
| `mcr_contrato_recurrente.dia_vencimiento` | `NU` | `SMALLINT` | `Dif:` 1 a 31 | Qué día del mes vence cada cuota. | Si el mes no tiene ese día, manda `regla_mes_corto`. |
| `mcr_contrato_recurrente.regla_mes_corto` | `CD` | `VARCHAR` | `Exp:` según el SRS del motor | Qué hacer cuando el mes es más corto que `dia_vencimiento`. | Ej.: el 31 en febrero. |
| `mcr_contrato_recurrente.dias_aviso_renovacion` | `NU` | `SMALLINT` | `Imp:` ≥ 0 | Con cuántos días de anticipación avisar el fin. | Pasa el contrato a `PorVencer`. |
| `mcr_contrato_recurrente.estado` | `IN` | `VARCHAR` | `Exp:` `Borrador`, `Vigente`, `PorVencer`, `Renovado`, `Finalizado`, `Rescindido`, `Cancelado` | En qué etapa está el contrato. | **Sintetizador** de la cuenta del servicio. |
| `mcr_contrato_recurrente.fecha_efectiva_cierre` + `motivo_cierre` | `FF` + `NO` | `DATE` + `VARCHAR` | `Imp:` obligatorios al cerrar | Cuándo y por qué terminó. | Desde esa fecha no se emiten cuotas. |
| `mcr_contrato_recurrente.contrato_origen_id` | `CD` | `UUID` nulo | `Imp:` contrato del mismo negocio | Qué contrato renueva este. | Une la historia de renovaciones sin editar el contrato anterior. |
| `mcr_participante_contrato.rol` | `CD` | `VARCHAR` | `Exp:` `titular_pagador`, `co_ocupante`, `fiador_garante` | Qué papel cumple la persona en el contrato. | **Personaje** (§2.5). Un solo `titular_pagador` vigente (`MCR-RN-01`). |
| `mcr_concepto_recurrente.nombre` | `NO` | `VARCHAR` | `Imp:` obligatorio; ej. "Alquiler mensual" | Qué rubro se cobra o paga. | **Producto** pactado en el contrato. |
| `mcr_concepto_recurrente.sentido` | `CD` | `VARCHAR` | `Exp:` `por_cobrar`, `por_pagar` | Si el negocio cobra o paga ese rubro. | Pasa tal cual a la obligación. |
| `mcr_concepto_recurrente.periodicidad` | `CD` | `VARCHAR` | `Exp:` `mensual`, `bimestral`, `trimestral`, `semestral`, `anual` | Cada cuánto se genera la cuota. | Define los períodos del ticket (§2.4). |
| `mcr_tarifa_vigencia.monto` | `MT` | `NUMERIC(14,2)` | `Imp:` > 0 | Cuánto vale el concepto desde `vigente_desde`. | **Atributo estático que cambia por vigencia**: cada cambio es una fila nueva (`MCR-RN-02`). |
| `mcr_tarifa_vigencia.moneda` | `CD` | `VARCHAR(3)` | `Imp:` = moneda del contrato | Unidad de la tarifa. | Subir la tarifa no cambia su moneda. |
| `mcr_tarifa_vigencia.motivo` | `NO` | `VARCHAR` | `Imp:` obligatorio | Por qué cambió el monto. | Ej.: incremento pactado, adenda. |
| `mcr_tarifa_vigencia.documento_sustento_id` | `CD` | `UUID` nulo | `Imp:` documento de `K5` | Qué papel respalda el cambio. | La prueba queda junto al monto. |
| `mcr_regla_incremento_programado.modo` | `CD` | `VARCHAR` | `Exp:` `porcentaje`, `monto_fijo`, `indice` | Cómo se calcula el aumento. | Norma pactada de antemano. |
| `mcr_regla_incremento_programado.valor` | `NU` o `MT` | `NUMERIC(10,6)` | `Imp:` > 0 | Cuánto sube. | Con `porcentaje` o `indice` es un factor; con `monto_fijo` es dinero en la moneda del contrato (hallazgo H-04). |
| `mcr_regla_incremento_programado.cada_n_meses` | `NU` | `SMALLINT` | `Imp:` > 0 | Cada cuántos meses aplica. | Ej.: cada 12 meses. |
| `mcr_regla_incremento_programado.proxima_fecha_aplicacion` | `FF` | `DATE` | `Imp:` futura | Cuándo toca el próximo aumento. | Ese día inserta una tarifa nueva o avisa para confirmarla. |
| `mcr_regla_incremento_programado.aplicacion_automatica` | `IN` | `BOOLEAN` | `Exp:` verdadero o falso | Si aplica solo o pide confirmación. | — |
| `mcr_registro_emision_periodo.periodo` | `FF` | `YYYY-MM` | `Imp:` único con `concepto_id` | Qué mes cobra esta cuota. | Parte del **ticket** (§2.4). |
| `mcr_registro_emision_periodo.tarifa_vigencia_id` | `CD` | `UUID` | `Imp:` tarifa vigente al inicio del período | Con qué tarifa se calculó. | Prueba de por qué la cuota salió por ese monto. |
| `mcr_registro_emision_periodo.obligacion_id` | `CD` | `UUID` | `Imp:` único | Qué deuda creó en `K4`. | Une el ticket con el evento programado. |
| `mcr_registro_emision_periodo.monto_emitido` | `MT` | `NUMERIC(14,2)` | `Imp:` = monto de la tarifa usada | Cuánto se emitió. | Su moneda es la de la tarifa; no necesita columna propia (§3.3). |
| `mcr_registro_emision_periodo.vence_en` / `emitido_en` | `FF` | `DATE` / `TIMESTAMPTZ` | `Imp:` calculados | Cuándo vence la cuota y cuándo se emitió. | — |
| `mcr_garantia_vinculada.monto_pactado` + `moneda` | `MT` + `CD` | `NUMERIC(14,2)` + `VARCHAR(3)` | `Imp:` > 0; moneda del contrato | Cuánto se pactó de garantía. | Al recibirla nace un `nuc_fondo_terceros` de la **misma moneda**. |
| `mcr_garantia_vinculada.fondo_terceros_id` | `CD` | `UUID` nulo | `Imp:` nulo hasta recibirla | Qué fondo custodia la garantía. | Une lo pactado con lo recibido. |

---

## 5. Reglas de consistencia semántica

Reglas que salen del análisis y que toda tabla nueva (de motores, clústeres o módulos) debe cumplir:

| # | Regla | Qué evita |
|:-:|-------|-----------|
| 1 | **Todo monto tiene unidad.** Cada atributo `MT` lleva su `moneda` en la fila o la deduce sin ambigüedad de una fila de la que depende. | Comparar o sumar cantidades sin unidad. |
| 2 | **Se suma solo dentro de una moneda.** Todo total, saldo o reporte agrupa por `moneda`. | Un gran total que mezcla soles y dólares. |
| 3 | **La moneda del bloque identificador no cambia** (cuenta, contrato, fondo). | Que el saldo anterior pierda su significado. |
| 4 | **La moneda viaja sin cambiar** por la cadena tarifa → obligación → aplicación ← pago → movimiento → cuenta. | Pagar una deuda en soles con dólares. |
| 5 | **No hay tipo de cambio en el modelo.** | Cifras que cambian según la fecha elegida (`MOD-D-12`). |
| 6 | **Todo `IN` tiene lista explícita** y, si es un estado, su diagrama en el doc 02. | Estados que nadie sabe de dónde salen. |
| 7 | **Se distingue la fecha del hecho de la del registro** (`fecha_operacion` frente a `creado_en`). | Confundir cuándo pasó algo con cuándo se anotó. |
| 8 | **Los estáticos cambian por vigencia y los dinámicos por evento.** | Perder la historia o tener saldos que no se pueden explicar. |
| 9 | **Cada atributo tiene una sola naturaleza.** Si según otro campo es a veces factor y a veces monto, se documenta la regla o se separa. | Ambigüedad al calcular (hallazgo H-04). |
| 10 | **Toda relación tiene su identificador semántico** (`UNIQUE` con los identificadores que une). | Duplicados de una misma combinación. |
| 11 | **La plantilla cambia palabras, no significados.** | Que un rubro reinterprete un dato del núcleo. |

---

## 6. Hallazgos del análisis y su efecto en el modelo

| ID | Hallazgo | Efecto | Estado |
|----|----------|--------|--------|
| `H-01` | `nuc_lote_verificacion.monto_declarado` y `nuc_regla_aprobacion.monto_desde` son montos sin moneda (regla 1). | Se agrega `moneda` `[PROPUESTO]` a las dos tablas (`MOD-D-13`). | Aplicado en el doc 01 |
| `H-02` | `nuc_pago.tipo_cambio`, `nuc_movimiento.tipo_cambio` y `nuc_organizacion.moneda_consolidacion` describen otro objeto (la cotización del mercado) y hacen inestables los totales (regla 5). | Se eliminan; cuentas de una sola moneda; totales por moneda (`MOD-D-12`). | Aplicado en el doc 01 |
| `H-03` | `nuc_parametro` con clave `meta_mensual` guarda un monto, pero la clave no dice en qué moneda (regla 1). | Proponer una meta por moneda: claves `meta_mensual.PEN` y `meta_mensual.USD`. | `[PROPUESTO]`, a validar en el PR |
| `H-04` | `mcr_regla_incremento_programado.valor` es un factor con `porcentaje`/`indice` y un monto con `monto_fijo` (regla 9). | Opción A: dejar la columna y documentar que con `monto_fijo` su unidad es la moneda del contrato. Opción B: separar en `factor NUMERIC(10,6)` y `monto NUMERIC(14,2)`. | `[PROPUESTO]`, a decidir por el equipo |
| `H-05` | Cambio de moneda hecho fuera del sistema (casa de cambio): hoy no tiene cómo registrarse sin afectar el P&L. | Queda fuera de este modelo. | Pendiente para el equipo (`MOD-D-12`) |
| `H-06` | El SRS del núcleo y algunos documentos de análisis todavía mencionan tipo de cambio o consolidación. | Se tacharon en el SRS del núcleo, con referencia a `MOD-D-12`. | Ver el detalle en el PR de `FIN-7` |
