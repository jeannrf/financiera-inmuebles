# 08. Preguntas abiertas

> Las marcadas con ⭐ bloquean el diseño.


| ID | Pregunta |
|----|----------|
| ~~INV-Q-20~~ | ~~¿Tiene inversiones en **dólares**? ¿Se muestran por separado o se convierten a soles (con qué tipo de cambio)?~~ 🟢 **Respondida (30/Nov):** hay en ambas monedas y se muestran **por separado**; no hay total consolidado (INV-RN-36). |
| ~~INV-Q-21~~ | ~~Para el % de una acción, ¿ganancia de compra y venta, utilidades o ambos?~~ 🟢 **Respondida (11/Nov):** ambos; (y − x + utilidades) / x, anualizado con regla de tres ([INV-C4](05-reglas-de-negocio-y-calculos.md#inv-c4-rendimiento-de-una-acción-anualizado-y-con-utilidades-método-del-cliente)) |
| ~~INV-Q-22~~ | ~~En las cuentas bancarias, ¿registrará cada movimiento o solo actualizará el saldo cada mes?~~ 🟢 **Respondida (30/Nov):** solo **actualiza el saldo cada mes** (INV-RN-37). |
| ~~INV-Q-23~~ | ~~¿Quiere ver la ganancia "no realizada" de las acciones que aún no vendió?~~ 🟢 **Respondida (11/Nov):** **no** (INV-RN-34) |
| ~~INV-Q-27~~ | 🟢 **Respondida (30/Nov) con pólizas reales:** la SAB cobra **0.43 %**; el costo total es ~0.6 % por operación, así que la "venta real 4.06" de la reunión no era exacta ([INV-C3](05-reglas-de-negocio-y-calculos.md#inv-c3-operación-bursátil-trading)). ~~En el ejemplo de venta (bolsa 4.05, "real 4.06"), ¿cuáles son exactamente los costos de su bróker? ¿Es 2 % o 0.2 %? ¿Nos puede mostrar una póliza o constancia de operación real?~~ |
| ~~INV-Q-38~~ | ~~¿Con qué brókers y bancos opera?~~ 🟢 **Respondida (30/Nov):** depende de cada cliente. El sistema no fija una lista: cada organización registra sus entidades y el tarifario de cada SAB (INV-RF-75). |
| INV-Q-39 ⭐ | ¿El **EBITDA trimestral** es de las empresas donde invierte (lo copia de sus estados financieros) o el de sus propios negocios? Si es de sus negocios, va en el núcleo y no en este módulo.  ⚙ **Default aplicado para SRS ([ronda 2](../../../clientes/cliente-piloto/05-cuestionario-ronda2-cierre.md)):** EBITDA de las empresas donde invierte, registrado a mano. |
| INV-Q-40 ⭐ | La alerta del ±5 %: ¿sobre qué precio (cierre diario, intradía)? ¿Acepta ingresar el precio a mano en las etapas 1–2?  ⚙ **Default aplicado para SRS ([ronda 2](../../../clientes/cliente-piloto/05-cuestionario-ronda2-cierre.md)):** precio de cierre ingresado a mano. |
| ~~INV-Q-41~~ | ~~"BV" en la PPT: confirmar que significa precio de Bolsa de Valores (y no *book value*, valor en libros).~~ 🟢 **Respondida (30/Nov):** BV = **Bolsa de Valores** (precio de bolsa). |

## Tras las respuestas P13 y P14 (11/Nov/2026)

| ID | Pregunta |
|----|----------|
| INV-Q-42 | En "compro a x y vendo a y", ¿x e y incluyen las comisiones del bróker (precio real) o son precios de bolsa? ¿El tiempo t se cuenta en días calendario (base 365)?  ⚙ **Default aplicado para SRS ([ronda 2](../../../clientes/cliente-piloto/05-cuestionario-ronda2-cierre.md)):** con comisiones; días calendario, base 365. |
| ~~INV-Q-43~~ | ~~Para el reporte del impuesto, ¿cómo se pasan a soles las ganancias en dólares?~~ 🟢 **Decidida por el equipo (29/Dic/2026):** no se pasan; las ventas en dólares se quedan en dólares en una sección aparte y el contador las convierte al declarar (INV-RN-48). |
| INV-Q-44 | La alerta de ±5 % del precio ([INV-RF-72](06-requerimientos-preliminares.md)) necesita el precio actual de las acciones en cartera. Como no quiere ver la ganancia estimada, ¿se mantiene esa alerta?  ⚙ **Default aplicado para SRS ([ronda 2](../../../clientes/cliente-piloto/05-cuestionario-ronda2-cierre.md)):** se mantiene, sin mostrar ganancia estimada. |

## Tras revisar la estructura de costos de la póliza (30/Nov/2026)

| ID | Pregunta |
|----|----------|
| INV-Q-45 ⭐ | Con una **póliza real** de compra y otra de venta: ¿su SAB cobra un % fijo o por **tramos de monto**? ¿Tiene **mínimo por operación**? ¿Hace **day trading** (compra y venta el mismo día), que tiene tarifas distintas? ¿Sobre qué conceptos se calcula el IGV? Ver [INV-C3](05-reglas-de-negocio-y-calculos.md#inv-c3-operación-bursátil-trading).  ⚙ **Default para SRS:** tarifario de la SAB como parámetro (INV-RF-75) y montos de la póliza editables por operación. *(Parcial 30/Nov, con las pólizas: SAB 0.43 % igual en S/ 11 120 y S/ 12 402, sin tramo visible en ese rango; CAVALI con mínimo de S/ 5; IGV sin la SMV. Faltan: el mínimo de la SAB y si hace day trading.)* |
| INV-Q-46 | En la póliza de **compra** hay diferencias de 1–2 céntimos frente al recálculo: CAVALI 5.07 (da 5.08), SMV 1.69 (da 1.67) e IGV 11.16 (da 11.15). ¿La captura se editó, o la SAB redondea de otra forma? ¿Qué es el "0-.02745 %" de la BVL y el "Fondo de liquidación"?  ⚙ **Default para SRS:** redondeo a 2 decimales por concepto y montos editables con los de la póliza. |

## Abiertas por el SRS v1.0 (30/Nov/2026)

Cada una tiene un default aplicado en el [SRS del módulo, Apéndice D.2](../02-srs/01-srs-inversiones-y-liquidez.md#d2-puntos-acotados-pendientes-no-bloquean-el-incremento-inv-1).

| ID | Pregunta |
|----|----------|
| INV-Q-47 | La alerta de ±5 %, ¿se compara con el **cierre anterior** que usted registró o con su **precio de compra**?  ⚙ **Default para SRS:** cierre anterior; si no hay, precio de bolsa promedio de compra (INV-RN-44). |
| INV-Q-48 | Si compra la misma acción en dos fechas y vende solo una parte, ¿está de acuerdo con usar el **costo promedio** de todas las compras (con comisiones) y repartir los dividendos en proporción?  ⚙ **Default para SRS:** sí (INV-RN-43); validar también con el contador. |
| INV-Q-49 | ¿Delegará al analista la digitación de pólizas o saldos? (Nunca vería totales ni rendimientos.)  ⚙ **Default para SRS:** sin acceso; permiso configurable de solo registro (INV-RN-40). |
| ~~INV-Q-50~~ | ~~**Contador:** tasa efectiva del impuesto por venta de valores, deducción anual en UIT aplicable, regla de pérdidas por recompra en 30 días y costo computable promedio.~~  **Descartada (29/Dic/2026):** el sistema no calcula el impuesto; solo resume el año y registra lo pagado. |
| INV-Q-51 ⭐ | ¿Dónde ve usted las **retenciones que le hace CAVALI** en cada venta y sus constancias? ¿Tiene registrado en CAVALI el **costo** de sus acciones? (Si no, CAVALI retiene sobre el precio total.)  ⚙ **Default para SRS:** el Dueño registra a mano cada retención o el total del año (INV-RF-76). |
