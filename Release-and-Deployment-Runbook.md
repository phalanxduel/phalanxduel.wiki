# Release and Deployment Runbook

Release checklist and deployment sanity checks for maintainers.

Canonical sources:
- [Pipeline workflow](https://github.com/phalanxduel/phalanxduel/blob/main/.github/workflows/pipeline.yml)
- [Production Fly config](https://github.com/phalanxduel/phalanxduel/blob/main/fly.production.toml)
- [Deployment checklist](https://github.com/phalanxduel/phalanxduel/blob/main/docs/ops/deployment-checklist.md)
Audience: maintainers
Last verified: 2026-07-13

## Pre-Release Checklist

- [ ] `rtk pnpm check`
- [ ] `pnpm schema:check`
- [ ] `pnpm rules:check`
- [ ] `pnpm qa:playthrough:verify`
- [ ] Docs updated for behavior/rule changes
- [ ] No unresolved P0 gameplay issues

## Deploy Flow

```mermaid
flowchart LR
    A[Run pre-release checklist] --> B[Build and test immutable GHCR image]
    B --> C[Promote tested image to production]
    C --> D[Run health, readiness, and version checks]
    D --> E{Checks pass}
    E -->|yes| F[Release complete]
    E -->|no| G[Rollback to last known good compatible image]
    G --> D
```

## Local Container Smoke

```bash
docker build -t phalanx .
docker run -p 3001:3001 phalanx
curl http://localhost:3001/health
```

## Production Deploy Flow

Push the reviewed release commit to `main`. The canonical GitHub Actions pipeline builds and tests one GHCR image, then the production environment job promotes that exact image with `flyctl --local-only --image`.

Staging is retired and is not a release gate.

Post-deploy checks:

- `https://phalanxduel-production.fly.dev/health` returns `status: ok`, the expected version, and release SHA
- `https://phalanxduel-production.fly.dev/ready` returns `ready: true` and `database: ok`
- `https://play.phalanxduel.com` is reachable over HTTPS
- Basic create/join/play flow works

## Rollback Plan

1. Identify the last known good immutable image and confirm schema compatibility
2. Promote that image to the production app
3. Verify `/health` and smoke flow
4. Open incident issue with remediation plan

## Secrets and Safety

- Keep OTLP and auth material in Fly secrets only
- Do not commit token-bearing env files
- A Fly image rollback does not rewind schema or persisted gameplay data
