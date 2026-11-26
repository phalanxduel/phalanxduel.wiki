# Observability and Debugging

Practical troubleshooting runbook for contributors.

Canonical sources:
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [`pnpm otel:console` runner](https://github.com/phalanxduel/phalanxduel/blob/main/bin/maint/run-otel-console.sh)
- [Collector config](https://github.com/phalanxduel/phalanxduel/blob/main/otel-collector-console.yaml)
- [Server instrumentation](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/instrument.ts)
Audience: developers and maintainers
Last verified: 2026-11-26

## Pipeline Diagram

- [[Telemetry-Pipeline-Diagram]]

## Local Observability Stack (`otel-collector -> [OpenObserve, Jaeger]`)

Native apps report OTLP to `http://127.0.0.1:4318` (containers use `http://host.docker.internal:4318`), routing distributed traces to **Jaeger** (`https://jaeger.localhost`) and longitudinal analytics/RUM to **OpenObserve** (`https://o2.localhost`).

For quick standalone stdout inspection without backends:

```bash
pnpm otel:console
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 pnpm dev:server
```

Stop stack:

```bash
# In the collector terminal: Ctrl+C
# If running as a dockerized collector:
docker stop phalanx-otel-console
```

## Debug Checklist

1. Verify server health: `curl http://localhost:3001/health`
2. Reproduce with minimal noise and clear timestamps
3. Confirm request/WS event path in logs and spans
4. Validate state transitions with targeted tests when rule-related
5. Add regression tests before merge

```mermaid
flowchart LR
    A[Health check] --> B[Reproduce issue]
    B --> C[Inspect logs and spans]
    C --> D{Rule or phase related}
    D -->|yes| E[Validate against state machine and tests]
    D -->|no| F[Trace transport or infra path]
    E --> G[Add regression test]
    F --> G
```

## Common Failure Patterns

- Reconnect loop: server unavailable or `/ws` path mismatch
- Rules-check failure: docs/FSM drift (`pnpm rules:check`)
- Schema-check failure: schema source changed without regenerated artifacts

## Escalate Quickly If

- Match progression deadlocks
- Divergent state appears between participants
- Health checks fail in deployed environment
