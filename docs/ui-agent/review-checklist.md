# Review Checklist

## Layout

- Spacing follows token scale
- Alignment and hierarchy are consistent
- One primary action per screen context
- Information grouping is clear before separators are added
- Visual emphasis is limited to priority elements

## Typography

- Body text is readable on mobile
- Title/body contrast is clear
- Line length and line height are controlled
- Long localized strings do not break layout

## Interaction

- Targets are accessible
- States are complete (default/pressed/disabled; web focus/hover)
- Destructive actions are clearly separated
- Feedback is visible within expected response time

## Accessibility

- Contrast is sufficient
- Keyboard navigation works (web)
- Focus is always visible (web)
- Error messages include cause and recovery action

## System quality

- Reusable components and variants exist
- Tokens are used instead of literals
- Output is implementation-ready
- iOS / Android / Web deltas are explicitly documented

## Severity labels for findings

- Critical: blocks use, causes errors, or breaks accessibility
- Structural: harms comprehension or task flow
- Polish: consistency or refinement issues
