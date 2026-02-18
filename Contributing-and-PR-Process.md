# Contributing and PR Process

This page defines the collaboration process not fully covered in the code docs.

## Before You Start

1. Check open issues and `docs/TASKS.md` in `phalanx`.
1. If no issue exists, create one before coding.
1. Keep one branch focused on one issue.

Issue forms are already defined in `phalanx/.github/ISSUE_TEMPLATE`:

- `bug_report.yml`
- `feature_request.yml`
- `balance_proposal.yml`

## Branch Naming

- `feat/<issue-id>-short-topic`
- `fix/<issue-id>-short-topic`
- `chore/<issue-id>-short-topic`

Examples:

- `feat/142-combat-log-events`
- `fix/155-reinforcement-deadlock`

## Definition of Done

- Behavior covered by tests
- All CI gates pass locally
- Rule/test mapping updated if rules changed
- Docs updated when behavior changes
- PR description explains user-visible impact

## Pull Request Checklist

- [ ] Linked issue in PR description
- [ ] Scope is focused and reviewable
- [ ] `pnpm lint typecheck test schema:check rules:check` passes
- [ ] Added/updated tests for behavior change
- [ ] Added screenshots/log snippets if UI/network behavior changed
- [ ] Updated relevant docs/wiki pages

PR template is canonical at `phalanx/.github/PULL_REQUEST_TEMPLATE.md`.

## Labels In Use

Current issue templates auto-apply:

- Bug: `bug`, `needs-triage`
- Feature/rule proposal: `enhancement`, `needs-triage`
- Balance proposal: `balance`, `needs-triage`

Recommended additional labels for maintainers:

- Priority: `P0`, `P1`, `P2`
- Area: `engine`, `server`, `client`, `shared`, `docs`, `ops`

## CI Contract

From `phalanx/.github/workflows/ci.yml`, PRs to `main` must pass:

- `pnpm lint`
- `pnpm typecheck`
- `pnpm test`
- `pnpm schema:check`
- `pnpm rules:check`

## Review Expectations

- Author keeps PR up to date and responds quickly to feedback.
- Reviewer prioritizes correctness, regressions, and missing tests.
- Merge only when checks pass and required feedback is addressed.
