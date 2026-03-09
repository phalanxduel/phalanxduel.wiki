# Container Architecture Diagram

Container-level component map for runtime and package boundaries.

Canonical sources:
- [`README.md` workspace packages](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`engine/src/turns.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)
- [`shared/src/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
Audience: developers and maintainers
Last verified: 2026-03-09

## Mermaid (C4-style Container View)

```mermaid
flowchart LR
    Browser[Browser]
    Postgres[(Postgres DB)]
    Sentry[Sentry]
    OTel[OTel Collector]

    subgraph Monorepo[phalanxduel monorepo]
        Client[@phalanxduel/client]
        Server[@phalanxduel/server]
        Engine[@phalanxduel/engine]
        Shared[@phalanxduel/shared]
    end

    Browser --> Client
    Client <--> Server
    Server --> Engine
    Server --> Shared
    Client --> Shared
    Engine --> Shared

    Server --> Postgres
    Server --> Sentry
    Server --> OTel
```

## Notes

- `@phalanxduel/engine` is deterministic business logic with no transport concerns.
- `@phalanxduel/shared` owns schema contracts and shared types.
- `@phalanxduel/server` is transport and orchestration authority for match state.

## Related References

- Context map: [[System-Context-Diagram]]
- Runtime flow: [[Runtime-Sequence-Diagram]]
- Data model: [[Database-ERD]]
