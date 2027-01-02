# 05. Reglas de negocio y cálculos

> Propuesta basada en lo que explicó el cliente. Los números son ilustrativos.
> Los temas tributarios **deben validarse con un contador** antes de implementarlos.

| ID | Regla | Origen |
|----|-------|--------|
| INV-RN-17 | El impuesto se calcula **solo sobre las ganancias**; si hay pérdida, no se paga. | [CONFIRMADO] |
| INV-RN-30 | El sistema solo **calcula y reporta**. Tasa y exoneración son parámetros. | [INFERIDO de la reunión] |
| INV-RN-31 | El rendimiento de una operación se **anualiza con regla de tres** (proporción lineal según los días que duró), no con interés compuesto. | [CONFIRMADO — cuestionario P13, 11/Nov/2026] |
| INV-RN-32 | Si la acción pagó **utilidades o dividendos** durante el período, se suman a la ganancia. | [CONFIRMADO — P13] |
| INV-RN-33 | Hay inversiones en **soles (S/)** y en **dólares (US$)**. Cada cuenta, depósito u operación guarda su moneda y nunca se mezcla ~~sin un tipo de cambio registrado~~ (no hay tipo de cambio: INV-D-08, `MOD-D-12`). | [CONFIRMADO — P14] |
| INV-RN-34 | **No** se muestra ganancia estimada ("en papel") de acciones que aún no se venden: solo cuenta la ganancia **realizada**. | [CONFIRMADO — P14] |
| INV-RN-35 | Los costos de cada operación bursátil se registran **por concepto**, como en la póliza: comisión SAB, comisión BVL, contribución CAVALI, comisión SMV, fondo de liquidación y fondo de garantía, luego subtotal, IGV e importe neto. El sistema **propone** cada monto con el tarifario de la SAB (INV-C3) y el usuario puede **corregirlo con el monto de la póliza**, que es el que vale. | [CONFIRMADO — pólizas reales, 30/Nov] / [PROPUESTO] la propuesta automática |
| INV-RN-38 | El **IGV (18 %)** se calcula sobre SAB + BVL + CAVALI + fondo de garantía, **no** sobre la comisión SMV. Cada concepto se redondea a 2 decimales antes de sumar. | [INFERIDO de las pólizas reales, 30/Nov → INV-Q-46] |
| INV-RN-39 | Cada concepto respeta su **mínimo por póliza** cuando existe (CAVALI: S/ 5). | [CONFIRMADO — póliza de venta, 30/Nov] |
| INV-RN-36 | Los totales, el rendimiento ponderado y el ranking se muestran **por separado en S/ y en US$**. **No** hay total consolidado. | [CONFIRMADO — INV-Q-20, 30/Nov] |
| INV-RN-37 | Las cuentas bancarias **no** registran movimientos: el usuario **actualiza el saldo una vez al mes**. | [CONFIRMADO — INV-Q-22, 30/Nov] |

## Cálculos

### INV-C1. Cuenta bancaria
```
Interés anual estimado = saldo × TEA      (saldo = último saldo mensual ingresado, INV-RN-37)
Rendimiento %          = TEA
Plazo                  = indefinido
```

### INV-C2. Depósito a plazo fijo (convención de 360 días, usada por la banca peruana)
```
Interés = monto × ((1 + TEA)^(días / 360) − 1)
```
Ejemplo: S/ 100 000 al 7 % TEA por 180 días → 100 000 × (1.07^0.5 − 1) = **S/ 3 440.80**.
Alerta X días antes de la fecha de vencimiento.

### INV-C3. Operación bursátil (trading)

```
Monto negociado       = cantidad × precio de bolsa
Costos                = Σ conceptos de la póliza + IGV                     (detalle abajo)
Costo real de compra  = monto negociado + costos                 (= "importe neto" de la póliza de compra)
Ingreso neto de venta = monto negociado − costos                 (= "importe neto" de la póliza de venta)
Ganancia o pérdida    = ingreso neto de venta − costo real de compra
Rendimiento %         = ganancia / costo real de compra × 100
```

**Ejemplo con las cifras de la reunión** (1 000 acciones, **solo ilustrativo**):

| | Precio bolsa | Precio real (con costos) | Monto |
|---|---:|---:|---:|
| Compra | 3.74 | 3.84 | S/ 3 840 |
| Venta | 4.05 | 3.95 *(supuesto)* | S/ 3 950 |
| **Ganancia** | | | **S/ 110 → 2.86 %** |

> ~~⚠ No quedó claro si el bróker cobra 2 % o 0.2 % (INV-Q-27).~~ Resuelto con las pólizas reales (30/Nov): la SAB cobra
> **0.43 %** y el costo total de cada operación es de **~0.6 %** del monto. Con eso, comprar a 3.74 cuesta en realidad
> ~3.76 (no 3.84) y vender a 4.05 deja ~4.03 (no 4.06). El ejemplo de arriba se mantiene solo para ilustrar la fórmula;
> los ejemplos válidos son los de las pólizas reales, abajo.

#### Pólizas reales del cliente (30/Nov/2026) [CONFIRMADO]

El cliente envió una póliza de **compra** y una de **venta** (de su SAB, en soles). El monto negociado no aparece en la
captura; se deduce del subtotal: compra = 12 465.62 − 63.62 = **S/ 12 402.00**; venta = 11 062.51 + 57.49 = **S/ 11 120.00**.

| Concepto | % en la póliza | Compra (S/) | Recalculado | Venta (S/) | Recalculado |
|----------|----------------|------------:|------------:|-----------:|------------:|
| Comisión SAB | 0.43001 % / 0.43004 % | 53.33 | 53.33 ✓ | 47.82 | 47.82 ✓ |
| Comisión BVL | "0-.02745 %" / 0.02100 % | 2.60 | 2.60 ✓ *(al 0.021 %)* | 2.34 | 2.34 ✓ |
| Contribución CAVALI | 0.04095 % | 5.07 | 5.08 ⚠ | **5.00** | 4.55 → **mínimo S/ 5** ✓ |
| Comisión SMV | 0.01350 % | 1.69 | 1.67 ⚠ | 1.50 | 1.50 ✓ |
| Fondo de liquidación | — | 0.00 | — | 0.00 | — |
| Fondo de garantía | 0.00750 % | 0.93 | 0.93 ✓ | 0.83 | 0.83 ✓ |
| **Subtotal** | | **12 465.62** (monto + costos) | | **11 062.51** (monto − costos) | |
| IGV | 18 % | 11.16 | 11.15 ⚠ | 10.08 | 10.08 ✓ |
| **Importe neto** | | **PEN 12 476.78** | | **PEN 11 052.43** | |
| Costo total / monto | | **0.60 %** | | **0.61 %** | |

**Lo que confirman las pólizas:**
1. **La comisión SAB es 0.43 %** nominal. El % impreso (0.43001 %, 0.43004 %) es el **efectivo**: monto redondeado ÷ monto negociado.
2. **La BVL aplicó 0.021 %** en ambas. El "0-.02745 %" de la compra parece un **rango de tarifa** (de 0 % a 0.02745 %), no la tasa aplicada.
3. **CAVALI tiene mínimo de S/ 5 por póliza:** en la venta el 0.04095 % daba 4.55 y se cobró 5.00.
4. **El IGV se calcula sobre SAB + BVL + CAVALI + fondo de garantía, no sobre la SMV.** La venta cuadra exacto
   (55.99 × 18 % = 10.08; con la SMV daría 10.20). [INFERIDO de las pólizas]
5. Cada concepto se **redondea a 2 decimales** y el IGV se calcula sobre los montos ya redondeados.
6. Existe un concepto **"Fondo de liquidación"**, en 0.00 en ambas pólizas.
7. En la **compra el subtotal suma** los costos al monto; en la **venta los resta**.

> ⚠ **Diferencias en la póliza de compra** (de 1 a 2 céntimos): CAVALI 5.07 (da 5.08), SMV 1.69 (da 1.67) e IGV 11.16
> (da 11.15). Pueden deberse a otra regla de redondeo o a un dato en la captura. Por eso el usuario siempre puede
> **corregir los montos con los de la póliza** (INV-RN-35) [PREGUNTA INV-Q-46].

#### Qué hace variables a los costos (investigación, 30/Nov/2026)

Las pólizas confirman la tasa de la SAB del cliente, el mínimo de CAVALI y las tasas fijas. Lo demás sale de fuentes
públicas (tarifarios de SAB y blogs) y es **referencial** (INV-Q-45).

| Concepto | Base | ¿Qué lo hace variable? | Valor |
|----------|------|------------------------|-------|
| **Comisión SAB** | % del monto negociado | Es **libre**: cada SAB fija su tarifario (registrado en la SMV). Puede tener **tramos según el monto**, tasas según el **tipo de operación** (contado o day trading) y la frecuencia, y un **mínimo por operación**. Con un mínimo, en órdenes pequeñas el % efectivo sube (p. ej., mínimo S/ 40 al 0.43 % → toda orden menor a S/ 9 302 paga S/ 40). | **0.43 % para el cliente** [CONFIRMADO]; mínimo desconocido |
| **Comisión BVL** | % del monto | Tiene **rango de tarifa** (la póliza imprime 0–0.02745 %) y depende del **tipo de operación**: una SAB publica 0.009 % para day trading. | **0.021 %** aplicado [CONFIRMADO] |
| **Contribución CAVALI** | % del monto liquidado | **Mínimo de S/ 5 por póliza** [CONFIRMADO]. Tasa distinta en day trading (0.0315 % en una SAB). Una fuente indica una **escala por volumen** desde el 1/Jul/2026, no confirmada. | **0.04095 %**, mínimo S/ 5 [CONFIRMADO] |
| **Comisión SMV** | % del monto | Fija. **No** lleva IGV. | **0.0135 %** [CONFIRMADO] |
| **Fondo de liquidación** | — | Sin datos: 0.00 en ambas pólizas. | 0 |
| **Fondo de garantía** | % del monto | Fijo. Sí lleva IGV. | **0.0075 %** [CONFIRMADO] |
| **IGV** | 18 % | Se aplica a SAB, BVL, CAVALI y fondo de garantía. | 18 % |

**En resumen, un costo es variable por cuatro causas:** (1) **la SAB elegida**, que fija libremente su tarifa; (2) **el monto**
de la operación, por los tramos y por los **mínimos** que pesan más en órdenes pequeñas (como el de CAVALI en la venta);
(3) **el tipo de operación** (contado o day trading); y (4) **cambios de tarifario** en el tiempo.

~~**Cómo lo calcula el sistema** [PROPUESTO]:~~ **Superado por decisión del equipo (29/Dic/2026):** la persona **escribe** los
costos variables (SAB, BVL, CAVALI, fondo de liquidación) copiándolos de la póliza y el sistema **calcula** los fijos (SMV,
fondo de garantía e IGV), todos editables; el tarifario pasa a futuro (INV-RF-75). Ver [SRS, INV-C3](../02-srs/01-srs-inversiones-y-liquidez.md).
Propuesta original, solo como historial:
```
Para cada concepto c, con el tarifario vigente de la SAB en la fecha de la operación:
  tasa_c     = tasa del tramo que corresponde al monto y al tipo de operación
  monto_c    = redondear(max(monto negociado × tasa_c, mínimo_c), 2)    (el mínimo en la moneda de la operación)
Costos sin IGV = Σ monto_c
IGV            = redondear(18 % × Σ monto_c afectos a IGV, 2)          (afectos: SAB, BVL, CAVALI, fondo de garantía)
Costos         = Costos sin IGV + IGV   → se suman en la compra y se restan en la venta
```
Cada tarifa guarda su **fecha de vigencia** para que una operación antigua no se recalcule con la tarifa nueva, y el
usuario puede **reemplazar** cualquier monto con el de la póliza (INV-RN-35).

### INV-C4. Rendimiento de una acción, anualizado y con utilidades (método del cliente)

Respuesta del cliente (P13) [CONFIRMADO]: se compra a un valor **x**, después de un tiempo **t** se vende a un precio **y**;
la ganancia del período es **y − x** y el rendimiento es esa ganancia entre **x**. Con **regla de tres** se lleva a un año, y
si hubo **utilidades** se añaden.

```
Ganancia del período t      = y − x + utilidades o dividendos cobrados en t
Rendimiento del período %   = ganancia del período / x × 100
Rendimiento anual %         = rendimiento del período % × 365 / días de t        (regla de tres, lineal)
Ganancia anual equivalente  = ganancia del período × 365 / días de t
```

- **x** e **y** son el **costo real de compra** y el **ingreso neto de venta** de INV-C3 (con comisiones) [INFERIDO → INV-Q-42].
- Base de **365 días** [INFERIDO → INV-Q-42].
- ~~Ganancia no realizada~~: el cliente **no** la quiere ver (P14, INV-RN-34). Solo cuentan las acciones vendidas.

**Ejemplo con las cifras de la reunión:** compra real S/ 3 840, venta neta S/ 3 950, mantenida **90 días**, sin utilidades:

```
Ganancia del período = 3 950 − 3 840 = S/ 110
Rendimiento período  = 110 / 3 840 = 2.86 %
Rendimiento anual    = 2.86 % × 365 / 90 = 11.62 %
```

El cliente quiere comparar el **% anual** de cada acción (por ejemplo, 3 %, 7 %, 17 %) entre sí y con un plazo fijo para
decidir dónde poner el dinero. Anualizar con regla de tres hace comparables operaciones de distinta duración.

> Nota para el equipo: una operación muy corta con una ganancia pequeña puede dar un % anual muy alto (por ejemplo, 1 % en
> 3 días ≈ 122 % anual). Conviene mostrar siempre los días junto al % anual.

### INV-C5. Resumen y rendimiento ponderado de la cartera
```
Total invertido = Σ cuentas + Σ plazos fijos + Σ bolsa            (por moneda)
Rendimiento ponderado % = Σ (monto_k × rendimiento_k) / total invertido
```

**Monedas (P14 e INV-Q-20)** [CONFIRMADO]: hay inversiones en **soles** y en **dólares**, y se muestran **por separado**:
un total, un rendimiento ponderado y un ranking en S/ y otros en US$ (INV-RN-36). ~~Para un total consolidado, los montos
en US$ se convierten a S/ con un tipo de cambio que ingresa el dueño~~ → **no hay total consolidado** (30/Nov). Los
rendimientos % de cada instrumento se calculan en su moneda de origen. ~~El tipo de cambio solo se usa en el reporte
tributario~~: tampoco el reporte tributario convierte (INV-Q-43, 29/Dic/2026).

### INV-C6. ~~Reporte tributario anual (ganancias de capital)~~ → Resumen anual e impuestos pagados

**Decisión del equipo (29/Dic/2026):** el sistema **no calcula ni estima** el impuesto. Muestra un **resumen anual por moneda**
(ganancias, pérdidas, resultado de ventas, dividendos, intereses) y el Dueño **registra lo que pagó** a SUNAT (retenciones de
CAVALI, pago de la declaración, devoluciones), con historial de **10 años** ([SRS, INV-C6 e INV-RF-76](../02-srs/01-srs-inversiones-y-liquidez.md)).
Lo siguiente queda como historial:

```
Ganancia neta del año = Σ ganancias − Σ pérdidas   (operaciones realizadas en el año)
Impuesto estimado     = max(0, ganancia neta − exoneración aplicable) × 5 %
```
> **Validar con contador:** para personas naturales domiciliadas, la ganancia de capital por venta de
> valores tributa un **5 % efectivo**. ~~Existe o ha existido una exoneración de las primeras 5 UIT~~ (la exoneración de la
> Ley 30341 era de 100 UIT y venció en 2023; desde 2024 CAVALI retiene el 5 % en cada venta con ganancia). El sistema solo debe **calcular y reportar**;
> la tasa y la exoneración deben ser **parámetros configurables**.
>
> ~~**Operaciones en dólares (P14):** para el reporte tributario las ganancias en US$ deben expresarse en soles. Qué tipo de
> cambio usar debe definirlo el contador.~~ **Decisión del equipo (29/Dic/2026):** las ventas en dólares se quedan en dólares, en una sección
> aparte del reporte; el contador las convierte al declarar. Como no se convierte, una pérdida en US$ no compensa una ganancia en
> S/ dentro del sistema ([SRS, INV-RN-48](../02-srs/01-srs-inversiones-y-liquidez.md)).
