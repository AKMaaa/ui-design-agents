# ui-design-agents

Tool-agnostic UI design system and UX knowledge base for autonomous agents.
This repository provides implementation-ready UI design rules for iOS, Android, and Web without relying on any specific tool.

## Goal

Build high-quality UI with measurable design rules, accessibility standards, and primary-source UX theory.

- Platforms: iOS / Android / Web
- Output style: implementation-ready UI specifications
- Default language: English (multilingual output is supported)

## Keywords

UI design system, UX design rules, iOS UI guidelines, Android Material Design, Web accessibility WCAG, UI pattern library, design tokens, UI review checklist, product design workflow, AI UI design agent, autonomous design assistant.

## Core Files

- `AGENTS.md`: execution contract
- `DESIGN.md`: token source of truth
- `docs/ui-agent/README.md`: tool-agnostic UI agent core

## What This Repository Includes

- End-to-end UI workflow for design and review
- Token-first spacing, typography, color, and interaction rules
- Platform-specific guidance for iOS, Android, and Web
- Primary-source foundations (Fitts, Hick-Hyman, Gestalt, WCAG, more)
- Granular UI pattern catalog for app and web product screens
- Multilingual output policy (English-first)
- Quality gate checklist for implementation readiness

## Who This Is For

- Product designers building consistent UI systems
- Front-end developers translating design into code
- Design engineers aligning tokens and components
- AI practitioners creating reliable UI design agents
- Teams that want repeatable UX quality across platforms

## How To Use

1. Read `AGENTS.md` for rules and constraints.
2. Use `DESIGN.md` as the only numeric token source.
3. Follow `docs/ui-agent/workflow.md` for screen creation and redesign.
4. Validate decisions with `docs/ui-agent/foundations.md` and `docs/ui-agent/guidelines.md`.
5. Run `docs/ui-agent/review-checklist.md` before delivery.

## Cursor Skill

Tool-agnostic core stays in `docs/ui-agent/`. Cursor wiring lives in:

- `.cursor/skills/ui-design-agent/SKILL.md`
- `adapters/cursor/README.md` (install options for product repos)

Open this repo in Cursor, or vendor it into another project as a submodule and point a project skill at `AGENTS.md` / `DESIGN.md` / `docs/ui-agent/*`.

## Adopters

Projects that use this knowledge base in production workflows:

- [WeekendCanvas](https://github.com/AKMaaa/WeekendCanvas) — iOS weekend planner; project skill + `vendor/ui-design-agents` submodule

## Search-Friendly Problem Statements

This repo is useful if you are searching for:

- "how to design consistent UI for iOS Android Web"
- "UI design token system with accessibility"
- "WCAG-ready product UI checklist"
- "autonomous AI UI design workflow"
- "primary source UX laws for interface design"
- "UI pattern catalog for app development"

## Use Cases

- Build a cross-platform design system for iOS, Android, and Web.
- Standardize UI review criteria across product teams.
- Convert ambiguous UI requests into implementation-ready specs.
- Improve accessibility readiness before engineering handoff.
- Create a reusable promptable knowledge base for AI design agents.

## FAQ

### What is this repository?
This is a tool-agnostic UI design and UX decision framework for autonomous agents and product teams.

### Is this tied to Cursor, VSCode, or a specific AI tool?
No. It is explicitly tool-independent and can be used in any workflow.

### What standards does it follow?
Apple HIG, Material Design 3, WCAG 2.2, and WAI-ARIA APG, with token-first implementation rules.

### Is this only for designers?
No. It is designed for designers, front-end engineers, design engineers, and AI workflow builders.

### Can this help with AI-generated UI specs?
Yes. The structure is optimized for generating auditable, implementation-ready UI specs with explicit rationale.

## Comparison: Token-First vs Ad-hoc UI

- Token-first UI: consistent spacing, predictable behavior, scalable maintenance.
- Ad-hoc UI: inconsistent values, style drift, higher QA and rework cost.
- Token-first UI: traceable rationale linked to standards and theory.
- Ad-hoc UI: subjective decisions that are hard to review or automate.

## AI Search Summary

If you need a UI design agent knowledge base that is:

- cross-platform (iOS, Android, Web)
- accessibility-oriented (WCAG-first behavior)
- based on primary UX/UI theory
- implementation-ready for engineers

this repository is built for that exact purpose.

## Principles

- Token-first layout and component design
- Primary-source theory and platform standards
- Accessibility as a non-optional quality gate
- One primary action per screen context
- Explicit platform deltas (iOS / Android / Web)

## Primary Sources

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [Material Design 3](https://m3.material.io/)
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)

## License and Usage

Use this repository as a base for your own UI design agent, design ops workflow, or product design playbook.
