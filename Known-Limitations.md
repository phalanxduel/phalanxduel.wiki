# Known Limitations

Current limitations that matter to players, contributors, and evaluators.

Canonical sources:
- [TODO.md](https://github.com/phalanxduel/phalanxduel/blob/main/TODO.md)
- [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
- [Schema contract (`shared/src/schema.ts`)](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
Audience: players, playtesters, developers, sponsors
Last verified: 2026-03-10

## Active Limitation: Reconnect Behavior

Current behavior:

- Client stores reconnect context and retries with `joinMatch`
- Server-side reattachment by stored `playerId` is not yet wired in the
  active reconnect path
- Reconnect attempts to an already-full match can return `MATCH_FULL`

Reconnect flow snapshot:

```mermaid
flowchart LR
    A[Player disconnects] --> B[Client retries with joinMatch]
    B --> C{Match already has two player slots}
    C -->|yes| D[MATCH_FULL can occur]
    C -->|no| E[Join succeeds]
```

Why this matters:

- Disconnected players may not seamlessly resume the same active match
- This is the highest-priority remaining protocol behavior gap in current docs

## Product Stage Constraints

- Pre-release software: behavior and UX may still change
- In-memory match lifecycle means server restarts clear active matches
- Balance and UX are still informed by active playtesting cycles

## Visibility and Tracking

- High-level roadmap: [[Roadmap-Now-Next-Later]]
- Production release updates: [[Production-Release-Updates]]
- Production-validated closures: [[Resolved-Limitations]]
- Runtime context diagram: [[Runtime-Sequence-Diagram]]
- Match lifecycle context: [[Match-Lifecycle-Diagram]]
- Detailed tasks and status: [TODO.md](https://github.com/phalanxduel/phalanxduel/blob/main/TODO.md)
- Rules and protocol references:
  - [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
  - [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
  - [Schema contract (`shared/src/schema.ts`)](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
