# Contribution Workflow Diagram

Focused flow for issue-driven contribution and review.

Canonical sources:
- [CONTRIBUTING.md](https://github.com/phalanxduel/phalanxduel/blob/main/CONTRIBUTING.md)
- [PR template](https://github.com/phalanxduel/phalanxduel/blob/main/.github/PULL_REQUEST_TEMPLATE.md)
Audience: contributors and maintainers
Last verified: 2026-11-26

## Mermaid (Issue to Merge)

```mermaid
flowchart LR
    A[Pick or create issue] --> B[Create focused branch]
    B --> C[Implement minimal scoped change]
    C --> D[Run local gates]
    D --> E[Update docs and tests]
    E --> F[Open pull request]
    F --> G{Review outcome}
    G -->|changes requested| C
    G -->|approved| H[Merge]
```

## Local Gates (Game Repo)

```bash
pnpm check:quick
pnpm test
```

If the change touches `../site`, also run:

```bash
cd ../site
./bin/pipeline test
```

## Related References

- Process details: [[Contributing-and-PR-Process]]
- Daily engineering loop: [[Run-and-Test-Playbook]]
