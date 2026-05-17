---
name: planta-mas-cercana
description: "Encuentra instalaciones generadoras dentro de un radio (km) de una coordenada o municipio. Filtros por tecnología, potencia mínima, empresa, geo-bounding. Use when the user says 'plantas cerca de Mérida', 'qué hay alrededor del nudo Aguayo 220', 'parques eólicos en 50 km radio Toledo', 'closest power plant to <coords>', 'installations near <location>'."
argument-hint: "<lat,lon o municipio> [radius_km] [tecnología] [min_mw]"
---

# Plantas más cercanas

Búsqueda espacial sobre el catálogo geolocalizado de 24K instalaciones (REE ArcGIS + RIPRE).

## Pasos al ejecutarse

1. **Resolver coordenadas** del input:
   - Si el usuario da lat/lon directas → usarlas
   - Si da un municipio → buscar coords en `esios.installations` por province/municipality o buscar el centroide via lookup geográfico
   - Si da el nombre de un nudo → resolver vía `esios.nodes`
2. **Parsear radio** (default 25 km, max 500 km).
3. **Parsear filtros** (tecnología, min MW, empresa).
4. **Llamar tool MCP `/geo/installations/near`** o equivalente SQL CH:
   ```sql
   SELECT description, technology, mw, province, municipality, lat, lon,
          round(geoDistance(<user_lon>, <user_lat>, lon, lat) / 1000, 1) AS km
   FROM generation_installations FINAL
   WHERE geo_quality IN ('located','ripre_no_geo')
     AND mw >= <min_mw>
     [AND technology = '<tech>']
     AND geoDistance(<user_lon>, <user_lat>, lon, lat) <= <radius_km> * 1000
   ORDER BY km
   LIMIT 100
   ```
5. **Presentar**: tabla con nombre, tecnología, MW, distancia, municipio. Resumen: total MW y mix por tecnología en el radio.

## Ejemplos esperados

<!-- TODO validate live -->

- *"plantas en 25 km Cáceres"*: tabla con ~30 plantas mixtas + "Total: 1.2 GW, 60% solar fotovoltaica, 25% biomasa, 15% otros".
- *"parques eólicos cerca del nudo Soria 400"*: filtro `technology='Eólica'`, devolver con km al nudo, no a la ciudad.

## Caveats

- **`geo_quality='ripre_no_geo'`**: 900 plantas RIPRE sin lat/lon, solo autonomía. Filtrar por defecto a `located` y comentar al usuario las que se excluyen.
- **Coordenadas imprecisas**: arcgis REE tiene precisión variable (algunos centroides de polígonos). Distancias <2 km no son fiables.
- **Auto-consumo / pequeña potencia**: 20K de las 24K instalaciones son fotovoltaica residencial/comercial pequeña (<5 MW). Si el usuario no especifica, filtrar por `mw >= 5` para evitar ruido.
