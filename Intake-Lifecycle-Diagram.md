# Intake Lifecycle Diagram

Task lifecycle used by maintainers and agents for roadmap alignment, triage, and throughput.

Canonical sources:
- [`backlog/tasks`](https://github.com/phalanxduel/phalanxduel/tree/main/backlog/tasks)
- [`docs/agents/triage-labels.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/agents/triage-labels.md)
- [`docs/agents/backlog-best-practices.md`](https://github.com/phalanxduel/phalanxduel/blob/main/docs/agents/backlog-best-practices.md)

Audience: maintainers and contributors
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid (Issue & Backlog Lifecycle)

```mermaid
flowchart LR
    A[needs-triage / intake] --> B[ready-for-agent or ready-for-human]
    A -->|clarification needed| N[needs-info]
    N --> A
    A -->|out of scope| W[wontfix]
    B --> C[In Progress]
    C --> D[In Review / Verification]
    D --> E[Done]
    D -->|changes requested| C
    B -->|retriage| A
```

## Priority Overlay

- `P0` core gameplay break or production outage
- `P1` major feature or significant defect
- `P2` improvement or non-blocking enhancement

## Related References

- Process page: [[Roadmap-and-Task-Intake]]
- Audience roadmap: [[Roadmap-Now-Next-Later]]
