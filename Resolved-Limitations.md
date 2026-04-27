# Resolved Limitations

Previously blocking limitations that are now validated in production.

Canonical sources:
- [Game repository (`phalanxduel/phalanxduel`)](https://github.com/phalanxduel/phalanxduel)
- [TODO.md](https://github.com/phalanxduel/phalanxduel/blob/main/TODO.md)
- [Status page (`phalanxduel.com/status/`)](https://phalanxduel.com/status/)
Audience: players, contributors, sponsors, evaluators
Last verified: 2026-03-10

## Validation Rule

- Entries are only listed here after production validation.
- Work that is fixed in mainline but not yet production-validated stays out of this page.

## Production-Validated Closures

| Limitation | Resolution Evidence | Production Validation |
| --- | --- | --- |
| Deployment/runtime instability during early Fly rollout | `778ae4b0`, `35e7b3db`, `63383d35` | Validated through `v0.2.3` deploy train on 2026-02-21 to 2026-02-25 |
| Deployment-phase mismatch and stale engine dist causing lifecycle breakage | `91ae0be0`, `64ff8fe4` | Validated through `v0.2.4` release series beginning 2026-02-25 |
| End-to-end playability regression around game-over/spectator flows | `0038b989`, `b8a31d18` | Validated through `v0.2.4` release series (2026-02-25 onward) |
| QA simulation skip behavior around deployment/reinforcement flows | `c777e4bd` | Validated in `v0.2.4-rev.2` and later |
| Reconnect behavior by persisted player identity | `TASK-120`, `TASK-157` | Validated in `v1.0.0` stable release |
| Match persistence (In-memory cleared on restart) | `TASK-130`, Ledger Persistence | Validated in `v1.0.0` with state rehydration |

## Still Active

- None (High Priority). Platform has reached v1.0 stability.

See: [[Known-Limitations]]
