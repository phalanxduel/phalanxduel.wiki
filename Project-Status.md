# Project Status

Current maturity snapshot for Phalanx: Duel.

Canonical sources:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [CHANGELOG.md](https://github.com/phalanxduel/phalanxduel/blob/main/CHANGELOG.md)
- [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
- [Status page (site)](https://phalanxduel.com/status/)
Audience: players, contributors, sponsors
Last verified: 2026-03-09
Status: pre-alpha active development

## What Works Today

- End-to-end deterministic core loop is playable (deployment, attack, cleanup, reinforcement, draw)
- Canonical v1.0 rules are implemented in `@phalanxduel/engine` and documented in `docs/RULES.md`
- Live play modes are available: PvP, spectator watch flow, and bot matches (Easy/Medium)
- CI guardrails for docs/FSM consistency and schema/rules checks are active
- Site now includes an official tutorial flow and an expanded battle calculator + unit-test surface for rule education and verification

## Known Limitations

- Reconnect behavior is not fully implemented for player socket reattachment by
  `playerId`; reconnect attempts can hit `MATCH_FULL` in current behavior
- Matches are in-memory; server restarts clear active matches
- Additional polish and production-hardening tasks remain

See: [[Known-Limitations]] and [TODO.md](https://github.com/phalanxduel/phalanxduel/blob/main/TODO.md)

## Stability Expectations

- Suitable for active development playtesting
- Protocol and rules are documented and increasingly stable
- Breaking changes are still possible while the project is pre-release

## How Progress Is Tracked

- High-level roadmap: [[Roadmap-Now-Next-Later]]
- Detailed backlog: [TODO.md](https://github.com/phalanxduel/phalanxduel/blob/main/TODO.md)
- Rule integrity and docs/FSM checks: [`pnpm rules:check`](https://github.com/phalanxduel/phalanxduel/blob/main/scripts/ci/verify-doc-fsm-consistency.ts)

## How You Can Help Right Now

- Play and submit feedback: [[Playtest-Feedback-Guide]]
- Contribute docs or code: [[Get-Involved]]
- Support roadmap delivery: [[Sponsorship-and-Support]]
