# Manual Operativo del Equipo — Core SaaS (John, Jeanpier, Ilia)

> **Propósito:** Definir los roles de dominio del equipo, el estándar de trabajo diario en **Linear**, la integración con **Git/Pull Requests** y el método de trabajo asistido por IA en **Antigravity**.

---

## 1. Roles Oficiales del Equipo

Aunque los tres somos ingenieros full-stack y revisamos el trabajo de todos mediante Pull Requests, cada integrante es **Dueño de Dominio (Owner)** de un área específica para evitar superposiciones:

| Integrante | Rol Principal | Responsabilidad de Diseño / SRS | Responsabilidad en Desarrollo (Etapas 1 y 2) |
|------------|---------------|----------------------------------|----------------------------------------------|
| **John** | **TPM & Arquitecto Core SaaS** | Contacto con Cliente Piloto, Acuerdo Comercial/PI, SRS del Núcleo (`NUC`) y Motor de Cobro (`MCR`), Arquitectura C4/ADRs y Cronograma. | Capa 1 (Núcleo Multi-tenant, RBAC, Seguridad, Alertas Cron, Outbox, Tablero *Holding View*, Cierre de Mes). |
| **Jeanpier** | **Líder Dominio Clúster 1 & UX/UI** | SRS Clúster 1 Inmobiliario (`C1`), Diseño de Wireframes (Core y C1) y Presentación Ejecutiva. | Paquete Clúster 1 (Inmuebles, Unidades, Contratos, Vouchers, Prorrateo Agua/Luz, Limpieza) y Frontend UX. |
| **Ilia** | **Líder Motor Financiero, Datos & QA** | Conciliación de Fórmulas, SRS Inversiones (`INV`), Modelo ERD Completo (Core + C1 + INV), UX Inversiones y Trazabilidad. | Esquema SQL PostgreSQL (`FORCE RLS` + `SET LOCAL`), Motor de Cálculos (`DECIMAL`), Rendimiento m² y Módulo Inversiones (BVL/Plazos Fijos). |

---

## 2. Estándar de Trabajo en Linear

Linear es la única fuente de verdad del equipo para saber **qué está en curso, qué espera revisión y qué está terminado**. Está conectado directamente al repositorio de GitHub para automatizar el avance de cada issue (`FIN-X`).

### 2.1 Estados de una Issue (Workflow conectado a GitHub)

Cada tarea (`FIN-X`) transita por estos 4 estados:

| Estado | Significado | Cómo cambia |
|--------|-------------|-------------|
| **`Todo`** | Tarea priorizada en el Ciclo actual, lista para tomarse. | Planificación del equipo en Linear. |
| **`In Progress`** | El responsable ya está trabajando activamente en ella. *(Regla: máximo **2 issues** en `In Progress` por persona).* | Automático al crear y subir rama `<tipo>/FIN-X-...` (o manual al iniciar). |
| **`In Review`** | El cambio ya tiene Pull Request abierta en GitHub con reviewers asignados. | **Automático** al abrir PR con título `[FIN-X] ...` en GitHub. |
| **`Done`** | Todos los **Criterios de Aceptación** se cumplieron, la PR fue aprobada y está integrada en `main`. | **Automático** al hacer merge a `main` de una PR con `Closes FIN-X`. |

### 2.2 Ritmo de Trabajo (Ciclos)

- Trabajamos en **Ciclos semanales** visibles en la vista **Active Cycle** de Linear.
- **Sincronización dominical (20 min):** revisar el *Active Cycle*, destrabar PRs pendientes de review y priorizar las siguientes issues del ciclo.
- Si una issue es demasiado grande para una sola PR, se divide en sub-PRs usando `Part of FIN-X` y se cierra en la última con `Closes FIN-X` (o se crean sub-issues en Linear).

---

## 3. Estándar de Git, Pull Requests y Revisión con IA

> **Documento normativo completo:** Todo el procedimiento de ramas, *Conventional Commits*, redacción de PRs, automatización con Linear y auditoría asistida por IA está detallado en **[01-estandar-git-pr-linear.md](01-estandar-git-pr-linear.md)** y soportado por **[.github/PULL_REQUEST_TEMPLATE.md](../../../.github/PULL_REQUEST_TEMPLATE.md)**.

Resumen operativo del flujo obligatorio:

1. **Autor:**
   - Crea rama desde `main` actualizado: `git checkout -b <tipo>/FIN-X-<descripcion-corta>`.
   - Realiza commits atómicos en inglés (`<type>(<scope>): <imperative summary> [FIN-X]`) y sube la rama (`git push -u origin ...`).
   - Abre la PR en GitHub con título **`[FIN-X] <type>(<scope>): <resumen>`** (sin espacio dentro de `[ ]`), completa la plantilla (`Closes FIN-X`) y **asigna reviewers en GitHub**.
2. **Reviewer:**
   - Trae y revisa la rama localmente: `git fetch origin` → `git checkout <rama>`.
   - Ejecuta la **auditoría con IA** usando el prompt estándar de [01-estandar-git-pr-linear.md](01-estandar-git-pr-linear.md#paso-2-solicitar-auditoría-asistida-por-ia-en-el-repositorio) y valida los hallazgos con criterio humano.
   - Publica su veredicto en GitHub (`Approve` o `Request changes` con etiquetas `[bloqueante]`, `[sugerencia]`, `[pregunta]`).
3. **Cierre:**
   - Tras aprobación, el autor integra con **Squash and merge** a `main`, elimina la rama remota y Linear cierra automáticamente la issue a **`Done`**.

---

## 4. Flujo de Trabajo Asistido por IA (Antigravity)

Actuamos como **Arquitectos y Revisores** sobre los agentes de IA:

1. **Leer la Issue en Linear:** revisar entregables exactos y *Criterios de Aceptación* de `FIN-X`.
2. **Contextualizar siempre con la documentación vigente:** indicar a la IA que consulte los **SRS v1.0** correspondientes ([Núcleo y Motor](../../general/02-srs/README.md), [Clúster 1](../../clusters/cluster-1-activos-alquileres-espacios/02-srs/README.md) o [Inversiones](../../modulos/inversiones-y-liquidez/02-srs/README.md)) antes de proponer diseño o código.
3. **Auditar las Reglas de Oro antes de subir PR:**
   - **Cero lógica de vertical en el Núcleo (`NUC-RN-24`):** `docs/general/` y `nucleo/` son 100 % agnósticos al rubro.
   - **Aislamiento multi-tenant:** toda tabla operativa lleva `organizacion_id` + `FORCE RLS` + `SET LOCAL app.organizacion_id`.
   - **Inmutabilidad (`NUC-RN-01`):** nada se sobrescribe ni borra en tarifas, parámetros ni `Movimiento`; períodos cerrados nunca se reabren (`NUC-D-10`).
   - **Ocultamiento de agregados al operador (`NUC-RN-12`, `NUC-RN-30`):** el analista no ve totales, sumas ni ganancias.
   - **Precisión monetaria (`NUC-I-14`):** tipo `DECIMAL`/`NUMERIC`, nunca `float`.
   - **Separación de funciones:** `NUC-I-09` (tareas), `NUC-I-10` (aprobaciones) y `NUC-I-15` (pagos).
4. **Integrar siempre mediante PR revisada** siguiendo la Sección 3.