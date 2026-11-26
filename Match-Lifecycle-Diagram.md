# Match Lifecycle Diagram

Lifecycle of a match instance from creation through persistence, reconnect, and cleanup.

Canonical sources:
- [`server/src/match.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match.ts)
- [`server/src/match-actor.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match-actor.ts)
- [`server/src/db/match-repo.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/db/match-repo.ts)
- [`server/src/db/ledger-store.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/db/ledger-store.ts)

Audience: developers, maintainers, reviewers
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid (In-Memory Actor Lifecycle + Persistence)

```mermaid
stateDiagram-v2
    [*] --> OpenSlots
    OpenSlots --> OpenSlots: createMatch / waiting for opponent
    OpenSlots --> Expired: public open match TTL exceeded
    OpenSlots --> ReadyToStart: both player slots filled (or bot attached)
    ReadyToStart --> Active: MatchActor initialize (system:init)
    Active --> Active: handleAction -> ledger append -> EventBus broadcast
    Active --> Disconnected: socket drop (reconnect window active)
    Disconnected --> Active: rejoinMatch (playerId + playerSecret)
    Disconnected --> Completed: inactivity forfeit window exceeded
    Active --> Completed: state.phase becomes gameOver
    Active --> Removed: cleanup abandoned TTL (10m) or no sockets (1m)
    Completed --> Removed: cleanup gameOver TTL (5m)
    Expired --> Removed
    Removed --> [*]
```

## Notes

- Match state is coordinated by `LocalMatchManager` + `MatchActor`, with append-only turn actions persisted through `PostgresLedgerStore` and cross-node notifications via `PostgresEventBus`.
- Match metadata and snapshots are saved through `MatchRepository.saveMatch`.
- Cleanup evicts in-memory matches after `GAME_OVER_TTL` (default 5m), `ABANDONED_TTL` (default 10m), or `INACTIVE_NO_SOCKETS_TTL` (1m) while completed matches and event logs remain persisted in Postgres.

## Related References

- Bootstrap sequence: [[Match-Bootstrap-Sequence-Diagram]]
- Runtime action flow: [[Runtime-Sequence-Diagram]]
- Database model: [[Database-ERD]]
