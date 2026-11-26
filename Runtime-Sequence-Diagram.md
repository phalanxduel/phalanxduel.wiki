# Runtime Sequence Diagram

Canonical request-to-state-update runtime sequence for the multiplayer engine (WebSocket and REST action paths).

Canonical sources:
- [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`server/src/match.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match.ts)
- [`server/src/match-actor.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match-actor.ts)
- [`engine/src/turns.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)

Audience: developers and protocol reviewers
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid (Server-Authoritative Action Loop)

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (Web / CLI / SwiftUI / MCP)
    participant S as Fastify WS / REST
    participant M as LocalMatchManager + MatchActor
    participant E as Engine
    participant DB as PostgresLedgerStore + EventBus

    C->>S: createMatch / joinMatch (WS or REST)
    S->>M: createMatch or joinMatch
    M-->>S: match metadata + playerSecret
    S-->>C: matchCreated / matchJoined + redacted gameState

    loop turn loop
        C->>S: action payload (/ws or POST /api/matches/:id/action)
        S->>M: handleAction (authorized via JWT or playerSecret)
        M->>E: validateAction and applyAction
        E-->>M: postState + transition trace + canonical hashes
        M->>DB: append action & state snapshot + publish update
        M-->>S: Fog-of-War projected state per viewer
        S-->>C: gameState (or actionError)
    end

    opt disconnect & reconnect path
        C-xS: socket closed
        S->>M: handleDisconnect
        M-->>S: player marked disconnected (reconnect window open)
        S-->>C: opponentDisconnected (to opponent)
        C->>S: rejoinMatch (matchId, playerId, playerSecret)
        S->>M: rejoinMatch
        M-->>S: reattach socket + replay latest projected gameState
        S-->>C: matchJoined + gameState
    end
```

## Related References

- Phase graph: [[State-Machine-Diagram]]
- Bootstrap handshake: [[Match-Bootstrap-Sequence-Diagram]]
- API and protocol details: [[Architecture-and-Protocol-Overview]]
