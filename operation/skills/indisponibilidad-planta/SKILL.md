---
name: indisponibilidad-planta
description: "Histórico de eventos de indisponibilidad de una planta (UF) concreta con la narrativa REE clasificada en categorías (FAULT/SCHEDULED_MAINTENANCE/NUCLEAR_REFUEL/INSPECTION/REHABILITATION/FUEL_LIMITATION/REGULATORY/OPERATIONAL/COMMERCIAL). Use when the user says '¿cuándo estuvo parada <planta>?', 'outages de <UF>', 'qué averías ha tenido Almaraz', '¿por qué bajó <unidad> en <fecha>?', 'maintenance schedule of <plant>', 'unplanned outages <unit>'. Consulta `esios.unavailability_events` (cargado del sheet I90DIA16 'Indisponibilidades en Unidades Físicas') vía GraphQL."
argument-hint: "<código UF o nombre de planta> [periodo]"
---

# Indisponibilidad de planta

Devuelve cada outage (programado o forzado) de una unidad física con sus fechas, MW disponibles durante el evento, la observación textual de REE, y una categoría de causa derivada.

## Cuándo usar esta skill

- "¿Cuándo estuvo parada Almaraz en 2024?"
- "Averías de la central de Vandellós"
- "¿Por qué bajó FYIBCUR el 12 de febrero?"
- "Maintenance schedule of nuclear plants"
- "What outages did Cofrentes have"

**No usar** para volúmenes agregados de curtailment (`curtailment-por-causa`) o para análisis por zona (`restricciones-por-zona`).

## Pasos al ejecutarse

1. **Resolver UF code** del input:
   - Si el usuario dice un nombre de planta ("Almaraz", "Vandellós"), buscar el uf_code via GraphQL sobre `esios.units`:
     ```graphql
     { allUnits(filter: { descriptionLong: { includesInsensitive: "Almaraz" } }) { nodes { ufCode descriptionLong powerMw productionType } } }
     ```
     Si hay varios matches (Almaraz tiene G.1 y G.2), preguntar al usuario o devolver todos.
   - Si el usuario dice un código directo ("ALZ1", "FYIBCUR"), usarlo tal cual.

2. **Parsear periodo** (opcional, default = todo el histórico):
   - Sin periodo → últimos 2 años (defensivo, evita devolver miles de eventos).
   - Con periodo → usar tal cual.

3. **Verificar acceso** vía `my_tier` — datos >D-90 requieren Analyst+.

4. **Query GraphQL** a `esios.unavailability_events`:
   ```graphql
   {
     allUnavailabilityEvents(
       filter: {
         ufCode: { equalTo: "ALZ1" }
         startAt: { lessThanOrEqualTo: "<window_end>" }
         endAt:   { greaterThanOrEqualTo: "<window_start>" }
       }
       orderBy: START_AT_DESC
     ) {
       nodes {
         ufCode startAt endAt mwAvailable
         causeCategory observations
         fileDate
       }
     }
   }
   ```

5. **Calcular duración** por evento (`end_at - start_at`). Marcar como "permanente / sin fecha de fin" los que tengan `end_at` en >2050 (placeholder REE de outages indefinidos).

6. **Presentar**: tabla con start_at, end_at, duración (horas/días), MW disponibles durante el evento, categoría, observación REE. Ordenar por start_at descendente (más reciente primero).

7. **Agregar resumen** al final: total horas indisponible en el periodo, % del tiempo, top-3 categorías por horas.

## Ejemplos esperados

<!-- TODO validate live -->

- *"outages de ALZ1 (Almaraz G.1) en 2024"*:
  ```
  | start_at | end_at | duración | MW disp | categoría | observación |
  |----------|--------|----------|---------|-----------|-------------|
  | 2024-10-15 00:00 | 2024-11-22 23:59 | 38.9 días | 0 | NUCLEAR_REFUEL | RECARGA 30 |
  | 2024-06-03 14:22 | 2024-06-04 08:15 | 17.9 h | 500 | FAULT | Disparo turbina alta presión |
  | …
  Total: 974 h indisponible (11.1% del año). Top causa: NUCLEAR_REFUEL (934 h).
  ```

- *"¿qué averías ha tenido Vandellós últimamente?"*:
  Filtrar `cause_category IN ('FAULT', 'INSPECTION')` últimos 12 meses, devolver lista.

## Caveats

- **REE refina eventos D+90 onwards**: un evento puede aparecer/cambiar de fechas hasta 3 meses después. Si el rango pedido es <D-90, marcar resultado como "provisional".

- **`end_at` placeholders**: algunos outages "indefinidos" se publican con `end_at` en 2050 o 2099. Devolver como "indefinido" en la tabla, no como duración literal de 25 años.

- **mw_available > 0**: outage parcial, no total. La planta sigue produciendo pero capada a `mw_available`. Comentarlo en la respuesta cuando aparezca.

- **Mojibake en observations**: algunos textos vienen con `ï¿½` (Latin-1↔UTF-8 mal codificado). El loader ya lo limpia, pero si pasa alguno, mostrar el texto crudo y avisar.

- **UNKNOWN category**: 17% de los eventos tienen `cause_category='UNKNOWN'` (texto libre no clasificable). Devolver la observación cruda en esos casos para que el usuario la interprete.
