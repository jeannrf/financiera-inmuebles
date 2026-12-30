# 04-arquitectura (general)

Arquitectura técnica v1.0 de la plataforma SaaS transversal (`FIN-9`). Las reglas de capas nacen de [02-dominio-nucleo.md](../01-analisis-negocio/02-dominio-nucleo.md) y los contratos funcionales de [SRS-NUC-01](../02-srs/01-srs-nucleo-saas.md).

> **Regla contra la duplicación:** la arquitectura de cada clúster (`docs/clusters/*/04-arquitectura/`) y de cada módulo extra (`docs/modulos/*/04-arquitectura/`) documenta **solo lo que agrega** a este núcleo y referencia los contratos aquí definidos.

## Documentos de Arquitectura v1.0

| Documento | Código | Qué cubre | Estado |
|-----------|--------|-----------|--------|
| [01-arquitectura-c4-saas.md](./01-arquitectura-c4-saas.md) | `ARQ-NUC-01` | Modelo C4 (Nivel 1 Contexto, Nivel 2 Contenedores y Despliegue en servidores del equipo, Nivel 3 Componentes del Monolito Modular), vistas dinámicas (RLS, Outbox, Planificador) y hoja de ruta E1–E3+. | ✅ v1.0 (`FIN-9`) |
| [02-puntos-de-extension-y-contratos.md](./02-puntos-de-extension-y-contratos.md) | `ARQ-EXT-02` | Contratos técnicos de los **7 puntos de extensión (`E1`–`E7`)**, **4 declaraciones estáticas (`D1`–`D4`)**, polimorfismo `RefRegistro`, validación JSON Schema, *Transactional Outbox* y matriz de integración real (`MCR`, `C1` e `INV`). | ✅ v1.0 (`FIN-9`) |

## Registros de Decisiones de Arquitectura (ADRs)

| ADR | Decisión | Estado |
|-----|----------|--------|
| [ADR-001](./adr/001-monolito-modular-single-codebase.md) | Monolito Modular *Single-Codebase* con separación de 5 capas y verificación de fronteras en CI | ✅ Aceptado |
| [ADR-002](./adr/002-aislamiento-multitenant-postgresql-rls.md) | Aislamiento multi-tenant en base de datos compartida mediante PostgreSQL `FORCE ROW LEVEL SECURITY` y `SET LOCAL` | ✅ Aceptado |
| [ADR-003](./adr/003-stack-web-bajo-costo-servidores-equipo.md) | Stack Web unificado de bajo costo (TypeScript + PostgreSQL 16+ + Docker Compose + Tauri/Electron E3+) en servidores operados por el equipo | ✅ Aceptado |

## Modelo de despliegue pedido por el cliente (CLI-Q-04, respondida el 10/11/2026)

**Lo que dijo el cliente** [CONFIRMADO]: está de acuerdo con la web, pero quiere
- una **versión web** para **empresas pequeñas**;
- una **aplicación de escritorio** para **empresas medianas y grandes**;
- que se use **servidores en lugar de la nube**.

**Qué cambia:** el análisis suponía un SaaS en la nube con una sola instalación para todos. Ahora el núcleo debe poder
entregarse de más de una forma **sin dejar de ser un solo código base** ([OE-NUC-03](../01-analisis-negocio/01-vision-y-modelo-de-negocio.md#14-objetivos-de-la-plataforma)).

**Decisión tras la ronda 2 (24/Nov/2026)** [CONFIRMADO, salvo lo marcado]:

| Pieza | Empresa pequeña (como el piloto) | Empresa más grande |
|-------|----------------------------------|--------------------|
| Interfaz | Navegador (web responsiva) | **App de escritorio** que empaqueta la **misma interfaz web** (por ejemplo, Electron o Tauri) [PROPUESTO] |
| Servidor y base de datos | **Servidores operados por el equipo** ([NUC-Q-32](../01-analisis-negocio/08-preguntas-abiertas.md)) | **Servidores operados por el equipo** |
| Código | El mismo backend y la misma interfaz | El mismo backend y la misma interfaz |
| Actualizaciones, respaldos y monitoreo | Los hace el equipo | Los hace el equipo |

Así la app de escritorio no es un segundo producto: es una "ventana" instalable sobre la misma aplicación. Y "servidores en vez
de la nube" se resuelve con **servidores que opera el equipo** para sus clientes; ya no se contempla instalar en servidores del cliente.

**Consecuencias para el núcleo:**
- Respaldos, monitoreo, correo de alertas y actualizaciones quedan **centralizados** en el equipo, lo que simplifica el soporte.
- La multi-tenancy (una base con `organizacion_id` y RLS) sigue siendo válida en esos servidores.
- Ver [NUC-RNF-07](../01-analisis-negocio/06-requerimientos-preliminares.md) (portabilidad) y [NUC-RNF-23](../01-analisis-negocio/06-requerimientos-preliminares.md) (despliegue).

**Para el cliente piloto** (1 analista, 11 unidades) corresponde la **versión web**, que él mismo prefiere porque tiene pocos
negocios [CONFIRMADO — [NUC-Q-33](../01-analisis-negocio/08-preguntas-abiertas.md)]. La app de escritorio **no** entra en las etapas 1 y 2.

Qué empresa es "pequeña" o "grande" ([NUC-Q-31](../01-analisis-negocio/08-preguntas-abiertas.md)) queda **postergado** hasta que llegue un cliente que lo necesite.
