# API Surface Diagram

Current HTTP + WebSocket surface grouped by runtime owner.

Canonical sources:
- [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`server/src/routes/auth.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/auth.ts)
- [`server/src/routes/ladder.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/ladder.ts)
- [`server/src/routes/stats.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/stats.ts)
- [`shared/src/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
Audience: integrators, contributors, maintainers
Last verified: 2026-03-09

## Mermaid (Route and Transport Map)

```mermaid
flowchart LR
    Client[Client]

    subgraph CoreHTTP[Core HTTP app.ts]
        H1["GET /health"]
        H2["GET /api/defaults"]
        H3["POST /matches"]
        H4["GET /matches"]
        H5["GET /matches/{matchId}/replay"]
        H6["GET /docs"]
    end

    subgraph AuthRoutes[routes auth.ts]
        A1["POST /api/auth/register"]
        A2["POST /api/auth/login"]
        A3["GET /api/auth/me"]
        A4["POST /api/auth/gamertag"]
        A5["POST /api/auth/profile"]
        A6["POST /api/auth/logout"]
    end

    subgraph LadderRoutes[routes ladder.ts]
        L1["GET /api/ladder/{category}"]
        L2["GET /api/ladder/{category}/{userId}"]
        L3["GET /api/stats/{userId}/history"]
    end

    subgraph StatsRoutes[routes stats.ts]
        S1["GET /api/stats"]
        S2["GET /api/matches/{matchId}/verify"]
    end

    subgraph WSLayer["WebSocket /ws"]
        W1["createMatch | joinMatch | watchMatch | action | authenticate"]
        W2["matchCreated | matchJoined | gameState | actionError | matchError"]
    end

    Client --> CoreHTTP
    Client --> AuthRoutes
    Client --> LadderRoutes
    Client --> StatsRoutes
    Client --> WSLayer
```

## Notes

- `/docs` and `/docs/json` are generated from Fastify swagger registration.
- WebSocket message contracts are owned by `ClientMessageSchema` and `ServerMessageSchema`.
- Replay/verify endpoints exist in both `app.ts` and `routes/stats.ts` for different validation workflows.
- Diagram uses `{param}` notation for readability; source code routes use Fastify `:param` syntax.

## Related References

- Runtime sequencing: [[Runtime-Sequence-Diagram]]
- Architecture overview: [[Architecture-and-Protocol-Overview]]
- Database model: [[Database-ERD]]
