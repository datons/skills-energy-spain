---
name: outages-rate-por-tecnologia
description: "Calcula la tasa de indisponibilidad por tecnología (% horas indisponibles sobre las disponibles teóricas) en un periodo. Compara nucleares vs CCGT vs hidráulica vs renovables. Use when the user says 'tasa de indisponibilidad por tecnología', 'fiabilidad nucleares', 'cuánto fallan los CCGTs', 'horas indisponible eólica vs solar', 'availability factor', 'outage rate by technology'."
argument-hint: "<periodo> [tecnología filtrada] [SCHEDULED|FAULT only]"
---

# Tasa de indisponibilidad por tecnología

Suma horas-MW indisponibles del periodo dividido entre horas-MW teóricas (potencia × horas del rango) y reporta el ratio por tecnología. Distingue indisponibilidad programada (mantenimiento) vs forzada (fault).

## Pasos al ejecutarse

1. **Parsear periodo**. Sin periodo → preguntar (default año actual).
2. **Parsear filtros**:
   - tecnología única → filtrar
   - "programada" / "scheduled" → solo SCHEDULED_MAINTENANCE + INSPECTION + NUCLEAR_REFUEL + REHABILITATION
   - "forzada" / "forced" → solo FAULT
   - sin filtro → ambos, separados
3. **Verificar acceso** vía `my_tier`.
4. **Query PG GraphQL** a `esios.unavailability_events` joineado con `esios.units` para tecnología y potencia:
   ```graphql
   {
     allUnavailabilityEvents(filter: {
       startAt: { lessThanOrEqualTo: "<end>" }
       endAt:   { greaterThanOrEqualTo: "<start>" }
     }) {
       nodes {
         ufCode startAt endAt mwAvailable causeCategory
         unitByUfCode { productionType powerMw }
       }
     }
   }
   ```
5. **Calcular** por tecnología:
   - `horas_mw_indisponibles = Σ (min(end_at, range_end) - max(start_at, range_start)) × (power_mw - mw_available)`
   - `horas_mw_teoricas = Σ power_mw × duración_periodo` (por tecnología)
   - `tasa = horas_mw_indisponibles / horas_mw_teoricas × 100`
6. **Presentar**: tabla con tecnología, horas-MW indisp, horas-MW teóricas, tasa %, desglose programada/forzada.

## Ejemplos esperados

<!-- TODO validate live -->

- *"tasa de indisponibilidad por tecnología 2024"*:
  | Tecnología | Tasa | Programada | Forzada |
  |---|---|---|---|
  | Nuclear | 18.4% | 16.2% (recargas) | 2.2% |
  | Ciclo combinado | 8.7% | 5.5% | 3.2% |
  | Carbón | 12.1% | 4.0% | 8.1% (forzada alta por reducción de uso) |
  | Hidráulica | 3.5% | 2.1% | 1.4% |
  | Eólica | 1.8% | 1.0% | 0.8% |

## Caveats

- **Eventos "indefinidos"** (end_at en 2050/2099) distorsionan el numerador. Truncar `end_at` al fin del periodo de análisis o al `today()`.
- **Potencia neta vs bruta**: usar `units.power_mw` (neta). Algunas plantas declaran potencia bruta en otros catálogos.
- **Renovables sin DIA16**: eólica/solar reportan menos outages porque su "indisponibilidad" es la propia variabilidad del recurso, no un evento. La tasa eólica/solar de DIA16 NO es la curtailment renovable — para eso usar `curtailment-por-causa`.
- **Plantas decommissioned**: si una planta cerró durante el periodo, sus horas indisponibles cuentan como "100%" desde el cierre. Filtrar por `end_date IS NULL` en units para evitar el sesgo.
