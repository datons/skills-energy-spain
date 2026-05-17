# datons skills-energy-spain

Claude Code / agent plugins for Spanish & Iberian energy data. Each plugin bundles natural-language skills that consume one of the datons MCP services hosted at `mcp.datons.com`.

## Plugins

- **`markets`** — Wholesale electricity market: precio MD (MIBEL daily auction), demand, generation by technology, balancing services (banda secundaria, SRAD).
- **`operation`** — System operation: curtailment cause attribution, generator unavailability events from I90, technical restrictions, balancing volumes by mechanism.

Roadmap:

- `grid` — installations + transmission nodes + evacuation capacity (Plan A geolocation work)
- `billing` — liquicomun + billing components + formula presets (Plan currently in progress)
- `gas` — Spanish gas market (when datons starts ingesting MIBGAS / Enagás)

## Install

### Claude Code (CLI / VSCode extension)

```bash
claude plugin marketplace add github:datons/skills-energy-spain
claude plugin install markets@energy-spain
claude plugin install operation@energy-spain
```

Or, inside Claude Code:

```
/plugin marketplace add github:datons/skills-energy-spain
/plugin install markets@energy-spain
/plugin install operation@energy-spain
```

## Authentication

Plugins call the datons MCP at `mcp.datons.com/esios/mcp/`. First invocation opens a browser for OAuth — subsequent calls reuse the cached token. A datons.com account is required.

## Repository structure

```
skills-energy-spain/
├── .claude-plugin/marketplace.json
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── markets/
│   ├── .claude-plugin/plugin.json
│   ├── README.md
│   └── skills/<skill-name>/SKILL.md
└── operation/
    └── (same structure)
```

## Trust

These plugins register the datons MCP server. Review each plugin's `.mcp.json` and `README.md` before installing. Skills always route through the MCP — responses are live, timestamped, and traceable to REE/ESIOS as the official source.

## License

[MIT](./LICENSE).
