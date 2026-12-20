---
status: accepted
date: 2026-12-20
decision-makers: LeLe maintainer
---

# 0001 — Record architecture decisions with MADR

## Context and Problem Statement

LeLe is a long-term ecosystem maintained mostly by one person, with AI assistants contributing. Decisions must be visible,
reviewable, and stable, so that neither humans nor AI agents change them silently. Where should decisions be recorded and in which format?

## Decision Drivers

- Decisions must be readable on GitHub without extra tooling.
- AI agents must be able to find and respect them.
- Ecosystem-wide and repository-specific decisions differ in scope.

## Considered Options

1. MADR files in `docs/adr/`, with ecosystem decisions in `lele-playground`.
2. All decisions in `lele-architecture`.
3. Decisions in a wiki or in issues.

## Decision Outcome

Chosen option: **1**.

- Ecosystem-wide ADRs live in `lele-playground/docs/adr/`.
- Each repository keeps its own decisions in `docs/adr/`.
- `lele-architecture` holds case studies and system design material, not the ecosystem's ADRs.
- Format: [MADR](https://adr.github.io/madr/), file names `NNNN-short-title.md`.

### Consequences

- Good, because decisions are versioned with the content they govern.
- Good, because `AGENTS.md` can point agents to one place.
- Bad, because ecosystem ADRs and architecture teaching material are in different repositories; the README of each links to the other.
