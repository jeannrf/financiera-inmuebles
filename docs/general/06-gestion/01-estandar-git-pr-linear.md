# 01. Estándar de Trabajo Git, Pull Requests, Linear y Auditoría con IA

| Atributo | Valor |
|----------|-------|
| **Versión** | `1.0` |
| **Fecha** | 2026-11-30 |
| **Ámbito** | Todo el repositorio (`docs/`, futuro código de núcleo, motores, paquetes e infraestructura) |
| **Integrantes** | John, Jeanpier e Ilia |
| **Objetivo** | Estandarizar el flujo de ramas, commits, Pull Requests, automatización con **Linear** y auditoría previa con **IA** para trabajar sin conflictos ni pérdida de trazabilidad |

---

## 1. Principios y Reglas de Oro

1. **`main` siempre es estable:** ningún cambio de rutina se sube directo a `main` una vez activo este estándar. Todo entra vía Pull Request (PR) aprobada. *(Recomendación técnica: activar **Branch Protection** en GitHub sobre `main` exigiendo al menos 1 aprobación y prohibiendo force-push).*
2. **Una issue = una rama = una PR:** cada rama y PR atiende **una única issue de Linear (`FIN-X`)**. No mezclar cambios de distintas issues en la misma PR.
3. **Sincronizar antes de empezar y antes de pedir revisión:** toda rama nueva nace desde `main` actualizado (`git pull origin main`), y antes de pedir review conviene traer cambios recientes de `main` si hubo merges paralelos.
4. **Cero secretos o datos privados reales:** jamás subir archivos `.env`, contraseñas, tokens, llaves API ni datos personales reales de inquilinos/clientes sin anonimizar (`NUC-RNF-02`).

---

## 2. Flujo General y Automatización GitHub ↔ Linear

El repositorio está conectado a **Linear**, por lo que las transiciones de estado de cada issue ocurren automáticamente si se respeta la nomenclatura exacta del identificador **`FIN-X`**:

```mermaid
flowchart LR
    T["Linear: Todo"] -->|"1. Crear rama feat/FIN-X-... y hacer push"| IP["Linear: In Progress"]
    IP -->|"2. Abrir PR con titulo [FIN-X] ..."| IR["Linear: In Review"]
    IR -->|"3. Reviewer revisa rama local + IA + aprueba"| MRG["Merge (Squash) a main"]
    MRG -->|"4. PR con Closes FIN-X mergeada"| DN["Linear: Done"]
```

| Acción en Git / GitHub | Qué detecta Linear | Cambio automático en Linear |
|------------------------|--------------------|-----------------------------|
| Crear rama con `FIN-X` (o usar *"Copy git branch name"* en Linear) y hacer `git push` | Identificador `FIN-X` en el nombre de la rama | Pasa de `Todo` → **`In Progress`** |
| Abrir Pull Request con título `[FIN-X] ...` | `[FIN-X]` en el título o rama vinculada | Pasa a **`In Review`** |
| Abrir Pull Request en modo **Draft** | Revisión temprana en curso | Vincula la PR sin exigir cierre todavía |
| Hacer merge a `main` con palabra clave de cierre en la descripción | `Closes FIN-X`, `Fixes FIN-X` o `Resolves FIN-X` | Pasa a **`Done`** |
| Vincular una PR parcial sin cerrar la issue (cuando una issue grande se divide en 2+ PRs) | `Part of FIN-X` o `Ref FIN-X` en la descripción | Vincula la PR pero **no** la pasa a `Done` hasta la PR final |

> **Regla crítica de formato del ID (`FIN-X`):**
> - Escribir siempre el ID exacto de Linear **sin espacios dentro de los corchetes**: **`[FIN-4]`**, **`[FIN-12]`**, **`[FIN-25]`**.
> - **Nunca** escribir `[ FIN-4]` (con espacio después de `[`), ni `[FIN 4]`, ni inventar el número. Si Linear muestra `FIN-7`, usa `[FIN-7]`.

---

## 3. Convención de Ramas (`Branches`)

Toda rama de trabajo debe seguir el formato:

```text
<tipo>/FIN-<id>-<descripcion-corta-en-kebab-case>
```

| Prefijo | Cuándo usarlo | Ejemplo válido |
|---------|---------------|----------------|
| `feat/` | Funcionalidad nueva de código o módulo (`nucleo`, `mcr`, `c1`, `inv`) | `feat/FIN-18-auth-rls-middleware` |
| `fix/` | Corrección de bug en código o falla funcional | `fix/FIN-24-rounding-proration` |
| `docs/` | Documentación (SRS, ERD, arquitectura C4, UX, gestión) | `docs/FIN-07-core-physical-erd` |
| `refactor/` | Mejora interna de estructura sin cambiar comportamiento funcional | `refactor/FIN-31-extract-outbox-worker` |
| `test/` | Pruebas unitarias, de integración, fuga RLS o carga | `test/FIN-22-rls-cross-tenant` |
| `chore/` | Configuración de proyecto, CI/CD, dependencias o scripts | `chore/FIN-19-ci-import-linter` |

**Notas prácticas:**
- Usar **minúsculas** y **guiones medios (`-`)** en la descripción (máximo 3–5 palabras clave).
- También es válido copiar directamente el nombre sugerido por Linear con el botón *"Copy git branch name"* y anteponer `<tipo>/` si Linear no lo incluye.
- **Evitar:** ramas genéricas como `test`, `cambios`, `john-dev` o trabajar directo sobre `main`.

---

## 4. Estándar de Commits (*Conventional Commits* en Inglés)

Los mensajes de commit se escriben en **inglés**, en modo **imperativo presente**, describiendo qué hace el commit al aplicarse:

```text
<type>(<scope>): <imperative summary in English> [FIN-<id>]
```

*(Si un commit toca varios módulos de una misma issue, puede usarse `<type>(FIN-<id>): <imperative summary>`).*

### 4.1 Tipos y alcances permitidos

| `type` | Uso |
|--------|-----|
| `feat` | Nueva capacidad funcional en aplicación o base de datos |
| `fix` | Corrección de un error o inconsistencia detectada |
| `docs` | Cambios solo en documentación (`.md`, diagramas, plantillas) |
| `refactor` | Reestructuración de código sin cambio funcional observable |
| `test` | Adición o ajuste de pruebas automatizadas |
| `perf` | Optimización de rendimiento o consultas SQL |
| `chore` | Mantenimiento técnico, configuración, tooling |
| `ci` | Ajustes en pipelines de GitHub Actions / linters |

| `scope` sugerido | Ámbito |
|------------------|--------|
| `nucleo` | Capa 1: Core SaaS (`K1`–`K9`) |
| `mcr` | Capa 2: Motor de Cobro Recurrente |
| `c1` | Capa 3: Clúster 1 Activos e Inmobiliario |
| `inv` | Módulo Inversiones y Liquidez |
| `piloto` | Carpeta `docs/clientes/cliente-piloto/` |
| `gestion` | Documentos de equipo, PR, cronograma (`06-gestion`) |
| `db` | Esquemas SQL, migraciones, políticas RLS |
| `api` / `ui` | Endpoints backend / componentes frontend |

### 4.2 Buenas prácticas de commits

- **Commits atómicos:** cada commit agrupa un cambio lógico coherente; no mezclar un refactor de rutas con un cambio de reglas de negocio en un solo commit gigante.
- **Primera línea corta (`<= 72` caracteres)** y sin punto final.
- **Verbo imperativo en inglés:** `add`, `fix`, `align`, `remove`, `enforce`, `update` *(evitar `added`, `fixed`, `actualizando`, `changes`)*.

| ✅ Buenos ejemplos | ❌ Evitar |
|-------------------|----------|
| `feat(db): enforce SET LOCAL RLS policy on nuc_movimiento [FIN-18]` | `cambios en bd` |
| `docs(nucleo): align period close with cash-basis recovery [FIN-4]` | `actualizado docs FIN 4` |
| `fix(mcr): clamp day 30 due date on February periods [FIN-21]` | `fixed bug fechas` |
| `test(nucleo): add cross-tenant RLS leak suite for K4 [FIN-22]` | `tests` |

---

## 5. Flujo del Autor — De la Rama a la Pull Request

Sigue exactamente estos pasos cada vez que completes una issue o avance revisable:

### Paso 1: Crear rama desde `main` actualizado y trabajar
```bash
git checkout main
git pull origin main
git checkout -b feat/FIN-18-auth-rls-middleware
```

### Paso 2: Autoverificación local antes de subir
Antes de ejecutar `git push`:
- Verificar con `git status` y `git diff --stat` que solo entren archivos de tu issue.
- Si es documentación: revisar que todos los enlaces relativos funcionen y no contradigan los SRS v1.0 (`NUC`, `MCR`, `C1`, `INV`).
- Si es código: ejecutar pruebas unitarias, linters y verificación de migraciones/RLS.

### Paso 3: Subir la rama con los cambios
```bash
git push -u origin feat/FIN-18-auth-rls-middleware
```

### Paso 4: Crear la Pull Request en GitHub con título estándar

El título de toda PR debe comenzar **obligatoriamente** con **`[FIN-X]`** seguido del formato Conventional Commit:

```text
[FIN-<id>] <type>(<scope>): <resumen claro y específico>
```

**Ejemplos reales para este proyecto:**
- `[FIN-7] docs(nucleo): physical ERD in PostgreSQL with RLS and append-only tables`
- `[FIN-9] docs(general): C4 architecture and initial technical ADRs`
- `[FIN-18] feat(api): implement session auth and SET LOCAL tenant context`
- `[FIN-23] fix(mcr): resolve short-month billing due date on leap years`

**Al redactar el cuerpo de la PR:** GitHub cargará automáticamente la plantilla [.github/PULL_REQUEST_TEMPLATE.md](../../../.github/PULL_REQUEST_TEMPLATE.md). Complétala siempre:
1. En **Issue de Linear**, escribe `Closes FIN-X` (si esta PR termina la issue) o `Part of FIN-X` (si habrá más PRs).
2. Explica **qué** cambia y **por qué** (en viñetas concretas, no dejes el cuerpo vacío).
3. Indica **cómo verificar** lo entregado (archivos clave a leer o comandos de prueba ejecutados).
4. Marca la **Checklist del Autor**.

### Paso 5: Asignar Reviewers en GitHub
- En la barra lateral derecha de la PR (**Reviewers**), asigna al menos a **1 compañero** del equipo.
- **Regla de doble revisión:** cuando la PR modifique el **Núcleo (`docs/general/` o `nucleo/`)**, el **ERD físico / RLS** o contratos entre capas (`E1`–`E7`), asigna a **los otros 2 integrantes** del equipo.
- Avisa en el chat del equipo compartiendo el link de la PR y verifica en Linear que la issue pasó a **`In Review`**.

### Paso 6: Atender comentarios y hacer merge
- Responde cada comentario del review y sube nuevos commits de corrección a la misma rama (`git push`). *(Evita `git push --force` mientras haya una revisión abierta para no borrar el historial de comentarios).*
- Cuando obtengas aprobación y checks verdes, integra usando **Squash and merge** (mantiene `main` limpio con 1 commit `[FIN-X]` por PR) y activa la opción de **eliminar la rama remota** tras el merge.

---

## 6. Flujo del Reviewer — Revisión Local y Auditoría con IA

Cuando te asignen como reviewer en GitHub, **no revises a ciegas solo mirando el navegador** en PRs medianas o complejas. Sigue este procedimiento:

### Paso 1: Traer la rama de la PR a tu máquina local
```bash
git fetch origin
git checkout <tipo>/FIN-<id>-<descripcion>
git pull origin <tipo>/FIN-<id>-<descripcion>
```
Para ver rápidamente el alcance de archivos modificados frente a `main`:
```bash
git diff origin/main...HEAD --stat
```

### Paso 2: Solicitar auditoría asistida por IA en el repositorio
Abre el asistente de IA en la rama recién descargada y ejecuta una auditoría estructurada usando el siguiente **prompt estándar** (cópialo y reemplaza `FIN-X` y el resumen de la issue):

```markdown
Audita los cambios de la rama actual frente a `origin/main` (`git diff origin/main...HEAD`) para la issue `FIN-X`.
Revisa con criterio de senior reviewer los siguientes puntos obligatorios:
1. Cumplimiento contra los criterios de aceptación de `FIN-X` en Linear y contra los SRS v1.0 (`docs/general/02-srs/`, `C1`, `INV`).
2. Contradicciones lógicas, términos ambiguos o datos no trazables contra el análisis y decisiones cerradas.
3. Reglas de oro de arquitectura y seguridad:
   - Aislamiento multi-tenant (`organizacion_id`, `FORCE RLS`, `SET LOCAL app.organizacion_id`).
   - El núcleo (`K1`–`K9` / `nucleo/`) no importa paquetes ni contiene lógica de vertical (`NUC-RN-24`).
   - Inmutabilidad histórica (`NUC-RN-01`: nada se sobrescribe/borra en tarifas, parámetros ni `Movimiento`).
   - Ocultamiento de totales y ganancias para el analista (`NUC-RN-12`, `NUC-RN-30`).
   - Separación de funciones en tareas, aprobaciones y pagos (`NUC-I-09`, `NUC-I-10`, `NUC-I-15`).
   - Aritmética decimal exacta (`DECIMAL` / `NUMERIC`, nunca `float`).
4. Huecos técnicos, casos borde sin cubrir, enlaces rotos en `.md` o errores de sintaxis.

Clasifica tus hallazgos en: [Bloqueantes], [Importantes / Riesgos] y [Sugerencias menores].
No edites archivos todavía; dime primero qué encontraste con archivo y línea exacta.
```

### Paso 3: Validación con criterio humano
- La IA acelera la detección de contradicciones y olvidos, pero **tú como reviewer eres responsable del criterio final**.
- Verifica en los archivos reales cada hallazgo que reporte la IA (no reenvíes falsos positivos sin comprobar la línea exacta).

### Paso 4: Publicar el veredicto en GitHub
En la pestaña **Files changed → Review changes** de GitHub, usa etiquetas claras al comentar:
- **`[bloqueante]`**: impide el merge hasta corregirse (contradicción normativa, brecha de seguridad/RLS, cálculo incorrecto, criterio de aceptación faltante).
- **`[sugerencia]`**: mejora técnica o de claridad recomendable, no bloquea aprobación.
- **`[pregunta]`**: duda de diseño o intención que requiere respuesta del autor.
- **`[nit]`**: detalle menor de redacción o formato.

Elige el estado del review:
- **Approve:** cumple criterios de aceptación y no tiene `[bloqueante]`s.
- **Request changes:** tiene al menos 1 hallazgo `[bloqueante]`.
- **Comment:** dudas o sugerencias menores pendientes de respuesta sin bloqueo formal.

### Paso 5: Volver a tu rama principal tras revisar
```bash
git checkout main
# Cuando la PR ya haya sido mergeada y quieras limpiar tu entorno local:
git pull origin main
git branch -d <tipo>/FIN-<id>-<descripcion>
```

---

## 7. Buenas Prácticas Adicionales Recomendadas

| Práctica | Estándar acordado | Beneficio directo |
|----------|-------------------|-------------------|
| **Estrategia de Merge** | Usar **Squash and merge** como opción por defecto en GitHub, conservando `[FIN-X] ...` en el título del commit final. | Historial de `main` lineal, legible por issue y reversible con un solo `git revert`. |
| **Tamaño máximo de PR** | Apuntar a PRs enfocadas (`<= 400` líneas de código o 1 documento completo coherente). Si una issue excede eso, dividir en 2 PRs (`Part of FIN-X` y luego `Closes FIN-X`). | Revisiones rápidas y menos errores pasados por alto. |
| **Conflictos en PR** | Resolver siempre trayendo `main` hacia tu rama (`git fetch origin; git merge origin/main`), **nunca** tocando archivos directo en `main`. | Evita sobrescribir el trabajo recién mergeado de un compañero. |
| **Tiempo de respuesta (SLA)** | Revisar PRs asignadas en **`<= 24–48 h`** (y en la sincronización de los domingos destrabar cualquier PR abierta). | Mantiene el flujo ágil trabajando a tiempo parcial. |
| **Sin commits "WIP" en `main`** | Está bien hacer commits WIP locales mientras desarrollas en tu rama, pero límpialos o usa *Squash and merge* al integrar. | `main` nunca queda a medias. |

---

## 8. Checklist Rápido de Bolsillo

### Antes de abrir una PR (Autor)
- [ ] La rama sigue `<tipo>/FIN-<id>-<descripcion>` y nació de `main` actualizado.
- [ ] El título empieza exactamente con `[FIN-<id>]` (sin espacio dentro de `[ ]`) seguido de `type(scope): resumen`.
- [ ] El cuerpo usa la plantilla, incluye `Closes FIN-<id>` (o `Part of FIN-<id>`) y explica cómo probarlo.
- [ ] Se verificaron enlaces `.md` / tests locales y no hay credenciales ni datos privados reales.
- [ ] Se asignaron reviewers en GitHub y se avisó al equipo.

### Antes de aprobar una PR (Reviewer)
- [ ] Hice `git fetch` y `git checkout` de la rama de la PR para revisarla localmente.
- [ ] Corrí la auditoría con IA verificando reglas de oro (RLS, `nucleo/`, inmutabilidad, `NUC-RN-30`, `DECIMAL`).
- [ ] Validé personalmente los hallazgos y etiqueté comentarios como `[bloqueante]`, `[sugerencia]` o `[pregunta]`.
- [ ] Se cumplen todos los criterios de aceptación de la issue en Linear.
