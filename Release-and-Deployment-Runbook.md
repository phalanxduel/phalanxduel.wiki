# Release and Deployment Runbook

Release checklist and deployment sanity checks for maintainers.

Canonical source:
- [deploy-fly.sh](https://github.com/phalanxduel/phalanxduel/blob/main/scripts/release/deploy-fly.sh)
- [fly.toml](https://github.com/phalanxduel/phalanxduel/blob/main/fly.toml)
Audience: maintainers
Last verified: 2026-03-08

## Pre-Release Checklist

- [ ] `pnpm lint`
- [ ] `pnpm typecheck`
- [ ] `pnpm test`
- [ ] `pnpm schema:check`
- [ ] `pnpm rules:check`
- [ ] Docs updated for behavior/rule changes
- [ ] No unresolved P0 gameplay issues

## Local Container Smoke

```bash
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

1. Identify last known good deploy revision
2. Redeploy last known good revision
3. Verify `/health` and smoke flow
4. Open incident issue with remediation plan

## Secrets and Safety

- Keep OTLP and auth material in Fly secrets only
- Do not commit token-bearing env files
