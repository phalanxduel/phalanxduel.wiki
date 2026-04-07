# What Is Phalanx: Duel?

Phalanx: Duel is a two-player tactical combat card game that uses a standard 52-card
deck and deterministic rules. The digital implementation is a multiplayer web
game with a server-authoritative engine.

Canonical sources:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- [Rules v1.0 summary (site)](https://phalanxduel.com/learn/rules/)
- [Briefing (site)](https://phalanxduel.com/learn/getting-started/)
Audience: curious visitors, players, sponsors
Last verified: 2026-03-09

## Classic Duel Defaults (Current)

- Battlefield: 4 columns x 2 ranks per player (front rank = 0)
- Initial draw: 12 cards per player
- Hand limit: 4 cards
- Initiative: P2 deploys first, P1 attacks first
- Pass limits: 3 consecutive or 5 total passes triggers pass-limit forfeit

## The Core Loop

1. Each player deploys until their full 8-slot board is filled and 4 cards remain in hand.
2. Every turn runs the same 7 phases: StartTurn, AttackPhase, AttackResolution, CleanupPhase, ReinforcementPhase, DrawPhase, EndTurn.
3. Attacks originate from rank 0 and currently target the directly opposing enemy column.
4. Damage resolves front -> back -> player life with suit boundary rules applied in deterministic order.
5. Cleanup collapses columns; reinforcement and draw restore pressure and options.
6. Matches end by life-point depletion, total card depletion, forfeit, or pass-limit.

## What Makes It Distinct

- Standard deck vocabulary (familiar cards, meaningful suit interactions)
- Deterministic rules engine (replayable and testable)
- Transparent contracts (rules IDs, schema validation, protocol docs)
- Operational emphasis on observability and verification

## Who It Is For

- Players who like tactical head-to-head combat systems
- Playtesters interested in balance and UX feedback
- Developers who care about deterministic game systems and protocol design
- Supporters who want to back a systems-first indie game effort

## Where To Go Next

- Try it: [[Play-Now]]
- Understand current maturity: [[Project-Status]]
- Visual maps first: [[Diagram-Index]]
- Deep dive into rules: [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- Deep dive into architecture: [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- Player context pages: [Briefing](https://phalanxduel.com/learn/getting-started/), [Quick Reference](https://phalanxduel.com/quick-reference/), [Suits and Strategy](https://phalanxduel.com/suits-strategy/)
