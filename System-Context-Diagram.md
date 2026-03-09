# System Context Diagram

High-level context map of users, runtime systems, and external dependencies.

Canonical sources:
- [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`server/src/match.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match.ts)
- [`server/src/db/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/db/schema.ts)
Audience: developers, architects, technical evaluators
Last verified: 2026-03-09

## Mermaid (C4-style Context)

```mermaid
flowchart LR
    Player[Player]
    Spectator[Spectator]
    Contributor[Contributor]

    PlayApp[Play Web App]
    GameServer[Game Server]
    SiteDocs[Official Website]
    Wiki[Wiki]
    GitHub[GitHub Repositories]
    Postgres[(Postgres DB)]
    Sentry[Sentry]
    OTel[OTel Collector Local]

    Player --> PlayApp
    Spectator --> PlayApp
    PlayApp <--> GameServer

    GameServer --> Postgres
    GameServer --> Sentry
    GameServer --> OTel

    Player --> SiteDocs
    Contributor --> Wiki
    Contributor --> GitHub
    Wiki --> GitHub
    SiteDocs --> GitHub
```

## Related References

- Container view: [[Container-Architecture-Diagram]]
- Runtime interaction: [[Runtime-Sequence-Diagram]]
- API map: [[API-Surface-Diagram]]
