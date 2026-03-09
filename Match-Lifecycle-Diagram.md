# Match Lifecycle Diagram

Lifecycle of a match instance from creation through cleanup.

Canonical sources:
- [`server/src/match.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match.ts)
- [`server/src/db/match-repo.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/db/match-repo.ts)
- [`server/src/db/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/db/schema.ts)
Audience: developers, maintainers, reviewers
Last verified: 2026-03-09

## Mermaid (In-Memory Lifecycle + Persistence)

```mermaid
stateDiagram-v2
    [*] --> OpenSlots
    OpenSlots --> OpenSlots: create match or join pending
    OpenSlots --> ReadyToStart: both player slots filled
    ReadyToStart --> Active: initialize game system init
    Active --> Active: handle action and broadcast
    Active --> Completed: state phase becomes gameOver
    Active --> Removed: cleanup abandoned ttl 10m
    Completed --> Removed: cleanup gameover ttl 5m
    Removed --> [*]
```

## Notes

- Persistence writes occur through `MatchRepository.saveMatch`.
- Saved status is currently `active` or `completed` based on `state.phase`.
- Enum values `pending` and `cancelled` exist in schema but are not the primary runtime write path today.

## Related References

- Bootstrap sequence: [[Match-Bootstrap-Sequence-Diagram]]
- Runtime action flow: [[Runtime-Sequence-Diagram]]
- Known reconnect caveat: [[Known-Limitations]]
