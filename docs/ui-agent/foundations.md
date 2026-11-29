# Foundations (Primary Sources)

Use primary-source theory as rationale for layout and interaction decisions.

## Core laws and heuristics

- Fitts's Law: larger/closer targets improve speed and accuracy
- Hick-Hyman Law: more choices increase decision time
- Miller's Law: limit working-memory load
- Gestalt principles: proximity/similarity drive grouping
- Nielsen heuristics: recognition, feedback, consistency

## Extended visual and interaction principles

- Von Restorff effect: isolate only truly primary elements
- Serial position effect: order critical items with intent
- Aesthetic-usability effect: visual polish improves perceived usability
- Steering law: narrow paths increase interaction errors
- Progressive disclosure: reveal complexity gradually
- Error prevention over error recovery: reduce invalid input upfront

## Accessibility base

- WCAG POUR principles
- Target size and spacing requirements
- Focus visibility and keyboard navigation

Accessibility emphasis:

- Perceivable: contrast, text clarity, state visibility
- Operable: keyboard and touch viability
- Understandable: predictable behavior and clear copy
- Robust: semantic structure compatible with assistive tech

## Platform mapping

- iOS: safe areas, Dynamic Type, HIG interaction behavior
- Android: Material interaction patterns, 48dp-friendly touch expectations
- Web: WCAG + APG semantics, focus management, responsive behavior

## Delivery rule

For major decisions, cite:

1. token used
2. theory/guideline applied
3. expected usability impact

Example:

- Token: `tap-min` >= 44
- Rationale: Fitts's Law + HIG touch guidance
- Impact: lower accidental taps and improved completion confidence
