---
name: liquicomun-raw
description: "Devuelve filas raw de liquicomun (sistema de liquidación REE) en formato long: 14 versiones de settlement (A1-C7), 500+ familias de ficheros, todas las regiones geográficas. Por defecto resuelve 'mejor disponible por LIQUICOMUN_PRIORITY' (C7 > A7 > … > A1). Use when the user says 'liquicomun raw', 'liquidación REE versión X', 'descargar settlement file', 'liquidación cierre C2', 'A1 liquidación enero'."
argument-hint: "<periodo> [versión: A1|C1|A2|…|C7|best] [archivo|familia]"
---

# Liquicomun raw firehose

Acceso al lago de liquidaciones de REE. Cada periodo (mes/día) tiene hasta 14 cierres con distintas prioridades — `best` (default) resuelve al más alto disponible.

## Pasos al ejecutarse

1. **Parsear periodo**. Granularidad mes recomendada (REE publica mensual). Sin periodo → preguntar.
2. **Parsear versión** (default `best`):
   - "A1"…"C7" → versión exacta
   - "best" → C7 si está, si no A7, … hasta A1
   - "cierre" / "closing" → solo Cs (C1..C7)
   - "avance" → solo As
3. **Parsear archivo o familia** (opcional):
   - Familia (string substring del fichero) → filtrar
   - Sin filtro → todas las familias (puede ser MUCHO; advertir)
4. **Verificar acceso** vía `my_tier`. Liquicomun raw requiere tier Analyst+ (datos detallados de mercado).
5. **Query CH**:
   ```sql
   SELECT period_start, settlement_version, file_family, geo_region,
          unit, magnitude, value
   FROM liquicomun_raw FINAL
   WHERE period_start >= '<start>' AND period_start < '<end>'
     [AND settlement_version = '<v>']
     [AND file_family LIKE '%<family>%']
   ORDER BY period_start, settlement_version DESC
   LIMIT 1000
   ```
6. **Presentar**: tabla cruda (puede ser larga). Recomendar agregaciones si row count > 1000.

## Ejemplos esperados

<!-- TODO validate live -->

- *"liquicomun raw C2 enero 2024 familia OMIE"*: filtra a la sub-familia OMIE del cierre C2 del mes específico.
- *"liquidación mejor disponible marzo 2025"*: devuelve C7 si existe, alerta si fallback a C6/C5.

## Caveats

- **Volumen masivo**: liquicomun de un mes son cientos de miles de filas. Solo usar raw para queries muy específicas (un fichero, una unit). Para análisis usar `billing-components` (vista wide).
- **Versiones provisionales** (As): pueden cambiar significativamente al cerrarse. Si el usuario consume A1/A2 para decisiones, advertir que C7 puede diferir hasta 6 meses después.
- **Familias**: `OMIE`, `SSAA`, `BOE`, `COEF_K`, `PYC`, `RTR`, `RR`, `BT`, `BS`. Cada una tiene sub-familias por concepto.
- **Geo_region**: ES, PT, MIBEL (joined), Islas. Filtrar si solo interesa un sistema.
