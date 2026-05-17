---
name: precio-final-tarifa
description: "Aplica una fórmula preset de tarifa (2.0TD doméstico, 3.0TD comercial pequeño, 6.1TD industrial) sobre un rango de consumo, devolviendo el coste hora a hora desglosado por componente. Use when the user says 'precio final 2.0TD', 'cuánto pagaría con 6.1TD', 'apply formula <tariff>', 'tarifa industrial coste', 'simular factura <fecha>'."
argument-hint: "<tarifa: 2.0TD|3.0TD|6.1TD|formula_preset_id> <periodo>"
---

# Precio final aplicando una fórmula de tarifa

Toma una fórmula preset del catálogo (`billing.formula_preset`), la aplica sobre `billing_components` del periodo, y devuelve el coste final por hora.

## Pasos al ejecutarse

1. **Resolver fórmula** del input:
   - "2.0TD" → preset doméstico con discriminación P1/P2/P3
   - "3.0TD" → comercial pequeña sin discriminación horaria
   - "6.1TD" / "6.2TD" → industrial con 6 periodos
   - ID numérico → preset específico (custom)
2. **Parsear periodo**. Sin periodo → preguntar.
3. **Llamar tool** `compute_billing_prices` o equivalente que aplique la fórmula:
   ```
   POST /billing/formula?preset=2.0TD&start=2025-03-01&end=2025-03-31
   ```
4. **Recibir** filas por hora con: `omie_component`, `ssaa_component`, `boe_cargos`, `coef_k_factor`, `pyc`, `peaje_atr`, `impuesto_electrico`, `iva`, `total_eur_mwh`.
5. **Presentar**:
   - Tabla horaria si periodo ≤2 días
   - Agregado diario si 2-30 días
   - Resumen estadístico (media, max, min, total €/MWh) si >30 días
6. **Comparar con PVPC** si tarifa = 2.0TD (sanity check para el usuario).

## Ejemplos esperados

<!-- TODO validate live -->

- *"precio final 2.0TD 2025-03-15"*: 24 horas con stack OMIE+RT+BOE+IVA, total medio diario.
- *"6.1TD coste industrial enero 2025"*: agregado mensual con € totales para 1 MWh.

## Caveats

- **IVA no es automático**: la fórmula puede o no incluir IVA según preset. Verificar en el preset y comentar al usuario.
- **Discriminación P1/P2/P3 en 2.0TD**: depende del horario civil. Festivos = todo el día P3. Cambio de hora afecta el cálculo de cuándo empieza/acaba cada periodo.
- **Cargos BOE estables hasta el cierre C7**: si rango incluye periodo con solo As, el resultado puede revisarse al cerrarse.
- **Tarifas "TD" desde 2021**: antes había 2.0A/2.0DHA/2.0DHS/2.1A. Si rango incluye periodos pre-2021, usar preset legacy correspondiente.
- **No es factura final**: faltan alquiler de contador, IVA reducido por bono social, etc. La skill devuelve el coste energía + componentes regulados.
