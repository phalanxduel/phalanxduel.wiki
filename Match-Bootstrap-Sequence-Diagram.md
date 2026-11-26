# Match Bootstrap Sequence Diagram

Sequence from match creation to first live state broadcast.

Canonical sources:
- [`server/src/app.ts` REST & WebSocket handlers](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`server/src/match.ts` create/join/watch](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match.ts)
Audience: developers and protocol implementers
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid (Discovery, Create, Join & Watch Bootstrap)

```mermaid
sequenceDiagram
    autonumber
    participant Host as Host Client
    participant Joiner as Join Client
    participant Spectator as Spectator Client
    participant API as Fastify REST / WS Server
    participant MM as MatchManager

    Host->>API: GET /api/defaults (schemaVersion & constraints)
    API-->>Host: defaults + versions
    Host->>API: WS createMatch (or POST /api/matches)
    API->>MM: createMatch
    MM-->>API: matchId playerId playerIndex
    API-->>Host: matchCreated

    Joiner->>API: GET /api/matches/lobby (optional discovery)
    Joiner->>API: WS joinMatch (or POST /api/matches/:id/join)
    API->>MM: joinMatch
    MM->>MM: initializeGame when both slots filled
    MM-->>API: playerId playerIndex
    API-->>Joiner: matchJoined
    API->>MM: broadcastMatchState
    MM-->>Host: gameState (redacted)
    MM-->>Joiner: gameState (redacted)

    Spectator->>API: WS watchMatch (?watch=matchId)
    API->>MM: watchMatch
    MM-->>API: spectatorId
    API-->>Spectator: spectatorJoined
    API->>MM: broadcastMatchState
    MM-->>Spectator: gameState (both sides redacted)
```

## Notes

- External clients (`duel-cli`, SwiftUI, MCP) validate `schemaVersion` via `GET /api/defaults` before opening `/ws`.
- Bot matches initialize during `createMatch` and broadcast state immediately after `matchCreated`.
- Player views receive filtered opponent hidden zones; spectators receive both sides redacted.

## Related References

- Lifecycle view: [[Match-Lifecycle-Diagram]]
- Message contracts: [[API-Surface-Diagram]]
- Runtime loop: [[Runtime-Sequence-Diagram]]
