---
name: instalaciones-por-empresa
description: "Lista todas las instalaciones generadoras de una empresa con su localización (CCAA, provincia, lat/lon), tecnología y potencia. Use when the user says 'plantas de Iberdrola', 'parque de Endesa por CCAA', 'donde tiene plantas Acciona', 'installations of <company>', 'asset portfolio <company>', '¿qué tiene <empresa> en Andalucía?'."
argument-hint: "<empresa> [tecnología] [CCAA filter]"
---

# Instalaciones por empresa

Cruzar el `unit_owner_group` (parámetro PG vía `programming_units_esios`) o el `company_group` (lado SM, vía `operational_data`) con `generation_installations` para listar el portfolio físico.

## Pasos al ejecutarse

1. **Resolver empresa** del input:
   - Nombre directo ("Iberdrola", "Acciona Energía") → match en `up_owners_taxonomy.yml` keys
   - Si fuzzy → buscar substring en `programming_units_esios.unit_owner_group`
2. **Parsear filtros opcionales** (tecnología, CCAA).
3. **Query GraphQL** PG join:
   ```graphql
   {
     allProgrammingUnits(filter: { unitOwnerGroup: { equalTo: "Iberdrola" } }) {
       nodes {
         upCode
         unitsByLinkedUp {
           nodes {
             ufCode
             ufInstallationLinksByUfCode {
               nodes {
                 installationByInstallationId {
                   description technology mw lat lon
                   province municipality
                 }
               }
             }
           }
         }
       }
     }
   }
   ```
4. **Agregar** instalaciones por (province, technology). Deduplicar si una install se enlaza a varias UFs.
5. **Presentar**:
   - Tabla detallada (top N por MW) con plant name, tech, MW, ubicación
   - Resumen agregado: MW total, mix por tecnología, distribución por CCAA

## Ejemplos esperados

<!-- TODO validate live -->

- *"plantas de Acciona Energía"*: ~150 instalaciones, "Eólica 65% / Solar FV 30% / Hidráulica 5%", concentradas en Navarra (HQ histórico) y Andalucía.
- *"plantas de Iberdrola en Andalucía"*: filtro doble. Devolver SOLO Andalucía + agregar MW por provincia.

## Caveats

- **Solo 22.9% de UPs tienen `unit_owner_group`**: las grandes utilities (Iberdrola, Endesa, Acciona, EDP, Naturgy, Repsol, Galp, …) están todas curadas. Las plantas pequeñas operadas por representantes (Gesternova, Ignis, Nexus, Axpo, Genera) **no tienen owner resuelto** — comentar al usuario si pregunta por una de esas.
- **Doble contabilidad SM vs owner**: Iberdrola opera (SM=`company_group=Iberdrola`) y posee (owner=Iberdrola). Pero Solaria opera a través de Gesternova — su SM es Gesternova, su owner es Solaria. Para "plantas de Solaria" usar **owner**, no SM.
- **Plantas sin matched installation**: ~60% de las UFs solar FV no tienen installation linked aún. Faltan en el resultado — comentar el % de cobertura para la empresa específica.
