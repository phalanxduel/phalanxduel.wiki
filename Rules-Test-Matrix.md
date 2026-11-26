# Rules Test Matrix

Rule mapping discipline and review expectations.

Canonical sources:
- [Canonical rules](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- [State machine](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/state-machine.ts)
- [Rules/FSM consistency check](https://github.com/phalanxduel/phalanxduel/blob/main/scripts/ci/verify-doc-fsm-consistency.ts)
- [Engine tests](https://github.com/phalanxduel/phalanxduel/tree/main/engine/tests)
- [Site battle resolver](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-resolver.js)
- [Site calculator QUnit suite](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-calculator.qunit.js)
Audience: developers and reviewers
Last verified: 2026-11-26

## Required Rule Change Procedure

1. Add or update the stable rule ID in `docs/gameplay/rules.md` and `docs/gameplay/rule-evidence.json`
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

## Website Battle Calculator Parity Gate

If the changed rule affects combat or suit/boundary semantics:

1. Update game authority first (`docs/gameplay/rules.md`, `engine/src/*`, `engine/tests/*`)
2. Update site calculator behavior (`assets/js/battle-resolver.js`)
3. Update site calculator assertions (`assets/js/battle-calculator.qunit.js`)
4. Run site pipeline and QUnit checks:

```bash
cd ../site
./bin/pipeline test
./bin/qunit_playwright.sh
```

If game and site disagree, game rules/engine are authoritative and site must be corrected.
