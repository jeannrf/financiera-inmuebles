# 06. Requerimientos preliminares

Prioridad **MoSCoW**. La columna **Etapa** remite a [07-fases-y-alcance.md](07-fases-y-alcance.md).

| ID | Requerimiento | Prioridad | Etapa |
|----|---------------|:---------:|:-----:|
| INV-RF-60 | Registrar cuentas bancarias (entidad, moneda, saldo, TEA) y **actualizar el saldo cada mes**, sin movimientos [CONFIRMADO — INV-Q-22] | M | 2 |
| INV-RF-61 | Registrar plazos fijos (monto, TEA, apertura, vencimiento) y calcular el interés esperado | M | 2 |
| INV-RF-62 | Alerta de vencimiento de plazo fijo | S | 2 |
| INV-RF-63 | Registrar operaciones de bolsa (compra y venta, modalidad, cantidad, precio de bolsa) con los **costos por concepto de la póliza** (SAB, BVL, CAVALI, SMV, fondo de liquidación, fondo de garantía, subtotal, IGV e importe neto, como en la [póliza real](../../../clientes/cliente-piloto/03-configuracion-y-datos.md#324-póliza-de-la-bvl)), ~~propuestos por el sistema~~ los variables los escribe la persona y los fijos (SMV, fondo de garantía, IGV) los calcula el sistema, todos editables (INV-RN-35, 29/Dic/2026) | M | 2 |
| INV-RF-64 | Registrar dividendos o utilidades recibidos | S | 2 |
| INV-RF-65 | Calcular la ganancia o pérdida y el rendimiento % por operación, por acción y total, incluyendo utilidades, y su **equivalente anual con regla de tres** mostrando los días de la operación [CONFIRMADO — P13] | M | 2 |
| INV-RF-66 | Resumen financiero: total por tipo de instrumento, rendimiento ponderado y ranking por % anual, **por separado en S/ y en US$**, sin consolidar [CONFIRMADO — P14, INV-Q-20] | M | 2 |
| INV-RF-74 | Registrar la **moneda** (S/ o US$) de cada cuenta, depósito y operación. ~~Tipo de cambio para consolidar en soles~~: no se consolida; ~~el tipo de cambio solo se usa en el reporte tributario~~; el módulo no usa tipo de cambio, ni en el resumen anual (INV-Q-43, 29/Dic) [CONFIRMADO — P14, INV-Q-20] | M | 2 |
| ~~INV-RF-75~~ | ~~Mantener el **tarifario de cada SAB** que use la organización: por concepto, tasa por tramo de monto y modalidad (contado o day trading), mínimo por moneda, afecto a IGV y fecha de vigencia. Se usa para proponer los costos de INV-RF-63 [PROPUESTO — investigación 30/Nov, INV-Q-45]~~ → **Futuro (29/Dic/2026):** los costos variables se copian de la póliza y solo los fijos se calculan | ~~S~~ W | Futuro |
| INV-RF-67 | ~~**Reporte anual** de ganancias de capital para el impuesto a la renta~~ → **Resumen anual por moneda** (ganancias, pérdidas, dividendos, intereses e impuestos pagados); el sistema no calcula el impuesto (29/Dic/2026) | M | 2 |
| INV-RF-76 | Registrar los **impuestos pagados** por año (retención CAVALI, pago de la declaración, devoluciones) con su constancia y conservar el **historial de 10 años** [EQUIPO — 29/Dic/2026] | M | 2 |
| INV-RF-68 | Activar el módulo por organización, con su propia tarjeta en el tablero | M | 2 |
| INV-RF-69 | Publicar la tasa ponderada para otros paquetes *(C1 ya no la usa: compara con una tasa media que ingresa el analista, C1-RN-49)* | **W** | Futuro |
| INV-RF-70 | Mostrar la ganancia o pérdida **mensual y anual** del módulo (además de por operación) [CONFIRMADO — PPT cliente] | M | 2 |
| INV-RF-71 | Registrar y guardar el **EBITDA trimestral** (ver [INV-Q-39](08-preguntas-abiertas.md) sobre de qué entidad) [CONFIRMADO — PPT cliente] | S | 2 |
| INV-RF-72 | **Alerta por teléfono** cuando el precio de una acción en cartera varíe **±5 %** (umbral configurable) [CONFIRMADO — PPT cliente] | S | 3 (o 2 si se elige la opción manual) |
| INV-RF-73 | Mostrar por cada acción el costo a **precio de bolsa (BV)** y el **costo real** con comisiones [CONFIRMADO — PPT cliente] | M | 2 |
| INV-RF-86 | Importación automática desde bancos o brókers y precios de bolsa en línea | W | Futuro |

> INV-RF-73 ya está cubierto por el cálculo INV-C3; esta fila solo lo hace explícito porque el cliente lo pidió así en la PPT.

> **Conflicto con el alcance:** INV-RF-72 necesita precios actualizados, y las cotizaciones de bolsa en tiempo real están
> **fuera de alcance** ([§7.4 general](../../../general/01-analisis-negocio/07-fases-y-alcance.md), INV-RF-86). Opciones:
> (a) el analista actualiza el precio a mano y la alerta se evalúa al guardar; (b) un precio de cierre diario de una fuente
> gratuita en la etapa 3. Pendiente en [INV-Q-40](08-preguntas-abiertas.md); no se cambia §7.4 sin decisión.