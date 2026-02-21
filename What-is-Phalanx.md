# What Is Phalanx: Duel?

Phalanx: Duel is a two-player tactical combat card game that uses a standard 52-card
deck and deterministic rules. The digital implementation is a multiplayer web
game with a server-authoritative engine.

Canonical sources:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/ARCHITECTURE.md)
Audience: curious visitors, players, sponsors
Last verified: 2026-02-19

## The Core Loop

1. Each player deploys cards to a 2x4 battlefield.
2. Players alternate attacks in combat.
3. Overflow damage moves through front row, back row, then life points.
4. Reinforcement and draw mechanics keep pressure and recovery in play.
5. The game ends by life-point depletion, full card depletion, or forfeit.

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
- Deep dive into rules: [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- Deep dive into architecture: [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/ARCHITECTURE.md)
