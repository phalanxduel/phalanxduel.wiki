# Architecture Decision Log

ADR-style decision tracking for project-level technical and process choices.

Canonical sources:
- [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
- [DECISIONS.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/DECISIONS.md)
Audience: maintainers and contributors
Last verified: 2026-03-09

## ADR Template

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

- `phalanxduel.site` already handles player-facing content
- `README` already covers quick start

Decision:

- Position wiki as audience-oriented handbook and runbook layer
- Keep canonical technical contracts in the `phalanx` repository docs

Consequences:

- Less duplication across repos
- Faster onboarding for contributors and external evaluators
