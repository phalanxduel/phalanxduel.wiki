# Observability and Debugging

Canonical telemetry contract: `phalanx/docs/OBSERVABILITY.md`.

Use this page as a practical debug runbook.

## Local Observability Stack

```bash
cd ~/github.com/just3ws/phalanx
pnpm otel:up
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 pnpm dev:server
```

Tools:

- Jaeger: `http://localhost:16686`
- Prometheus: `http://localhost:9090`
- Grafana: `http://localhost:3000`

Stop:

```bash
pnpm otel:down
```

## Debug Checklist

1. Verify server health: `curl http://localhost:3001/health`.
1. Reproduce once with clean logs.
1. Confirm request/WS event path in logs and spans.
1. Validate resulting state transition in engine tests if rule-related.
1. Add regression test before merge.

## Common Failure Patterns

- Client reconnect loop: server not running or WS endpoint mismatch.

- Rules-check failure: rule IDs changed without test plan/test references.

- Schema-check failure: schema source changed without regenerated artifacts.

## When to Escalate

Create a high-priority issue when:

- Match progression deadlocks
- State divergence appears between players
- Production health checks fail
