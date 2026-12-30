# Puntos de Extensión y Contratos del Núcleo SaaS

| Campo | Valor |
|-------|-------|
| **Código** | `ARQ-EXT-02` |
| **Versión** | `1.0` |
| **Fecha** | `2026-12-30` |
| **Estado** | Aprobado para Fase 0 (`FIN-9`) |
| **Issue Linear** | `FIN-9` |
| **Documentos base** | [Arquitectura C4 SaaS (`ARQ-NUC-01`)](./01-arquitectura-c4-saas.md) · [SRS Núcleo (`SRS-NUC-01`)](../02-srs/01-srs-nucleo-saas.md) · [Motor de Cobro Recurrente (`SRS-MCR-01`)](../02-srs/02-especificacion-motor-cobro-recurrente.md) · [SRS Clúster 1 (`SRS-C1-01`)](../../clusters/cluster-1-activos-alquileres-espacios/02-srs/01-srs-cluster-1-inmobiliario.md) · [SRS Inversiones (`SRS-INV-01`)](../../modulos/inversiones-y-liquidez/02-srs/01-srs-inversiones-y-liquidez.md) |

---

## 1. Principio de Inversión de Dependencias y Ciclo de Vida de un Módulo

El objetivo arquitectónico central del SaaS (`OE-NUC-01`, `OE-NUC-02`, `NUC-RNF-15`) es que **un motor (`Capa 2`), un paquete de clúster (`Capa 3`) o un módulo extra (`modulos/`) pueda conectarse, evolucionar o desactivarse sin modificar una sola línea de `src/nucleo/`**.

### 1.1. Grafo de Dependencias Permitidas (Verificado en CI)

- **Permitido:**
  - `src/motores/*` → `src/nucleo/*` (solo interfaces y servicios exportados en la fachada pública).
  - `src/paquetes/*` → `src/nucleo/*` y `src/motores/*`.
  - `src/modulos/*` → `src/nucleo/*` (fachada pública; en `INV`, sin invocación de escritura sobre `K4`).
  - `src/plantillas/*` → referencias declarativas por identificador de paquete/módulo.
- **Prohibido (falla el *build* en CI):**
  - `src/nucleo/*` → cualquier archivo en `src/motores/`, `src/paquetes/`, `src/modulos/` o `src/plantillas/`.
  - `src/paquetes/cA` ↔ `src/paquetes/cB` (los paquetes de clúster no se importan entre sí).
  - `src/paquetes/*` ↔ `src/modulos/*` (cualquier interacción entre negocios distintos ocurre a través del Núcleo o eventos).
  - Llaves foráneas SQL desde tablas `nuc_*` hacia tablas `mcr_*`, `c1_*` o `inv_*` (el enlace polimórfico usa `RefRegistro(tipo, id)`).

### 1.2. Ciclo de Vida en Tres Momentos

1. **En compilación / CI:**
   - Linter de fronteras (`eslint-plugin-boundaries` o equivalente) verifica `0` importaciones prohibidas.
   - Validador de manifiestos verifica que cada plantilla YAML cumpla el esquema oficial (`D1`–`D4`) y que cada `JSON Schema` de `campos_adicionales` sea válido según *Draft 2020-12*.
2. **En el arranque del proceso (Bootstrap):**
   - Cada motor, paquete y módulo exporta un objeto `DefinicionModulo` con su `codigo` único (ej. `mcr`, `c1-activos`, `inv-liquidez`), su manifiesto estático (`D1`–`D4`) y sus implementaciones opcionales de `E1`–`E7`.
   - `ExtensionRegistry` y `ManifestLoader` validan colisiones de prefijos, códigos de permiso y códigos de trabajos programados; si hay colisión, el arranque falla rápido (*fail-fast*).
3. **Al activar un `Negocio` en base de datos (`NUC-D-01`):**
   - En una transacción con `SET LOCAL app.organizacion_id`, el Núcleo registra el `Negocio` (`K1`) asociado a una plantilla/módulo y ejecuta el sembrado idempotente de categorías iniciales (`K4`, si aplica), parámetros (`K9`), roles/permisos (`K2`) y configuración de tarjeta (`K8`).

---

## 2. Especificación Técnica de los 7 Puntos de Extensión (`E1` a `E7`)

Las interfaces de referencia usan sintaxis **TypeScript estricta** alineada con [ADR-003](./adr/003-stack-web-bajo-costo-servidores-equipo.md). Todo valor monetario o tasa usa el tipo exacto `Decimal` (nunca `number`).

### Tipos Comunes del Núcleo

```ts
export type UUID = string;
export type MonedaISO = "PEN" | "USD";
export type DecimalStr = string; // Representación exacta serializada, p. ej. "1500.00"

export interface RefRegistro {
  tipo: string; // Formato "<prefijo>.<entidad>", p. ej. "c1.unidad", "mcr.contrato", "inv.deposito"
  id: UUID;
}

export interface ContextoTransaccional {
  readonly organizacionId: UUID;
  readonly negocioId: UUID;
  readonly actorUsuarioId: UUID | null; // null cuando lo invoca el Planificador E6
  readonly fechaOperacion: string;      // ISO-8601 YYYY-MM-DD (zona America/Lima)
  readonly tx: TransaccionSQL;          // Conexión con SET LOCAL app.organizacion_id activo
}
```

---

### `E1` — Generador de Obligaciones (`GeneradorObligacion`)

- **Propósito:** Permitir que un motor (como `MCR`) o paquete (como `C1` para prorrateo de servicios) genere borradores de obligaciones de cobro o pago en `K4` sin que `K4` conozca las reglas de contratos, prorrateos o planes de cuotas.
- **Contrato:**

```ts
export interface BorradorObligacion {
  claveIdempotencia: string;     // Única por negocio, p. ej. "mcr:<contrato_id>:2026-12"
  direccion: "por_cobrar" | "por_pagar";
  contraparteId: UUID;
  categoriaCodigo: string;       // Debe existir en K4 del negocio
  centroCostoRef?: RefRegistro;  // Opcional, resuelto a CentroCosto K4 (p. ej. c1.unidad)
  origenRef: RefRegistro;        // Polimorfismo trazable (p. ej. mcr.contrato)
  moneda: MonedaISO;
  montoOriginal: DecimalStr;     // > 0 en Decimal
  fechaEmision: string;          // YYYY-MM-DD
  fechaVencimiento: string;      // YYYY-MM-DD
  descripcion: string;
  metadatos?: Record<string, unknown>;
}

export interface GeneradorObligacion {
  readonly codigo: string; // p. ej. "mcr.cuotas_recurrentes", "c1.prorrateo_servicios"
  generarObligaciones(
    ctx: ContextoTransaccional,
    periodo: string // YYYY-MM
  ): Promise<BorradorObligacion[]>;
}
```

- **Invariantes impuestas por `K4`:**
  1. `montoOriginal > 0` (`NUC-I-02`); si es `<= 0` se rechaza el lote o el ítem según política de error.
  2. Unicidad por `(negocio_id, clave_idempotencia)` (`MCR-I-02`): re-ejecutar `E1` para el mismo período nunca duplica cuotas.
  3. El período contable objetivo no puede estar en estado `Cerrado` (`NUC-RN-11`).
  4. Al persistir cada obligación, `K4` emite el evento `obligacion.emitida` (`NUC-EV-04`) en `nuc_outbox_evento` dentro de la misma transacción.
- **Etapa:** **Etapa 1** (usado por `MCR` y `C1`).

---

### `E2` — Proveedor de Indicador del Tablero Holding (`ProveedorIndicadorTablero`)

- **Propósito:** Alimentar la tarjeta de cada `Negocio` en la **Vista Holding (`K8`, `NUC-RF-05`)** sin acoplar `K8` a métricas específicas de inmuebles o inversiones.
- **Decisión de diseño unificada (`SRS-NUC-01`, `SRS-C1-01` Ap. E.2 y `SRS-INV-01` §3.1.5):** Soporta **dos modos explícitos** para resolver tanto los negocios operativos que recaudan en `K4` (como `C1`) como los módulos patrimoniales que no crean `Movimiento` en `K4` (como `INV`, `INV-D-03`).
- **Contrato:**

```ts
export type EstadoSemaforo = "verde" | "amarillo" | "rojo" | "neutral";

export interface TarjetaCobranzaObjetivo {
  modo: "cobranza_objetivo";
  categoriasObjetivo: string[]; // p. ej. ["Alquiler"] en C1 (excluye reembolsos pass-through)
  kpiAdicional: {
    etiqueta: string;           // p. ej. "Ocupación"
    valorFormateado: string;    // p. ej. "90.9 %"
    valorNumerico: DecimalStr;
    semaforo: EstadoSemaforo;
  };
}

export interface SerieIndicadorMoneda {
  moneda: MonedaISO;
  etiqueta: string;             // p. ej. "Renta fija vigente (tasa anual pond.)"
  valorFormateado: string;      // p. ej. "6.25 %"
  valorNumerico: DecimalStr;
  subetiqueta?: string;         // p. ej. "Capital vigente: S/ 120,000.00"
  semaforo: EstadoSemaforo;
}

export interface TarjetaIndicadoresPropios {
  modo: "indicadores_propios";
  seriesPorMoneda: SerieIndicadorMoneda[]; // En INV: PEN y USD siempre separados (INV-RN-36)
  alertasPendientes: number;
}

export type ResultadoTarjetaE2 = TarjetaCobranzaObjetivo | TarjetaIndicadoresPropios;

export interface ProveedorIndicadorTablero {
  readonly codigo: string;
  calcularTarjeta(
    ctx: ContextoTransaccional,
    periodo: string // YYYY-MM
  ): Promise<ResultadoTarjetaE2>;
}
```

- **Invariantes impuestas por `K8`:**
  1. Solo se ejecuta si el usuario posee `tablero.ver` (`NUC-RN-30`); un analista sin `finanzas.ver_totales` jamás recibe esta respuesta.
  2. En modo `cobranza_objetivo`, el Núcleo calcula el porcentaje cobrado verificado en `K4` usando únicamente las `categoriasObjetivo` declaradas y aplica la fórmula estándar del semáforo (`mensual` por defecto o `proporcional_dias` configurable, `NUC-RF-05`).
  3. En modo `indicadores_propios`, el Núcleo renderiza las series por moneda tal cual sin sumar ni convertir entre `PEN` y `USD`.
- **Etapa:** Contrato diseñado en v1.0; implementación operativa en **Etapa 2** (modo `cobranza_objetivo` en `C1`; modo `indicadores_propios` en `INV`).

---

### `E3` — Condiciones de Cierre de Período (`ValidadorCierrePeriodo`)

- **Propósito:** Permitir que un paquete agregue verificaciones previas antes de que `K4` marque un período como **`Cerrado` de forma definitiva** (sin reapertura, `NUC-RN-11`; los cobros tardíos de incobrables se registran en el período abierto como *"recuperación de incobrable"*).
- **Contrato:**

```ts
export interface HallazgoCierre {
  codigo: string;                        // p. ej. "C1_LECTURAS_PENDIENTES"
  severidad: "bloqueante" | "advertencia";
  mensaje: string;
  refRegistro?: RefRegistro;
}

export interface ValidadorCierrePeriodo {
  readonly codigo: string;
  validarCierre(
    ctx: ContextoTransaccional,
    periodo: string // YYYY-MM
  ): Promise<HallazgoCierre[]>;
}
```

- **Invariantes impuestas por `K4`:**
  1. El Núcleo evalúa primero sus propias condiciones bloqueantes (pagos sin verificar, egresos sin aprobar, período previo sin cerrar según política).
  2. Luego invoca todos los validadores `E3` registrados para el paquete del negocio.
  3. Si existe al menos un hallazgo con `severidad === "bloqueante"`, el cierre se aborta devolviendo la lista consolidada. Los hallazgos `"advertencia"` exigen confirmación explícita del Dueño y quedan grabados en la auditoría del cierre (`NUC-EV-13`).
  4. No existe gancho de reapertura: un período `Cerrado` es inmutable.
- **Etapa:** Contrato diseñado en v1.0; implementación completa en **Etapa 2** (cierre base `K4` + validadores `C1`).

---

### `E4` — Política de Verificación de Dinero (`PoliticaVerificacionDinero`)

- **Propósito:** Desacoplar cómo se verifica el ingreso de dinero en `K4` según el tipo de negocio: verificación individual por comprobante (`por_pago`, caso `C1`) frente a verificación por lote de caja (`por_cierre_de_caja`, caso futuros clústeres `C4`/`C6`), gobernando además la segregación de funciones (`NUC-I-15`) y el arqueo a ciegas compatible con `NUC-RN-30`.
- **Contrato:**

```ts
export interface ConfiguracionPoliticaE4 {
  modo: "por_pago" | "por_cierre_de_caja";
  permisoVerificacion: string;       // Por defecto "finanzas.verificar_pago"
  permitirAutoverificacion: boolean; // true en piloto (1 analista); false con 2+ operadores (NUC-I-15)
  arqueoCiego: boolean;              // true en cierre de caja sin finanzas.ver_totales (NUC-RN-30)
}

export interface PoliticaVerificacionDinero {
  readonly codigo: string;
  obtenerConfiguracion(ctx: ContextoTransaccional): Promise<ConfiguracionPoliticaE4>;
  validarAntesDeVerificar?(
    ctx: ContextoTransaccional,
    pagoId: UUID
  ): Promise<{ valido: boolean; motivo?: string }>;
}
```

- **Invariantes impuestas por `K4`:**
  1. Ningún pago no verificado genera `Movimiento` ni afecta reportes de caja (`NUC-I-04`).
  2. Si `permitirAutoverificacion === false`, `K4` rechaza la operación cuando `pago.registrado_por === ctx.actorUsuarioId` (`NUC-I-15`).
  3. Cuando `modo === "por_cierre_de_caja"` y `arqueoCiego === true`, el operador ingresa el conteo físico sin que el sistema revele previamente el total esperado en `K4`; la diferencia se muestra únicamente a quien posea `finanzas.ver_totales`.
- **Etapa:** **Etapa 1** (`modo: "por_pago"` con `permitirAutoverificacion` configurable en `K9`); **Etapa 3+** (`modo: "por_cierre_de_caja"` y `arqueoCiego`).

---

### `E5` — Suscripción a Eventos del Dominio (`SuscriptorEventoDominio`)

- **Propósito:** Permitir que módulos internos del Núcleo (como `K7` Alertas o `K3` Calificación) y paquetes/módulos externos reaccionen a hechos ya confirmados en base de datos de forma desacoplada y sin pérdidas, sobre el *Transactional Outbox* (`nuc_outbox_evento`).
- **Contrato:**

```ts
export interface SobreEventoDominio<TPayload = Record<string, unknown>> {
  readonly eventoId: UUID;
  readonly tipoEvento: string;       // p. ej. "pago.verificado", "inv.deposito.proximo_vencimiento"
  readonly versionEsquema: number;   // p. ej. 1
  readonly organizacionId: UUID;
  readonly negocioId: UUID | null;
  readonly ocurridoEn: string;       // ISO-8601 UTC
  readonly actorUsuarioId: UUID | null;
  readonly correlacionId: UUID;
  readonly refRegistro?: RefRegistro;
  readonly payload: TPayload;
}

export interface SuscriptorEventoDominio {
  readonly suscriptorId: string;     // Único y estable, p. ej. "k7.alertas_cobranza"
  readonly tiposSuscritos: readonly string[];
  manejar(ctx: ContextoTransaccional, evento: SobreEventoDominio): Promise<void>;
}
```

- **Invariantes impuestas por el Despachador Outbox:**
  1. Cada suscriptor recibe una transacción aislada con `SET LOCAL app.organizacion_id = evento.organizacionId`.
  2. La tabla `nuc_outbox_consumo (evento_id, suscriptor_id)` impide procesar dos veces el mismo evento por el mismo suscriptor (*effectively-once*).
  3. Un error en un suscriptor reintenta con *backoff* exponencial (hasta `N` intentos) y pasa a `fallido_permanente` con alerta técnica, **sin afectar** a otros suscriptores ni revertir la transacción de origen.
- **Etapa:** **Etapa 1**.

---

### `E6` — Trabajos Programados (`TrabajoProgramado`)

- **Propósito:** Permitir que motores, paquetes y módulos registren tareas periódicas (emisión de cuotas `MCR`, recordatorios de lectura de medidores `C1`, alertas de vencimiento de depósitos y dividendos `INV`, apertura automática de período `K4`) ejecutadas por el único **Planificador** del monolito.
- **Contrato:**

```ts
export type ProgramacionTrabajo =
  | { frecuencia: "diaria" }
  | { frecuencia: "semanal"; diaSemana: 1 | 2 | 3 | 4 | 5 | 6 | 7 }
  | { frecuencia: "mensual"; diaMes: number | { parametroK9: string; defaultDia: number } };

export interface TrabajoProgramado {
  readonly codigo: string; // p. ej. "mcr.generar_cuotas_mes", "c1.recordar_lecturas", "inv.alertar_vencimientos"
  readonly programacion: ProgramacionTrabajo;
  readonly aplicaATipoNegocio: readonly string[]; // códigos de plantilla o módulo
  ejecutar(ctx: ContextoTransaccional): Promise<{ elementosProcesados: number }>;
}
```

- **Invariantes impuestas por el Planificador:**
  1. Soporte nativo para `diaMes` proveniente de un parámetro en `K9` (resolviendo `SRS-C1-01` Ap. E.2 donde el día de recordatorio de lecturas es configurable, p. ej. día 5).
  2. Aislamiento estricto por organización: cada ejecución ocurre dentro de `BEGIN` + `SET LOCAL app.organizacion_id`.
  3. Idempotencia obligatoria mediante llave única `(negocio_id, codigo_trabajo, fecha_programada)` en `nuc_ejecucion_trabajo`: si el servidor reinicia o el cron se dispara dos veces el mismo día, el trabajo no se repite (`NUC-RNF-09`).
- **Etapa:** **Etapa 1**.

---

### `E7` — Criterios de Calificación de Contrapartes (`CalculadorCalificacionContraparte`)

- **Propósito:** Permitir que un paquete personalice cómo se calcula `CalificacionPago` en `K3` (p. ej. puntualidad de pago de alquileres en `C1` o cumplimiento de proveedores) **sin crear una dependencia cíclica `K3 -> K4`**.
- **Contrato:**

```ts
export type NivelCalificacion = "excelente" | "bueno" | "regular" | "riesgo" | "sin_historial";

export interface ResultadoCalificacion {
  contraparteId: UUID;
  nivel: NivelCalificacion;
  puntaje: DecimalStr;    // 0.00 a 100.00
  resumenMotivo: string;
}

export interface CalculadorCalificacionContraparte {
  readonly codigo: string;
  recalcular(
    ctx: ContextoTransaccional,
    contraparteId: UUID,
    eventosRecientes: readonly SobreEventoDominio[]
  ): Promise<ResultadoCalificacion>;
}
```

- **Invariantes impuestas por `K3`:**
  1. Se ejecuta como proyección reactiva vía `E5` (al recibir `pago.verificado` `NUC-EV-09` u `obligacion.vencida` `NUC-EV-06`) o corte diario `E6`, nunca como consulta síncrona desde `K3` hacia `K4`.
  2. El resultado se persiste en `K3` (`nuc_contraparte_calificacion`) respetando el grafo acíclico.
- **Etapa:** Contrato definido en v1.0; implementación operativa en **Etapa 2** (`SRS-NUC-01` §3.1.5).

---

## 3. Declaraciones Estáticas (`D1` a `D4`), Polimorfismo y JSON Schema

Todo paquete o módulo declara un manifiesto YAML estático versionado en Git (`src/plantillas/`) que el Núcleo carga al arrancar:

| Declaración | Propósito | Qué registra en el Núcleo |
|-------------|-----------|---------------------------|
| **`D1` — Tipos de registro** | Polimorfismo `RefRegistro(tipo, id)` | Prefijo de módulo (`c1.inmueble`, `c1.unidad`, `mcr.contrato`, `inv.deposito`, `inv.operacion_bursatil`), ruta de navegación en UI, resolvedor de etiqueta legible y bandera `origen_centro_costo: boolean` para proyectar `CentroCosto` en `K4`. |
| **`D2` — Permisos y cargos** | Seguridad RBAC (`K2`) | Permisos con espacio de nombres `<prefijo>.<recurso>.<accion>` (ej. `c1.unidad.editar`, `inv.operacion.registrar`) y cargos sugeridos por plantilla (`Dueño`, `Analista Inmobiliario`, etc.). |
| **`D3` — UI, vocabulario y JSON Schema** | Adaptación sin código y `campos_adicionales` | Menús del negocio, glosario contextual (`contraparte` → `Inquilino`), categorías iniciales de `K4`, parámetros `K9` con tipos/defaults y **esquemas JSON Schema (Draft 2020-12)** para validar `campos_adicionales JSONB` en servidor antes de persistir (prohibiendo tablas EAV, `NUC-RNF-16`). |
| **`D4` — Datos y documentos sensibles** | Privacidad y retención (`K5` + Ley 29733) | Lista de campos con cifrado en reposo `AES-256-GCM` y máscara en UI (`NUC-RNF-21`, ej. cuentas bancarias y cuenta CAVALI en `INV`), tipos documentales restringidos (`c1.dni_copia`, `c1.boleta_pago`, `inv.poliza_sab`, `inv.constancia_retencion`) y plazo mínimo de retención (`conservar_hasta`: 10 años para sustento tributario/financiero, `NUC-RNF-22`). |

### 3.1. Ejemplo Normativo de Manifiesto YAML (`1.1-inmobiliaria`)

```yaml
codigo: "1.1-inmobiliaria"
version: "1.0.0"
paquete: "c1-activos"
motores_requeridos:
  - "cobro-recurrente"

d1_tipos_registro:
  - tipo: "c1.inmueble"
    etiqueta: "Inmueble"
    origen_centro_costo: true
  - tipo: "c1.unidad"
    etiqueta: "Unidad"
    origen_centro_costo: true
  - tipo: "c1.mantenimiento"
    etiqueta: "Orden de Mantenimiento"
    origen_centro_costo: false

d2_permisos:
  - codigo: "c1.inmueble.gestionar"
    descripcion: "Crear y editar inmuebles y unidades"
  - codigo: "c1.lectura.registrar"
    descripcion: "Registrar lecturas de medidores y prorrateo"
  - codigo: "c1.desalojo.gestionar"
    descripcion: "Armar expediente y seguimiento de desalojo"

d3_ui_y_esquemas:
  vocabulario:
    contraparte: "Inquilino"
    obligacion: "Cuota"
    centro_costo: "Inmueble / Unidad"
  categorias_k4_iniciales:
    ingresos: ["Alquiler", "Reembolso Luz", "Reembolso Agua", "Recuperación de Incobrable"]
    egresos: ["Mantenimiento", "Servicios Comunes", "Impuesto Predial", "Arbitrios"]
  parametros_k9:
    - codigo: "c1.dia_recordatorio_lecturas"
      tipo: "entero"
      default: 5
    - codigo: "c1.dias_alerta_mora_dueno"
      tipo: "entero"
      default: 7
    - codigo: "k4.permitir_autoverificacion_pago"
      tipo: "booleano"
      default: true
  campos_adicionales_schema:
    "c1.unidad":
      "$schema": "https://json-schema.org/draft/2020-12/schema"
      type: "object"
      additionalProperties: false
      properties:
        piso: { type: "integer", minimum: -3, maximum: 60 }
        area_m2: { type: "string", pattern: "^[0-9]+(\\.[0-9]{1,2})?$" }
        tiene_medidor_independiente: { type: "boolean" }

d4_sensibilidad:
  campos_cifrados: []
  documentos_restringidos:
    - tipo: "c1.dni_copia"
      permiso_lectura: "c1.expediente.ver_sensible"
      retencion_anios: 5
    - tipo: "c1.boleta_pago"
      permiso_lectura: "c1.expediente.ver_sensible"
      retencion_anios: 5
    - tipo: "c1.contrato_firmado"
      permiso_lectura: "c1.inmueble.gestionar"
      retencion_anios: 10
```

---

## 4. Catálogo de Eventos y Patrón *Transactional Outbox*

### 4.1. Esquema Lógico del Outbox (`nuc_outbox_evento` y `nuc_outbox_consumo`)

- **`nuc_outbox_evento`:** `evento_id (UUID PK)`, `organizacion_id (UUID NOT NULL)`, `negocio_id (UUID NULL)`, `tipo_evento (TEXT)`, `version_esquema (INT)`, `ref_tipo (TEXT NULL)`, `ref_id (UUID NULL)`, `payload (JSONB)`, `estado ('pendiente' | 'procesando' | 'despachado' | 'fallido_permanente')`, `intentos (INT DEFAULT 0)`, `proximo_intento_en (TIMESTAMPTZ)`, `creado_en (TIMESTAMPTZ)`.
- **`nuc_outbox_consumo`:** `(evento_id, suscriptor_id)` como llave primaria compuesta + `procesado_en (TIMESTAMPTZ)` para idempotencia estricta por suscriptor.

### 4.2. Catálogo de Eventos Soportados (Alineado con `SRS-NUC-01` §3.1.5)

| Código | `tipo_evento` | Productor | Consumidores principales (`E5`) |
|--------|---------------|-----------|----------------------------------|
| `NUC-EV-01` | `negocio.activado` | `K1` | `K9` (auditoría), `K7` (registro trabajos iniciales) |
| `NUC-EV-02` | `modulo.activado` / `modulo.desactivado` | `K1` | `K9` (auditoría), `K7` (activación de reglas/jobs) |
| `NUC-EV-03` | `contacto.creado` | `K3` | `K9` (auditoría), paquetes suscritos |
| `NUC-EV-04` | `obligacion.emitida` | `K4` (vía `E1` o manual) | `K7` (recordatorio preventivo) |
| `NUC-EV-05` | `obligacion.por_vencer` | `K4` (vía `E6` diario) | `K7` (aviso previo a vencimiento) |
| `NUC-EV-06` | `obligacion.vencida` | `K4` (vía `E6` diario) | `K7` (alerta de mora), `K3` (`E7`) |
| `NUC-EV-07` | `obligacion.pagada` | `K4` | `K3` (`E7`), `C1` (actualización estado cobranza) |
| `NUC-EV-08` | `pago.registrado` | `K4` | `K7` (aviso de pago pendiente de verificación) |
| `NUC-EV-09` | `pago.verificado` | `K4` | `K7` (confirmación), `K3` (`E7`), `MCR`/`C1` |
| `NUC-EV-10` | `pago.rechazado` / `pago.revertido` | `K4` | `K7` (notificación), `K9` (auditoría de excepción) |
| `NUC-EV-11` | `aprobacion.solicitada` / `aprobacion.resuelta` | `K6` | `K4` (emisión de egreso al aprobarse), `K7` (aviso) |
| `NUC-EV-12` | `tarea.asignada` / `tarea.por_aprobar` / `tarea.vencida` | `K6` | `K7` (bandeja y correo SMTP) |
| `NUC-EV-13` | `periodo.cerrado` | `K4` | `K9` (auditoría sellada), `K7` (resumen al Dueño) |
| `NUC-EV-14` | `alerta.escalada` | `K7` | `K7` (escalamiento a supervisor/dueño), `K9` |
| `C1-EV-*` | `c1.contrato.proximo_vencer`, `c1.lectura.pendiente`, `c1.mantenimiento.creado` | `c1-activos` (`E6`/dominio) | `K7` (alertas y recordatorios al Analista / Dueño) |
| `INV-EV-*` | `inv.deposito.proximo_vencimiento`, `inv.dividendo.fecha_entrega`, `inv.impuesto.constancia_pendiente` | `inversiones-y-liquidez` (`E6`/dominio) | `K7` (alertas al Dueño / Inversionista) |

---

## 5. Matriz de Integración Real (Sin Modificar el Núcleo)

Demuestra cómo las piezas reales del proyecto se conectan exclusivamente mediante los contratos `E1`–`E7` y `D1`–`D4`:

| Punto / Declaración | `motores/cobro-recurrente` (`MCR`) | `paquetes/c1-activos` (`1.1-inmobiliaria`) | `modulos/inversiones-y-liquidez` (`INV`) |
|---------------------|------------------------------------|--------------------------------------------|------------------------------------------|
| **`E1` Generador obligaciones** | Emite cuotas mensuales desde contratos vigentes con vigencia histórica inmutable. | Emite obligaciones de prorrateo de servicios (luz/agua) por unidad. | **No aplica** (`INV` no crea obligaciones ni movimientos en `K4`, `INV-D-03`). |
| **`E2` Tarjeta Holding (`K8`)** | No aplica. | Modo `cobranza_objetivo` con `categoriasObjetivo: ["Alquiler"]` + KPI `% de ocupación`. | Modo `indicadores_propios` con series separadas en `PEN` y `USD` (renta fija vigente y rendimiento anual realizado BVL, `INV-C5`). |
| **`E3` Cierre de período** | Valida que no existan contratos activos sin cuota generada del mes. | Valida lecturas de servicios cerradas y sin pagos pendientes de conciliar antes del cierre definitivo. | **No aplica** (portafolio opera por corte anual calendario realizado por moneda). |
| **`E4` Política verificación** | No aplica. | `modo: "por_pago"`, `permitirAutoverificacion` parametrizable en `K9` (`NUC-I-15`). | **No aplica** (sin flujo de caja operativa `K4`). |
| **`E5` Eventos Outbox** | Escucha `pago.verificado` (`NUC-EV-09`) si requiere actualizar estado de cuota. | Publica eventos `c1.*` y escucha `obligacion.*` / `pago.*` / `periodo.cerrado`. | Publica eventos `inv.*` hacia `K7` (vencimientos de depósitos, fechas de entrega de dividendos). |
| **`E6` Trabajos programados** | Generación mensual de cuotas recurrentes. | Recordatorio mensual de lecturas (día parametrizado en `K9`), alertas de contratos por vencer y mora. | Revisión diaria de depósitos a plazo próximos a vencer y calendario de dividendos. |
| **`E7` Calificación (`K3`)** | No aplica. | Regla de puntualidad de inquilinos (E3+). | No aplica. |
| **`D1` Tipos `RefRegistro`** | `mcr.contrato`, `mcr.vigencia`. | `c1.inmueble` (`origen_centro_costo: true`), `c1.unidad` (`origen_centro_costo: true`), `c1.mantenimiento`, `c1.desalojo`. | `inv.cuenta_entidad`, `inv.deposito`, `inv.operacion_bursatil`, `inv.dividendo`, `inv.impuesto_pagado` (todos `origen_centro_costo: false`). |
| **`D2` Permisos** | `mcr.contrato.*`. | `c1.inmueble.*`, `c1.lectura.*`, `c1.desalojo.*`. | `inv.portafolio.ver`, `inv.operacion.registrar`, `inv.impuesto.registrar`. |
| **`D3` UI / `K9` / JSON Schema** | Parámetros de vencimiento y prorrateo de días. | Vocabulario inmobiliario, categorías `K4`, parámetros `K9` y esquemas JSON de `c1.unidad`/`c1.inmueble`. | Parámetros `K9` de tasas regulatorias editables (SMV, fondo de garantía, IGV — `INV-D-05`), sin tabla de tipo de cambio (`INV-RN-36`). |
| **`D4` Sensibilidad y retención** | Contratos retenidos 10 años. | `c1.dni_copia` y `c1.boleta_pago` restringidos; contratos 10 años. | Cuentas bancarias y cuenta CAVALI cifradas (`AES-256-GCM`) y enmascaradas; pólizas SAB y constancias de impuestos pagados con `conservar_hasta` de 10 años (`INV-RF-76`). |
