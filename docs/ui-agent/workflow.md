# Workflow

Use this flow for new screens, redesigns, and delegated UI tasks.

## 1) Define

- One-line screen goal
- One primary CTA
- Measurable success criteria

Definition template:

- Goal: "Enable [user] to [action] in [time/effort constraint]."
- Primary CTA: one action that represents completion.
- Success metrics: completion rate, error rate, time-to-complete.

## 2) Structure

- Classify content: required / optional / support
- Map happy path and failure path
- Keep initial scope minimal

Structure checks:

- Required content appears before optional content.
- Error and empty paths are defined early.
- No screen contains multiple competing primary outcomes.

## 3) Compose with tokens

- Use `../../DESIGN.md` as source of truth
- Apply spacing, type, and color tokens consistently
- Avoid ad-hoc values

Composition order:

1. Frame and safe area constraints
2. Spacing rhythm and grouping
3. Typography hierarchy
4. Component states and interaction affordances
5. Color semantics and emphasis distribution

## 4) Validate

- Check platform behavior (iOS / Android / Web)
- Check accessibility and interaction states
- Check rationale against primary-source theory

Validation pass:

- iOS: safe area, Dynamic Type resilience, hit targets
- Android: touch target comfort, scalable text, component conventions
- Web: keyboard navigation, focus visibility, contrast, responsive reflow

Theory pass:

- Fitts for target sizing/placement
- Hick-Hyman for choice reduction
- Gestalt for grouping/hierarchy
- WCAG for accessibility constraints

## 5) Deliver

- Output implementation-ready specs
- Include component states and variants
- Include open risks and next steps

Delivery artifact:

1. Goal and scope
2. IA and flow
3. Token-based layout spec
4. Component list (with variants/states)
5. Platform deltas
6. Accessibility notes
7. Rationale references
8. Risks and follow-up actions
