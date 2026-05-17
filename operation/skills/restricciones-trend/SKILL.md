---
name: restricciones-trend
description: "Evolución mensual o anual de los volúmenes de restricciones técnicas, con desglose por código REE. Útil para entender si la red está empeorando, qué tipo de restricción crece, y cuándo se concentra. Use when the user says 'evolución de las restricciones', 'tendencia curtailment renovable', 'cómo ha cambiado el SCA en los últimos 2 años', 'historic restrictions trend', '¿está creciendo la congestión?'."
argument-hint: "<periodo largo> [granularidad mes|año] [filtro código]"
---

# Tendencia temporal de restricciones técnicas

Series temporal del volumen bajado por restricciones técnicas (RTR + PDVP con `restriction` no nulo), agregado por mes o año, con desglose por código REE.

## Pasos al ejecutarse

1. **Parsear periodo** (debe ser largo: ≥6 meses para mes, ≥3 años para año). Sin periodo → preguntar.
2. **Parsear granularidad** (default mes si rango ≤3 años, año si >3):
   - "mensual" / "monthly" → `toStartOfMonth`
   - "anual" / "yearly" → `toStartOfYear`
3. **Parsear código** (opcional): filtrar a un solo código (SCA, PEV, RTD, etc.) o "todos" (default).
4. **Verificar acceso** vía `my_tier` (rangos largos requieren Analyst+).
5. **Query CH**:
   ```sql
   SELECT toStartOfMonth(datetime) AS bucket,
          restriction,
          sum(abs(energy)) AS mwh
   FROM operational_data
   WHERE sign = 'Bajar'
     AND program IN ('RTR', 'PDVP')
     AND restriction IS NOT NULL AND restriction != 'N/A'
     AND datetime BETWEEN '<start>' AND '<end>'
     [AND restriction = '<code>']
   GROUP BY bucket, restriction
   ORDER BY bucket, mwh DESC
   ```
6. **Presentar**:
   - Tabla pivot: filas=bucket, columnas=código, valores=GWh
   - Gráfico ASCII opcional para tendencia
   - Resumen: tasa de crecimiento YoY del total, código que más crece (en absoluto y %), código que decrece
7. **Comentar drivers**: si SCA crece → incremento de renovables sin línea aún; si RTD crece → distribuidoras limitando; si PEV crece → plantas conectándose a nudos saturados.

## Ejemplos esperados

<!-- TODO validate live -->

- *"evolución de restricciones técnicas 2020-2025"*:
  ```
  Total restricciones (GWh):
  2020: 412   2021: 580 (+41%)   2022: 920 (+59%)
  2023: 1450 (+58%)   2024: 2100 (+45%)   2025: 1850 (-12%)
  
  Códigos que más crecen:
  - PEV (imposibilidad evacuación): +890% desde 2020 — saturación de nudos con conexiones renovables
  - SCA (N-1): +120% — más generación → más casos contingencia
  - SCB (caso base): estable, sin tendencia
  ```

## Caveats

- **Granularidad vs ruido**: por mes a 6 meses → 6 puntos, demasiado poco. Recomendar mínimo 12 meses para mes.
- **2022 (excepción ibérica)**: la regulación del tope al gas afectó al despacho. Restricciones de ese año tienen un sesgo difícil de comparar con otros.
- **Códigos best_effort**: algunos códigos minoritarios (CEX, MEX, OTROS) están como provisionales en el diccionario. Sumarlos al total pero marcarlo en la respuesta.
