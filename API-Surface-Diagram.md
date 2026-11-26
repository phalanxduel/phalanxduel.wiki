# API Surface Diagram

Current HTTP + WebSocket surface grouped by runtime owner for v1.0.

Canonical sources:
- [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`server/src/routes/auth.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/auth.ts)
- [`server/src/routes/ladder.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/ladder.ts)
- [`server/src/routes/matchmaking.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/matchmaking.ts)
- [`server/src/routes/matches.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/matches.ts)

Audience: integrators, contributors, maintainers
Last verified: 2026-11-26

## Mermaid (Route and Transport Map)

```mermaid
flowchart LR
    Client[Client]

    subgraph Discovery[Discovery / Config]
        H1["GET /health"]
        H2["GET /api/defaults"]
        H3["GET /api/rules/phases"]
        H4["GET /api/cards/manifest"]
        H5["GET /docs"]
    end

    subgraph Matchmaking[Matchmaking & Lobby]
        M1["GET /api/matches/lobby"]
        M2["POST /api/matches/{id}/join"]
        M3["GET /api/matches/active"]
        M4["POST /api/matches/{id}/abandon"]
        M5["POST /matches (Create)"]
        M6["GET /matches (Feed)"]
    end

    subgraph Gameplay[REST Gameplay]
        G1["POST /api/matches/{id}/action"]
        G2["POST /api/matches/{id}/simulate"]
        G3["GET /api/matches/{id}/log"]
        G4["GET /matches/{id}/replay"]
    end

    subgraph Auth[Identity & Social]
        A1["POST /api/auth/register"]
        A2["POST /api/auth/login"]
        A3["GET /api/auth/me"]
        A4["POST /api/auth/gamertag"]
        A5["GET /api/ladder/{category}"]
    end

    subgraph WSLayer["WebSocket /ws"]
        W1["createMatch | joinMatch | watchMatch | action | authenticate"]
        W2["matchCreated | matchJoined | gameState | actionError | matchError"]
    end

    Client --> Discovery
    Client --> Matchmaking
    Client --> Gameplay
    Client --> Auth
    Client --> WSLayer
```

## Notes

- `/docs` provides full OpenAPI 3.0 documentation for all REST endpoints.
- `/ws` protocol is documented in `docs/api/asyncapi.yaml`.
- REST Action Submission (`/api/matches/{id}/action`) requires the same authorization (JWT or Player Secret) as the WebSocket path.
- Redaction is applied to all gameplay endpoints (ViewModel/Log) to enforce Fog of War for active participants.

## Related References

- Runtime sequencing: [[Runtime-Sequence-Diagram]]
- Architecture overview: [[Architecture-and-Protocol-Overview]]
- Database model: [[Database-ERD]]
- Go SDK: [[Go-SDK-and-CLI]]
