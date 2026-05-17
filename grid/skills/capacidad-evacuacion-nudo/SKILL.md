---
name: capacidad-evacuacion-nudo
description: "Capacidad de evacuación generación de un nudo de transporte: MW en servicio + en curso + horizonte 2026 (H2026), desglosado por tipo (renovable existente, convencional existente, almacenamiento, distribución). Use when the user says 'capacidad de evacuación del nudo X', 'MW disponibles en <nudo>', 'cuánto hay en curso en <subestación>', 'evacuation capacity <node>', 'available MW for renewables <node>'."
argument-hint: "<nudo_full>"
---

# Capacidad de evacuación por nudo

Para cada nudo del GRT, REE publica las "posiciones" — puntos de conexión de generadores con sus MW asignados, en servicio, pendientes y horizonte 2026 (PNIEC).

## Pasos al ejecutarse

1. **Resolver nudo** del input:
   - Si el usuario da el nombre exacto ("AGUAYO 220") → usar tal cual
   - Si da nombre fuzzy ("Aguayo") → buscar en `esios.nodes` por substring
   - Si da coord → resolver el nudo más cercano primero (delegar a `nudo-mas-cercano`)
2. **Query CH** sobre `network_positions`:
   ```sql
   SELECT motivation,
          position_code,
          mw_values_raw
   FROM network_positions FINAL
   WHERE nudo_full = '<nudo>'
   ORDER BY motivation, position_code
   ```
3. **Agregar por motivación**:
   - `EvRE_Exist` (evacuación renovable existente)
   - `EvCo_Exist` (evacuación convencional existente)
   - `EvRE_H2026` (renovable horizonte 2026)
   - `ALM_Exist` (almacenamiento existente)
   - `Posición/es RdD` (red de distribución)
4. **Presentar**: tabla por motivación con MW totales y nº posiciones. Resumen: total existente, total H2026, ratio H2026/existente (indicador de "crecimiento previsto").

## Ejemplos esperados

<!-- TODO validate live -->

- *"capacidad de evacuación de AGUAYO 220"*:
  | Motivación | Posiciones | MW total |
  |---|---|---|
  | EvRE_Exist | 3 | 240 |
  | EvCo_Exist | 1 | 360 |
  | EvRE_H2026 | 2 | 400 |
  | ALM_Exist | 1 | 50 |
  
  Total existente: 650 MW. Horizonte 2026: +400 MW renovable.

## Caveats

- **`mw_values_raw` es Array(Float32) con 1-6 valores**: posiciones de las 6 columnas del PDF (En servicio MGES/MPE, Pendiente MGES/MPE, En curso MGES/MPE). Si el array tiene <6 valores, la asignación es ambigua — comentar al usuario que hay incertidumbre.
- **Cobertura**: 1.080 posiciones en 650 nudos (69% del total). 30% de nudos no tienen posiciones publicadas — devolver "sin datos publicados" para esos.
- **PDF parser pierde alineación**: los valores numéricos pueden estar mal alineados cuando hay celdas vacías. Si el total parece anormal, devolver el `mw_values_raw` crudo y dejar interpretación al usuario.
- **MGES vs MPE**: módulos de generación eléctrica vs módulos de potencia de evacuación. Ambos relevantes pero distintos — no sumar a ciegas.
