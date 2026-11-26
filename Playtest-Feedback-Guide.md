# Playtest Feedback Guide

How to provide useful feedback for gameplay, balance, and UX during early
project phases.

Canonical sources:
- [Canonical rules](https://github.com/phalanxduel/phalanxduel/blob/main/docs/gameplay/rules.md)
- [Backlog tasks](https://github.com/phalanxduel/phalanxduel/tree/main/backlog/tasks)
- [Issue templates](https://github.com/phalanxduel/phalanxduel/tree/main/.github/ISSUE_TEMPLATE)
- [Briefing (site)](https://phalanxduel.com/learn/getting-started/)
- [Quick Reference (site)](https://phalanxduel.com/quick-reference/)
Audience: playtesters, players, contributors
Last verified: 2026-11-26

## Where To Submit Feedback

- Bugs: [Bug Report template](https://github.com/phalanxduel/phalanxduel/issues/new?template=bug_report.yml)
- Features/rules ideas: [Feature Request template](https://github.com/phalanxduel/phalanxduel/issues/new?template=feature_request.yml)
- Balance feedback: [Balance Proposal template](https://github.com/phalanxduel/phalanxduel/issues/new?template=balance_proposal.yml)

## What Makes Feedback Actionable

Include:

- Match setup (hosted/local, browser, timestamp, mode: PvP/Bot/Spectator)
- Steps to reproduce (numbered and exact)
- Expected vs actual behavior
- Rule references when relevant (stable `PD-RULE-*` identifiers from `docs/gameplay/rules.md`)
- Screenshots or console/network snippets if available

## Playtest Report Template

```md
### Session Context
- Environment:
- Build/branch:
- Players:
- Mode:
- Match ID (if available):

### Scenario
1. ...
2. ...
3. ...

### Observed Outcome
- ...

### Expected Outcome
- ...

### Impact
- blocker | major | minor

### Evidence
- screenshot/log link(s)
```

## Feedback Categories

- Balance: damage scaling, suit interactions, pacing
- UX clarity: turn state, targeting affordances, error messaging
- Reliability: reconnect/disconnect, match state continuity, invalid state transitions

## Next Steps After Submission

- Maintainers triage with priority and area labels
- Follow-up questions may be posted on the issue
- Accepted work is tracked in roadmap/backlog docs

Roadmap context: [[Roadmap-Now-Next-Later]]
