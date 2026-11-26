# Architecture Decision Log

ADR-style decision tracking for project-level technical and process choices.

Canonical sources:
- [ARCHITECTURE.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/ARCHITECTURE.md)
- [SITE_FLOW.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/SITE_FLOW.md)
- [DECISIONS.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/system/DECISIONS.md)
Audience: maintainers and contributors
Last verified: 2026-11-26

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

Links:

- [[Home]]
- [[Technical-Tutorial]]
- [[Project-Status]]

### ADR-20260309-continuity-first-context

Date: 2026-03-09
Status: Accepted

Context:

- A decision log without visible follow-through can look stale even when delivery is active
- Major March 2026 work across game/site/wiki was not explicitly connected in one historical thread

Decision:

- Add and maintain a date-stamped continuity timeline that maps decision -> execution -> outcome
- Surface continuity links from Home, Status, Roadmap, and ADR pages

Consequences:

- Better evaluator confidence: history now shows momentum instead of isolated entries
- Ongoing maintenance cost: update continuity entries when major work lands

Links:

- [[Project-Timeline-and-Continuity]]
- [[Project-Status]]
- [[Roadmap-Now-Next-Later]]

## Continuity Ledger (Decision -> Execution -> Outcome)

### 2026-02-18 Decision Baseline

- Decision: wiki as audience/runbook layer, canonical contracts remain in game/site repos
- Execution (2026-02-19): IA restructure, onboarding/status/roadmap expansion, source metadata coverage
- Outcome: cross-repo documentation became navigable and verifiable

### 2026-03-08 to 2026-03-09 Delivery Burst

- Execution in site repo: official tutorial, progression framing, battle calculator canonical alignment
- Execution in game repo: ladder and Elo foundation, auth/invite reliability, API proxy fixes
- Execution in wiki repo: diagram-first navigation plus system/process visual maps
- Outcome: continuity from rules and architecture decisions to user-facing and operational improvements
