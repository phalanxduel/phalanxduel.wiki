# Gameplay Assurance and Combat Mathematics

How Phalanx Duel v1.4.0 makes deterministic outcomes explainable and independently checkable.

Canonical sources:

- [Gameplay Assurance Charter](https://github.com/phalanxduel/phalanxduel/blob/main/docs/reference/gameplay-assurance.md)
- [Combat Reference Proof Boundary](https://github.com/phalanxduel/phalanxduel/blob/main/docs/quality/combat-reference-proof.md)
- [Canonical rules](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- [Rule evidence registry](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rule-evidence.json)

Audience: players, contributors, integrators, evaluators
Last verified: 2026-11-26

## Correctness Model

Correctness is a relationship between a versioned claim, the authoritative rule, the implementation, and inspectable evidence. Determinism is necessary but not sufficient: identical wrong logic would still be deterministic.

The evidence vocabulary distinguishes examples, generated properties, exhaustive finite checks, formal arguments, statistical experiments, and production observations. Claims are described at the level actually established.

## Authoritative Damage Witness

Competitive v3.0 combat records a schema-versioned arithmetic witness. It contains ordered integer operators, named operands and origins, results, visibility labels, and stable `PD-RULE-*` identifiers. The engine verifies the witness before committing the transaction.

For ordinary contact with incoming damage `d` and target HP `h`:

- `absorbed = min(d, h)`
- `remainingHp = max(0, h - d)`
- `carryover = max(0, d - h)`

At Card -> Card, an eligible Diamond subtracts before an eligible Club doubles. At Card -> Player, the final destroyed Heart subtracts before an attacking Spade doubles. Classic Ace and Face rules create explicit eligibility branches.

The same witness drives previews, live events, narration, replay, and the post-match **Proof of Damage**. Clients display authoritative evidence instead of reinterpreting the rule.

## Declared Proof Boundary

The independent combat verifier checks 2,355,388 declared finite cases and pins a SHA-256 result digest. Its domain covers all 52 cards, legal target HP values, supported version/mode dispatches, boundary inputs, player LP inputs, physical two-rank chain topologies, and an orchestration basis for suit and eligibility interactions.

This is bounded model checking plus a composition argument. It does not prove balance, optimal strategy, network availability, generalized custom geometries, or future Joker rules.

## Knowledge Safety and Replay

- Players and competitive bots receive observer-relative projections rather than raw game state.
- Negative noninterference tests perturb hidden hands, deck order, seeds, hashes, and liveness witnesses and require equivalent visible outputs.
- Live spectators consume delayed deterministic replay frames; completed replay unlock is terminal-only.
- Event fingerprints commit to the complete payload, including calculation provenance.

## Verification Entry Points

```bash
rtk pnpm rules:check
rtk pnpm qa:replay:verify
rtk pnpm qa:playthrough:verify
```

See also: [[Rules-Test-Matrix]], [[Technical-Tutorial]], [[Production-Release-Updates]].
