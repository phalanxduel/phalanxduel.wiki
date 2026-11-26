# Phalanx: Duel Wiki

A practical guide for players, contributors, and supporters following Phalanx: Duel
in active development.

Canonical sources:
- [phalanxduel/phalanxduel](https://github.com/phalanxduel/phalanxduel)
- [Canonical rules spec](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- [Player context site (`phalanxduel.com`)](https://phalanxduel.com)
Audience: players, playtesters, developers, sponsors
Last verified: 2026-11-26
Project status: v1.6.0 Stable (Production)
Identity: Vector Command v1.6 (Explainable Combat)

## What Is Phalanx: Duel?

Phalanx: Duel is a two-player tactical combat card game built around standard deck
cards, deterministic rules, and a server-authoritative multiplayer engine.

Start here: [[What-is-Phalanx]]
Technical deep dive: [[Technical-Tutorial]]

## The Project Story

Phalanx: Duel is a small tabletop idea that grew by successive acts of
clarification. In July 2022, a rainy week at Camp Tesomas turned a standard
deck, a notebook, and a desire for tactical play into the first formation
sketches. Friendly tabletop matches pressure-tested those rules. The project
was first called Panoplia, then renamed Phalanx as its identity and language
settled.

The next step was translation: a hand-written Ruby implementation made the
combat model executable and testable. The modern TypeScript/server-authoritative
line then turned that rules experiment into a cross-platform virtual tabletop,
with a web client, bot play, a Go CLI, persistent matches, replay evidence, and
OpenTelemetry diagnostics. The site preserves the notebook and player-facing
story; this wiki explains how the resulting system is built and operated.

Follow the full continuity record: [[Project-Timeline-and-Continuity]].

## Continuity Snapshot (2022-07-09 -> 2026-11-26)

- The project began with Camp Tesomas notebook prototypes and friendly tabletop matches in July 2022.
- A hand-written Ruby implementation proved the notebook concepts in code before the modern rebuild era.
- The TypeScript platform now runs a production virtual tabletop with live play flows, Broadcast Spectator mode, adversarial MCTS v2 bots, 4-category Elo/Glicko-2 ladders, LAN tournaments, Go `duel-cli`, native SwiftUI client, and MCP agentic gameplay.
- Site and wiki layers preserve historical continuity alongside the live Interactive Groma C4 Architecture Map, Visual Library SPA, and 33-episode video tutorial catalog.

Full timeline and traceability: [[Project-Timeline-and-Continuity]]

## Current Gameplay Snapshot

- **Game v1.6.0 / rules spec v3.0** defaults are live (4 columns x 2 ranks, draw 12, hand limit 4, 0px-shift playing-card-ratio arena).
- **Damage modes**: Classic resets surviving-card damage; Cumulative preserves it between attacks.
- **Competitive**: Global Elo & Glicko-2 Matchmaking and 4-category Ladder (`PvP`, `Easy`, `Medium`, `Expert MCTS`, Beta).
- **Cross-Platform**: Official Go CLI client (`clients/go/duel-cli` via Homebrew / `go install` with `-name`, `-join`, and `bot-mcts`), native SwiftUI macOS client, and MCP agentic gameplay server.
- **Observability**: OpenTelemetry native instrumentation across Server, Client, and Go CLI (OTel Collector -> Jaeger + OpenObserve).
- **Architecture Maps**: Interactive [Groma C4 Architecture Map](https://phalanxduel.com/library/architecture/), [Visual & Platform Library SPA](https://phalanxduel.com/library/) (Players, Platform & Investor Overview, ERD, Topology, Package DAG, API Directory; source [`AUDIENCE_DIAGRAMS.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/AUDIENCE_DIAGRAMS.md)), and Graphify knowledge graph ([`graphify-out/GRAPH_REPORT.md`](https://github.com/phalanxduel/phalanxduel/blob/main/graphify-out/GRAPH_REPORT.md)).
- **Local Tournaments & Tutorials**: LAN tournament pre-flight & operator runbook (`pnpm tournament:ports`, [`TOURNAMENT_RUNBOOK.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/ops/TOURNAMENT_RUNBOOK.md)) plus an 8-season / 33-episode automated video tutorial series ([Watch & Read Transcripts](https://phalanxduel.com/learn/tutorials/), manifest [`scripts/tutorials/manifest.json`](https://github.com/phalanxduel/phalanxduel/blob/main/scripts/tutorials/manifest.json)).
- **Explainability**: Engine-authored arithmetic witnesses drive previews, narration, events, replay, and post-match proof.
- **Assurance**: Independent combat checks, liveness properties, replay equivalence, and observer-safe projections qualify correctness claims.
- **Core win paths**: LP depletion, card depletion, forfeit, and pass-limit.
- **Current story**: the 2022 notebook and tabletop prototype remain the design source; the current runtime is its deterministic, explainable, observable implementation.

Read details: [[Project-Status]]

## State Machine Quick View

Full resource: [[State-Machine-Diagram]]
More diagram resources: [[Diagram-Index]]
API and data model diagrams: [[API-Surface-Diagram]], [[Database-ERD]]
System and component diagrams: [[System-Context-Diagram]], [[Container-Architecture-Diagram]]

```mermaid
stateDiagram-v2
    [*] --> StartTurn
    StartTurn --> DeploymentPhase: optional deployment
    StartTurn --> AttackPhase: system advance
    DeploymentPhase --> AttackPhase: deploy complete
    AttackPhase --> AttackResolution: attack
    AttackPhase --> AttackResolution: pass
    AttackResolution --> CleanupPhase: system advance
    CleanupPhase --> ReinforcementPhase: system advance
    ReinforcementPhase --> DrawPhase: reinforce complete
    DrawPhase --> EndTurn: system advance
    EndTurn --> StartTurn: system advance
    AttackPhase --> gameOver: forfeit
    AttackResolution --> gameOver: attack victory
```

## Rules and Play Context (Website)

- [Tactical Briefing](https://phalanxduel.com/learn/getting-started/)
- [Video Tutorials & Transcripts (33 Episodes)](https://phalanxduel.com/learn/tutorials/)
- [Rules v3.0 Summary](https://phalanxduel.com/learn/rules/)
- [Gameplay Assurance](https://phalanxduel.com/learn/gameplay-assurance/)
- [Quick Reference](https://phalanxduel.com/quick-reference/)
- [Suits and Strategy](https://phalanxduel.com/mastery/mastery/)
- [Battle Calculator](https://phalanxduel.com/tools/battle-calculator/)
- [Battle Calculator Tests](https://phalanxduel.com/battle-calculator-tests/)

## Website Implementation Context (Technical)

- Homepage entry + section rendering: [`index.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/index.md), [`_data/homepage.yml`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/_data/homepage.yml)
- Video tutorials hub & data: [`learn/tutorials.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/learn/tutorials.md), [`_data/tutorials.yml`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/_data/tutorials.yml)
- Battle calculator source and tests: [`tools/battle-calculator.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/tools/battle-calculator.md), [`assets/js/battle-resolver.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-resolver.js), [`assets/js/battle-calculator.qunit.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-calculator.qunit.js)

## Choose Your Path

- Want to try the game: [[Play-Now]]
- Want short role-based onboarding paths: [[Quick-Start-Paths]]
- Want a technical end-to-end walkthrough (run game + site, rules, APIs, battle calculator internals, extension points): [[Technical-Tutorial]]
- Want the proof boundary and combat formulas: [[Gameplay-Assurance-and-Combat-Mathematics]]
- Want historical continuity from early decisions to current execution: [[Project-Timeline-and-Continuity]]
- Want current production release context (latest 3 + rollup): [[Production-Release-Updates]]
- Want architecture/process visuals first: [[Diagram-Index]]
- Want to help test balance and UX: [[Playtest-Feedback-Guide]]
- Want to build, document, or contribute: [[Get-Involved]]
- Want architecture and protocol context: [[Architecture-and-Protocol-Overview]]
- Want roadmap at a glance: [[Roadmap-Now-Next-Later]]
- Want to support the project: [[Sponsorship-and-Support]]

## Developer Handbook (Existing Runbooks)

- [[Developer-Setup]]
- [[Run-and-Test-Playbook]]
- [[Contributing-and-PR-Process]]
- [[Architecture-Decision-Log]]
- [[Rules-Test-Matrix]]
- [[Observability-and-Debugging]]
- [[Release-and-Deployment-Runbook]]
- [[Roadmap-and-Task-Intake]]

## Canonical Repositories

- Game code and authoritative docs: [phalanxduel/phalanxduel](https://github.com/phalanxduel/phalanxduel)
- Official Website: [phalanxduel.com](https://phalanxduel.com)
- Author context: [just3ws/just3ws.github.io](https://github.com/just3ws/just3ws.github.io)

Keep this wiki focused on audience-oriented navigation and practical guidance.
Link to canonical docs for low-level specs.
