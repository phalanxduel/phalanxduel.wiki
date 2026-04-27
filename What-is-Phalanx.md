# What Is Phalanx: Duel?

Phalanx: Duel is a two-player deterministic tactical combat game that uses a standard 52-card deck. It combines the familiar vocabulary of playing cards with a deep, server-authoritative engine designed for competitive cross-platform play.

Canonical sources:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- [Rules v1.0 summary (site)](https://phalanxduel.com/learn/rules/)

Audience: curious visitors, players, sponsors
Last verified: 2026-04-27

## 🛡️ The Phalanx v1.0 Philosophy

We stripped away the RNG of traditional card games. In Phalanx, identical inputs produce identical outcomes. Every combat result is hashable, verifiable, and mathematically inevitable. Your victory is a result of tactical positioning and deployment, not a lucky draw.

## ⚔️ Key Features (v1.0)

- **Deterministic Core**: 0% RNG. Every match is reproducible and verifiable.
- **Cross-Platform Play**: Battle via Web, Go CLI, or experimental Mobile clients.
- **Competitive Ladder**: Global Glicko-2 ratings and public lobbies.
- **Cascade Damage**: A unique tactical flow where damage breaches ranks and collapses formations.
- **Integrated Tutorials**: High-fidelity video briefings (WebM) built directly into the game client.
- **Observability**: Production-grade telemetry (OTel/LGTM) for every tactical engagement.

## 🃏 The Core Loop

1. **Deployment**: Players fill their 4x2 grid, establishing their defensive phalanx and offensive reach.
2. **Phase Combat**: Every turn follows a strict sequence: StartTurn → Attack → Resolution → Cleanup → Reinforcement → Draw → EndTurn.
3. **The Cascade**: Attacks flow front → back. Suits modify kinetic energy (e.g., Diamonds provide armor; Clubs add blunt impact).
4. **Win Paths**: Matches end by life-point depletion, total deck exhaustion, forfeit, or pass-limit.

## 🛠️ Who It Is For

- **Tacticians**: Players who crave pure strategic depth without the frustration of bad luck.
- **Developers**: Engineers who appreciate deterministic systems, actor-based architecture, and open SDKs.
- **Competitive Souls**: Players looking for a fair, ratings-based ladder to prove their tactical superiority.

## 🚀 Where To Go Next

- Try it: [[Play-Now]]
- Understand current maturity: [[Project-Status]]
- Visual maps first: [[Diagram-Index]]
- Deep dive into rules: [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- Player context pages: [Briefing](https://phalanxduel.com/learn/getting-started/), [Quick Reference](https://phalanxduel.com/quick-reference/)
