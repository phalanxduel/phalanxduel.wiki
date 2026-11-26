# Telemetry Pipeline Diagram

Evidence-based map of Phalanx Duel's OpenTelemetry-native observability pipeline.

Canonical sources:
- [`server/src/instrument.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/instrument.ts)
- [`client/src/instrument.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/client/src/instrument.ts)
- [`docs/system/TECHNOLOGY_AND_OBSERVABILITY_CATALOG.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/TECHNOLOGY_AND_OBSERVABILITY_CATALOG.md)
Audience: maintainers, platform contributors
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid (Runtime Telemetry Paths)

```mermaid
flowchart LR
    Client[Web Client RUM]
    Server[Fastify + WS Server]
    Admin[Admin Cockpit]
    Collector[OTel Collector :4318 / :4317]
    Jaeger[Jaeger Distributed Traces]
    OpenObserve[OpenObserve Logs & Analytics]

    Client -->|OTLP/HTTP| Collector
    Server -->|OTLP/HTTP| Collector
    Admin -->|OTLP/HTTP| Collector
    Collector --> Jaeger
    Collector --> OpenObserve
```

## Notes

- All active apps emit OTLP traces, metrics, and logs to the host collector (`http://127.0.0.1:4318` natively; `http://host.docker.internal:4318` from containers).
- Legacy Sentry and LGTM (Grafana/Tempo/Loki) backends have been completely retired in favor of **otel-collector -> [OpenObserve, Jaeger]**.

## Related References

- Troubleshooting runbook: [[Observability-and-Debugging]]
- Runtime flow: [[Runtime-Sequence-Diagram]]
- Interactive Library Topology: [phalanxduel.com/library/](https://phalanxduel.com/library/)
