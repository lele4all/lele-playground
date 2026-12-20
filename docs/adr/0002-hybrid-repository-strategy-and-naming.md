---
status: accepted
date: 2026-12-20
decision-makers: LeLe maintainer
---

# 0002 — Hybrid repository strategy and naming

## Context and Problem Statement

LeLe covers many technologies. A single monorepo would grow without limit; fully independent repositories would be hard to navigate.

## Considered Options

1. One monorepo for everything.
2. Fully independent repositories with no central entry point.
3. Hybrid: a central entry repository plus independent repositories per subject.

## Decision Outcome

Chosen option: **3 — hybrid**.

- GitHub organization: `lele4all`.
- `lele-playground` is the central entry point.
- Technology and subject repositories: `lele-<subject>`.
- Cross-cutting repositories, such as `lele-architecture`, cover architecture and system design.
- Every repository name starts with `lele-`, **except** the organization `.github` repository.
  GitHub requires that exact name to apply default community files and the organization profile.

### Consequences

- Good, because each subject can evolve, be versioned, and be starred independently.
- Good, because community files and templates are maintained once in `.github`.
- Bad, because cross-repository consistency needs conventions and checks; see [repository layout](../conventions/repository-layout.md).
