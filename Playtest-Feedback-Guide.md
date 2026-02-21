# Playtest Feedback Guide

How to provide useful feedback for gameplay, balance, and UX during early
project phases.

Canonical sources:
- [TASKS.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/TASKS.md)
- [RULES.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/RULES.md)
- [Issue templates](https://github.com/phalanxduel/phalanxduel/tree/main/.github/ISSUE_TEMPLATE)
Audience: playtesters, players, contributors
Last verified: 2026-02-19

## Where To Submit Feedback

- Bugs: [Bug Report template](https://github.com/phalanxduel/phalanxduel/issues/new?template=bug_report.yml)
- Features/rules ideas: [Feature Request template](https://github.com/phalanxduel/phalanxduel/issues/new?template=feature_request.yml)
- Balance feedback: [Balance Proposal template](https://github.com/phalanxduel/phalanxduel/issues/new?template=balance_proposal.yml)

## What Makes Feedback Actionable

Include:

- Match setup (hosted/local, browser, timestamp)
- Steps to reproduce (numbered and exact)
- Expected vs actual behavior
- Rule references when relevant (PHX-* IDs)
- Screenshots or console/network snippets if available

## Playtest Report Template

```md
### Session Context
- Environment:
- Build/branch:
- Players:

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
