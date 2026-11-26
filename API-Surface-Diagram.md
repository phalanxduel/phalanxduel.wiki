# API Surface Diagram

Current HTTP + WebSocket surface grouped by runtime owner for `v1.6.0`.

Canonical sources:
- [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`server/src/routes/auth.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/auth.ts)
- [`server/src/routes/ladder.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/ladder.ts)
- [`server/src/routes/matchmaking.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/matchmaking.ts)
- [`server/src/routes/matches.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/matches.ts)
- [`server/src/routes/social.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/social.ts)
- [`server/src/routes/store.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/routes/store.ts)

Audience: integrators, contributors, maintainers
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid (Route and Transport Map)

```mermaid
flowchart LR
    Client[Clients: Web / Go CLI / SwiftUI / MCP]

    subgraph Discovery[Health, Discovery & Docs]
        H1["GET /health | /ready"]
        H2["GET /api/defaults | /api/stats"]
        H3["GET /api/rules/phases | /api/cards/manifest"]
        H4["GET /docs | /docs/asyncapi.yaml | /docs/library"]
    end

    subgraph Matchmaking[Matchmaking, Lobby & Spectators]
        M1["GET /api/matches/lobby"]
        M2["POST /api/matches/:id/join"]
        M3["GET /api/matches/active | /api/matches/history"]
        M4["POST /api/matches/:id/abandon"]
        M5["GET /api/spectator/matches"]
    end

    subgraph Gameplay[REST Gameplay & Replay]
        G1["POST /api/matches/:id/action"]
        G2["POST /matches/:id/simulate"]
        G3["GET /matches/:id/log | /matches/completed"]
        G4["GET /api/matches/:id/actions | /api/matches/:id/replay"]
    end

    subgraph Auth[Identity, Profiles, Ladder & Social]
        A1["POST /api/auth/register | login | logout | handoff"]
        A2["GET /api/auth/me | /api/profiles/:userId"]
        A3["GET /api/ladder/:category (pvp, sp-random, sp-heuristic, sp-mcts)"]
        A4["GET /api/users/:userId/achievements | /api/achievements/stats"]
        A5["POST/GET /api/users/:id/follow | /api/matches/:id/favorite|rate|comments"]
    end

    subgraph Store[Cosmetics & Store]
        S1["GET /store/products | /store/inventory | /store/loadout"]
        S2["POST /store/equip | /store/create-checkout-session | /store/verify-purchase"]
    end

    subgraph WSLayer["WebSocket /ws"]
        W1["createMatch | joinMatch | rejoinMatch | watchMatch | action | authenticate"]
        W2["matchCreated | matchJoined | gameState | actionError | matchError"]
    end

    Client --> Discovery
    Client --> Matchmaking
    Client --> Gameplay
    Client --> Auth
    Client --> Store
    Client --> WSLayer
```

## Notes

- `/docs` provides OpenAPI 3.0 documentation for all public REST endpoints; `/docs/library` serves the interactive architecture & API directory.
- `/ws` protocol is documented in `docs/api/asyncapi.yaml` (`/docs/asyncapi.yaml`).
- REST Action Submission (`POST /api/matches/:id/action`) enforces the same authorization (JWT or Player Secret) and Fog-of-War redaction as `/ws`.
- Internal operator routes (`/internal/admin/ab-tests`, `/internal/broadcast/reload`) are hidden from public OpenAPI schemas.

## Related References

- Runtime sequencing: [[Runtime-Sequence-Diagram]]
- Architecture overview: [[Architecture-and-Protocol-Overview]]
- Database model: [[Database-ERD]]
- Go SDK: [[Go-SDK-and-CLI]]
