# Rules Test Matrix

Rule mapping discipline and review expectations.

Canonical sources:
- [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- [State machine](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/state-machine.ts)
- [Rules/FSM consistency check](https://github.com/phalanxduel/phalanxduel/blob/main/scripts/ci/verify-doc-fsm-consistency.ts)
- [Engine tests](https://github.com/phalanxduel/phalanxduel/tree/main/engine/tests)
Audience: developers and reviewers
Last verified: 2026-03-08

## Required Rule Change Procedure

1. Add or update rule ID in `docs/RULES.md`
2. If turn/phase semantics changed, update `docs/system/ARCHITECTURE.md` and `engine/src/state-machine.ts`
3. Add or adjust engine tests for the changed behavior
4. Run:

```bash
pnpm rules:check
pnpm test:engine
```

## Rule ID Convention

- Format: `PHX-<CATEGORY>-NNN`
- Keep IDs stable after publication
- Prefer new IDs when semantics change significantly

## Review Gate

A PR changing rule behavior should be blocked unless:

- Rule text is updated
- Rules/FSM consistency check passes
- Tests demonstrate the behavior change
