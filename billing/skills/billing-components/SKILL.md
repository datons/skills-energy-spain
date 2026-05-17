---
name: billing-components
description: "Vista wide 34-columnas con los componentes de coste de la energía hora a hora: precio OMIE (mercado diario), restricciones técnicas, servicios de ajuste, cargos BOE, COEF_K (corrección por pérdidas), PYC, peajes regulados. Use when the user says 'componentes facturación', 'breakdown coste energía', 'price stack hora X', 'descompose el precio horario', 'cost components by hour', 'energy cost breakdown <date>'."
argument-hint: "<periodo> [filtrar componentes] [version C7|A1|...]"
---

# Componentes de facturación por hora

Vista canónica que junta todos los componentes del coste final por hora. Resuelta automáticamente por `LIQUICOMUN_PRIORITY` (C7 > A7 > …), o fija una versión via `as_of_priority`.

## Pasos al ejecutarse

1. **Parsear periodo** (granularidad horaria; default último día disponible).
2. **Parsear filtro de componentes** (opcional). Componentes disponibles:
   - **OMIE**: `omie_md_price`, `omie_md_energy_mwh`
   - **Servicios de ajuste**: `bs_eur`, `rr_eur`, `bt_eur`, `rtr_eur`, `desvios_eur`
   - **Cargos BOE**: `boe_<concepto>_eur` (varía por horario regulatorio)
   - **Correcciones**: `coef_k_factor`, `pyc_eur`
3. **Parsear versión** (default `best`).
4. **Verificar acceso** vía `my_tier` (Analyst+).
5. **Query CH**:
   ```sql
   SELECT datetime, omie_md_price, bs_eur, rr_eur, bt_eur, rtr_eur,
          coef_k_factor, pyc_eur, boe_cargo_total_eur,
          omie_md_price + (bs_eur + rr_eur + bt_eur + rtr_eur)/omie_md_energy_mwh
            + coef_k_factor + boe_cargo_total_eur/omie_md_energy_mwh AS estimated_total_eur_mwh
   FROM billing_components FINAL
   WHERE datetime BETWEEN '<start>' AND '<end>'
   ORDER BY datetime
   ```
6. **Presentar**: tabla por hora con el stack de componentes; resumen con peso % de cada componente sobre el total.

## Ejemplos esperados

<!-- TODO validate live -->

- *"componentes facturación 2025-03-15 14:00"*: una fila con todos los componentes desglosados.
- *"breakdown coste medio en marzo"*: agregado mensual con peso % de OMIE/RT/BS/cargos.

## Caveats

- **Solo C7 cierra cargos BOE estables**: As (provisionales) tienen cargos BOE que pueden cambiar. Si pides versión A1 para análisis financiero, advertir.
- **COEF_K es factor multiplicativo, no aditivo**: aplicar como `(1 + coef_k_factor) × energía` no como suma.
- **Cargos BOE varían por horario regulatorio**: hay decretos que cambian los cargos en mitad de un año. La vista refleja el cargo aplicable en cada hora.
- **PYC = Pagos Por Capacidad**: histórico hasta su eliminación 2014. Solo aparece en periodos antiguos.
