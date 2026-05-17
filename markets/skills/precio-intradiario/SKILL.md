---
name: precio-intradiario
description: "Devuelve los precios del mercado intradiario continuo (MIC) y de las subastas intradiarias (MI1-MI3) en €/MWh, hora a hora. Use when the user says 'precio intradiario', 'precio MI hoy', 'precio intraday market', 'intra-day prices', 'precio sesión 2', 'evolución del precio intradiario última semana'. Llama al tool ESIOS con los indicadores oficiales del MI."
argument-hint: "<periodo> [sesión] [ES|PT]"
---

# Precio del mercado intradiario

Precios de las subastas intradiarias (MI1, MI2, MI3) y del mercado intradiario continuo (XBID/MIC) que ajustan el programa post-mercado diario.

## Pasos al ejecutarse

1. **Parsear periodo** (hoy/ayer/última semana/rango). Sin periodo → preguntar.
2. **Parsear sesión** (opcional, default todas):
   - "MI1" / "sesión 1" → primera subasta intradiaria
   - "MI2" / "sesión 2", "MI3" → siguientes subastas
   - "continuo" / "XBID" / "MIC" → precio continuo
   - sin filtro → todas las sesiones lado a lado
3. **Parsear país** (default ES). PT disponible para algunas sesiones.
4. **Verificar acceso** vía `my_tier`.
5. **Llamar tool ESIOS** con indicador correspondiente (varían según sesión y zona).
6. **Presentar**: tabla horaria precio €/MWh + variación vs precio MD del mismo periodo.

## Ejemplos esperados

<!-- TODO validate live -->

- *"precio intradiario hoy"* → 4 series (MI1+MI2+MI3+continuo), 24 horas.
- *"precio MI3 vs MD última semana"* → tabla con delta hora a hora.

## Caveats

- **Cambio de modelo XBID (junio 2018)**: antes hubo MI4-MI7 que desaparecieron. Si rango incluye 2014-2018, alertar al usuario que cobertura difiere.
- **Liquidez**: el MI continuo tiene mucha menos liquidez que MD; precios pueden ser extremos en horas valle.
- **PT-only sessions**: algunas sesiones solo aplican a Portugal; comprobar magnitud del valor antes de inferir.
