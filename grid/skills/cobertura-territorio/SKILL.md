---
name: cobertura-territorio
description: "MW instalados de cada tecnología por CCAA o provincia. Útil para mapas de cobertura, análisis de penetración renovable territorial, comparativas regionales. Use when the user says 'MW solar por CCAA', 'cuánto eólico tiene Castilla y León', 'comunidad con más renovable', 'territorial mix Spain', 'parque generador por provincia', 'mix Andalucía vs Cataluña'."
argument-hint: "<tecnología|all> [granularidad: ccaa|provincia]"
---

# Cobertura del territorio por tecnología

Agrega MW de `generation_installations` por CCAA / provincia, con desglose por tecnología. Vista de "mapa del parque generador".

## Pasos al ejecutarse

1. **Parsear tecnología** del input:
   - Una tecnología → filtrar (ej. "Fotovoltaica", "Eólica", "Hidráulica")
   - "all" / sin filtro → desglose por tecnología
   - Comparativa (ej. "renovable vs convencional") → agrupar
2. **Parsear granularidad** (default CCAA):
   - "CCAA" / "autonomía" → agg por `province` con CCAA-level mapping
   - "provincia" → granularidad provincial
3. **Query CH** o GraphQL:
   ```sql
   SELECT province, technology,
          sum(mw) AS total_mw,
          count(*) AS n_plants
   FROM generation_installations FINAL
   WHERE geo_quality = 'located'
     AND (end_date IS NULL OR end_date > today())
     [AND technology = '<tech>']
   GROUP BY province, technology
   ORDER BY total_mw DESC
   ```
4. **Pivotar** si se pidió desglose (filas=región, columnas=tecnología).
5. **Presentar**:
   - Tabla principal con MW por región (top 10 o all)
   - Resumen nacional: total MW, % renovable, ranking de CCAAs por penetración renovable
   - Si pidió mapa-friendly → CSV con `region, lat, lon, mw, technology` para feeds a herramientas mapping

## Ejemplos esperados

<!-- TODO validate live -->

- *"MW solar por CCAA"*:
  | CCAA | MW FV | Plantas |
  |---|---|---|
  | Andalucía | 8,200 | 220 |
  | Castilla-La Mancha | 6,400 | 180 |
  | Extremadura | 5,800 | 95 |
  | …
  
  Resumen: total 38 GW, top 3 CCAAs concentran 53%.

- *"mix Andalucía vs Cataluña"*: pivotada por tecnología, comparativa lado a lado.

## Caveats

- **Auto-consumo residencial inflating counts**: arcgis incluye instalaciones <50 kW. Para análisis estructural, filtrar `mw >= 1` (descarta autoconsumo doméstico).
- **`province` no normalizado a CCAA**: la columna lleva nombre de provincia ("Cáceres", "Badajoz"); CCAA derivada vía taxonomy YAML. Si una provincia falta del mapping, agrupará incorrectamente.
- **Plantas `ripre_no_geo` (900)**: tienen `province=autonomia` (CCAA-level) en lugar de provincia. Si granularidad=provincia, estas filas agrupan al CCAA — comentarlo.
- **end_date placeholders**: algunas plantas decomisionadas tienen `end_date IS NULL`. Cross-check con `start_date` y `synced_at` si la fecha activa parece dudosa.
