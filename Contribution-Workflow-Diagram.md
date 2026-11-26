# Contribution Workflow Diagram

Focused flow for issue-driven contribution, verification, and delivery.

Canonical sources:
- [`CONTRIBUTING.md`](https://github.com/phalanxduel/phalanxduel/blob/main/CONTRIBUTING.md)
- [`AGENTS.md`](https://github.com/phalanxduel/phalanxduel/blob/main/AGENTS.md)
- [`PR template`](https://github.com/phalanxduel/phalanxduel/blob/main/.github/PULL_REQUEST_TEMPLATE.md)

Audience: contributors and maintainers
Applies to version: v1.6.0
Last verified: 2026-11-26
Reconfirm by: 2027-02-24

## Mermaid (Issue to Delivery)

```mermaid
flowchart LR
    A[Pick Backlog task or GitHub issue] --> B{Contributor type}
    B -->|External contributor| B1[Fork / create focused branch]
    B -->|Maintainer / agent default| B2[Single-threaded commit on main]
    B1 --> C[Implement minimal scoped change]
    B2 --> C
    C --> D[Run local gates: pnpm check]
    D --> E[Update docs, tests & Backlog status]
    E --> F{Delivery path}
    F -->|External PR| G[Open pull request -> review -> merge]
    F -->|Direct main| H[Push & verify CI green]
    G -->|changes requested| C
```

## Local Gates (Game Repo)

```bash
pnpm check                 # Runs verify:quick (build, lint, typecheck) + test:run:all
pnpm qa:playthrough:verify # Playability gate before UI changes
```

If the change touches `../site`, also run:

```bash
cd ../site
./bin/pipeline test
```

## Related References

- Process details: [[Contributing-and-PR-Process]]
- Daily engineering loop: [[Run-and-Test-Playbook]]
