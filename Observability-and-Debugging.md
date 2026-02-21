# Observability and Debugging

Practical troubleshooting runbook for contributors.

Canonical source:
- [OBSERVABILITY.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/OBSERVABILITY.md)
Audience: developers and maintainers
Last verified: 2026-02-19

## Local Observability Stack

```bash
pnpm otel:up
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 pnpm dev:server
```

Tools:

- Jaeger: `http://localhost:16686`
- Prometheus: `http://localhost:9090`
- Grafana: `http://localhost:3000`

Stop stack:

```bash
pnpm otel:down
```

## Debug Checklist

1. Verify server health: `curl http://localhost:3001/health`
2. Reproduce with minimal noise and clear timestamps
3. Confirm request/WS event path in logs and spans
4. Validate state transitions with targeted tests when rule-related
5. Add regression tests before merge

## Common Failure Patterns

- Reconnect loop: server unavailable or `/ws` path mismatch
- Rules-check failure: rule IDs changed without mapping/test updates
- Schema-check failure: schema source changed without regenerated artifacts

## Escalate Quickly If

- Match progression deadlocks
- Divergent state appears between participants
- Health checks fail in deployed environment
