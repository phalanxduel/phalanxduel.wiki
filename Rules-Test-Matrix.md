# Rules Test Matrix

Rule mapping discipline and review expectations.

Canonical sources:
- [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [TESTPLAN.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/TESTPLAN.md)
Audience: developers and reviewers
Last verified: 2026-02-19

## Required Rule Change Procedure

1. Add or update rule ID in `docs/RULES.md`
2. Add or update mapping in `docs/TESTPLAN.md`
3. Add or adjust tests referencing the rule ID
4. Run:

```bash
pnpm rules:check
pnpm test
```

## Rule ID Convention

- Format: `PHX-<CATEGORY>-NNN`
- Keep IDs stable after publication
- Prefer new IDs when semantics change significantly

## Review Gate

A PR changing rule behavior should be blocked unless:

- Rule text is updated
- Mapping is updated
- Tests demonstrate the behavior change
