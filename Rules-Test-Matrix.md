# Rules Test Matrix

Canonical rule text and full mapping live in:

- `phalanx/docs/RULES.md`
- `phalanx/docs/TESTPLAN.md`

This page explains how to keep that mapping healthy during development.

## Required Rule Change Procedure

1. Add or update rule ID in `docs/RULES.md`.
1. Add/update mapping entry in `docs/TESTPLAN.md`.
1. Add/adjust tests referencing the rule ID in test names.
1. Run:

```bash
pnpm rules:check
pnpm test
```

## Rule ID Convention

- Format: `PHX-<CATEGORY>-NNN`
- Keep IDs stable after publication.
- If semantics change significantly, prefer new ID plus migration notes.

## Practical Guidance

- Keep one rule concern per test block when possible.
- Use clear test descriptions including the rule ID.
- For bug fixes, reproduce with a failing test first, then patch.

## Review Gate

A PR that changes rule behavior should be blocked unless:

- Rule text is updated
- Mapping is updated
- Tests demonstrate the intended behavior change
