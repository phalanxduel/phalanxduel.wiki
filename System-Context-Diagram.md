# System Context Diagram

High-level context map of users, clients, runtime systems, and external dependencies.

Canonical sources:
- [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`server/src/match.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match.ts)
- [`server/src/db/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/db/schema.ts)
- [`docs/architecture/c4/context.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/architecture/c4/context.md)

Audience: developers, architects, technical evaluators
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid (C4-style Context)

```mermaid
flowchart LR
    Player[Player]
    Spectator[Spectator]
    Agent[AI Agent / Bot]
    Operator[Maintainer / Operator]

    PlayApp[React Web Client]
    GoCLI[Go CLI - duel-cli]
    SwiftApp[SwiftUI Client]
    MCP[MCP Server]
    AdminApp[Admin Cockpit]
    GameServer[Fastify Game Server + Engine]
    SiteDocs[Official Website & Library]
    Wiki[GitHub Wiki]
    GitHub[GitHub Repositories]
    Postgres[(Postgres DB)]
    OTel[OTel Collector -> Jaeger & OpenObserve]

    Player --> PlayApp
    Player --> GoCLI
    Player --> SwiftApp
    Spectator --> PlayApp
    Agent --> MCP
    Operator --> AdminApp

    PlayApp <--> GameServer
    GoCLI <--> GameServer
    SwiftApp <--> GameServer
    MCP <--> GameServer
    AdminApp <--> GameServer

    GameServer --> Postgres
    GameServer --> OTel

    Player --> SiteDocs
    Operator --> Wiki
    Operator --> GitHub
    Wiki --> GitHub
    SiteDocs --> GitHub
```

## Related References

- Interactive C4 explorer: [phalanxduel.com/library/architecture/](https://phalanxduel.com/library/architecture/)
- Container view: [[Container-Architecture-Diagram]]
- Runtime interaction: [[Runtime-Sequence-Diagram]]
- API map: [[API-Surface-Diagram]]
