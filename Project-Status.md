# Project Status

Current maturity snapshot for Phalanx: Duel.

Canonical sources:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [Canonical rules](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- [CHANGELOG.md](https://github.com/phalanxduel/phalanxduel/blob/main/CHANGELOG.md)
- [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
- [Status page (site)](https://phalanxduel.com/status/)
Audience: players, contributors, sponsors
Last verified: 2026-11-26
Status: v1.6.0 Stable (Production)

## What Works Today

- End-to-end deterministic core loop is playable (deployment, attack, cleanup, reinforcement, draw)
- Competitive rules spec v3.0 is implemented in `@phalanxduel/engine` and documented in `docs/gameplay/rules.md`
- Live play modes are available: PvP, Broadcast Spectator watch flow, local LAN tournaments (including plain HTTP LAN play), and 8 bot tiers (`scout` through adversarial `champion` MCTS)
- Curated Groma C4 architecture maps (`phalanxduel.com/library/architecture/`) and Graphify knowledge graph (`graphify-out/`) are verified alongside 2,355,388 exhaustive combat reference proofs
- Automated tutorial production harness (`scripts/tutorials/`) produces 33 dark-mode episodes across 8 seasons (with `requiredRuleIds` telemetry gates) synced to `phalanxduel.com/learn/tutorials/` and `media-pipeline` staging
- CI guardrails for docs/FSM consistency and schema/rules checks are active
- Site now includes an official tutorial flow and an expanded battle calculator + unit-test surface for rule education and verification
- Combat explanations are engine-authored and carry arithmetic provenance through preview, narration, events, replay, and post-match proof
- Independent assurance covers the declared combat domain, match liveness, replay semantics, and observer-relative knowledge
- Deterministic MCTS and bot-battle benchmarking support stronger solo play and bounded balance experiments

## Recently Completed (v1.6.0, 2026-11-26)

- Adversarial MCTS v2 bot (perspective-flipping UCB1 + 40-ply rollouts; 66% win rate vs Heuristic, 90% Champion vs Soldier) and `sp-mcts` Global Ladder category.
- Arena polish: 0px-shift locked grid (`minmax(0, 1fr)`), portrait playing-card aspect ratio scaling across laptop/1080p/1440p/4K, inline `PASS`/`SKIP`, `AttackForecastBanner`, Broadcast Spectator mode, and `RewatchGameFrame` layout fixes.
- Plain HTTP LAN tournament play support (gating Helmet `upgradeInsecureRequests`/`hsts`/`COOP` to TLS production/staging) and Go `duel-cli` v1.6.0 (`-name`, `-join`, `bot-mcts`).
- Published the Interactive Groma C4 Architecture Map (`phalanxduel.com/library/architecture/`) and 33-episode / 8-season dark-mode video tutorial catalog (`phalanxduel.com/learn/tutorials/`) with `requiredRuleIds` telemetry gates.
- Aligned all five Phalanx Duel repositories (`game`, `site`, `game-swiftui`, `monitor`, `wiki`) to `v1.6.0`.

## Earlier Milestone (v1.5.0, 2026-09-07)

- Corrected combat semantics and versioned rules dispatch were aligned across engine, replay, API, and client projections.
- The combat witness and proof UI shipped across previews, narration, event details, and the game-over screen.
- Narration, phase, effect, and terminal choreography now use deterministic cue ownership with reduced-motion support.
- The high-impact combo banner moved to a non-interactive overlay and no longer shifts the battlefield.
- Production is the deployed environment; staging is retired. The current pipeline uses source-based Fly deployment after CI/build verification.

See full continuity detail: [[Project-Timeline-and-Continuity]]

## Known Limitations

- The browser remains the primary fully supported visual client; native wrappers are experimental.
- Exhaustive combat evidence is bounded to the declared competitive domain and does not prove balance or optimal strategy.
- Production is currently a single canonical environment; there is no staging validation tier.

See: [[Known-Limitations]] and [Backlog tasks](https://github.com/phalanxduel/phalanxduel/tree/main/backlog/tasks)

## Stability Expectations

- Suitable for active development playtesting
- Protocol and rules are documented and increasingly stable
- Rules changes require explicit versioning and replay-compatibility decisions

## Continuity: Decision -> Delivery

1. Decision baseline (2026-02-18): wiki acts as audience/runbook layer while canonical technical contracts stay in game/site repos.
2. Execution phase (2026-02-19 onward): source-linked runbooks, roadmap/status pages, and verification metadata were rolled out.
3. Recent outcome (2026-03-08 to 2026-03-09): platform, tutorial/calculator, and diagram updates now show active cross-repo throughput instead of isolated historical notes.

## How Progress Is Tracked

- Release-to-release updates (latest 3 production releases): [[Production-Release-Updates]]
- Production-validated closure log: [[Resolved-Limitations]]
- High-level roadmap: [[Roadmap-Now-Next-Later]]
- Historical continuity timeline: [[Project-Timeline-and-Continuity]]
- Detailed backlog: [`backlog/tasks`](https://github.com/phalanxduel/phalanxduel/tree/main/backlog/tasks)
- Rule integrity and docs/FSM checks: [`pnpm rules:check`](https://github.com/phalanxduel/phalanxduel/blob/main/scripts/ci/verify-doc-fsm-consistency.ts)

## How You Can Help Right Now

- Play and submit feedback: [[Playtest-Feedback-Guide]]
- Contribute docs or code: [[Get-Involved]]
- Support roadmap delivery: [[Sponsorship-and-Support]]
