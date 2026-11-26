# Diagram Index

Focused visual references for high-context navigation across the wiki.

Canonical sources:
- [State machine source](https://github.com/phalanxduel/phalanxduel/blob/main/engine/src/state-machine.ts)
- [Server runtime entry](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/app.ts)
- [Match orchestration](https://github.com/phalanxduel/phalanxduel/blob/main/server/src/match.ts)

Audience: developers, reviewers, technical evaluators
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Player, Partner & Investor Overviews (Auto-Generated)

- [Interactive Groma C4 Architecture Map](https://phalanxduel.com/library/architecture/) — Live drill-down C4 explorer covering systems, containers, and components
- [Interactive Documentation & Visual Library](https://phalanxduel.com/library/) — Live SPA featuring **For Players** (match lifecycle, combat cascade, ways to play, competitive loop), **Platform & Investor Overview**, Database ERD, System Topology, Package DAG, and Fastify API Directory
- [Audience Diagrams Source (`AUDIENCE_DIAGRAMS.md`)](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/AUDIENCE_DIAGRAMS.md) — Canonical Mermaid source in the game repository

## Diagram Freshness & Version Matrix

Every curated wiki diagram carries three machine-checked header fields:
- `Applies to version:` — target release tag (must match `../game/package.json` on minor/major bumps)
- `Last verified:` — ISO date (`YYYY-MM-DD`) when the diagram was audited against canonical source code
- `Reconfirm by:` — ISO expiration/reconfirmation date (default **+90 days**, or immediately on a minor/major release)

Run `./bin/check-diagram-freshness` in the wiki repo to audit version drift and upcoming/past reconfirmation dates.

| Diagram | Scope | Applies to | Last Verified | Reconfirm By | Canonical Source(s) |
| --- | --- | --- | --- | --- | --- |
| [[System-Context-Diagram]] | Clients, server, DB, OTel | `v1.6.0` | `2026-11-26` | `2027-02-24` | `server/src/app.ts`, `docs/architecture/c4/context.md` |
| [[Container-Architecture-Diagram]] | Runtime containers & ports | `v1.6.0` | `2026-11-26` | `2027-02-24` | `server/src/app.ts`, `Dockerfile`, `docker-compose.yml` |
| [[State-Machine-Diagram]] | Canonical engine phases | `v1.6.0` (rules `v3.0`) | `2026-11-26` | `2027-02-24` | `engine/src/state-machine.ts` |
| [[Match-Lifecycle-Diagram]] | Actor, TTLs, reconnect, ledger | `v1.6.0` | `2026-11-26` | `2027-02-24` | `server/src/match.ts`, `server/src/match-actor.ts` |
| [[Match-Bootstrap-Sequence-Diagram]] | Create/join handshake | `v1.6.0` | `2026-11-26` | `2027-02-24` | `server/src/ws-handler.ts`, `server/src/routes/matchmaking.ts` |
| [[Runtime-Sequence-Diagram]] | WS/REST action & reconnect loop | `v1.6.0` | `2026-11-26` | `2027-02-24` | `server/src/match.ts`, `engine/src/turns.ts` |
| [[API-Surface-Diagram]] | Public REST + `/ws` routes | `v1.6.0` | `2026-11-26` | `2027-02-24` | `server/src/routes/*.ts`, `server/src/app.ts` |
| [[Database-ERD]] | Postgres schema & ledger | `v1.6.0` | `2026-11-26` | `2027-02-24` | `server/src/db/schema.ts` |
| [[Telemetry-Pipeline-Diagram]] | OTel -> Jaeger & OpenObserve | `v1.6.0` | `2026-11-26` | `2027-02-24` | `server/src/instrument.ts`, `client/src/telemetry.ts` |
| [[Contribution-Workflow-Diagram]] | Delivery & local gates | `v1.6.0` | `2026-11-26` | `2027-02-24` | `CONTRIBUTING.md`, `AGENTS.md` |
| [[Intake-Lifecycle-Diagram]] | Triage labels & Backlog states | `v1.6.0` | `2026-11-26` | `2027-02-24` | `docs/agents/triage-labels.md`, `backlog/tasks/` |

## Recommended Reading Order

1. [[System-Context-Diagram]]
2. [[Container-Architecture-Diagram]]
3. [[State-Machine-Diagram]]
4. [[Match-Lifecycle-Diagram]]
5. [[Match-Bootstrap-Sequence-Diagram]]
6. [[Runtime-Sequence-Diagram]]
7. [[API-Surface-Diagram]]
8. [[Database-ERD]]
9. [[Telemetry-Pipeline-Diagram]]
10. [[Technical-Tutorial]]
