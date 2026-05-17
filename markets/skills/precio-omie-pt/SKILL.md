---
name: precio-omie-pt
description: "Compara el precio del Mercado Diario MIBEL entre España (ES) y Portugal (PT), hora a hora. Detecta las horas con desacoplamiento de mercado (split) cuando los precios divergen por congestión en la interconexión. Use when the user says 'precio Portugal vs España', 'cómo cotizó Portugal hoy', 'split de mercado MIBEL', 'desacoplamiento ES-PT', 'precio OMIE Portugal', 'congestión interconexión MIBEL'."
argument-hint: "<periodo>"
---

# Comparativa de precio MD ES vs PT

El mercado diario MIBEL se subasta de forma conjunta ES+PT (OMIE), pero cuando la capacidad de interconexión entre ambas zonas se satura, el algoritmo descopla los mercados y publica precios diferentes. Esta skill detecta y cuantifica esos splits.

## Pasos al ejecutarse

1. **Parsear periodo**. Sin periodo → preguntar.
2. **Verificar acceso** vía `my_tier`.
3. **Llamar tool ESIOS** dos veces — indicador del MD ES y del MD PT — para el mismo rango.
4. **Calcular delta hora a hora**: `precio_ES - precio_PT`. Marcar como "split" toda hora con |delta| > 0.5 €/MWh.
5. **Presentar**:
   - Tabla horaria: ES, PT, delta, marca split (✓)
   - Resumen: % horas en split, dirección dominante (ES > PT o al revés), magnitud media del split en horas desacopladas
6. **Añadir interpretación**: split habitual en horas valle con alta hidro PT, o en horas de exportación PT→ES en picos eólicos.

## Ejemplos esperados

<!-- TODO validate live -->

- *"precio Portugal vs España hoy"*: tabla 24h + "8 horas con split, dirección dominante ES > PT con media +3.2 €/MWh, indicando que España importaba caro de Portugal durante esas horas".
- *"cuántas horas de desacoplamiento en marzo"*: solo el resumen.

## Caveats

- **Días sin split**: cuando la interconexión no está saturada, ES = PT a la centésima. No es bug.
- **Sentido del flujo**: precio mayor = zona importadora. Si PT > ES, PT importa de ES y el split paga al productor español.
- **Eventos de 2022 (excepción ibérica)**: el "tope al gas" subsidió el precio del MD ES y PT por igual, eliminando splits estructurales. Si rango incluye junio 2022 → diciembre 2023, comentar la anomalía.
