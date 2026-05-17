# markets — mercado eléctrico ibérico

Skills para consultas sobre el mercado mayorista MIBEL: precios spot, demanda, mix de generación, servicios de balance.

## Skills

- `/markets:precio-md` — Precio del Mercado Diario (€/MWh) por hora.
- `/markets:demanda-real` — Demanda peninsular real, hora a hora.
- `/markets:generacion-por-tecnologia` — Reparto de generación por tecnología.
- `/markets:precio-banda-secundaria` — Precios de banda secundaria (servicio de regulación).
- `/markets:subastas-srad` — Resultados de subastas SRAD (Servicios de Reserva Adicional a Disposición).
- `/markets:comparar-periodos` — Compara cualquiera de las series anteriores entre dos rangos de fechas.

## MCP server

Todas las skills llaman al MCP `mcp.datons.com/esios/mcp/` (tools `query`, `search`, `describe`, `graphql`, `my_tier`). Autenticación OAuth en primera invocación.

## Trazabilidad

Cada respuesta incluye el indicador ESIOS oficial, el rango temporal consultado, y un enlace a `datons.com/apps/esios/<indicator>` para verificación cruzada.
