# Runtime Sequence Diagram

Canonical request-to-state-update runtime sequence for the multiplayer engine.

Canonical sources:
- [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`server/src/match.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match.ts)
- [`engine/src/turns.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)
- [`shared/src/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
Audience: developers and protocol reviewers
Last verified: 2026-03-09

## Mermaid (Server-Authoritative Action Loop)

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as WS Server
    participant M as MatchManager
    participant E as Engine

    C->>S: send createMatch or joinMatch
    S->>M: createMatch or joinMatch
    M-->>S: match metadata
    S-->>C: matchCreated or matchJoined
    S-->>C: gameState

    loop turn loop
        C->>S: send action payload
        S->>M: handleAction
        M->>E: validateAction and applyAction
        E-->>M: postState and transition trace
        M-->>S: filtered state for each connection
        S-->>C: gameState or actionError
    end

    opt disconnect path
        C-xS: socket closed
        S->>M: handleDisconnect
        M-->>S: player marked disconnected
        S-->>C: opponentDisconnected
    end
```

## Related References

- Phase graph: [[State-Machine-Diagram]]
- Current reconnect caveat: [[Known-Limitations]]
- API and protocol details: [[Architecture-and-Protocol-Overview]]
