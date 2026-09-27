# Extracción 11 — Información Crédito de Consumo

**Archivo origen:** `informeCredito.pdf`
**Banco:** Banco de Chile
**Titular:** Catalina Lucia Orellana Molnar
**Fecha de la información:** 15/06/2026
**CAEV:** 23%

## Producto principal (Crédito Consumo)

| Campo                               | Valor              |
| ----------------------------------- | ------------------ |
| Número del Producto                 | 035199169793012268 |
| Plazo del Crédito Pendiente (meses) | **13**             |
| Número Cuota                        | **5/18**           |
| Saldo del Crédito                   | **$1.911.686**     |
| Valor de la Cuota (pesos)           | **$136.549**       |
| Valor de la Última Cuota (pesos)    | $136.549           |
| Fecha Próximo Pago                  | 06/07/2026         |
| Costo Total de Prepago              | $1.662.747         |

## Historial de pago

| Campo                                | Valor |
| ------------------------------------ | ----- |
| Número de Cuotas Pagadas             | 4     |
| Número de Cuotas Vencidas no Pagadas | **0** |
| Monto Vencido no Pagado              | $0    |
| Monto Cargado por Atrasos            | $0    |
| Cobranza                             | $0    |
| Monto Total Atrasado                 | $0    |

## Costos asociados

- Valor de la Cuota de Referencia: $130.201
- Total Productos/Servicios Voluntariamente Contratados: $91.547 (seguros, si aplica)

## Condiciones de prepago y atraso

- Cargo Prepago: 1 mes de interés calculado sobre capital de prepago.
- Interés Moratorio: Tasa Máxima Convencional.
- Gastos de cobranza: 9% hasta UF 10; 6% entre UF 10 y UF 50; 3% sobre UF 50.

## Interpretación de "13 meses pendientes"

- El crédito es de **18 cuotas**; van pagadas **4**, está en la **cuota 5** (que se paga el 06/07/2026).
- "Plazo pendiente 13 meses" = quedan 13 cuotas **después** de la cuota 5. En total faltan **14 pagos** (cuota 5 en julio + 13 más), hasta ~agosto 2027.

## Observaciones de extracción

- Crédito **al día** (0 cuotas vencidas, $0 atrasado). ✅
- El plan dice "13 cuotas restantes": si se cuentan las que faltan tras pagar julio, son 13; incluyendo julio son 14. El saldo a pagar futuro real es **14 × $136.549 = $1.911.686**, que coincide exactamente con el "Saldo del Crédito". ✅ (Es decir, técnicamente **faltan 14 cuotas**, no 13.)
