# Resolved Limitations

Previously blocking limitations that are now validated in production.

Canonical sources:
- [Game repository (`phalanxduel/phalanxduel`)](https://github.com/phalanxduel/phalanxduel)
- [Backlog tasks](https://github.com/phalanxduel/phalanxduel/tree/main/backlog/tasks)
- [Status page (`phalanxduel.com/status/`)](https://phalanxduel.com/status/)
Audience: players, contributors, sponsors, evaluators
Last verified: 2026-07-13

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
| Combat-rule drift across implementation, prose, replay, and clients | `TASK-249`, `TASK-250`, `211d3657` | Validated in production `v1.4.0` with rules spec v3.0 |
| Combat results lacked independently checkable arithmetic provenance | `a8505592`, `6a664966`, `287a556f` | Validated in production `v1.4.0` previews, narration, events, replay, and post-match proof |
| Match liveness and replay semantics lacked explicit evidence | `bec9e5cd` | Validated by the v1.4.0 trust gates and production release pipeline |
| Player/bot/spectator projections could not state noninterference evidence | `44aba985` | Observer-safe knowledge checks shipped in `v1.4.0` |
| Narration, effects, phase changes, and game-over could overlap | `69811aed` | Deterministic presentation ownership shipped in `v1.4.0` |
| High-impact combo feedback shifted the game board | `d473e143` | Layout-stable overlay shipped in `v1.4.0` |

## Still Active

- No currently documented production-blocking limitation. See the scoped non-claims in [[Known-Limitations]].

See: [[Known-Limitations]]
