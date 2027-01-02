# 08. Preguntas abiertas

> **Hipótesis sin validar:** aún no hay cliente real en este clúster. `[MAPEO]` viene del documento de mapeo de verticales; `[INFERIDO]` es deducción del equipo. Validar con el primer cliente antes del SRS.

⭐ = bloquea el diseño.

## Comunes

| ID | Pregunta |
|----|----------|
| C2-Q-01 ⭐ | ¿La comisión se devenga al vender, al facturar o al cobrar? ¿Cambia si el cliente paga en cuotas? |
| C2-Q-02 | ¿Cuántas etapas tiene su pipeline? ¿Cambian según el producto? |
| C2-Q-03 | ¿El vendedor debe ver el costo y el margen? |
| C2-Q-04 | ¿Quién aprueba descuentos y desde qué porcentaje? |
| C2-Q-05 | ¿Qué pasa con la comisión si el cliente cancela? |

## Por vertical

| ID | Vertical | Pregunta |
|----|:--------:|----------|
| C2-Q-10 ⭐ | 2.1 | ¿El cliente paga la prima al corredor o a la aseguradora? Define si hay dinero de terceros en caja |
| C2-Q-11 | 2.1 | ¿Cómo informa cada aseguradora las comisiones? ¿Hay archivos para importar? |
| C2-Q-12 | 2.1 | ¿Qué exigencias de la SBS afectan al registro de operaciones? (validar con especialista) |
| C2-Q-20 ⭐ | 2.2 | ¿Se venden vehículos nuevos, usados o ambos? ¿Quién autoriza la tasación? |
| C2-Q-21 | 2.2 | ¿Cómo se pacta la consignación: comisión fija, porcentaje o precio mínimo? |
| C2-Q-30 | 2.3 | ¿Mantenimiento e instalación los ejecuta el mismo equipo? Define si conviene usar C5 |
| C2-Q-40 ⭐ | 2.4 | ¿Se factura el total del viaje o solo la comisión? Afecta el ingreso y los comprobantes (validar con contador) |
| C2-Q-41 | 2.4 | ¿En qué monedas operan ~~y cómo se fija el tipo de cambio~~? *(El núcleo no convierte monedas, `MOD-D-12`.)* |
