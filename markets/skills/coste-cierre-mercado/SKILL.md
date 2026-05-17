---
name: coste-cierre-mercado
description: "Calcula el sobrecoste de los servicios de ajuste del sistema (banda secundaria, terciaria, RR, restricciones técnicas) sobre el precio del Mercado Diario, en €/MWh equivalentes. Útil para entender cuánto encarece la operación sobre el mayorista puro. Use when the user says 'coste del cierre de mercado', 'cuánto encarecen los servicios de ajuste', 'sobrecoste de la operación', 'precio final del sistema vs MD', 'overcost balancing services'."
argument-hint: "<periodo> [desglose por mecanismo]"
---

# Coste de cierre de mercado sobre el MD

Suma los costes de todos los mecanismos posteriores al mercado diario (RT1+RT2+BS+RR+BT+restricciones tiempo real+desvíos) divididos por la energía total del sistema, dando un sobrecoste €/MWh.

## Pasos al ejecutarse

1. **Parsear periodo**. Sin periodo → preguntar.
2. **Parsear modo** (default summary):
   - "summary" → un solo número €/MWh medio + porcentaje sobre MD
   - "desglose" → cada mecanismo por separado (BS, RR, BT, RTR, etc.)
   - "evolución" → series horaria/diaria del sobrecoste
3. **Verificar acceso** vía `my_tier` (granularidad por mecanismo requiere Analyst+).
4. **Construir SQL CH** sobre `operational_data`:
   ```sql
   SELECT toDate(datetime) AS day,
          sum(CASE WHEN program='BS' THEN abs(energy * price) ELSE 0 END) AS coste_bs,
          sum(CASE WHEN program='RR' THEN abs(energy * price) ELSE 0 END) AS coste_rr,
          ...
          sum(CASE WHEN program='PDBF' AND sign='Subir' THEN abs(energy) END) AS energia_md
   FROM operational_data
   WHERE datetime BETWEEN '<start>' AND '<end>'
   GROUP BY day
   ```
5. **Llamar tool ESIOS** para el precio MD medio del periodo (indicador 600).
6. **Calcular**: sobrecoste €/MWh = sum(costes_servicios) / sum(energía_demandada). %sobre MD = sobrecoste / precio_MD_medio × 100.
7. **Presentar**: número final + tabla por mecanismo + comparación con periodo anterior.

## Ejemplos esperados

<!-- TODO validate live -->

- *"sobrecoste de la operación marzo 2025"*: "El coste de los servicios de ajuste fue 8.4 €/MWh sobre un MD medio de 45 €/MWh → 18.7% de sobrecoste."
- *"desglose por mecanismo este trimestre"*: tabla con BS, RR, BT, RTR, desvíos.

## Caveats

- **Definición de "energía base"**: divisor puede ser demanda peninsular, energía PDBF, o casado MIBEL. Aclarar en la respuesta.
- **Precios negativos en BS**: cuando la banda secundaria baja a precios negativos, el coste es negativo (productor paga al sistema). Sumarlo con signo.
- **Restricciones costoso pero no facturado al consumidor directamente**: los costes de restricciones técnicas se imputan a la regulación (CSP/CSM) y aparecen en la factura años después. Comentarlo.
