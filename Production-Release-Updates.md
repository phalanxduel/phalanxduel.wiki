# Production Release Updates

Current release-to-release visibility for what is in production and what is
directly heading to production from mainline.

Canonical sources:
- [Game repository (`phalanxduel/phalanxduel`)](https://github.com/phalanxduel/phalanxduel)
- [Site repository (`phalanxduel/phalanxduel.github.io`)](https://github.com/phalanxduel/phalanxduel.github.io)
- [Wiki repository (`phalanxduel/wiki`)](https://github.com/phalanxduel/wiki)
Audience: players, contributors, sponsors, evaluators
Last verified: 2026-03-10

## Operating Rule

- Keep detailed release notes for the latest 3 production releases.
- When a new production release lands, roll the oldest detailed entry into
  `Historical Rollup`.
- "Shipped" means deployed and running in production.
- Source scope is mainline history representing production or direct-to-production work.

## Latest 3 Production Releases (Detailed)

### 2026-03-08 - `v0.3.0-rev.6` (`eac6f333`)

Notable delivery in the lead-up window:
- Gamertag/profile auth foundation (`72fff5e3`, `53ba9745`, `6141f0bb`)
- Persistent match storage and migration groundwork (`049425bd`, `33873b3c`)
- Narration and presentation pass for in-match readability (`02f06aa3`, `41c5b720`)
- Elo engine introduced (`c79f24eb`)

### 2026-02-27 - `v0.2.4-rev.8` (`ad0c840a`)

Notable delivery in the lead-up window:
- Mandatory deployment-phase enforcement and lifecycle alignment (`64ff8fe4`, `cf65bea0`)
- Canonical v1 behavior and suit/rules alignment work (`38c27195`, `9683251a`, `ea16f36d`)
- Pass-limit enforcement and FSM/runtime drift controls (`b5887e0c`, `ddf9152c`, `7c981fc4`)
- Telemetry and operational hardening across revs

### 2026-02-25 - `v0.2.3-rev.44` (`43e08d03`)

Notable delivery in the lead-up window:
- Production deployment bootstrap and static serving (`7db42c4a`, `56a674aa`)
- Live spectator mode and share-oriented UX (`fdf6351f`, `3918b4c5`)
- Site/status/support visibility improvements and docs alignment
- Deployment-loop hardening through iterative revs

## Mainline Since Latest Release (Directly Going To Production)

Recent mainline work after `v0.3.0-rev.6`:
- Ladder storage/service/API and lobby Elo visibility (`b3f708b7`, `4eb0887c`, `a341d061`, `c55997f7`)
- Reliability fixes for auth cookie flow, invite/join empty screen, and API proxying (`041d60a5`, `3c41c20d`, `8a61c771`)
- Site tutorial/calculator alignment and verification hardening (`7ca38f2`, `37c7778`, `4cffa4a`, `0444c87`)
- Wiki architecture/timeline continuity expansion (`80f9a6f`, `595b6a1`)

## Historical Rollup (Superseded Detailed Entries)

- 2026-02-21 to 2026-02-25: `v0.2.3` revision train established production
  deploy cadence and stabilized runtime boot/deploy behavior.
- 2022 to early 2026: notebook/Ruby-era concepts evolved into a modern,
  server-authoritative multiplayer implementation.

Historical continuity reference: [[Project-Timeline-and-Continuity]]
