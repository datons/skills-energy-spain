---
name: top-curtailment-empresa
description: "Ranking de empresas (utilities, comercializadoras, propietarios) por volumen de curtailment (energía bajada) en un periodo, con desglose por tecnología y causa principal. Use when the user says 'qué empresa sufrió más curtailment', 'top utilities curtailment 2025', 'ranking de cortes por empresa', 'curtailment Iberdrola vs Endesa', 'who lost most energy to curtailment'."
argument-hint: "<periodo> [tecnología] [SM|owner] [top N]"
---

# Top curtailment por empresa

Identifica los grupos empresariales con más curtailment (sign='Bajar') acumulado en el periodo. Distingue entre **SM side** (quien lo factura en el mercado, `company_group`) y **owner side** (quien posee el activo, `unit_owner_group`) — los dos números pueden divergir cuando la utility opera vía representante.

## Pasos al ejecutarse

1. **Parsear periodo**. Sin periodo → preguntar (defecto del año actual).
2. **Parsear lado** (default `owner` cuando aplica, fallback `sm`):
   - "SM" / "comercializador" → agrupa por `company_group` (operational_data)
   - "owner" / "propietario" → join con `programming_units_esios.unit_owner_group`
3. **Parsear tecnología** (opcional). Si no filtra, todas.
4. **Parsear top N** (default 10).
5. **Verificar acceso** vía `my_tier` (granularidad por grupo requiere Analyst+).
6. **Query CH**:
   ```sql
   SELECT pu.unit_owner_group AS owner,  -- o od.company_group si SM mode
          sum(abs(od.energy)) AS curtailed_mwh,
          countDistinct(od.unit) AS units
   FROM operational_data od
   LEFT JOIN programming_units_esios pu FINAL ON od.unit = pu.up_code
   WHERE od.sign = 'Bajar'
     AND od.datetime BETWEEN '<start>' AND '<end>'
     [AND od.technology = '<tech>']
   GROUP BY owner
   ORDER BY curtailed_mwh DESC
   LIMIT <N>
   ```
7. **Enriquecer con causa dominante** por empresa (segunda query con `redispatch`/`restriction` join al diccionario `curtailment_cause_codes`).
8. **Presentar**: tabla con empresa, GWh curtailed, # unidades, causa dominante (%).

## Ejemplos esperados

<!-- TODO validate live -->

- *"top utilities curtailment 2025"*:
  | # | owner | GWh | Unidades | Causa dominante |
  |---|---|---|---|---|
  | 1 | Iberdrola | 1,245 | 87 | TECHNICAL_RESTRICTION (62%) |
  | 2 | Endesa | 980 | 65 | FORCED_OUTAGE (45%) |
  | 3 | Acciona Energía | 720 | 110 | TECHNICAL_RESTRICTION (88%) |

## Caveats

- **Cobertura company_group**: ~95% para PDVP/RR pero <60% para PHF/PDBF (taxonomía YAML solo cubre los grupos curados). Las empresas sin grupo aparecen como NULL — agrupar por `company_name` como fallback.
- **owner vs SM**: en plantas operadas por representantes (Gesternova, Ignis, Nexus), el SM es el representante y el owner el desarrollador. El usuario debe entender la distinción — comentar en la respuesta cuál se usó.
- **Solo 22.9% de UPs tienen `unit_owner_group`** poblado. En modo `owner`, ese 22.9% cubre ~46% del volumen de curtailment (las utilities-direct grandes están todas curadas).
