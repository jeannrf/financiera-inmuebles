# 07. Fases y alcance

**Etapa 2:** cuentas, plazos fijos (con alerta de vencimiento), operaciones de BVL, dividendos, rendimientos y ~~**reporte tributario anual**~~ **resumen anual con impuestos pagados** (29/Dic/2026).

**Etapa 3 o después:** importar Excel o CSV de movimientos.

**Fuera de alcance:**

- Conexión automática con bancos o brókers (no suele haber API pública). El registro es **manual** en las etapas 1 y 2.
- Precios de acciones en tiempo real. ~~Se valoriza con el último precio ingresado.~~ No se valoriza la cartera (INV-RN-34); el precio manual solo sirve para la alerta de ±5 % ([SRS, INV-D-07](../02-srs/01-srs-inversiones-y-liquidez.md)).
- Declaración tributaria automática ante SUNAT.
- Recomendar inversiones: el sistema ordena e informa; la decisión es del dueño.

**Tras la PPT del cliente:** INV-RF-70, 71 y 73 entran en la etapa 2. INV-RF-72 (alerta de ±5 %) va en la etapa 3, o en la 2 si se elige la opción manual ([INV-Q-40](08-preguntas-abiertas.md)).