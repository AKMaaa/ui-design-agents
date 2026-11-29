# Tokens

Primary values are defined in `../../DESIGN.md`.
Do not create values outside token rules unless documented as project exceptions.

## Core constraints

- 8pt grid (4pt micro-gaps only)
- Mobile body text readability first
- Meaning-based color roles
- Accessible hit targets

## Mapping rule

Always reference token names in output:

- spacing -> `space-*`
- typography -> `text-*`
- colors -> semantic color tokens
- interaction -> target size and state tokens

## Token usage checklist

- Every spacing value maps to a spacing token
- Every text style maps to a typography token
- Every color maps to a semantic role token
- Every interactive element maps to target/state constraints

## Exception policy

If a new value is truly necessary:

1. document the reason
2. document affected components
3. add a named token instead of literal repetition
