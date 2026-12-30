# ADR-003: Stack Web Unificado de Bajo Costo y Despliegue en Servidores Operados por el Equipo

| Campo | Valor |
|-------|-------|
| **ID** | `ADR-003` |
| **Estado** | Aceptado |
| **Fecha** | `2026-12-30` |
| **Issue Linear** | `FIN-9` |
| **Documentos relacionados** | [Arquitectura C4 SaaS](../01-arquitectura-c4-saas.md) · [ADR-001](./001-monolito-modular-single-codebase.md) · [ADR-002](./002-aislamiento-multitenant-postgresql-rls.md) · [Preguntas abiertas (`NUC-Q-32`, `NUC-Q-33`)](../../01-analisis-negocio/08-preguntas-abiertas.md) |

---

## 1. Contexto y Fuerzas en Juego

La elección tecnológica debe maximizar la velocidad de entrega de un equipo de **3 desarrolladores full-stack a tiempo parcial (~2 semestres)** y minimizar el costo fijo mensual, respetando todas las decisiones funcionales y de despliegue confirmadas:

1. **Servidores operados por el equipo (`CLI-Q-04`, `NUC-Q-32`, `NUC-RNF-23`):** el cliente descartó depender de servicios PaaS costosos en nube pública y acordó operar sobre servidores administrados por el equipo (compartido para pequeños, dedicado opcional para grandes).
2. **Interfaz Web (E1–E2) + Escritorio futuro (E3+) sin duplicar código (`NUC-Q-33`, `NUC-RNF-07`):** el piloto y empresas pequeñas usan navegador web responsivo; en Etapa 3+ empresas medianas/grandes podrán usar una app de escritorio que empaquete la misma interfaz web.
3. **Precisión financiera estricta (`NUC-RNF-10`):** prohibido el uso de punto flotante binario (`float` / `number` IEEE 754) en montos, porcentajes, prorrateos y cálculos de `INV-C1`..`INV-C6`.
4. **Confiabilidad sin infraestructura pesada (`NUC-RNF-09`, `NUC-RNF-22`):** eventos sin pérdida ni duplicados (Outbox), tareas programadas diarias (`E6`), validación de `campos_adicionales` vía JSON Schema y retención de respaldos y documentos por 10 años (`RPO <= 24 h`, `RTO <= 4 h`).

---

## 2. Alternativas Evaluadas por Eje

| Eje | Alternativas descartadas | Opción seleccionada | Motivo principal |
|-----|--------------------------|---------------------|------------------|
| **Lenguaje Backend + Frontend** | Dos lenguajes distintos (p. ej. Java/Spring o .NET en backend + TS en frontend) | **TypeScript estricto end-to-end** (Node.js LTS + React) | Elimina cambios de contexto en un equipo de 3 devs; permite compartir tipos de DTOs, contratos `E1`–`E7` y validadores `JSON Schema` (`Ajv`) entre backend y frontend. |
| **Interfaz Escritorio (E3+)** | App nativa separada (WPF / Swift / Qt) | **UI Web única empaquetada en Tauri** (o Electron) | Cero duplicación de vistas y lógica de presentación; Tauri genera binarios livianos (~10–15 MB) reutilizando la misma SPA web contra la misma API HTTPS. |
| **Base de datos y mensajería** | MySQL (sin RLS nativo comparable) + Redis/RabbitMQ/Kafka | **PostgreSQL 16+ único** (`NUMERIC` + `JSONB` + `FORCE RLS` + Outbox `SKIP LOCKED`) | Cumple [ADR-002](./002-aislamiento-multitenant-postgresql-rls.md) nativamente y cubre colas Outbox y locks de trabajos `E6` sin pagar ni mantener un *broker* adicional en Etapas 1–2. |
| **Despliegue y TLS** | Kubernetes / AWS ECS gestionado / RDS administrado | **Docker Compose + Caddy (TLS 1.3 automático)** sobre VPS/servidor Linux | Costo mensual mínimo, despliegue reproducible con un solo `docker compose up -d`, certificados Let's Encrypt automáticos y migración trivial a servidor dedicado. |

---

## 3. Decisión — Stack Tecnológico de Referencia

### 3.1. Backend (Monolito Modular)
- **Runtime y lenguaje:** **Node.js LTS** con **TypeScript** en modo estricto (`strict: true`).
- **Estructura HTTP y modularidad:** Framework modular ligero (**Fastify** o **NestJS**) organizado según [ADR-001](./001-monolito-modular-single-codebase.md) con `eslint-plugin-boundaries` en CI.
- **Exactitud financiera (`NUC-RNF-10`):** librería **`decimal.js`** (o `big.js`) obligatoria para toda operación aritmética en `K4`, `MCR`, `C1` e `INV`, respaldada por columnas `NUMERIC` en PostgreSQL y regla de linter que prohíbe aritmética nativa con `number` en servicios de dominio financiero.
- **Validación y seguridad:** **`Ajv`** (JSON Schema Draft 2020-12) para validar `campos_adicionales` (`D3`) y cargas HTTP; **`Argon2id`** para hashes de contraseñas; **TOTP (RFC 6238)** para 2FA; cifrado **`AES-256-GCM`** con clave en variable de entorno/gestor externo para campos `D4` (`NUC-RNF-21`).

### 3.2. Frontend Único (Web Responsiva E1–E2 + Escritorio E3+)
- **Stack UI:** **React + TypeScript + Vite + Tailwind CSS**, con diseño responsivo (*desktop-first* para operación financiera y adaptable a móvil/tablet para consultas y carga de comprobantes).
- **Empaquetado Escritorio (E3+):** **Tauri** (opción principal por bajo consumo de RAM y tamaño de instalador) o Electron como respaldo, cargando la misma aplicación web conectada por HTTPS al servidor del equipo.

### 3.3. Persistencia, Archivos, Correo y Respaldos
- **Base de datos:** **PostgreSQL 16+** con migraciones SQL versionadas en Git (p. ej. `Prisma Migrate`, `Drizzle Kit` o `Knex`/`node-pg-migrate` con soporte explícito de SQL puro para `FORCE RLS`, índices y políticas).
- **Almacenamiento de archivos:** Volumen privado en servidor Linux (estructura `storage/<organizacion_id>/<uuid>`) o almacenamiento compatible S3 autoalojado/económico, servido exclusivamente por la API tras validar sesión, organización y permisos `D4`.
- **Correo transaccional:** Proveedor SMTP económico/capa gratuita (p. ej. Brevo, Resend, Postmark o Amazon SES vía SMTP/TLS) desacoplado detrás de una interfaz `PuertoCorreo`.
- **Respaldos externos cifrados (`NUC-RNF-23`):** Cron nocturno ejecutando `pg_dump --format=custom` + sincronización incremental cifrada con **`restic`** (o `rclone crypt`) hacia almacenamiento de objetos externo de bajo costo (p. ej. Backblaze B2 / Cloudflare R2), garantizando `RPO <= 24 h` y `RTO <= 4 h` con retención histórica para cumplimiento de 10 años.

---

## 4. Consecuencias y Perfil de Costo

### Positivas
- **Costo operativo mínimo en Etapa 1–2:** 1 servidor Linux VPS/dedicado (~`US$ 15`–`40`/mes) + almacenamiento cifrado de respaldos (~`US$ 2`–`5`/mes) + SMTP en capa gratuita/inicial (~`US$ 0`–`15`/mes), manteniendo el costo fijo mensual muy por debajo de una arquitectura PaaS/microservicios.
- **Un solo lenguaje y una sola UI:** los 3 desarrolladores pueden trabajar indistintamente en backend, frontend, manifiestos `D3` y pruebas automatizadas.
- **Sin *vendor lock-in*:** Docker Compose + PostgreSQL + archivos estándar permiten mover toda la plataforma de un proveedor de servidores a otro (o a un servidor dedicado por cliente grande) en menos de 4 horas.

### Negativas y Mitigaciones
- **Riesgo de precisión flotante en JavaScript/TypeScript:** mitigado exigiendo representación serializada como `string` (`DecimalStr`) en API/DTOs, uso obligatorio de `Decimal` en dominio y columna `NUMERIC` en PostgreSQL (nunca `REAL`/`DOUBLE PRECISION`).
- **Operación manual del servidor Linux (parches de SO, monitoreo de disco y alertas):** mitigado documentando un *runbook* operativo en Fase de implementación, actualizaciones automáticas de seguridad del SO (`unattended-upgrades`), alertas de uso de disco/RAM y simulacros periódicos de restauración de respaldos en Etapa 2.
