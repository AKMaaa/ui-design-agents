# Guidelines

When values or patterns conflict, use this precedence:

1. Product design system
2. Platform standards (Apple HIG / Material 3)
3. Web standards (WCAG 2.2 / WAI-ARIA APG)
4. Repository defaults in `../../DESIGN.md`

## Platform checks

- iOS: safe area, dynamic type, target size
- Android: 48dp-friendly touch targets, scalable text
- Web: keyboard access, visible focus, contrast, reflow

## Standards references

- Apple Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines/
- Material Design 3: https://m3.material.io/
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- WAI-ARIA APG: https://www.w3.org/WAI/ARIA/apg/

## Conflict resolution rule

If a product rule conflicts with platform guidance:

1. preserve accessibility and safety first
2. preserve platform-native interaction expectations second
3. preserve brand expression third
