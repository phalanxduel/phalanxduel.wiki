# Telemetry Pipeline Diagram

Evidence-based map of server observability export paths.

Canonical sources:
- [`server/src/instrument.ts`](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/instrument.ts)
- [`otel-collector-console.yaml`](https://github.com/phalanxduel/phalanxduel/blob/main/otel-collector-console.yaml)
- [`bin/maint/run-otel-console.sh`](https://github.com/phalanxduel/phalanxduel/blob/main/bin/maint/run-otel-console.sh)
Audience: maintainers, platform contributors
Last verified: 2026-03-09

## Mermaid (Runtime Telemetry Paths)

```mermaid
flowchart LR
    App[Fastify Server]
    Sentry[Sentry SDK]
    OTelExporter[OTLP Trace and Metric Exporters]
    Collector[Local OTel Collector]
    DebugOut[Debug Exporter Stdout]
    FileLog[logs/server.log file tail]

    App --> Sentry
    App --> OTelExporter
    OTelExporter --> Collector
    FileLog --> Collector
    Collector --> DebugOut
```

## Notes

- Sentry initialization is gated by `SENTRY__SERVER__SENTRY_DSN`.
- OTLP exporters are enabled when `OTEL_EXPORTER_OTLP_ENDPOINT` is present.
- Local collector receives OTLP traces/metrics and tails `logs/server.log` for logs.

## Related References

- Troubleshooting runbook: [[Observability-and-Debugging]]
- Runtime flow: [[Runtime-Sequence-Diagram]]
