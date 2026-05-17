---
name: restricciones-por-zona
description: "Volumen de restricciones técnicas por zona de regulación con desglose por código REE oficial: SCA (sobrecarga ante contingencia N-1), SCB (sobrecarga caso base), SOT (sobretensión), COT (control de tensión), PEV (imposibilidad evacuación), PCB (pérdida capacidad bombeo), RTD (restricción red distribución), ASE (área síncrona Europa), EST/DAN (estabilidad/desfase), RBI/RSI (reserva insuficiente). Use when the user says 'restricciones técnicas por zona', 'qué zona tiene más curtailment', 'desglose SCA/SCB en <periodo>', 'en qué zona se evacúa peor', 'congestión por nudo', 'where is grid congestion worst'."
argument-hint: "<periodo> [filtro zona] [filtro código de restricción]"
---

# Restricciones técnicas por zona

Agrega volúmenes bajados (`sign='Bajar'`) por zona de regulación, con desglose por el código REE de restricción. Responde "¿dónde se está congestionando la red?" y "¿qué tipo de restricción domina cada zona?".

## Cuándo usar esta skill

- "Restricciones técnicas por zona en marzo 2025"
- "¿Qué zona tiene más PEV (imposibilidad evacuación)?"
- "Desglose SCA vs SCB en Cataluña últimos 6 meses"
- "Where are grid bottlenecks in Spain"

**No usar** para indisponibilidades por planta (`indisponibilidad-planta`) o para el desglose total de curtailment (`curtailment-por-causa`).

## Pasos al ejecutarse

1. **Parsear periodo** (mismas reglas que las otras skills). **No asumir periodo** — si falta, preguntar.

2. **Verificar acceso** vía `my_tier`. Granularidad por zona requiere Analyst+ para >D-90.

3. **Query SQL CH** (tool `query`):
   ```sql
   SELECT zone_regulation, restriction,
          sum(abs(energy)) AS mwh,
          count(*) AS rows
   FROM operational_data
   WHERE sign = 'Bajar'
     AND program IN ('RTR', 'PDVP')      -- solo restricciones técnicas
     AND restriction IS NOT NULL AND restriction != 'N/A'
     AND datetime >= '<start>' AND datetime < '<end>'
     [AND zone_regulation = '<zone>']
     [AND restriction = '<code>']
   GROUP BY zone_regulation, restriction
   ORDER BY mwh DESC
   ```

4. **Traducir códigos** vía GraphQL al diccionario:
   ```graphql
   {
     allCurtailmentCauseCodes(filter: { scope: { equalTo: "restriction" } }) {
       nodes { code descriptionEs definitionSource }
     }
   }
   ```

5. **Pivotar**: zonas como filas, códigos como columnas (o al revés según el shape de la pregunta). Si pidió ranking ("qué zona tiene más X"), una sola tabla ordenada.

6. **Añadir contexto**:
   - Total nacional para que las zonas se comparen como % del total
   - Top-3 códigos dominantes con su descripción oficial
   - Marcar codes con `definition_source='best_effort'` como provisionales

## Ejemplos esperados

<!-- TODO validate live -->

- *"restricciones técnicas por zona 2025-Q1"*:
  | zone_regulation | SCA (N-1) | SCB (base) | RTD (distribución) | PEV (evacuación) | Total GWh |
  |---|---|---|---|---|---|
  | NORTE | 1,234 | 892 | 156 | 412 | 2,694 |
  | NORDESTE | 678 | 345 | 89 | 234 | 1,346 |
  | …
  
  Códigos:
  - **SCA**: Red Transporte — Sobrecarga ante contingencia (análisis N-1)
  - **SCB**: Red Transporte — Sobrecarga en caso base
  - **RTD**: Restricción técnica en la red de distribución
  - **PEV**: Red Transporte — Imposibilidad de evacuación

- *"qué zona tiene más PEV este año"*: filtrar `restriction='PEV'`, ranking por zona. Útil para identificar cuellos de botella de evacuación renovable.

## Caveats

- **`zone_regulation` vs `zone_raw`**: `zone_regulation` es canónico (canonicalized por taxonomy YAML), `zone_raw` mantiene lo que vino de REE. Si una zona aparece con muchas variantes en raw pero pocas en canonical, indica que el taxonomy YAML resuelve bien — usar `zone_regulation`.

- **Tier insuficiente**: la columna `zone_regulation` sigue siendo granular. Si el tier no permite, agregar a nivel nacional ("España total") sin desglose por zona.

- **Codes oficiales vs best_effort**: solo los 12 codes de transmission-network están como `definition_source='ree_official'`. Otros (CEX, MEX, OTROS) pueden cambiar de descripción si REE publica clarificación. Marcarlos como "(provisional)" en la respuesta.

- **RTR vs PDVP**: ambos llevan restricciones técnicas. RTR es la resolución en tiempo real, PDVP es la resolución en mercado diario. Sumar ambos da el total. Si el usuario pregunta solo por "intra-day", filtrar `program='RTR'`.

- **Bajar negativo**: en operational_data `sign='Bajar'` ya implica energía negativa; usamos `abs(energy)` por convención de "MWh curtailed".
