# grid — topología y geolocalización del sistema eléctrico

Skills para resolver preguntas sobre la geografía del sistema: dónde está cada planta, qué nudo está más cerca, qué capacidad de evacuación tiene un punto, cómo se reparten las instalaciones por empresa o CCAA.

## Skills

- `/grid:planta-mas-cercana` — Instalaciones generadoras dentro de un radio.
- `/grid:nudo-mas-cercano` — Nudo de transporte más próximo a un punto.
- `/grid:composicion-up` — Cadena UP → UFs → instalaciones → nudo.
- `/grid:capacidad-evacuacion-nudo` — MW disponibles + en curso por nudo.
- `/grid:instalaciones-por-empresa` — Distribución geográfica del parque de una empresa.
- `/grid:cobertura-territorio` — MW instalados por CCAA/provincia/tecnología.

## Datos detrás

| Tabla | Filas | Origen |
|---|---|---|
| `esios.installations` (`generation_installations` CH) | 24.4k (23.5k arcgis + 900 RIPRE) | REE ArcGIS + MITECO RIPRE |
| `esios.nodes` (`network_nodes` CH) | 937 nudos | REE GRT CSV + OpenStreetMap |
| `esios.installation_node_link` | 23.5k | Asignación espacial nearest-neighbour |
| `esios.network_positions` | 1.080 | PDF `Generacion_por_posicion` REE |
| `esios.uf_installation_link` | 2.5k | Matching cascada UF↔Installation |

Refrescados semanal/mensualmente por el `worker-catalogs`. Coordenadas en WGS84.
