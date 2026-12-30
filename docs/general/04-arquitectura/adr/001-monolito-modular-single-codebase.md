# ADR-001: Monolito Modular Single-Codebase con Separación de 5 Capas

| Campo | Valor |
|-------|-------|
| **ID** | `ADR-001` |
| **Estado** | Aceptado |
| **Fecha** | `2026-12-30` |
| **Issue Linear** | `FIN-9` |
| **Documentos relacionados** | [Arquitectura C4 SaaS](../01-arquitectura-c4-saas.md) · [Puntos de Extensión (`ARQ-EXT-02`)](../02-puntos-de-extension-y-contratos.md) · [SRS Núcleo (`SRS-NUC-01`)](../../02-srs/01-srs-nucleo-saas.md) |

---

## 1. Contexto y Fuerzas en Juego

La plataforma debe atender múltiples rubros de negocio (6 clústeres planificados más módulos transversales como `inversiones-y-liquidez`) bajo el concepto de **"fábrica de software oculta"** (`OE-NUC-01`, `OE-NUC-02`, `OE-NUC-03`), cumpliendo simultáneamente las siguientes restricciones reales del proyecto:

1. **Equipo reducido:** 3 desarrolladores trabajando a tiempo parcial durante ~2 semestres, con responsabilidad de diseño, desarrollo, pruebas y operación en servidores propios.
2. **Transacciones financieras ACID:** pagos, aplicaciones a obligaciones, movimientos de caja (`K4`), cierres definitivos de período y auditoría *append-only* requieren atomicidad estricta sin consistencia eventual frágil.
3. **Cero proliferación de código por cliente:** el riesgo principal de negocio es terminar manteniendo un *fork* o repositorio distinto por cada cliente o vertical (`NUC-RNF-15`, `NUC-RNF-16`).
4. **Presupuesto operativo acotado:** evitar sobrecosto de infraestructura, orquestadores complejos (Kubernetes, *service mesh*) o *brokers* distribuidos innecesarios en Etapas 1–2.

---

## 2. Alternativas Evaluadas

| Alternativa | Ventajas | Desventajas / Riesgos | Resultado |
|-------------|----------|-----------------------|-----------|
| **Opción A — Microservicios por clúster y subdominio** | Despliegue independiente por servicio y escalado granular. | Complejidad operativa desproporcionada para 3 devs; transacciones financieras distribuidas (Sagas/2PC); latencia de red interna; mayor costo de servidores y observabilidad. | **Descartada** |
| **Opción B — Un repositorio o *fork* por cliente/vertical** | Rapidez aparente en el primer cliente. | Destruye `OE-NUC-03`; cada corrección de seguridad o del núcleo debe portarse manualmente a N repositorios; costo de mantenimiento exponencial. | **Descartada** |
| **Opción C — Monolito tradicional sin fronteras internas** | Arranque muy rápido y despliegue simple. | Acoplamiento rápido entre `K1`–`K9` y reglas inmobiliarias (`C1`); imposible activar nuevos clústeres sin modificar el núcleo; deuda técnica difícil de revertir. | **Descartada** |
| **Opción D — Monolito Modular *Single-Codebase* con 5 capas y verificación en CI** | Un solo despliegue y transacciones SQL ACID; fronteras estrictas entre `nucleo/`, `motores/`, `paquetes/`, `modulos/` y `plantillas/`; cero costo distribuido; fácil extracción futura si un módulo escala distinto. | Requiere disciplina arquitectónica y reglas automáticas en CI para evitar que los módulos rompan sus fronteras. | **Aceptada** |

---

## 3. Decisión

Adoptar una arquitectura de **Monolito Modular *Single-Codebase*** estructurada en **5 capas** más módulos extra transversales, compilada y desplegada como una sola unidad lógica (API HTTP + proceso Worker/Planificador del mismo repositorio):

1. **Fronteras estrictas de código verificadas en CI:**
   - `src/nucleo/` (`K1`–`K9`) tiene un grafo de dependencias estrictamente acíclico y **nunca** importa desde `src/motores/`, `src/paquetes/`, `src/modulos/` ni `src/plantillas/` (`NUC-RNF-15`).
   - Toda comunicación de `src/nucleo/` hacia arriba ocurre mediante los **7 puntos de extensión (`E1`–`E7`)**, las **4 declaraciones estáticas (`D1`–`D4`)** y eventos en `nuc_outbox_evento` ([ARQ-EXT-02](../02-puntos-de-extension-y-contratos.md)).
   - El linter de fronteras en CI falla el *build* ante cualquier importación prohibida (`0` excepciones).
2. **Propiedad exclusiva de tablas por módulo:**
   - Cada módulo posee sus tablas con prefijo propio (`nuc_*`, `mcr_*`, `c1_*`, `inv_*`).
   - Un módulo **no** escribe directamente en tablas de otro módulo: utiliza las interfaces de servicio públicas del módulo dueño o eventos vía *Transactional Outbox*.
   - Las tablas `nuc_*` no contienen llaves foráneas hacia tablas de paquetes o módulos; las referencias polimórficas usan `RefRegistro(tipo, id)`.
3. **Configuración y variantes sin código adicional:**
   - Nuevos sub-tipos dentro de un clúster (p. ej. `1.2-coworking` sobre `c1-activos`) se incorporan como plantillas YAML declarativas + `JSON Schema` validado sobre `campos_adicionales JSONB` (`NUC-RNF-16`).

---

## 4. Consecuencias

### Positivas
- **Velocidad de entrega para 3 desarrolladores:** un solo repositorio, un solo *pipeline* de CI, un solo juego de migraciones y depuración local inmediata.
- **Consistencia financiera garantizada:** las escrituras de dominio, auditoría y publicación en `nuc_outbox_evento` comparten la misma transacción PostgreSQL ACID.
- **Preparado para crecer:** agregar el clúster `C2` o activar `INV` junto a `C1` no toca una línea de `src/nucleo/`.

### Negativas y Mitigaciones
- **Riesgo de degradación hacia un monolito acoplado ("big ball of mud"):** mitigado mediante reglas obligatorias de linter de fronteras en CI y revisión de PRs según el estándar del equipo.
- **Un fallo crítico de memoria o CPU afecta a todos los módulos del proceso:** mitigado separando el proceso del **Worker/Planificador** del proceso de la **API HTTP** (mismo código base, distinto contenedor en Docker Compose) y aplicando límites de recursos por contenedor.

---

## 5. Criterio Objetivo de Revisión / Extracción Futura

Solo se evaluará extraer un módulo a un servicio independiente en Etapa 3+ si se cumple alguna de estas señales medibles:
1. Un módulo específico (p. ej. OCR, facturación electrónica o procesamiento masivo de alertas) supera sostenidamente el **70 % de CPU/RAM** del servidor afectando el `p95` de la API operativa.
2. Un requerimiento regulatorio exige aislar físicamente un componente en una red o certificación separada.
3. El equipo supera los 10–12 desarrolladores con bloqueos frecuentes de integración en el mismo repositorio.
