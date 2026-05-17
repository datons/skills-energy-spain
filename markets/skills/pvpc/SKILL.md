---
name: pvpc
description: "Precio Voluntario al Pequeño Consumidor (PVPC) — la tarifa regulada que pagan ~10M consumidores domésticos en España, hora a hora en €/MWh. Use when the user says 'precio PVPC', 'precio de la luz', 'tarifa regulada', 'cuánto cuesta la luz hoy', 'precio luz hora', 'cuánto costará mi factura', 'precio doméstico'. Llama al tool ESIOS con los indicadores PVPC oficiales."
argument-hint: "<periodo> [peaje 2.0TD|3.0TD]"
---

# Precio PVPC (tarifa regulada)

Tarifa regulada del consumidor doméstico, calculada por el operador con la fórmula PVPC (BOE 2014, revisada 2020 con MD pesado al 25%/75% entre día anterior y diario).

## Pasos al ejecutarse

1. **Parsear periodo**. Sin periodo → preguntar.
2. **Parsear peaje** (opcional, default 2.0TD):
   - "2.0TD" / "doméstico" → tarifa de pequeña potencia (P≤15 kW)
   - "3.0TD" → comercial pequeña (P>15 kW)
   - El PVPC propio solo aplica a 2.0TD; para 3.0TD se da el precio mayorista equivalente
3. **Verificar acceso** vía `my_tier`. PVPC suele ser tier libre (es público REE).
4. **Llamar tool ESIOS** con el indicador PVPC del periodo correspondiente. El indicador cambia con cada revisión legal — usar el más reciente.
5. **Presentar**: tabla horaria + media diaria + identificar horas punta/llano/valle (P1/P2/P3 de la 2.0TD).

## Ejemplos esperados

<!-- TODO validate live -->

- *"precio luz hoy"* → 24 horas con discriminación P1/P2/P3 y media diaria.
- *"¿cuánto pagaré por 5 kWh entre 19:00 y 21:00?"* → multiplicación inline, devolver € totales.

## Caveats

- **Cambio de fórmula 2024**: el PVPC se calcula ahora con 25% MD-1 + 75% MD; rangos a caballo del cambio mezclan dos metodologías. Comentarlo si el rango cruza la fecha.
- **Festivos y fines de semana**: en 2.0TD todo el día es P3 (valle). No marcar como anomalía.
- **P1/P2/P3 cambian con cambio de hora**: el calendario es civil, no UTC. Reportar en hora local.
- **PVPC ≠ factura final**: es solo la parte de energía; impuestos (IVA, ImpEE), peajes, alquiler de contador y otros cargos se suman aparte.
