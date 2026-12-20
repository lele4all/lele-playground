---
status: accepted
date: 2026-12-20
decision-makers: LeLe maintainer
---

# 0010 — Reusable workflows in the organization repository

## Context and Problem Statement

The `docs-quality` workflow (Markdown lint and link check) was copied into `.github` and `lele-playground`.
`lele-docker` would make a third copy. Every fix or action update would then be made three times, and copies drift.

## Decision Drivers

- One maintainer with limited time: a change should be made once.
- Consistent checks across repositories.
- Avoid abstractions that only one repository needs.

## Considered Options

1. Keep a copy of each workflow in every repository.
2. Reusable workflows (`workflow_call`) in the organization `.github` repository, called at `@main`.
3. Reusable workflows called at a release tag or commit SHA.

## Decision Outcome

Chosen option: **2**.

- A workflow moves to `lele4all/.github` as a reusable workflow once a **third** repository needs it.
  `reusable-docs-quality.yml` is the first one.
- Callers reference it at `@main`. Workflows that only one or two repositories need stay local
  (for example the container checks in `lele-docker`).
- Lint configuration files (`.markdownlint.jsonc`, `lychee.toml`) stay in each repository, because they are small
  and some settings are repository-specific.
- The reusable workflow keeps pinning third-party actions by commit SHA.

### Consequences

- Good, because a fix or Dependabot update in `.github` reaches every repository at once.
- Good, because each repository's workflow file shrinks to its triggers and one `uses:` line.
- Bad, because a broken change on `.github` `main` breaks the checks of every caller. Mitigation: `.github` runs the
  workflow on its own pull requests, by local path, before merge.
- Bad, because `@main` is not immutable. This is acceptable while every caller and the workflow belong to the same
  maintainer. Revisit and switch to tags or SHAs when external maintainers can merge into `.github`.

## More Information

- [Reusing workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows) in the GitHub documentation.
- Related: [ADR-0011](0011-repository-creation-and-work-in-progress-limit.md), which supersedes ADR-0004.
