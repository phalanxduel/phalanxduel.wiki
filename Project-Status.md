# Project Status

Current maturity snapshot for Phalanx: Duel.

Canonical sources:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [TASKS.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/TASKS.md)
- [CLIENT_CONTRACT.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/CLIENT_CONTRACT.md)
- [PROTOCOL.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/PROTOCOL.md)
Audience: players, contributors, sponsors
Last verified: 2026-02-19
Status: pre-alpha active development

## What Works Today

- End-to-end two-player game loop is playable
- Deterministic rules engine with test coverage and rule ID mapping
- WebSocket protocol documented for players, spectators, and client builders
- Deployment and observability guides are available

## Known Limitations

- Reconnect behavior is not fully implemented for player socket reattachment by
  `playerId`; reconnect attempts can hit `MATCH_FULL` in current behavior
- Additional polish and production-hardening tasks remain

See: [[Known-Limitations]] and [TASKS.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/TASKS.md)

## Stability Expectations

- Suitable for active development playtesting
- Protocol and rules are documented and increasingly stable
- Breaking changes are still possible while the project is pre-release

## How Progress Is Tracked

- High-level roadmap: [[Roadmap-Now-Next-Later]]
- Detailed backlog: [TASKS.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/TASKS.md)
- Rule integrity and tests: [TESTPLAN.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/TESTPLAN.md)

## How You Can Help Right Now

- Play and submit feedback: [[Playtest-Feedback-Guide]]
- Contribute docs or code: [[Get-Involved]]
- Support roadmap delivery: [[Sponsorship-and-Support]]
