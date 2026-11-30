---
name: ui-design-agent
description: >-
  Applies the tool-agnostic UI design agent workflow (token-first layout,
  8pt grid, mobile type, 60:30:10 color, accessible targets, HIG/Material/WCAG)
  when designing, reviewing, or implementing screens. Use whenever the user
  mentions UI, UX, screen design, layout, spacing, color, buttons, tap targets,
  design review, DESIGN.md, AGENTS.md, Figma, 画面, レイアウト, 余白, 配色,
  デザインレビュー, or wants implementation-ready UI specs.
---

# UI Design Agent (Cursor adapter)

Thin Cursor adapter for the tool-agnostic core in this repository.
Do not invent values outside `DESIGN.md`. Prefer progressive disclosure: read only what the task needs.

## Required reading (always)

1. [AGENTS.md](../../../AGENTS.md) — execution contract
2. [DESIGN.md](../../../DESIGN.md) — only numeric token source

## Task routing (read one extra file)

| Request | Read |
|---|---|
| New screen / redesign / 0→1 | [workflow.md](../../../docs/ui-agent/workflow.md) |
| Token / spacing / type / color check | [tokens.md](../../../docs/ui-agent/tokens.md) |
| Platform conflict (iOS / Android / Web) | [guidelines.md](../../../docs/ui-agent/guidelines.md) |
| Theory rationale | [foundations.md](../../../docs/ui-agent/foundations.md) |
| Pre-delivery QA | [review-checklist.md](../../../docs/ui-agent/review-checklist.md) |
| Pattern selection | [ui-pattern-catalog.md](../../../docs/ui-agent/ui-pattern-catalog.md) |
| Multilingual / JA copy | [language-support.md](../../../docs/ui-agent/language-support.md) |
| Autonomous loop / incomplete reqs | [skill-operations.md](../../../docs/ui-agent/skill-operations.md) |

Core index: [docs/ui-agent/README.md](../../../docs/ui-agent/README.md)

## Hard rules

- Spacing: 8pt grid (`space-*`); 4pt only for micro-gaps
- Mobile body: default 16; never below 15 for body
- Tap targets: minimum 44; prefer 48
- One primary CTA per screen context
- Danger color is never confirmation
- Cite token names next to values in specs and code suggestions

## Delivery format

1. Goal statement
2. IA structure
3. Layout spec with tokens
4. Component states and variants
5. iOS / Android / Web deltas (as relevant)
6. Accessibility notes
7. Rationale references
8. Risks and next steps

## Review severity

- Critical: blocks use, errors, or accessibility
- Structural: harms comprehension or task flow
- Polish: consistency / refinement

## Language

Default English for specs. User-facing copy may be localized (`ja` / bilingual). Keep token names and technical identifiers in English.
