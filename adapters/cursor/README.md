# Cursor adapter

This repository stays tool-agnostic. Cursor support is an optional adapter.

## Install in a product repo

### Option A — Git submodule (recommended)

```bash
git submodule add https://github.com/AKMaaa/ui-design-agents.git vendor/ui-design-agents
mkdir -p .cursor/skills/ui-design-agent
```

Copy `.cursor/skills/ui-design-agent/SKILL.md` from this repo into the product repo, then rewrite relative links so they point at `vendor/ui-design-agents/` (see WeekendCanvas for a working example).

### Option B — Open this repo in Cursor

Clone this repository and open it as a Cursor workspace. The skill under `.cursor/skills/ui-design-agent/` is picked up automatically.

## Contract

- Knowledge source of truth: `AGENTS.md`, `DESIGN.md`, `docs/ui-agent/*`
- Adapter responsibility: routing + progressive disclosure only
- Do not fork numeric tokens inside adapter files
