# Match Bootstrap Sequence Diagram

Sequence from match creation to first live state broadcast.

Canonical sources:
- [`server/src/app.ts` WebSocket handlers](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`server/src/match.ts` create/join/watch](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match.ts)
Audience: developers and protocol implementers
Last verified: 2026-03-09

## Mermaid (Create Join Watch Bootstrap)

```mermaid
sequenceDiagram
    autonumber
    participant Host as Host Client
    participant Joiner as Join Client
    participant Spectator as Spectator Client
    participant WS as WS Server
    participant MM as MatchManager

    Host->>WS: createMatch
    WS->>MM: createMatch
    MM-->>WS: matchId playerId playerIndex
    WS-->>Host: matchCreated

    Joiner->>WS: joinMatch
    WS->>MM: joinMatch
    MM->>MM: initializeGame when both slots filled
    MM-->>WS: playerId playerIndex
    WS-->>Joiner: matchJoined
    WS->>MM: broadcastMatchState
    MM-->>Host: gameState
    MM-->>Joiner: gameState

    Spectator->>WS: watchMatch
    WS->>MM: watchMatch
    MM-->>WS: spectatorId
    WS-->>Spectator: spectatorJoined
    WS->>MM: broadcastMatchState
    MM-->>Spectator: gameState redacted
```

## Notes

- Bot matches initialize during `createMatch` and can broadcast state immediately after `matchCreated`.
- Player views receive filtered opponent hidden zones; spectators receive both sides redacted.

## Related References

- Lifecycle view: [[Match-Lifecycle-Diagram]]
- Message contracts: [[API-Surface-Diagram]]
- Runtime loop: [[Runtime-Sequence-Diagram]]
