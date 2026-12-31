# 03-modelado (general)

Modelo de datos y de comportamiento del **núcleo** (`nuc_`, contextos `K1`–`K9`) y del **Motor de Cobro Recurrente** (`mcr_`).
Los modelos de un clúster o módulo extienden estos y no los copian.

| Documento | Contenido | Estado |
|-----------|-----------|:------:|
| [01. Modelo de dominio y ERD](01-modelo-dominio-y-erd-nucleo.md) | Versión ejecutiva para el cliente, mapa conceptual de tablas, ERD por contexto con explicación de cada tabla, garantías de inmutabilidad (`NUC-RN-01`), fondos de terceros (`NUC-RN-27`), aislamiento RLS y precisión `NUMERIC(14,2)` | ✅ v1.0 |
| [02. Diagramas de estados y actividades](02-diagramas-estados-y-actividades-nucleo.md) | Ciclos de vida de las entidades con estado y flujos principales (alta de negocio, pago y verificación, ronda diaria, cambio de tarifa, fondo de terceros, cierre mensual, egreso con aprobación) | ✅ v1.0 |

_Pendiente:_ casos de uso consolidados y ERD físico (DDL, índices y triggers).
