# operation — operación del sistema eléctrico

Skills para análisis del lado operativo del sistema: por qué se cortó energía, qué plantas estuvieron indisponibles y por qué, qué restricciones técnicas dominaron en cada zona, cómo se asignaron los servicios de balance.

## Skills

- `/operation:curtailment-por-causa` — Reparto del curtailment (`sign='Bajar'`) por categoría de causa: restricciones técnicas (SCA, SCB, RTD…), indisponibilidades, balancing, reservas. Cualquier rango temporal.
- `/operation:indisponibilidad-planta` — Histórico de eventos de indisponibilidad para una UF concreta, con la narrativa REE (Parada programada, RECARGA 29, Disparo, etc.) clasificada en categorías (FAULT, SCHEDULED_MAINTENANCE, NUCLEAR_REFUEL, …).
- `/operation:restricciones-por-zona` — Volumen de restricciones técnicas por zona de regulación, con desglose por código REE (SCA = sobrecarga N-1, PEV = imposibilidad evacuación, etc.).

## MCP server

Todas las skills llaman al MCP `mcp.datons.com/esios/mcp/`:

- `query` para SQL sobre ClickHouse `operational_data` (filas de dispatch I90).
- `graphql` para entidades en Postgres (`esios.unavailability_events`, `esios.curtailment_cause_codes`).
- `my_tier` para verificar acceso histórico (curtailment + indisponibilidades requieren tier Analyst+ para >D-90).

## Datos detrás

| Tabla | Dónde | Contenido |
|---|---|---|
| `operational_data` | ClickHouse | 1.3B rows de dispatch I90 2014→presente. Columnas `restriction`, `redispatch`, `program`, `sign` ya codifican la causa. |
| `esios.unavailability_events` | Postgres | 100k+ eventos de I90DIA16 ("Indisponibilidades en Unidades Físicas") con narrativa REE + `cause_category` derivado (FAULT, SCHEDULED_MAINTENANCE, NUCLEAR_REFUEL, …). |
| `esios.curtailment_cause_codes` | Postgres | Diccionario de 44 codes REE (12 oficiales) que traducen `restriction`/`redispatch`/`program` a descripciones humanas y categorías coarse. |

Refrescado diariamente: el worker `esios-worker-i90` añade el archivo D-90 a `operational_data` y el sheet DIA16 a `unavailability_events`.
