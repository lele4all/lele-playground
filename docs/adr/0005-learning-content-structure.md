---
status: accepted
date: 2026-12-20
decision-makers: LeLe maintainer
---

# 0005 — Learning content structure

## Context and Problem Statement

LeLe defines six levels (`00-prerequisites` to `05-real-world-projects`). They can be applied per repository or per topic.
Interview material and integrated projects also need a home.

## Decision Outcome

- **Levels are applied per topic inside each repository**, not as the repository's top-level folders.
  A topic may skip levels that do not apply.
- **Interview preparation:** technical questions live in each repository, next to the topic.
  System design interviews live in `lele-architecture`. Algorithms and behavioral interviews are deferred; no dedicated repository for now.
- **Integrated projects** use one shared, fictional **e-commerce** domain, so context accumulates across projects.
  The host repository is decided when the first integrated project starts.

### Consequences

- Good, because learners can study one topic end-to-end without jumping across the repository.
- Good, because one domain reduces explanation effort and lets later projects extend earlier ones.
- Bad, because a deep topic tree is longer to navigate; each topic README must index its levels.
