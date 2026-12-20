---
status: accepted
date: 2026-12-20
decision-makers: LeLe maintainer
---

# 0003 — Licensing: MIT for code, CC BY 4.0 for content

## Context and Problem Statement

LeLe mixes source code and educational text. One license rarely fits both well.

## Decision Outcome

- Source code: **MIT License**, in `LICENSE`.
- Educational content and documentation: **Creative Commons Attribution 4.0 International**, in `LICENSE-DOCS`.
- Both files are present in every repository.

### Consequences

- Good, because both licenses are permissive, widely understood, and allow reuse in courses and companies.
- Good, because CC BY 4.0 requires attribution, which keeps LeLe credited when content is reused.
- Bad, because both licenses allow commercial reuse by third parties; any future monetization must add value beyond the open core.
- Third-party content keeps its own license and must be credited.
