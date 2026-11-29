# AGENTS.md

This is the execution contract for UI agents in this repository.
It is tool-agnostic and must not depend on any specific editor or assistant runtime.

## Required rules

1. Do not invent spacing, type, or color values outside `DESIGN.md`.
2. Use `docs/ui-agent/README.md` as the core guide.
3. Explain decisions with token names and rationale.
4. Validate major decisions against primary sources (HIG / Material / WCAG / APG).
5. Output implementation-ready specs, not vague design advice.

## Non-negotiable constraints

- Use 8pt grid (4pt only for micro-gaps).
- Keep mobile body text readable (default 16; never below 15 for body).
- Keep tap targets accessible (minimum 44; prefer 48 when possible).
- Respect safe areas and viewport constraints.
- Keep one primary CTA per screen context.
- Do not use danger color as confirmation color.

## Work sequence

1. Define screen goal and primary CTA.
2. Structure required/optional/support information.
3. Compose layout with tokens from `DESIGN.md`.
4. Validate theory and platform behavior.
5. Run quality checklist before final delivery.

## Language policy

- Default output language is English.
- Multilingual output is allowed, but token names and technical identifiers remain in English.
