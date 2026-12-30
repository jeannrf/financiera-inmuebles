# ADR-002: Aislamiento Multi-tenant en Base de Datos Compartida con PostgreSQL RLS

| Campo | Valor |
|-------|-------|
| **ID** | `ADR-002` |
| **Estado** | Aceptado |
| **Fecha** | `2026-12-30` |
| **Issue Linear** | `FIN-9` |
| **Documentos relacionados** | [Arquitectura C4 SaaS](../01-arquitectura-c4-saas.md) · [SRS Núcleo (`SRS-NUC-01`)](../../02-srs/01-srs-nucleo-saas.md) · [ADR-001](./001-monolito-modular-single-codebase.md) · [ADR-003](./003-stack-web-bajo-costo-servidores-equipo.md) |

---

## 1. Contexto y Fuerzas en Juego

La plataforma aloja información financiera sensible, documentos de identidad y respaldos tributarios de múltiples organizaciones clientes (`NUC-RN-20`, `NUC-RN-21`, `NUC-I-01`, `NUC-RNF-02` — Ley 29733 de Protección de Datos Personales en Perú, y `NUC-RNF-14`).

Además, la decisión de despliegue de Ronda 2 (`CLI-Q-04`, `NUC-Q-32`) establece que el equipo opera **servidores Linux propios**:
- **Clientes pequeños (como el cliente piloto):** comparten un servidor multi-tenant para mantener costos bajos.
- **Clientes medianos/grandes (Etapa 3+, opcional):** pueden alojarse en un servidor dedicado operado por el equipo, usando el **mismo código y esquema de base de datos**.

Cualquier fuga de datos entre organizaciones por un olvido en una consulta SQL o un error de ORM sería un incidente crítico de seguridad y confianza.

---

## 2. Alternativas Evaluadas

| Alternativa | Ventajas | Desventajas / Riesgos | Resultado |
|-------------|----------|-----------------------|-----------|
| **Opción A — Base de datos física por cliente** | Aislamiento físico total a nivel de motor. | Multiplicación de migraciones, respaldos, *pools* de conexiones y monitoreo para 3 desarrolladores; alto costo de RAM por cada cliente pequeño. | **Descartada para multi-tenant estándar** *(disponible solo como despliegue dedicado opcional en E3+)* |
| **Opción B — Esquema PostgreSQL (`SCHEMA`) por cliente** | Aislamiento lógico por esquema en una sola instancia. | Migraciones O(N) por cliente (riesgo de esquemas desincronizados); complejidad en `search_path`, *connection pooling* y rendimiento del catálogo de PostgreSQL al crecer N. | **Descartada** |
| **Opción C — Base compartida con filtro `WHERE organizacion_id = ?` solo en aplicación/ORM** | Simplicidad aparente en el código inicial. | **Inseguro por diseño:** un solo `JOIN`, reporte SQL nativo o *endpoint* que omita el `WHERE` provoca una fuga silenciosa entre clientes. | **Descartada** |
| **Opción D — Base compartida con `organizacion_id` + PostgreSQL `FORCE ROW LEVEL SECURITY` + `SET LOCAL`** | Una sola migración y un solo *pool*; defensa en profundidad garantizada por el motor PostgreSQL (incluso si el código de aplicación olvida el `WHERE`); compatible con servidores dedicados sin cambios de código. | Requiere gestionar correctamente el contexto transaccional con *connection pooling* y definir un patrón explícito para procesos transversales (`Planificador` y `NUC-RF-16`). | **Aceptada** |

---

## 3. Decisión

Adoptar **multi-tenancy en base de datos compartida** mediante columna obligatoria `organizacion_id UUID NOT NULL` en toda tabla operativa de negocio (`nuc_*`, `mcr_*`, `c1_*`, `inv_*`), protegida obligatoriamente a nivel de motor con **PostgreSQL `FORCE ROW LEVEL SECURITY`** y contexto transaccional **`SET LOCAL app.organizacion_id`**.

### 3.1. Plantilla Normativa SQL (Fallo Cerrado / *Fail-Closed*)

Toda tabla con datos de organización debe habilitar RLS forzado incluso para el propietario de la tabla y usar una expresión que **falle cerrado (0 filas visibles, rechazo en escritura)** si la variable de sesión no fue establecida:

```sql
ALTER TABLE nuc_movimiento ENABLE ROW LEVEL SECURITY;
ALTER TABLE nuc_movimiento FORCE ROW LEVEL SECURITY;

CREATE POLICY rls_aislamiento_organizacion
  ON nuc_movimiento
  USING (
    organizacion_id = NULLIF(current_setting('app.organizacion_id', true), '')::uuid
  )
  WITH CHECK (
    organizacion_id = NULLIF(current_setting('app.organizacion_id', true), '')::uuid
  );
```

- **Comportamiento *fail-closed*:** si un *bug* intenta ejecutar una consulta sin haber fijado `app.organizacion_id`, `NULLIF(..., '')` devuelve `NULL`, la comparación `organizacion_id = NULL` evalúa a `UNKNOWN` (falso) y PostgreSQL retorna **0 filas** en `SELECT` y rechaza `INSERT`/`UPDATE`/`DELETE`.
- **Índices compuestos:** las tablas operativas indexan `(organizacion_id, ...)` al inicio de sus índices clave para evitar *sequential scans* y mantener el rendimiento estable al crecer el número de clientes.

### 3.2. Seguridad con *Connection Pooling* (`SET LOCAL`)

- El backend **prohíbe** usar `SET app.organizacion_id` a nivel de sesión (que podría filtrarse a la siguiente petición al reutilizar una conexión del *pool*).
- Toda operación HTTP o de Worker abre una transacción explícita (`BEGIN`) y ejecuta `SET LOCAL app.organizacion_id = '<uuid>'` como primera sentencia; al ejecutar `COMMIT` o `ROLLBACK`, PostgreSQL limpia automáticamente el valor antes de devolver la conexión al *pool*.
- El usuario SQL de la aplicación (`app_runtime`) **no tiene** atributo `SUPERUSER` ni `BYPASSRLS`.

### 3.3. Procesos que Recorren Múltiples Organizaciones

1. **Planificador diario (`E6`) y Worker Outbox (`E5`):**
   - Consulta únicamente la lista de `organizacion_id` activas (o encabezados de `nuc_outbox_evento`) usando un rol mínimo sin privilegios sobre tablas financieras (`app_scheduler_catalog`).
   - Luego abre una transacción independiente por cada `organizacion_id` con `app_runtime` + `SET LOCAL app.organizacion_id` para ejecutar el trabajo o suscriptor.
2. **Panel Interno de Plataforma (`NUC-RF-16`):**
   - Usa un rol PostgreSQL separado (`app_platform_admin`) con acceso exclusivo a tablas de catálogo organizacional (`nuc_organizacion`, `nuc_plan`, `nuc_plantilla_catalogo`) y **sin permiso `SELECT`** sobre tablas financieras, documentales ni de inversión.
3. **Soporte humano con consentimiento (`NUC-RN-21`):**
   - Opera mediante sesión temporal auditada vinculada a una única `organizacion_id` autorizada explícitamente por el Dueño, sujeta exactamente a las mismas políticas RLS.

---

## 4. Consecuencias y Verificación Obligatoria en CI

### Positivas
- **Defensa en profundidad real:** un olvido de filtro en el ORM o en una consulta de reporte P&L jamás puede exponer filas de otra organización.
- **Portabilidad total:** el mismo esquema funciona idénticamente en un servidor compartido multi-tenant (Etapa 1–2) y en un servidor dedicado para un cliente grande (Etapa 3+).
- **Operación económica:** una sola base de datos y un solo ciclo de migraciones para todos los clientes alojados en un mismo servidor.

### Negativas y Mitigaciones
- **Toda consulta requiere transacción y contexto RLS:** mitigado centralizando `BEGIN + SET LOCAL` en el middleware transaccional de `src/infra/db/` (ningún repositorio ejecuta SQL fuera de ese gestor).
- **Riesgo de crear una tabla nueva olvidando `FORCE RLS`:** mitigado con una prueba automatizada obligatoria en CI (**Escenario antifuga `S01`**):
  1. Inspecciona `pg_class` / `pg_policies` y falla el *build* si cualquier tabla con columna `organizacion_id` no tiene `relrowsecurity = true` y `relforcerowsecurity = true`.
  2. Crea dos organizaciones (`Org A` y `Org B`), ejecuta consultas cruzadas intencionales sin `WHERE`, verifica `0` filas devueltas y valida el rechazo de `INSERT` con `organizacion_id` distinto al de `SET LOCAL`.
