# UI Agent Core (Tool-Agnostic)

This directory is the canonical, tool-agnostic knowledge base for UI design agents.
It is not tied to Cursor and can be used from any assistant framework.

## Scope

- iOS, Android, and Web UI design and review
- Token-first layout and component specs
- Primary-source theory and accessibility standards
- Granular UI pattern selection
- English-first, multilingual-ready output

## Documents

- `workflow.md`: end-to-end execution flow
- `tokens.md`: spacing/type/color/interaction tokens
- `guidelines.md`: platform standards and precedence rules
- `foundations.md`: primary-source UX/UI theory
- `review-checklist.md`: quality gate before delivery
- `skill-operations.md`: autonomous agent operating model
- `ui-pattern-catalog.md`: granular pattern dictionary
- `language-support.md`: multilingual output policy

## Expected Output Quality

When an agent uses this core correctly, output should be:

- implementation-ready (not conceptual-only)
- token-referenced (no magic numbers)
- platform-explicit (iOS / Android / Web deltas included)
- accessibility-aware (state, target size, contrast, focus)
- rationale-backed (theory + standard references)

## Delegated UI Tasks This Supports

- "Design this screen from scratch"
- "Redesign this feature for better conversion"
- "Make this flow accessible and platform-consistent"
- "Convert UI ideas into component specs"
- "Review and fix layout hierarchy problems"

## Recommended Reading Order

1. `../../AGENTS.md`
2. `../../DESIGN.md`
3. `workflow.md`
4. `tokens.md`
5. `guidelines.md`
6. `foundations.md`
7. `review-checklist.md`
8. `skill-operations.md`
9. `ui-pattern-catalog.md`
10. `language-support.md`

## Minimal Delivery Format

1. Goal statement
2. Information architecture
3. Token-based layout specification
4. Component states and variants
5. iOS / Android / Web behavior deltas
6. Accessibility checks
7. Theory-based rationale
8. Risks and next implementation steps
