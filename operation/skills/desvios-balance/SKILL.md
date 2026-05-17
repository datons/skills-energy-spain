---
name: desvios-balance
description: "Identifica las empresas o unidades que más desvíos de balance generaron en el sistema en un periodo. Los desvíos son la diferencia entre programa y producción real, y se penalizan/compensan a precio de desvío. Use when the user says 'quién provocó más desvíos', 'penalty desvíos balance', 'unbalance fees', 'imbalance settlement', 'top desviadores eólicos', 'wind imbalance ranking'."
argument-hint: "<periodo> [tecnología] [top N]"
---

# Top desviadores de balance

Ranking por empresa o tecnología de la energía desviada del programa (programa REAL - programa ANUNCIADO), con su coste asociado al precio de desvío.

## Pasos al ejecutarse

1. **Parsear periodo**. Sin periodo → preguntar (default último mes).
2. **Parsear filtros**: tecnología, dirección de desvío (positivo = produjo más / negativo = produjo menos), top N (default 10).
3. **Verificar acceso** vía `my_tier`.
4. **Query CH** sobre filas con `redispatch='Desvíos'`:
   ```sql
   SELECT company_group, technology,
          sum(CASE WHEN sign='Subir' THEN abs(energy) ELSE 0 END) AS desvio_positivo_mwh,
          sum(CASE WHEN sign='Bajar' THEN abs(energy) ELSE 0 END) AS desvio_negativo_mwh,
          sum(abs(energy * price)) AS coste_total_eur
   FROM operational_data
   WHERE redispatch = 'Desvíos'
     AND datetime BETWEEN '<start>' AND '<end>'
     [AND technology = '<tech>']
   GROUP BY company_group, technology
   ORDER BY (desvio_positivo_mwh + desvio_negativo_mwh) DESC
   LIMIT <N>
   ```
5. **Presentar**: tabla con empresa, tecnología, MWh +/- desviados, coste total, ratio "% del programa total" (proxy de calidad de predicción).
6. **Contexto**: comparar contra previsión bruta del sistema; identificar tendencias (ej. parques solares mal predichos en días de cubertura variable).

## Ejemplos esperados

<!-- TODO validate live -->

- *"top desviadores eólicos marzo 2025"*:
  | # | empresa | tecnología | +MWh | -MWh | coste | % programa |
  |---|---|---|---|---|---|---|
  | 1 | Iberdrola | Eólica | 12,400 | 18,200 | 1.85 M€ | 4.2% |
  | 2 | Acciona | Eólica | 8,700 | 14,500 | 1.32 M€ | 5.8% |
  ...

## Caveats

- **Desvíos no son curtailment**: son ajustes ex-post por imprecisión en predicción. Distinto de curtailment forzado (`Restricciones Técnicas`).
- **Asimetría regulatoria**: los desvíos a subir y a bajar tienen precios distintos según el sentido del desvío del sistema. El coste agregado tiene esta no-linealidad.
- **Renovables top desviadoras**: por la propia naturaleza estocástica del recurso. No implica mala gestión.
- **Cobertura company_group**: ~95% en 2025; <60% antes de 2022. Comentar si rango incluye años antiguos.
