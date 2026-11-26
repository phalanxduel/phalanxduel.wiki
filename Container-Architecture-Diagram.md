# Container Architecture Diagram

Container-level component map for runtime and package boundaries.

Canonical sources:
- [`README.md` workspace packages](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [`server/src/app.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [`engine/src/turns.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/turns.ts)
- [`shared/src/schema.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/shared/src/schema.ts)
- [Interactive Groma C4 Architecture Map](https://phalanxduel.com/library/architecture/)
Audience: developers and maintainers
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid (C4-style Container View)

```mermaid
flowchart LR
    Browser[Web Browser]
    GoCLI[Go duel-cli]
    SwiftUI[macOS SwiftUI Client]
    Postgres[(Postgres DB)]
    OTel[OTel Collector :4318]
    Jaeger[Jaeger Traces]
    OpenObserve[OpenObserve RUM & Logs]

    subgraph Monorepo[phalanxduel monorepo]
        Client[@phalanxduel/client]
        Admin[@phalanxduel/admin]
        Server[@phalanxduel/server]
        Engine[@phalanxduel/engine]
        Shared[@phalanxduel/shared]
        MCP[@phalanxduel/mcp]
    end

    Browser --> Client
    Browser --> Admin
    Client <--> Server
    Admin <--> Server
    GoCLI <--> Server
    SwiftUI <--> Server
    MCP <--> Server
    Server --> Engine
    Server --> Shared
    Client --> Shared
    Engine --> Shared
    MCP --> Engine

    Server --> Postgres
    Server --> OTel
    Client --> OTel
    OTel --> Jaeger
    OTel --> OpenObserve
```

## Notes

- `@phalanxduel/engine` is pure, zero-I/O deterministic rules logic with no transport concerns.
- `@phalanxduel/shared` owns Zod schema contracts, SHA-256 hash helpers, and OpenAPI/AsyncAPI types.
- `@phalanxduel/server` is the authoritative Fastify + WebSocket actor backed by an append-only Postgres ledger.
- Telemetry flows through `otel-collector` to **Jaeger** (distributed traces) and **OpenObserve** (longitudinal analytics & RUM).
- For interactive drill-down across all systems, containers, and components, open the **[Interactive Groma C4 Map](https://phalanxduel.com/library/architecture/)**.

## Related References

- Interactive C4 explorer: [phalanxduel.com/library/architecture/](https://phalanxduel.com/library/architecture/)
- Context map: [[System-Context-Diagram]]
- Runtime flow: [[Runtime-Sequence-Diagram]]
- Data model: [[Database-ERD]]
