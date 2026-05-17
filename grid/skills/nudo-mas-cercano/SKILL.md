---
name: nudo-mas-cercano
description: "Encuentra los nudos de transporte (400 kV, 220 kV, …) más cercanos a una coordenada. Útil para evaluar opciones de conexión de un proyecto generador. Filtros por tensión, CCAA. Use when the user says 'nudo más cercano a <coord>', 'subestación más próxima', 'where can I connect to the grid near X', 'a qué nudo conecto mi planta', 'nearest transmission substation'."
argument-hint: "<lat,lon o municipio> [voltage_kv] [radius_km]"
---

# Nudo de transporte más cercano

Búsqueda espacial sobre los 937 nudos del GRT (Grid de Red de Transporte) de REE, con coords resueltas vía OpenStreetMap.

## Pasos al ejecutarse

1. **Resolver coordenadas** del input (mismas reglas que `planta-mas-cercana`).
2. **Parsear voltaje** (opcional):
   - "400 kV" → nudos high-voltage
   - "220 kV" / "132 kV" / "66 kV" / "45 kV"
   - sin filtro → todos
3. **Parsear radio** (default 50 km).
4. **Llamar tool MCP `/geo/nodes/near`** o SQL CH:
   ```sql
   SELECT nudo_full, ccaa, voltage_kv,
          capacity_granted_gen_mw, lat, lon,
          round(geoDistance(<user_lon>, <user_lat>, lon, lat) / 1000, 1) AS km
   FROM network_nodes FINAL
   WHERE lat IS NOT NULL
     [AND voltage_kv = <kv>]
     AND geoDistance(<user_lon>, <user_lat>, lon, lat) <= <radius_km> * 1000
   ORDER BY km
   LIMIT 20
   ```
5. **Presentar**: tabla con nombre, voltaje, distancia, capacidad otorgada generación, CCAA. Comentar también el % de instalaciones existentes ya conectadas.

## Ejemplos esperados

<!-- TODO validate live -->

- *"nudo más cercano a 40.42, -3.70"* → top 5 nudos en orden de distancia con detalle.
- *"subestaciones 400 kV cerca de Sevilla"*: filtro `voltage_kv=400`, devolver con capacidad otorgada.

## Caveats

- **30% de nudos sin coords**: 280 nudos no tienen lat/lon resueltas por OSM. Filtrar `lat IS NOT NULL` o avisar al usuario.
- **400 kV mejor cobertura**: alta tensión está mejor mapeada en OSM; 45 kV / 66 kV pierden coords con más frecuencia.
- **Distancia espacial ≠ distancia eléctrica**: 2 nudos a 10 km físicos pueden estar a 200 km eléctricamente si hay una línea privada. Comentarlo en proyectos de conexión.
- **Capacidad otorgada vs disponible**: `capacity_granted_gen_mw` es lo asignado, no lo libre. Para evacuación disponible usar skill `capacidad-evacuacion-nudo`.
