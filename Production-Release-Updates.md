# Production Release Updates

Current release-to-release visibility for what is in production and what is
directly heading to production from mainline.

Canonical sources:
- [Game repository (`phalanxduel/phalanxduel`)](https://github.com/phalanxduel/phalanxduel)
- [Site repository (`phalanxduel/phalanxduel.github.io`)](https://github.com/phalanxduel/phalanxduel.github.io)
- [Wiki repository (`phalanxduel/wiki`)](https://github.com/phalanxduel/wiki)
Audience: players, contributors, sponsors, evaluators
Last verified: 2026-07-13

## Operating Rule

- Keep detailed release notes for the latest 3 production releases.
- When a new production release lands, roll the oldest detailed entry into
  `Historical Rollup`.
- "Shipped" means deployed and running in production.
- Source scope is mainline history representing production or direct-to-production work.

## Latest 3 Production Releases (Detailed)

### 2026-09-07 - `v1.5.0`

Production evidence:

- Replay / Historical Rewatch schema serialization and unredacted action log recovery (fast-json-stringify tuple normalization)
- Canonical Full Stack Architecture & Operational Blueprint (`docs/architecture/FULL_STACK.md`)
- Tournament operations suite: live network top (`bin/phx-tournament-top`), LAN diagnostics with firewall auditing (`bin/phx-tournament-check`), and Tournament Runbook (`docs/ops/TOURNAMENT_RUNBOOK.md`)
- Live runtime & analytics terminal monitor (`bin/phx-top` / `pnpm top`) and multi-repo cinematic Gource visualization runner (`bin/phx-gource`)
- macOS SwiftBar pulse integration (`phalanxduel-pulse`) with live telemetry
- Cleaned root clutter: relocated historical Godot prototypes and experiments under local gitignored `artifacts/` (-168k lines / 60MB)
- Automated playthrough matrix verification (12/12) and 24/24 database isolation assertions

### 2026-07-13 - `v1.4.0` (`3f11ea8e`)

Production evidence:

- Corrected competitive combat semantics with rules spec v3.0 and public schema 1.4.0
- Authoritative calculation provenance across preview, narration, event display, replay, and post-match proof
- Independent combat reference verification, match-liveness properties, replay checks, and observer noninterference
- Deterministic MCTS bot strategy and bot-battle benchmark
- Tightened narration, phase, combat-effect, and terminal choreography
- Layout-stable high-impact combo feedback
- [Successful production pipeline](https://github.com/phalanxduel/phalanxduel/actions/runs/29279793773)
- Production health reported version `1.4.0` and commit `3f11ea8e8fad0f0a5c31cc8b25f762cf398a5b89`

### 2026-05-08 - `v1.3.0`

- Combat explanation fidelity and semantic cause tags
- Formal playability gate for UI and engine changes
- Recovery, workspace, documentation, and container-build hardening

## Mainline Since Latest Release

No unreleased gameplay claim is listed here. Backlog-only bookkeeping after the release tag does not change the deployed artifact.

## Historical Rollup (Superseded Detailed Entries)

- 2026-05-06: `v1.2.0` added semantic event normalization, cause tags, atmospheric cinematic UI, and CI hardening.
- 2026-02-21 to 2026-03-08: `v0.2.3` through `v0.3.0` established production
  deploy cadence and stabilized runtime boot/deploy behavior.
- 2026-04-15 to 2026-04-28: `v1.0.0` and `v1.1.0` established the stable product, REST/SDK automation, CLI, and visual signal model.
- 2022 to early 2026: notebook/Ruby-era concepts evolved into a modern,
  server-authoritative multiplayer implementation.

Historical continuity reference: [[Project-Timeline-and-Continuity]]
