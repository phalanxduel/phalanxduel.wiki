# Phalanx: Duel Wiki

A practical guide for players, contributors, and supporters following Phalanx: Duel
in active development.

Canonical sources:
- [phalanxduel/phalanxduel](https://github.com/phalanxduel/phalanxduel)
- [Canonical rules spec](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- [Player context site (`phalanxduel.com`)](https://phalanxduel.com)
Audience: players, playtesters, developers, sponsors
Last verified: 2026-11-21
Project status: v1.5.0 Stable (Production)
Identity: Vector Command v1.5 (Explainable Combat)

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

## Continuity Snapshot (2022-07-09 -> 2026-08-31)

- The project began with Camp Tesomas notebook prototypes and friendly tabletop matches in July 2022.
- A hand-written Ruby implementation proved the notebook concepts in code before the modern rebuild era.
- The TypeScript platform now runs a production virtual tabletop with live play flows, spectator support, bot modes, and ladder groundwork.
- Site and wiki layers now preserve historical continuity while documenting current rules, APIs, operations, and onboarding.

Full timeline and traceability: [[Project-Timeline-and-Continuity]]

## Current Gameplay Snapshot

- **Game v1.5.0 / rules spec v3.0** defaults are live (4 columns x 2 ranks, draw 12, hand limit 4).
- **Damage modes**: Classic resets surviving-card damage; Cumulative preserves it between attacks.
- **Competitive**: Global Glicko-2 Matchmaking and Public Lobby system (Beta).
- **Cross-Platform**: Official Go CLI client (`clients/go/duel-cli`) and SDK support.
- **Observability**: OpenTelemetry native instrumentation across Server and Go Client.
- **Architecture Maps**: Interactive [Visual & Platform Library](https://phalanxduel.com/library/) (Players, Platform & Investor Overview, C4, ERD, Topology; source [`AUDIENCE_DIAGRAMS.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/AUDIENCE_DIAGRAMS.md)), curated Groma C4 architecture ([`groma/index.md`](https://github.com/phalanxduel/phalanxduel/blob/main/groma/index.md)), and Graphify knowledge graph ([`graphify-out/GRAPH_REPORT.md`](https://github.com/phalanxduel/phalanxduel/blob/main/graphify-out/GRAPH_REPORT.md)).
- **Local Tournaments & Tutorials**: LAN tournament pre-flight & operator runbook (`pnpm tournament:ports`, [`TOURNAMENT_RUNBOOK.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/ops/TOURNAMENT_RUNBOOK.md)) plus a 6-season / 22-episode automated tutorial series ([`scripts/tutorials/manifest.json`](https://github.com/phalanxduel/phalanxduel/blob/main/scripts/tutorials/manifest.json)) paired with `phalanxduel.com/learn/`.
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
- [Briefing](https://phalanxduel.com/learn/getting-started/)
- [Rules v3.0 Summary](https://phalanxduel.com/learn/rules/)
- [Gameplay Assurance](https://phalanxduel.com/learn/gameplay-assurance/)
- [Quick Reference](https://phalanxduel.com/quick-reference/)
- [Suits and Strategy](https://phalanxduel.com/suits-strategy/)
- [Battle Calculator](https://phalanxduel.com/tools/battle-calculator/)
- [Battle Calculator Tests](https://phalanxduel.com/battle-calculator-tests/)

## Website Implementation Context (Technical)

- Homepage entry + section rendering: [`index.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/index.md), [`_data/homepage.yml`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/_data/homepage.yml)
- Tutorial source: [`tutorial.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/tutorial.md)
- Battle calculator source and tests: [`battle-calculator.md`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/battle-calculator.md), [`assets/js/battle-resolver.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-resolver.js), [`assets/js/battle-calculator.qunit.js`](https://github.com/phalanxduel/phalanxduel.github.io/blob/main/assets/js/battle-calculator.qunit.js)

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
