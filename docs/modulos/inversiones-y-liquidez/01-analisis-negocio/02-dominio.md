# 02. Dominio: inversiones (origen: negocio financiero del cliente piloto)

## 2.1 Descripción del negocio

Es un negocio **100 % digital** (sin activos físicos ni mantenimiento). El cliente tiene su
dinero repartido en tres tipos de instrumentos y quiere ver **cuánto tiene en cada uno y
cuánto rinde (%)**, para decidir dónde moverlo ("este instrumento rinde 3 %: lo mato y lo paso
al que rinde más").

Además, a fin de año necesita un **reporte de ganancias de trading** para declarar y pagar el
**impuesto a la renta** (solo sobre ganancias; si hay pérdidas, no paga).

## 2.2 Instrumentos

### A) Cuentas bancarias (de ahorro con rendimiento)
- Banco, tipo de cuenta, moneda (**S/ o US$**: el cliente tiene en ambas [CONFIRMADO — P14]), **saldo** y **tasa (TEA)** (por ejemplo, 5 %).
- **Plazo: indefinido.** El dinero se puede retirar en cualquier momento.

### B) Depósitos a plazo fijo
- Entidad (banco o caja), monto, moneda, **TEA** (por ejemplo, 7–9 %), **fecha de apertura** y **fecha de vencimiento** (ejemplo dado: 11/12/2037).
- En la fecha de vencimiento hay que retirar o renovar → **alerta de vencimiento** [INFERIDO].
- Referencia de mercado: el cliente usa **comparabien.com** para comparar tasas (en la reunión salieron TEA de 5.3–5.8 % para S/ 500 000 en Lima).

### C) Bolsa de Valores de Lima (BVL)
- Acciones de distintas empresas (mencionó BCP / Credicorp y otras; por ejemplo, "Puerto"). [INFERIDO]
- Se opera a través de un **bróker** (por ejemplo, Trii o Renta 4) que cobra comisión.
- **Operaciones**: compra y venta, con:
  - **Precio de bolsa** (por ejemplo, compra a 3.74).
  - **Costo real** (precio + comisión del bróker + costos de bolsa + IGV; por ejemplo, 3.84).
  - Igual en la venta (precio de bolsa 4.05; **venta real** neta de costos).
- **Utilidades / dividendos** que reparte la empresa a los accionistas → también suman al rendimiento.
- El cliente prefiere que el % de una acción se calcule sobre las **utilidades o beneficios totales** frente a lo invertido, no solo sobre la diferencia de precio [PREGUNTA INV-Q-21].

## 2.3 Lo que el sistema debe mostrar

| Vista | Contenido |
|-------|-----------|
| **Resumen financiero** | Monto en cuentas + monto en plazos fijos + monto en bolsa = **total** (por ejemplo, S/ 300 000), con su rendimiento promedio ponderado |
| **Por instrumento** | Monto, % de rendimiento, plazo (indefinido o fecha de vencimiento), ganancia esperada o realizada |
| **Ranking** | Ordenar los instrumentos por rendimiento, para identificar los que rinden menos |
| ~~**Reporte tributario anual**~~ **Resumen anual** | ~~Ganancias y pérdidas realizadas de trading en el año, base imponible e impuesto estimado~~ Resultados realizados del año por moneda; no calcula impuestos (29/Dic/2026) |
| **Impuesto pagado** | Lo que el Dueño pagó a SUNAT en un año (retención CAVALI, pago de la declaración, devolución), con constancia; se conserva 10 años |
| **Comparación con el inmobiliario** | El rendimiento de cada inmueble frente a la tasa de un plazo fijo [INFERIDO; el cliente hizo esta comparación en la reunión] |

## 2.4 Entidades preliminares

- **Entidad financiera** (banco, caja, bróker).
- **Cuenta bancaria**: TEA y **saldo actualizado cada mes** (historial de saldos mensuales, sin movimientos) [CONFIRMADO — INV-Q-22].
- **Depósito a plazo**: monto, TEA, fechas e interés esperado.
- **Acción / Valor**: emisor, ticker (nemónico BVL), moneda.
- **Operación bursátil**: tipo (compra o venta), modalidad (contado o day trading), fecha, cantidad, precio de bolsa, **costos por concepto** (SAB, BVL, CAVALI, fondo de garantía, SMV, subtotal, IGV) y monto real.
- **Tarifario de SAB**: por concepto, tasa por tramo de monto y modalidad, mínimo por moneda, afecto o no a IGV y fecha de vigencia [PROPUESTO — INV-RF-75].
- **Posición**: cantidad en cartera y costo promedio [INFERIDO]. **Sin** ganancia estimada (P14).
- ~~**Tipo de cambio**: fecha y valor S/ por US$, para consolidar en soles o para el reporte tributario.~~ **Descartado (29/Dic/2026):** el módulo no usa tipo de cambio; las operaciones en dólares se quedan en dólares (INV-Q-20, INV-Q-43).
- **Dividendo / Utilidad recibida**: fecha, acción y monto.
- **Objetivo financiero** del negocio, para el tablero.

## 2.5 Fuera de alcance inicial (sugerido)

- La conexión automática con bancos o brókers para importar saldos y operaciones (no suele haber APIs públicas). En las etapas 1 y 2 el **registro es manual**, con importación de Excel o CSV como posible mejora.
- Precios de acciones en tiempo real. ~~La valorización de la cartera abierta se haría con el último precio que ingrese el usuario.~~
  El cliente **no** quiere ver la ganancia estimada de la cartera abierta (P14), así que no se valoriza [CONFIRMADO].
