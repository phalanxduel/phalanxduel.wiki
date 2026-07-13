# Intake Lifecycle Diagram

Task lifecycle used by maintainers for roadmap alignment and throughput.

Canonical source:
- [Backlog tasks](https://github.com/phalanxduel/phalanxduel/tree/main/backlog/tasks)
Audience: maintainers and contributors
Last verified: 2026-03-09

## Mermaid (Issue Lifecycle)

```mermaid
flowchart LR
    A[intake] --> B[ready]
    B --> C[in progress]
    C --> D[in review]
    D --> E[done]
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
