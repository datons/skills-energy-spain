# billing — liquicomun y componentes de facturación

Skills para analizar el sistema de liquidación del operador (liquicomun) y los componentes de facturación eléctrica (OMIE + servicios de ajuste + cargos BOE + COEF_K + PYC). Util para comercializadoras, settlement teams y consumidores grandes.

## Skills

- `/billing:liquicomun-raw` — Firehose long-format con las 14 versiones de settlement (A1-C7).
- `/billing:billing-components` — Vista wide 34-columnas de componentes por hora.
- `/billing:precio-final-tarifa` — Aplica una fórmula preset (2.0TD, 3.0TD, 6.1TD) a un rango de consumo.

## Conceptos clave

- **LIQUICOMUN_PRIORITY**: REE publica 14 cierres de liquidación con prioridad C7 > A7 > … > A1. C = "Cierre" (final), A = "Avance" (provisional). Las skills resuelven al "mejor disponible" por defecto; opt-in para fijar versión.
- **Componentes**: el coste final = MD (OMIE) + RT + BS + RR + BT + RTR + cargos BOE + COEF_K + PYC. Cada uno con su columna en la vista wide.
- **Fórmulas**: persistidas en `billing.formula_preset`. Diferentes tarifas combinan los componentes de forma distinta.

## MCP server

`mcp.datons.com/esios/mcp/` — tools `query` (CH para liquicomun_raw + billing_components) y `graphql` (PG para formula_preset + boe_concept).

## Acceso

Datos requieren tier Analyst+ para volúmenes históricos detallados. PVPC y precios spot disponibles en tiers inferiores.
