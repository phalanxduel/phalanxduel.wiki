# Project Timeline and Continuity

Cross-repo timeline showing how Phalanx: Duel moved from Camp Tesomas notebook
concepts and friendly tabletop matches to a production virtual tabletop.

Canonical sources:
- [Game repository (`phalanxduel/phalanxduel`)](https://github.com/phalanxduel/phalanxduel)
- [Site repository (`phalanxduel/phalanxduel.github.io`)](https://github.com/phalanxduel/phalanxduel.github.io)
- [Wiki repository (`phalanxduel/wiki`)](https://github.com/phalanxduel/wiki)
- [Site history page (`/history/`)](https://phalanxduel.com/history/)
- [Site design journey (`/history/notebook/`)](https://phalanxduel.com/history/notebook/)
Audience: players, contributors, sponsors, evaluators
Last verified: 2026-11-26

## Scope

This synthesis uses commit histories from all local projects under
`~/github.com/phalanxduel`:
- `game`
- `site`
- `wiki`
- `.archive/phalanx-ruby`
- `.archive/demo-repository`

## Timeline (Camp Tesomas -> Production)

| Date / Period | Key Commits and Artifacts | Continuity Outcome |
| --- | --- | --- |
| July 2022 (origin context) | Site history narrative anchors origin at Camp Tesomas and notebook-based tabletop play (`site/history/notebook.md`) | Project starts as physical game design and field-tested friendly matches over a tabletop. |
| 2022-07-09 to 2022-07-16 | `game`: `984ff36b` (Initial commit), `76397905` (Scanned notebook), `11e9be9e` (Documenting basics), `49b26bfc` (Adding deployment description) | Notebook concepts are translated into tracked digital artifacts and explicit mechanics. |
| 2022-07-11 | `game`: `35a3e026` (Renamed from Panoplia to Phalanx) | Identity and terminology converge around the Phalanx system. |
| 2022-07-29 to 2022-10-15 | `.archive/phalanx-ruby` (oldest implementation lineage): `63e676e` (Initial commit) through `120a014` (Alive or dead), including deck/hand/player models, battle calculator, attack parsing, rules testing, and state machine commits | Hand-written Ruby era proves notebook rules can be implemented, tested, and iterated in code. |
| 2024-08-02 | `.archive/phalanx-ruby`: `29f4d0f` (dependency maintenance) | Ruby line remains preserved as a historical implementation branch. |
| 2026-02-09 to 2026-02-11 | `game`: modern TypeScript monorepo and phased rebuild (`06fb2e67`, `83eb2412`, `8b57dab0`, `1dbf5b85`, `bf546f75`, `3c2609be`, `485b39e2`) | Core loop is re-established in a server-authoritative modern stack. |
| 2026-02-17 to 2026-02-21 | `game`: production/deploy and reliability burst (`7db42c4a`, `56a674aa`, deploy rev series); `site`: standalone launch (`4379b72`); `wiki`: initial handbook (`4323a13`, `2a86ffa`) | Public runtime, website, and documentation layers come online together. |
| 2026-02-19 | `game`: camp-history refinement commit `d583f77d`; `site`: history, status, and support expansion | Origin story and current delivery are linked in the public narrative. |
| 2026-02-21 | `.archive/demo-repository`: `f842f0a` (Initial commit), `dcdffc0` (workflow badges) | Small companion repo captures CI/process experimentation during broader production hardening. |
| 2026-02-24 to 2026-02-27 | `game`: v1 alignment, deployment phase enforcement, pass-limit behavior, repeated deploy hardening (`64ff8fe4`, `38c27195`, `b5887e0c` + deploy revs) | Rules fidelity and production stability improve in tandem. |
| 2026-03-04 to 2026-03-06 | `game`: flexible match params/grid, bot play, persistent storage, auth/gamertag groundwork (`15864fa1`, `8d346760`, `049425bd`, `72fff5e3`) | Platform evolves from fixed prototype behavior to configurable/flexible implementation. |
| 2026-03-08 to 2026-03-09 | `game`: Elo/ladder and join/auth reliability (`b3f708b7` -> `c60545b3`); `site`: tutorial/calculator canon pass (`7ca38f2`, `37c7778`, `4cffa4a`); `wiki`: diagram/runbook expansion (`7abafdc` -> `595b6a1`) | Culmination: production virtual tabletop accepts friendly players, supports live games, and documents the system with current operational context. |
| 2026-04-20 to 2026-04-27 | `game`: v1.0.0 Stable release series. Global AGPLv3 rewrite, high-fidelity video tutorials, deterministic ID hardening, state rehydration, and Go/TS SDK formalization. | Milestone: Phalanx Duel v1.0.0 is officially released. The system is legally, technically, and operationally hardened for global competition. |
| 2026-05-06 to 2026-05-08 | `game`: v1.2.0 and v1.3.0 semantic event, combat explanation, playability-gate, recovery, and documentation hardening. | The platform moves from stable runtime to explainable, consistently verified play. |
| 2026-07-13 | `game`: v1.4.0 (`3f11ea8e`) corrected rules semantics, arithmetic provenance, independent combat verification, liveness/replay/knowledge assurance, MCTS, and presentation choreography. | Production now exposes not only deterministic outcomes but the scoped evidence and formulas behind them. Staging is retired in favor of immutable-image promotion and direct production verification. |
| 2026-07-22 to 2026-09-07 | `game`: v1.5.0 maintenance, replay scrubber, tournament ops suite (`bin/phx-tournament-top`, `bin/phx-tournament-check`, `bin/phx-top`), SwiftBar pulse, and Full Stack Architecture blueprint. | The platform gains full local tournament operations, longitudinal observability, and replay recovery. |
| 2026-11-25 to 2026-11-26 | `game`: v1.6.0 (`a19292cc`..`475a6aa6`) adversarial MCTS v2 (66% vs Heuristic, 90% Champion vs Soldier), `sp-mcts` ladder, 0px-shift playing-card-ratio arena, Broadcast Spectator layout, LAN HTTP play fix, `duel-cli` v1.6.0 (`-name`, `-join`, `bot-mcts`), and 33-episode / 8-season video tutorial harness with `requiredRuleIds` telemetry gates; `site`: `e2302e7` Interactive Groma C4 Architecture Map (`/library/architecture/`), 33-episode Tutorials hub, single-source `meta.version`, and fast CI Pages deploys; `game-swiftui`: `e8ec115` aligned to `v1.6.0`. | All five Phalanx Duel repositories are aligned on `v1.6.0` with live interactive architecture maps, verified dark-mode video tutorials, and cross-platform play. |

## Notebook -> Implementation Chain

1. Camp notebook and tabletop testing establish deterministic tactical core.
2. Ruby implementation validates that the core can be encoded and tested.
3. TypeScript/server-authoritative rebuild operationalizes the core for multiplayer runtime.
4. Production deployment, site onboarding, and wiki runbooks make the system usable and understandable for real players.
5. Flexibility work (match params, bot modes, persistence, auth, ladder) extends the concept into a scalable product direction.

## Notes

- The Camp Tesomas origin and notebook details come from maintained site history
  pages and are intentionally preserved as first-party narrative context.
- The statement that production accepts players and live games is inferred from
  combined deployment, matchmaking, invite/join, spectator, auth, and QA/playthrough
  commit history across `game`, `site`, and `wiki`.

## Keeping This Evergreen

Update this page when:
- A major gameplay or platform capability ships
- Production architecture or deployment model changes
- Historical framing (origin, naming, rules lineage) is revised
