# Architecture Decision Log

Use this page for short ADR-style entries. Keep each decision explicit and dated.

## Template

```md
### ADR-YYYYMMDD-<short-name>
Date: YYYY-MM-DD
Status: Proposed | Accepted | Superseded

Context:
- What problem are we solving?

Decision:
- What we chose.

Consequences:
- Tradeoffs and follow-up work.

Links:
- PR(s), issue(s), docs.
```

## Current Decisions

### ADR-20260218-wiki-role

Date: 2026-02-18  
Status: Accepted

Context:

- `phalanx-site` already handles player-facing content.
- `README` already covers quick start.

Decision:

- Position wiki as developer handbook: process, runbooks, and team conventions.

Consequences:

- Less duplication across repos.
- Faster onboarding for contributors doing implementation work.
