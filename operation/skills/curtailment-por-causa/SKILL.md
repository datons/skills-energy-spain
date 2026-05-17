---
name: curtailment-por-causa
description: "Descompone el curtailment (energía bajada, `sign='Bajar'`) por categoría de causa: restricciones técnicas (sobrecarga N-1, sobretensión, evacuación), indisponibilidades de generadores, balancing (banda secundaria/terciaria), reservas, redespacho económico. Devuelve MWh y % por categoría. Use when the user says 'cuánto curtailment hubo en <periodo>', 'por qué se cortó energía', 'desglose curtailment por causa', 'qué % fue restricciones técnicas', 'curtailment renovable por motivo', 'why was generation curtailed'. Cruza ClickHouse `operational_data` con la tabla `esios.curtailment_cause_codes` de Postgres."
argument-hint: "<periodo> [filtro tecnología] [filtro empresa]"
---

# Curtailment por causa

Descompone toda la energía bajada en el sistema (todos los programas, no solo `redispatch='Indisponibilidad'`) en categorías de causa humanas, joineando el dispatch I90 con la taxonomía REE.

## Cuándo usar esta skill

- "¿Cuánto curtailment fue restricciones técnicas en Q1 2025?"
- "¿Por qué se cortó la generación eólica en marzo?"
- "Desglose de curtailment en 2024 por motivo"
- "% de curtailment por categoría en últimos 6 meses"

**No usar** para preguntas de un único evento concreto (`indisponibilidad-planta` es mejor) o para volúmenes por zona (`restricciones-por-zona`).

## Pasos al ejecutarse

1. **Parsear el periodo** del input (mismas reglas que las otras skills temporales: hoy/ayer/última semana/Q1/2025/rango explícito). **No asumir periodo** — si no está claro, pedir.

2. **Verificar acceso** vía `my_tier` — `operational_data` con filtros granulares (`technology`, `unit`) requiere Analyst+ para datos >D-90. Si el usuario es tier inferior, restringir a últimos 90 días o agregar sin desglose granular.

3. **Construir SQL CH** (tool `query`):
   ```sql
   SELECT program, restriction, redispatch,
          sum(abs(energy)) AS mwh,
          count(*) AS rows
   FROM operational_data
   WHERE sign = 'Bajar'
     AND datetime >= '<start>' AND datetime < '<end>'
     [AND technology = '<tech>']
     [AND company_group = '<company>']
   GROUP BY program, restriction, redispatch
   ```

4. **Traducir codes a categorías** vía GraphQL al diccionario PG (tool `graphql`):
   ```graphql
   {
     allCurtailmentCauseCodes {
       nodes { code scope causeCategory descriptionEs definitionSource }
     }
   }
   ```

5. **Resolver categoría por prioridad** (restricción > redispatch > program):
   - Si la fila tiene `restriction` no-null y no-`N/A` → categoría = `causeCategory` del code en scope `restriction`.
   - Si no, si `redispatch` matchea un code → categoría del scope `redispatch`.
   - Si no → categoría del `program` (último recurso).

6. **Agregar** por categoría: suma de MWh, % del total.

7. **Presentar**: tabla con categoría, GWh, % del total. Ordenada por volumen descendente. Si pidió desglose temporal (granularidad mensual/diaria), añadir segunda tabla con stacked breakdown.

## Ejemplos esperados

<!-- TODO validate live -->

- *"curtailment por causa en 2025-Q1"*:
  | Categoría | GWh | % |
  |---|---|---|
  | BALANCING (BS) | 9,903 | 62 |
  | ECONOMIC | 2,630 | 16 |
  | RESERVE (RR + BT) | 2,489 | 16 |
  | CROSS_BORDER | 486 | 3 |
  | TECHNICAL_RESTRICTION | 442 | 3 |
  | FORCED_OUTAGE | 73 | 0.5 |
  | DEVIATION | 16 | 0.1 |

- *"por qué se cortó solar fotovoltaica en marzo 2025"*: filtrar `technology='Solar fotovoltaica'`, esperar que TECHNICAL_RESTRICTION domine (Solar suele cortarse por restricciones de evacuación/PEV).

## Caveats

- **"Curtailment" estricto vs total bajado**: en jerga REE/CNMC, "curtailment renovable" = solo TECHNICAL_RESTRICTION + FORCED_OUTAGE. Las otras categorías (BALANCING/RESERVE/ECONOMIC) son operación normal del mercado. **Aclarar la métrica en la respuesta** — si el usuario dice "curtailment" sin contexto, asumir definición estricta y mostrar ambas.

- **Codes "best_effort"**: 32 de los 44 codes en el diccionario están como `definition_source='best_effort'` (no validados contra REE oficial). Los 12 oficiales son las restricciones técnicas de red de transporte (SCA, SCB, SOT, COT, PEV, PCB, EST, DAN, ASE, RTD, RBI, RSI). Si el código no aparece o tiene `definition_source='best_effort'`, marcarlo como provisional.

- **N/A en restriction**: significa "redespacho general sin restricción específica". No tratar como UNKNOWN — usar `redispatch` para la categoría.
