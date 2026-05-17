# Contributing to skills-energy-spain

Guide for adding plugins or skills.

## Repository conventions

- One plugin per **vertical** (markets / operation / grid / billing / gas / …), not per data source.
- Plugin names are lowercase, short, descriptive (`markets`, `operation`, not `mibel-prices` or `system-operation`).
- Full slash command becomes `/<plugin>:<skill>` (e.g. `/operation:curtailment-por-causa`).
- Spanish for user-facing strings (skill descriptions, error messages, trigger phrases). English for code-internal docs.

## Add a new skill

```
<plugin>/skills/<skill-name>/
└── SKILL.md            (required)
```

Minimum `SKILL.md` frontmatter:

```markdown
---
name: <skill-name>
description: "Verb-first one-sentence summary in Spanish. Include 3-5 concrete Spanish + English trigger phrases. End with 'Use when ...'."
argument-hint: "<positional-args>"
---
```

Rules:

- `description` ≤ 1024 chars; third person; verb-first; **must** contain real trigger phrases (Claude uses these for skill discovery).
- Include both Spanish AND English triggers — many users mix languages.
- `argument-hint` is a single short string shown in the autocomplete UI.
- Body of `SKILL.md` documents:
  1. When the skill applies and when not.
  2. The MCP tool(s) it calls and how it maps arguments.
  3. Error / empty-result handling.
  4. 2-3 example invocations with expected output shape.
  5. Caveats (data quirks, tier restrictions, edge cases).

## Add a new plugin

Top-level: `<plugin>/.claude-plugin/plugin.json` + `<plugin>/README.md` + `<plugin>/skills/*/SKILL.md`.

Register in `.claude-plugin/marketplace.json`:

```json
{
  "name": "<plugin>",
  "source": "./<plugin>",
  "description": "...",
  "category": "energy",
  "tags": ["energy", "...", "..."]
}
```

## Validating a skill end-to-end

Before merging, run the skill at least once against the live MCP and add a one-line note to the relevant `<!-- TODO validate live -->` markers in the SKILL body documenting the exact query / response shape. Skills that haven't been validated end up with consumers running broken examples.

## Versioning

Each plugin has its own `version` in `plugin.json`. Bump on every release that changes user-visible behavior. The marketplace itself is unversioned (rolling).
