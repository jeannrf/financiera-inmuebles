# Arquitectura Técnica SaaS (Modelo C4)

| Campo | Valor |
|-------|-------|
| **Código** | `ARQ-NUC-01` |
| **Versión** | `1.0` |
| **Fecha** | `2026-12-30` |
| **Estado** | Aprobado para Fase 0 (`FIN-9`) |
| **Issue Linear** | `FIN-9` |
| **Documentos base** | [SRS Núcleo SaaS (`SRS-NUC-01`)](../02-srs/01-srs-nucleo-saas.md) · [Motor de Cobro Recurrente (`SRS-MCR-01`)](../02-srs/02-especificacion-motor-cobro-recurrente.md) · [SRS Clúster 1 (`SRS-C1-01`)](../../clusters/cluster-1-activos-alquileres-espacios/02-srs/01-srs-cluster-1-inmobiliario.md) · [SRS Inversiones y Liquidez (`SRS-INV-01`)](../../modulos/inversiones-y-liquidez/02-srs/01-srs-inversiones-y-liquidez.md) |
| **Documentos hermanos** | [Puntos de Extensión y Contratos (`ARQ-EXT-02`)](./02-puntos-de-extension-y-contratos.md) · [ADR-001](./adr/001-monolito-modular-single-codebase.md) · [ADR-002](./adr/002-aislamiento-multitenant-postgresql-rls.md) · [ADR-003](./adr/003-stack-web-bajo-costo-servidores-equipo.md) |

---

## 1. Propósito, Principios y Arquitectura de 5 Capas

Este documento define la arquitectura técnica de la **Plataforma de Gestión Multinegocio (SaaS)** usando los tres primeros niveles del modelo **C4** (Contexto, Contenedores y Componentes), junto con sus vistas dinámicas críticas y su hoja de ruta de implementación por etapas (`Etapa 1`, `Etapa 2`, `Etapa 3+`).

La arquitectura responde a un problema central: operar **un solo código base** (`single-codebase`) capaz de servir múltiples negocios de distintos rubros (**6 clústeres** previstos más módulos transversales como **Inversiones y Liquidez**) para múltiples organizaciones clientes, construido y operado por un equipo reducido de **3 desarrolladores** con infraestructura de bajo costo en **servidores operados por el equipo** (`NUC-Q-32`, `NUC-Q-33`, `NUC-RNF-07`, `NUC-RNF-23`).

### 1.1. Las 5 Capas del Sistema y Módulos Transversales

| Capa | Ubicación lógica | Qué contiene | Cambia cuando… |
|------|------------------|--------------|----------------|
| **Capa 1 — Núcleo transversal** | `src/nucleo/` (`K1`–`K9`) | Plataforma y catálogo (`K1`), identidad y RBAC (`K2`), directorio (`K3`), finanzas operativas (`K4`), documentos (`K5`), colaboración: tareas y aprobaciones (`K6`), alertas y planificador (`K7`), tablero Holding y reportes (`K8`), configuración y auditoría (`K9`). | Evoluciona una capacidad común a **todos** los negocios. **Nunca** conoce a un clúster ni a un cliente. |
| **Capa 2 — Motores transversales** | `src/motores/` (p. ej. `cobro-recurrente`) | Reglas reutilizadas por 2 o más clústeres (p. ej. `MCR` para contratos con vigencia histórica inmutable y generación periódica de cuotas). | Se incorpora o evoluciona un motor compartido entre clústeres. |
| **Capa 3 — Paquetes de dominio (clústeres)** | `src/paquetes/` (p. ej. `c1-activos`) | Entidades y lógica propia de un clúster (inmuebles, unidades, prorrateo de servicios, mantenimiento, desalojo en `C1`). | Se habilita un clúster nuevo (`C1`..`C6`). Se conecta al núcleo únicamente vía `E1`–`E7` y `D1`–`D4`. |
| **Capa 4 — Plantillas declarativas** | `src/plantillas/` (YAML + JSON Schema) | Vocabulario, menús, roles base, categorías de `K4`, parámetros `K9` y esquemas JSON de `campos_adicionales` (p. ej. `1.1-inmobiliaria`, `1.2-coworking`). | Se agrega un sub-tipo de negocio dentro de un clúster existente (sin escribir código de negocio). |
| **Capa 5 — Configuración de negocio** | Base de datos (`nuc_parametro`, `nuc_categoria`, etc.) | Valores concretos por `Organizacion` y `Negocio` (umbrales de aprobación, días de alerta, moneda, etiquetas, categorías propias). | Un cliente ajusta sus reglas desde la UI sin desplegar código. |
| **Módulos extra (complementos)** | `src/modulos/` (p. ej. `inversiones-y-liquidez`) | Capacidades independientes que cualquier dueño puede activar como un `Negocio` dedicado sin depender de un clúster operativo (p. ej. portafolio `INV` en `S/` y `US$` sin movimientos en `K4`, `INV-D-02`, `INV-D-03`). | Se agrega un complemento transversal que se conecta directamente a `src/nucleo/`. |

### 1.2. Regla de Oro: Metadato vs. Código

- **Va en código (Capas 1–3 y Módulos):** invariantes financieras, cálculos exactos con `Decimal` (`NUC-RNF-10`), máquinas de estado, generación de obligaciones (`E1`), validaciones de cierre (`E3`) y flujos transaccionales.
- **Va en metadatos (Capas 4–5):** nombres visibles de campos/menús, categorías iniciales, parámetros numéricos/temporales en `K9` (como días de aviso o tasas fijas regulatorias editables en `INV`), esquemas de validación `JSON Schema` para `campos_adicionales JSONB` y activación de políticas (`E4`).
- **Prohibiciones arquitectónicas:** no existen ramas o *forks* por cliente (`OE-NUC-03`), no existen tablas EAV (*Entity-Attribute-Value*, `NUC-RNF-16`), y no se permite ninguna importación desde `src/nucleo/` hacia `src/motores/`, `src/paquetes/` o `src/modulos/` (`NUC-RNF-15`).

### 1.3. Trazabilidad hacia Atributos de Calidad (`NUC-RNF`)

| Atributo (`SRS-NUC-01`) | Mecanismo arquitectónico | Etapa de exigencia |
|-------------------------|--------------------------|--------------------|
| `NUC-RNF-01`, `02`, `03`, `21` (Seguridad y Ley 29733) | TLS 1.3 en proxy inverso, `Argon2id` + sesiones revocables + 2FA TOTP, RBAC en servidor, `AES-256-GCM` para campos `D4` y auditoría *append-only*. | E1 (base y TLS/RBAC/auditoría); E2 (cifrado de campo `D4` y 2FA opcional/forzado). |
| `NUC-RNF-14` (Aislamiento multi-tenant) | `organizacion_id` obligatorio + PostgreSQL `FORCE ROW LEVEL SECURITY` + `SET LOCAL app.organizacion_id` por transacción ([ADR-002](./adr/002-aislamiento-multitenant-postgresql-rls.md)). | E1 (obligatorio desde el día 1). |
| `NUC-RNF-09` (Confiabilidad de eventos y jobs) | Patrón *Transactional Outbox* (`nuc_outbox_evento`) en la misma transacción SQL + tabla de idempotencia de trabajos programados (`nuc_ejecucion_trabajo`). | E1 (Outbox y Scheduler idempotente). |
| `NUC-RNF-10` (Exactitud numérica) | `NUMERIC` en PostgreSQL + librería `Decimal` en backend; prohibido `float` / `number` IEEE 754 para dinero, porcentajes y tasas. | E1 (verificado por linter en CI). |
| `NUC-RNF-07`, `23` (Portabilidad y operación en servidores) | Monolito modular empaquetado en Docker Compose sobre servidores Linux del equipo; UI Web única reutilizable en Tauri/Electron en E3+; respaldos cifrados diarios (`RPO <= 24 h`, `RTO <= 4 h`). | E1 (Web + servidor Linux + backups); E3+ (empaquetado escritorio). |
| `NUC-RNF-15`, `16` (Extensibilidad) | 7 puntos de extensión (`E1`–`E7`) + 4 declaraciones (`D1`–`D4`) + verificación estática de fronteras en CI ([ARQ-EXT-02](./02-puntos-de-extension-y-contratos.md)). | E1 (`E1`–`E6` base, `D1`–`D4`); E3+ (`E7` y `E4` cierre de caja). |
| `NUC-RNF-22` (Retención legal 10 años) | Metadato `conservar_hasta` en documentos (`K5`) y constancias tributarias (`INV-RF-76`) con protección contra borrado físico prematuro. | E1 (metadato y bloqueo de borrado). |

---

## 2. Nivel 1 C4 — Diagrama de Contexto del Sistema

Muestra la plataforma como una caja negra, los actores que interactúan con ella y los sistemas externos reales (distinguiendo lo activo en **Etapa 1** de las integraciones opcionales diferidas a **Etapa 2 / 3+**).

```mermaid
flowchart LR
    subgraph Actores["Actores del Sistema"]
        DUENO["Dueño / Inversionista - Holding, aprobaciones, inversiones"]
        ANALISTA["Analista / Operador - Operación diaria, cobros, lecturas, tareas"]
        CONTRA["Contraparte Externa - Inquilino / Proveedor (E2/E3+)"]
        ADMIN["Admin. de Plataforma - Catálogo organizaciones y soporte"]
        CONSTR["Constructor de Paquetes - Clústeres y plantillas YAML"]
    end

    SAAS["Plataforma SaaS Gestión Multinegocio (Monolito Modular + RLS)"]

    subgraph ExtE1["Sistemas Externos Activos (Etapa 1)"]
        SMTP["Proveedor SMTP Transaccional - Alertas y recordatorios"]
        STORAGE["Almacenamiento Privado - Comprobantes, contratos y respaldos"]
    end

    subgraph ExtFut["Integraciones Opcionales (Etapa 2 / Etapa 3+)"]
        MSG["Pasarelas SMS / WhatsApp - Recordatorios y avisos"]
        DOC_EXT["OCR y PSE / OSE SUNAT - Comprobantes y facturación"]
        LLM["Servicio IA Asistiva - Consultas anonimizadas (NUC-RN-29)"]
    end

    DUENO -->|"HTTPS (Web E1-E2 / Escritorio E3+)"| SAAS
    ANALISTA -->|"HTTPS (Web E1-E2 / Escritorio E3+)"| SAAS
    CONTRA -.->|"Portal restringido HTTPS (E2/E3+)"| SAAS
    ADMIN -->|"Panel interno catálogo HTTPS"| SAAS
    CONSTR -->|"Git / CI-CD (paquetes y YAML)"| SAAS

    SAAS -->|"SMTP/TLS (reintentos Outbox)"| SMTP
    SAAS -->|"API autenticada / volumen cifrado"| STORAGE
    SAAS -.->|"HTTPS / Webhook (E2+)"| MSG
    SAAS -.->|"HTTPS API (E3+)"| DOC_EXT
    SAAS -.->|"HTTPS sin PII (E3+)"| LLM
```

### 2.1. Actores y Fronteras Externas

| Actor / Sistema Externo | Interacción principal | Etapa | Política de seguridad y degradación |
|-------------------------|-----------------------|-------|-------------------------------------|
| **Dueño / Inversionista** | Vista Holding (`K8`), aprobaciones (`K6`), cierres de período, reportes P&L y portafolio `INV`. | E1 | Sesión autenticada, 2FA TOTP disponible, permiso `tablero.ver` y `finanzas.ver_totales`. |
| **Analista / Operador** | Registro de pagos, egresos, contratos, lecturas y tareas del negocio asignado. | E1 | RBAC por membresía + regla `NUC-RN-30` (sin acceso a totales globales si no posee `finanzas.ver_totales`). |
| **Contraparte externa** | Recepción de avisos por correo (E1) y consulta/subida acotada en portal (E2/E3+). | E1 (correo) / E2+ (portal) | Nunca accede a datos de otras contrapartes ni del negocio. |
| **Admin. de Plataforma / Soporte** | Alta de organizaciones (`NUC-RF-16`), activación de paquetes, diagnóstico con consentimiento temporal. | E1 | Panel de catálogo sin acceso a tablas financieras operativas (`ADR-002`). |
| **Proveedor SMTP Transaccional** | Envío de correos desde `K7` (vencimientos, alertas de mora, vencimientos de depósitos `INV`). | E1 | Si SMTP falla, la transacción de negocio **no se revierte** (`NUC-RNF-08`); el evento reintenta vía Outbox y la alerta queda visible en bandeja interna. |
| **Almacenamiento Privado y Respaldos** | Custodia de vouchers, contratos, recibos, pólizas SAB y constancias tributarias (retención 10 años). | E1 | Sin URLs públicas permanentes; toda descarga valida sesión + organización + permiso `D4`. Respaldo cifrado externo diario. |
| **SMS / WhatsApp / OCR / PSE-OSE / IA** | Extensiones progresivas de comunicación, comprobantes y asistencia analítica. | E2–E3+ | Desacopladas detrás de puertos/adaptadores; el proveedor de IA nunca recibe nombres reales ni documentos de identidad (`NUC-RN-29`). |
| **Bancos / SAB / BVL / CAVALI** | **Excluidos explícitamente de integración directa.** | No aplica | `INV` opera mediante registro asistido con adjunto de póliza/constancia y tasas regulatorias editables en `K9` (`INV-D-05`, `INV-D-10`); no existen conectores bancarios ni *scraping*. |

---

## 3. Nivel 2 C4 — Diagrama de Contenedores y Topología de Despliegue

Refleja las decisiones confirmadas en Ronda 2 (`CLI-Q-04`, `NUC-Q-32`, `NUC-Q-33`): **servidores Linux operados por el equipo**, una **única interfaz web responsiva** para clientes pequeños y piloto (E1–E2), y un **contenedor de escritorio** (Tauri o Electron) en Etapa 3+ que empaqueta la misma UI web sin duplicar código.

```mermaid
flowchart TB
    subgraph Clientes["Capa de Presentación (Misma UI Web)"]
        WEB["Aplicación Web Responsiva - Navegador (E1-E2: Piloto y Pequeñas)"]
        DESK["App de Escritorio Tauri / Electron - Misma UI Web (E3+: Medianas y Grandes)"]
    end

    subgraph Server["Servidor Linux Operado por el Equipo (Docker Compose)"]
        PROXY["Proxy Inverso TLS (Caddy / Nginx) - HTTPS TLS 1.3 + Rate Limit"]

        subgraph AppHost["Runtime del Monolito Modular (Single-Codebase)"]
            API["Servidor API HTTP - REST/JSON + Auth + RBAC + JSON Schema + RLS"]
            WORKER["Planificador + Worker Outbox - Cron diario E6 y nuc_outbox_evento"]
        end

        DB[("PostgreSQL 16+ - NUMERIC, JSONB, FORCE RLS, nuc_outbox_evento")]
        FS[("Volumen Privado de Archivos - Fuera de webroot / S3 local")]
    end

    subgraph Externos["Servicios Externos de Operación"]
        BACKUP[("Respaldos Cifrados Externos - RPO <= 24h / RTO <= 4h")]
        SMTP2["Proveedor SMTP Transaccional"]
    end

    WEB -->|"HTTPS (TLS 1.3)"| PROXY
    DESK -.->|"HTTPS (TLS 1.3) - E3+"| PROXY
    PROXY -->|"HTTP interno"| API

    API -->|"SQL en transacción con SET LOCAL app.organizacion_id"| DB
    WORKER -->|"FOR UPDATE SKIP LOCKED + SET LOCAL por organización"| DB

    API -->|"Lectura / Escritura autenticada"| FS
    WORKER -->|"Envío correos K7"| SMTP2

    DB -->|"Dump diario cifrado"| BACKUP
    FS -->|"Sincronización diaria cifrada"| BACKUP
```

### 3.1. Responsabilidad de cada Contenedor

| Contenedor | Tecnología de referencia ([ADR-003](./adr/003-stack-web-bajo-costo-servidores-equipo.md)) | Responsabilidades clave |
|------------|----------------------------------------------------------------------------------------|-------------------------|
| **Aplicación Web Responsiva** | SPA/SSR TypeScript + React + Tailwind CSS | Vistas de Holding (`K8`), operación diaria por negocio (`C1`), portafolio (`INV`), formularios generados/validados contra `D3` y gestión de adjuntos. |
| **App de Escritorio (E3+)** | Tauri (preferido por bajo consumo) o Electron | Ventana instalable para clientes medianos/grandes que carga la misma aplicación web contra el mismo backend HTTPS; cero lógica de negocio duplicada. |
| **Proxy Inverso TLS** | Caddy (TLS automático) o Nginx + Certbot | Terminación HTTPS TLS 1.3, redirección HTTP → HTTPS, cabeceras HSTS/CSP, compresión y límite de tasa en endpoints de autenticación. |
| **Servidor API HTTP (Monolito Modular)** | Node.js LTS + TypeScript estricto + `Decimal.js` + `Ajv` | Expone la API versionada `/api/v1/*`, autentica sesiones (`Argon2id` + cookie `HttpOnly`/`Secure` o token revocable), valida RBAC y `NUC-RN-30`, abre transacciones con `SET LOCAL app.organizacion_id` y ejecuta los módulos de negocio. |
| **Planificador + Worker Outbox** | Proceso secundario del mismo repositorio Node.js/TypeScript | (1) Lee `nuc_outbox_evento` en lotes con `FOR UPDATE SKIP LOCKED` y despacha a suscriptores `E5` y SMTP; (2) Ejecuta trabajos programados `E6` (cuotas `MCR`, recordatorios `C1`, vencimientos `INV`, apertura automática de período) iterando organización por organización. |
| **PostgreSQL 16+** | PostgreSQL en contenedor con volumen persistente | Única base de datos operativa y de colas en Etapas 1–2. Garantiza integridad ACID, `NUMERIC` exacto, `JSONB`, `FORCE ROW LEVEL SECURITY` por `organizacion_id` y auditoría *append-only*. |
| **Volumen Privado de Archivos** | Directorio cifrado en disco o MinIO/S3 privado | Guarda binarios (`voucher`, `contrato`, `póliza SAB`, `recibo`) indexados por UUID y organizados por `organizacion_id/`. Nunca se expone directamente al proxy; la API transmite el archivo en *streaming* tras validar permisos. |

### 3.2. Modalidades de Despliegue Soportadas sin Cambiar Código

1. **Servidor compartido multi-tenant (Etapas 1–2 y clientes pequeños):** una instancia de Docker Compose aloja múltiples `Organizacion` en la misma base PostgreSQL protegida por `FORCE RLS`.
2. **Servidor dedicado por cliente grande (Etapa 3+, opcional bajo contrato):** el mismo paquete Docker Compose se despliega en un servidor Linux exclusivo operado por el equipo, manteniendo `FORCE RLS` activa como defensa en profundidad.

---

## 4. Nivel 3 C4 — Diagrama de Componentes del Monolito Modular

Muestra la organización interna del backend en un único repositorio (`single-codebase`) con fronteras estrictas de compilación y el grafo acíclico del Núcleo (`K1`–`K9`).

```mermaid
flowchart TB
    REQ["Petición HTTPS desde Proxy"]

    subgraph Pipeline["Pipeline Transversal HTTP (src/infra/http/)"]
        AUTH["Middleware Auth y Sesión (Argon2id / 2FA / Revocación)"]
        RBAC["Guardia RBAC y Segregación (Permisos K2 + NUC-I-09/10/15)"]
        CONF["Filtro Confidencialidad (NUC-RN-30: oculta totales)"]
        TXRLS["Gestor Transaccional RLS (BEGIN + SET LOCAL app.organizacion_id)"]
    end

    subgraph Extensibility["Registro de Extensibilidad (src/nucleo/extensiones/)"]
        REG["ExtensionRegistry (Contratos E1 a E7)"]
        MAN["ManifestLoader (D1 a D4 + Plantillas YAML + JSON Schema)"]
    end

    subgraph Nucleo["Capa 1: Núcleo Transversal (src/nucleo/ - Grafo Acíclico)"]
        K1["K1: Plataforma y Catálogo (Organizacion, Negocio, Plantilla)"]
        K2["K2: Identidad y Acceso (Usuario, Membresia, Cargo, Permiso)"]
        K3["K3: Directorio (Contacto y Proyección CalificacionPago)"]
        K4["K4: Finanzas Central (Obligacion, Pago, Movimiento, Periodo)"]
        K5["K5: Documentos y Retención (conservar_hasta 10 años)"]
        K6["K6: Colaboración (Tareas, ReglaAprobacion, Solicitudes)"]
        K7["K7: Alertas, Notificaciones y Planificador"]
        K8["K8: Tablero Holding y Reportes (Tarjetas E2 y P&L)"]
        K9["K9: Configuración (Parametro) y Auditoría Append-Only"]
        OUTBOX["Transactional Outbox (nuc_outbox_evento)"]
    end

    subgraph CapasSup["Capas Superiores y Módulos (Importan solo hacia abajo)"]
        MCR["Capa 2: motores/cobro-recurrente (Contratos, Vigencias, E1)"]
        C1["Capa 3: paquetes/c1-activos (Inmuebles, Unidades, Prorrateo, Cap Rate)"]
        INV["Módulo Extra: modulos/inversiones-y-liquidez (Renta Fija, BVL, Sin K4)"]
    end

    REQ --> AUTH --> RBAC --> CONF --> TXRLS

    TXRLS --> K8
    TXRLS --> C1
    TXRLS --> INV
    TXRLS --> MCR

    MCR -->|"usa contratos"| K4
    MCR -->|"registra E1, E6"| REG
    C1 -->|"usa"| MCR
    C1 -->|"usa K1-K9"| Nucleo
    C1 -->|"registra E1-E6, D1-D4"| REG
    C1 -->|"declara YAML"| MAN
    INV -->|"usa K1, K2, K5, K7, K8, K9 (NO K4)"| Nucleo
    INV -->|"registra E2, E5, E6, D1-D4"| REG
    INV -->|"declara YAML"| MAN

    K8 -->|"consulta E2"| REG
    K8 -->|"lee movimientos"| K4
    K4 -->|"valida E3, E4 y publica"| OUTBOX
    K6 -->|"orquesta aprobaciones"| K4
    K6 -->|"adjunta"| K5
    K7 -->|"consume vía E5"| OUTBOX
    K3 -->|"actualiza vía E5/E7"| OUTBOX
    K4 -->|"usa"| K3
    K4 -->|"usa"| K5
    K4 -->|"usa"| K2
    K4 -->|"usa"| K9
    K2 -->|"usa"| K1
    K1 -->|"usa"| K9
```

### 4.1. Estructura Física del Repositorio y Prefijos de Base de Datos

| Directorio | Capa | Prefijo de tablas SQL | Dependencias permitidas | Dependencias prohibidas |
|------------|------|-----------------------|-------------------------|-------------------------|
| `src/nucleo/k1-plataforma/` .. `k9-config/` | Capa 1 (Núcleo) | `nuc_*` | Solo otros módulos `k*` respetando el grafo acíclico y `src/infra/` | **Ninguna** hacia `motores/`, `paquetes/`, `modulos/` o `plantillas/`. |
| `src/motores/cobro-recurrente/` | Capa 2 (Motor) | `mcr_*` | `src/nucleo/*` (puertos públicos) | `src/paquetes/*`, `src/modulos/*`. |
| `src/paquetes/c1-activos/` | Capa 3 (Clúster 1) | `c1_*` | `src/nucleo/*`, `src/motores/cobro-recurrente/` | Otros `src/paquetes/*`, `src/modulos/*`. |
| `src/modulos/inversiones-y-liquidez/` | Módulo Extra | `inv_*` | `src/nucleo/*` (excepto escritura en `K4`) | `src/motores/*`, `src/paquetes/*`. |
| `src/plantillas/` | Capa 4 (Metadatos) | *(sembrado en `nuc_*`)* | Referencias declarativas por código a paquetes/módulos | Código ejecutable de negocio. |
| `src/infra/` | Infraestructura | *(pool SQL, HTTP, SMTP, storage)* | Librerías externas y puertos de `src/nucleo/` | Lógica de negocio de dominio. |

### 4.2. Convivencia Real: Clúster 1 (`C1`) e Inversiones (`INV`) en el Mismo Monolito

Los ajustes recientes de `SRS-INV-01` (PR #12) y `SRS-C1-01` quedan reflejados limpiamente sin excepciones en el núcleo:

- **Clúster 1 (`c1-activos`):** usa `MCR` (`E1`) para emitir cuotas mensuales de alquiler y servicios, escribe pagos verificados y egresos en `K4`, sincroniza `Inmueble` y `Unidad` como `CentroCosto` en `K4` (`D1`), bloquea el cierre definitivo (`E3`) si hay pendientes sin resolver y reporta su tarjeta `E2` en modo `cobranza_objetivo` filtrando `categorias_objetivo: ["Alquiler"]` para excluir reembolsos *pass-through* de servicios.
- **Inversiones y Liquidez (`inversiones-y-liquidez`):** opera como un `Negocio` dedicado ("Inversiones") dentro de la misma `Organizacion` (`INV-D-02`), **no** escribe `Movimiento` en `K4` (`INV-D-03`), mantiene `PEN` (`S/`) y `USD` (`US$`) estrictamente separados sin tabla de tipo de cambio (`INV-RN-36`, `INV-RN-48`), encapsula sus fórmulas financieras exactas (`INV-C1` a `INV-C6`) en un motor puro interno, usa `K9` para parámetros editables de tasas regulatorias (SMV, fondo de garantía, IGV — `INV-D-05`), usa `K5` con `conservar_hasta` de 10 años para pólizas y constancias de impuestos efectivamente pagados (`INV-D-10`, `INV-RF-76`), dispara alertas de vencimiento/dividendos hacia `K7` mediante Outbox (`E5` + `E6`), y publica su tarjeta Holding en `K8` mediante `E2` en modo `indicadores_propios` multimoneda.

---

## 5. Vistas Dinámicas (Flujos Arquitectónicos Críticos)

### 5.1. Petición Autenticada con RBAC, Filtro `NUC-RN-30` y Aislamiento RLS

```mermaid
sequenceDiagram
    actor U as Usuario (Analista / Dueño)
    participant API as Servidor API (Pipeline HTTP)
    participant K2 as K2 Identidad y RBAC
    participant MOD as Módulo (p. ej. K4 / C1 / INV)
    participant PG as PostgreSQL 16+ (FORCE RLS)

    U->>API: HTTPS Request (cookie de sesión + negocio_id)
    API->>K2: Validar sesión activa y membresía en negocio_id
    K2-->>API: Contexto usuario_id, organizacion_id y permisos
    API->>API: Verificar permiso requerido y segregación (NUC-I-15)
    API->>PG: BEGIN
    API->>PG: SET LOCAL app.organizacion_id = 'org_uuid'
    API->>MOD: Ejecutar caso de uso con transacción aislada
    MOD->>PG: SELECT / INSERT / UPDATE (sin filtro manual obligatorio)
    PG-->>MOD: Solo filas donde organizacion_id coincide con current_setting
    MOD-->>API: DTO de respuesta
    API->>PG: COMMIT (libera contexto SET LOCAL al devolver conexión al pool)
    API->>API: Si falta finanzas.ver_totales, omitir totales agregados (NUC-RN-30)
    API-->>U: 200 OK (JSON filtrado)
```

### 5.2. Escritura Transaccional y Despacho Idempotente vía *Transactional Outbox*

Garantiza **0 pérdidas y 0 duplicados efectivos** (`NUC-RNF-09`) sin introducir un *broker* distribuido en Etapas 1–2.

```mermaid
sequenceDiagram
    participant MOD as Caso de Uso (p. ej. K4 Verificar Pago)
    participant PG as PostgreSQL (nuc_* + nuc_outbox_evento)
    participant W as Worker Outbox
    participant SUB as Suscriptor E5 (K7 Alertas / K3 Calificación)
    participant SMTP as Proveedor SMTP

    MOD->>PG: BEGIN + SET LOCAL app.organizacion_id
    MOD->>PG: UPDATE nuc_pago SET estado = 'verificado'
    MOD->>PG: INSERT nuc_movimiento + INSERT nuc_auditoria
    MOD->>PG: INSERT nuc_outbox_evento (tipo = 'pago.verificado', estado = 'pendiente')
    MOD->>PG: COMMIT (cambio de dominio y evento nacen juntos)

    loop Polling controlado cada N segundos
        W->>PG: SELECT * FROM nuc_outbox_evento WHERE estado = 'pendiente' FOR UPDATE SKIP LOCKED LIMIT 50
        PG-->>W: Lote de eventos pendientes
        W->>PG: BEGIN + SET LOCAL app.organizacion_id = evento.organizacion_id
        W->>SUB: manejar(evento)
        SUB->>PG: INSERT nuc_outbox_consumo (evento_id, suscriptor_id) ON CONFLICT DO NOTHING
        SUB->>PG: Ejecutar efecto (crear Alerta K7 / actualizar proyección K3)
        SUB->>SMTP: Enviar correo si aplica (fallo no revierte dominio, agenda reintento)
        W->>PG: UPDATE nuc_outbox_evento SET estado = 'despachado' + COMMIT
    end
```

### 5.3. Planificador Multi-Organización (`E6`) y Panel Interno de Catálogo (`NUC-RF-16`)

```mermaid
sequenceDiagram
    participant CRON as Planificador Diario (05:00 hora local)
    participant PG as PostgreSQL (FORCE RLS)
    participant REG as ExtensionRegistry (Trabajos E6)

    CRON->>PG: Consultar IDs de organizaciones activas (rol mínimo 'app_scheduler_catalog')
    PG-->>CRON: Lista [org_1, org_2, ..., org_N]

    loop Por cada organizacion_id (aislamiento estricto)
        CRON->>PG: BEGIN + SET LOCAL app.organizacion_id = org_i
        CRON->>PG: Obtener negocios activos y trabajos E6 aplicables a fecha_corte
        CRON->>PG: INSERT nuc_ejecucion_trabajo (negocio_id, codigo, fecha) ON CONFLICT DO NOTHING
        alt Ejecución nueva (idempotente)
            CRON->>REG: ejecutarTrabajo(ctx_tx, negocio_id, fecha_corte)
            REG->>PG: Emitir cuotas E1 / alertas vencimiento INV / recordatorios C1 + Outbox
            CRON->>PG: UPDATE nuc_ejecucion_trabajo SET estado = 'completado' + COMMIT
        else Ya ejecutado para esa fecha
            CRON->>PG: ROLLBACK (omite duplicado)
        end
    end
```

> **Regla de aislamiento para `NUC-RF-16` (Panel Interno):** El Panel Interno de la plataforma opera con un rol PostgreSQL dedicado de solo catálogo (`app_platform_admin`) que solo puede leer/escribir tablas de registro organizacional (`nuc_organizacion`, `nuc_plan`, `nuc_plantilla_catalogo`) y **carece de privilegios `SELECT`** sobre tablas financieras, documentales o de inversión (`nuc_movimiento`, `nuc_pago`, `c1_*`, `inv_*`).

---

## 6. Evolución Arquitectónica por Etapas

| Dimensión | Etapa 1 (Piloto Cliente Real) | Etapa 2 (Pre-comercial / Primeros Clientes) | Etapa 3+ (Escala y Clientes Grandes) |
|-----------|-------------------------------|---------------------------------------------|--------------------------------------|
| **Interfaz** | Web responsiva única (`C1` + `INV`). | Web responsiva + Holding View (`K8`) + Portal acotado para contrapartes. | Contenedor de escritorio (Tauri/Electron) empaquetando la misma UI Web. |
| **Paquetes activos** | `nucleo` + `mcr` + `c1-activos` (`1.1-inmobiliaria`) + `inversiones-y-liquidez`. | Plantilla `1.2-coworking` (YAML) + segundo clúster (`C2` o `C4`). | Clústeres adicionales (`C3`, `C5`, `C6`) y módulos extra. |
| **Puntos de extensión** | `E1`, `E4` (`por_pago` + `NUC-I-15`), `E5` (Outbox), `E6` (cron diario) y `D1`–`D4`. | `E2` (Holding View `K8`, ambos modos), `E3` (cierre de período), `E7` (calificación `K3`), endurecimiento `D4` y SMS/WhatsApp. | `E4` (`por_cierre_de_caja` con arqueo ciego), OCR, PSE/OSE e IA anonimizada. |
| **Despliegue** | 1 servidor Linux operado por el equipo (Docker Compose) + respaldo cifrado externo diario. | Staging + Producción con monitoreo automatizado, simulacros de restauración y alertas de salud. | Opcionalmente servidores dedicados por cliente grande y extracción selectiva de workers si la carga lo exige ([ADR-001](./adr/001-monolito-modular-single-codebase.md)). |
