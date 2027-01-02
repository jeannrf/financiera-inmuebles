# 03-modelado (general)

Modelo de datos y de comportamiento del **núcleo** (`nuc_`, contextos `K1`–`K9`) y del **Motor de Cobro Recurrente** (`mcr_`).
Los modelos de un clúster o módulo extienden estos y no los copian.

| Documento | Contenido | Estado |
|-----------|-----------|:------:|
| [01. Modelo de dominio y ERD](01-modelo-dominio-y-erd-nucleo.md) | Versión ejecutiva para el cliente, mapa conceptual de tablas, ERD por contexto con explicación de cada tabla, garantías de inmutabilidad (`NUC-RN-01`), fondos de terceros (`NUC-RN-27`), aislamiento RLS y precisión `NUMERIC(14,2)`; soles y dólares en cuentas separadas, sin tipo de cambio (`MOD-D-12`) | ✅ v1.1 |
| [02. Diagramas de estados y actividades](02-diagramas-estados-y-actividades-nucleo.md) | Ciclos de vida de las entidades con estado y flujos principales (alta de negocio, pago y verificación, ronda diaria, cambio de tarifa, fondo de terceros, cierre mensual, egreso con aprobación) | ✅ v1.0 |
| [03. Diccionario semántico-ontológico de atributos](03-diccionario-semantico-ontologico-nucleo.md) | Significado de cada atributo (naturaleza, formato, valores, semántica y ontología) según el método de Tino Reyna; taxonomía de tablas (catálogo y parque; normativas, ejecutivas y pasivas); la moneda como unidad de medida del monto; hallazgos | ✅ v1.0 |

_Pendiente:_ casos de uso consolidados y ERD físico (DDL, índices y triggers).
