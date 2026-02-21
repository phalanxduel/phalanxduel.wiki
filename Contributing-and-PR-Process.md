# Contributing and PR Process

Contributor workflow for implementation, docs, and review quality.

Canonical sources:
- [CONTRIBUTING.md](https://github.com/phalanxduel/phalanxduel/blob/main/docs/CONTRIBUTING.md)
- [README.md](https://github.com/phalanxduel/phalanxduel/blob/main/README.md)
- [PULL_REQUEST_TEMPLATE.md](https://github.com/phalanxduel/phalanxduel/blob/main/.github/PULL_REQUEST_TEMPLATE.md)
Audience: contributors and maintainers
Last verified: 2026-02-19

## Before You Start

1. Review open issues and current backlog priorities.
2. Choose or create one issue per non-trivial change.
3. Keep branch scope focused to one issue when possible.

Issue templates:

- [Bug report](https://github.com/phalanxduel/phalanxduel/blob/main/.github/ISSUE_TEMPLATE/bug_report.yml)
- [Feature request](https://github.com/phalanxduel/phalanxduel/blob/main/.github/ISSUE_TEMPLATE/feature_request.yml)
- [Balance proposal](https://github.com/phalanxduel/phalanxduel/blob/main/.github/ISSUE_TEMPLATE/balance_proposal.yml)

## Branch Naming

- `feat/<issue-id>-short-topic`
- `fix/<issue-id>-short-topic`
- `chore/<issue-id>-short-topic`

## Definition of Done

- Behavior covered by tests
- Relevant docs updated
- Rule/test mapping updated when rules change
- All CI gates pass locally
- PR description explains user-visible impact

## PR Checklist

- [ ] Linked issue in PR description
- [ ] Scope is focused and reviewable
- [ ] Local gates pass
- [ ] Tests added/updated for behavior changes
- [ ] Docs/wiki updates included when behavior changed

## CI Contract (Exact Commands)

Run these commands explicitly:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm schema:check
pnpm rules:check
```

## Review Expectations

- Author keeps PR current and responds quickly to feedback
- Reviewer focuses on correctness, regressions, and test coverage
- Merge only when checks pass and required feedback is addressed
