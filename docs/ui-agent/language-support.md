# Language Support

Default language is English.
Multilingual output is supported for user-facing content.

## Rules

- Keep token names and technical identifiers in English
- Localize UI copy and explanatory text as needed
- Keep IA terminology consistent across languages
- Reserve extra space for CJK and long-language expansion
- Ensure CTA verbs are consistent within each language
- Do not translate platform-specific technical terms when ambiguity risk is high

## Modes

- `en`: default, full implementation spec
- `ja`: Japanese output with English technical identifiers
- `bilingual`: English first, localized line second

## Localization QA

- Terminology consistency across screens
- No truncation for long strings
- Error messages include cause and recovery
- RTL readiness documented when target includes RTL languages
