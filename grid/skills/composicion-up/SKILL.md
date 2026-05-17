---
name: composicion-up
description: "Devuelve la cadena completa de un programa unit (UP): qué unidades físicas (UFs) la componen, qué instalaciones físicas, su potencia, ubicación, nudo de transporte asignado. Use when the user says 'composición de la UP <X>', 'qué UFs hay bajo <UP>', 'cuáles son las plantas del programming unit', 'breakdown de <UP>', 'composition UP <X>'."
argument-hint: "<up_code>"
---

# Composición de un Programming Unit (UP)

Para una UP del catálogo ESIOS (archivo 82, `programming_units_esios`), resuelve la cadena descendente:

```
UP → UFs (esios.units.linked_up) 
   → installations (esios.uf_installation_link)
     → nudo asignado (esios.installation_node_link)
```

## Pasos al ejecutarse

1. **Resolver up_code** del input (o aceptar fuzzy: "AGUG" / "AGUAYO GENERACION").
2. **Llamar tool MCP `/geo/units/{up_code}`** o componer via GraphQL:
   ```graphql
   {
     programmingUnitByUpCode(upCode: "AGUG") {
       upCode descriptionLong technology unitOwnerGroup
       unitsByLinkedUp {
         nodes {
           ufCode descriptionShort productionType powerMw
           ufInstallationLinksByUfCode {
             nodes {
               matchMethod matchScore
               installationByInstallationId {
                 description technology mw lat lon
                 province municipality
                 installationNodeLinkByInstallationId {
                   nodesByNudoFull { nudoFull voltageKv lat lon }
                   distanceKm
                 }
               }
             }
           }
         }
       }
     }
   }
   ```
3. **Presentar** estructurado:
   - Cabecera con UP descripción + technology + unit_owner_group
   - Sección "UFs" con cada UF (código, descripción, MW)
   - Sección "Installations" para cada instalación enlazada con coords + nudo asignado + distancia
   - Resumen final: total MW agregado, nº UFs, nº instalaciones, primary tecnología

## Ejemplos esperados

<!-- TODO validate live -->

- *"composición de UP AGUG"*: encabezado UP AGUG (Turbinación bombeo, Iberdrola), 4 UFs (AGU1..AGU4 ~90 MW c/u), 4 instalaciones AGUAYO 1-4 en Cáceres, todas asignadas al nudo AGUAYO 220 (3.0 km).

## Caveats

- **Coverage uf_installation_link**: solo 41% de las UFs físicas están matched (depende de tecnología, mejor cobertura en CCGT/Nuclear, peor en Solar FV). Para las no matched, devolver UF sin instalación pero comentarlo.
- **Asignación nudo**: nearest-neighbour espacial; precisión 70-80% (no electrical-aware). Comentarlo si la distancia >25 km.
- **UPs comerciales/virtuales**: tipo Comercializador o Genérica no tienen UFs físicas. Devolver advertencia "UP virtual sin composición física".
