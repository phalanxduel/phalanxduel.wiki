# Roadmap and Task Intake

Canonical task list is currently `phalanx/docs/TASKS.md`.

Use this page to define how work enters and moves through the project.

## Intake Rules

1. Every non-trivial change starts with an issue.
1. Issues must include acceptance criteria.
1. Use built-in templates in `phalanx/.github/ISSUE_TEMPLATE` and keep base
   labels (`needs-triage` + template label) intact.
1. Add priority (`P0`, `P1`, `P2`) and area labels (`engine`, `server`,
   `client`, `shared`, `docs`, `ops`) during triage.
1. Link related rule IDs when gameplay behavior changes.

## Priority Guide

- `P0`: broken core gameplay, data loss, production outage
- `P1`: major feature work or significant bug affecting normal dev/testing
- `P2`: improvements, refactors, and non-blocking enhancements

## Suggested Workflow States

- `intake`
- `ready`
- `in progress`
- `in review`
- `done`

## Current Template Types

- Bug Report
- Feature / Rule Proposal
- Balance Proposal

## Ownership Norms

- One owner per issue/PR.
- Keep PR size small enough for same-day review when possible.
- If blocked for more than 1 day, post an update on the issue.

## Good First Tasks (for new contributors)

- Add tests for uncovered rule edge cases.
- Improve error messages and recovery paths in client/server.
- Tighten docs where setup/debugging confusion occurred.

## Weekly Maintenance

- Review stale issues and close/retag.
- Reconfirm `P0` and `P1` priorities.
- Convert `docs/TASKS.md` items into trackable issues if missing.
