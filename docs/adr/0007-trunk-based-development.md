---
status: accepted
date: 2026-12-20
decision-makers: LeLe maintainer
---

# 0007 — Trunk-based development

## Context and Problem Statement

The Master Prompt allows GitFlow or trunk-based development according to project needs.

## Decision Outcome

All LeLe repositories use **trunk-based development**: `main` is always publishable and changes arrive through short-lived branches and pull requests.
Commit messages follow Conventional Commits.

### Consequences

- Good, because a single maintainer does not pay the overhead of `develop` and release branches.
- Good, because learners see a simple, modern workflow.
- Bad, because there are no release branches; if a repository later needs versioned releases, it uses tags.
