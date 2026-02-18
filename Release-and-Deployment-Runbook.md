# Release and Deployment Runbook

Canonical deployment details: `phalanx/docs/DEPLOYMENT.md`.

This page defines a release checklist for maintainers.

## Pre-Release Checklist

- [ ] `pnpm lint`
- [ ] `pnpm typecheck`
- [ ] `pnpm test`
- [ ] `pnpm schema:check`
- [ ] `pnpm rules:check`
- [ ] Confirm docs updated for behavior/rule changes
- [ ] Confirm no known P0 gameplay bugs open

## Local Container Smoke

```bash
cd ~/github.com/just3ws/phalanx
docker build -t phalanx .
docker run -p 3001:3001 phalanx
curl http://localhost:3001/health
```

## Fly Deploy Flow

```bash
fly deploy
```

Post-deploy checks:

- `/health` returns `status: ok`
- App is reachable over HTTPS
- Basic create/join/play flow works

## Rollback Plan

1. Identify last known good deploy image/revision.
1. Redeploy last known good revision.
1. Verify `/health` and smoke flow.
1. Open incident issue with root cause and remediation plan.

## Secrets and Safety

- Keep OTLP and auth material in Fly secrets only.
- Do not commit token-bearing env files.
