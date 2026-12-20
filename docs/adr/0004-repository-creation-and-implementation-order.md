---
status: superseded by ADR-0011
date: 2026-12-20
decision-makers: LeLe maintainer
---

# 0004 — Repository creation rule and implementation order

> Superseded by [ADR-0011](0011-repository-creation-and-work-in-progress-limit.md) on 2026-12-20.
> The one-repository-per-quarter rule no longer applies.

## Context and Problem Statement

The vision lists more than 25 possible repositories. The maintainer has about 10–15 hours per week.
Creating repositories faster than they can be filled produces empty, abandoned projects.

## Decision Drivers

- Sustainable scope for one maintainer.
- Learning priorities: Docker, Kubernetes, AWS, Terraform, Git and GitHub, AI, CNAPP and Security.
- Git is a practical prerequisite for everything else.

## Decision Outcome

- Implementation order: `.github` and `lele-playground` first, then `lele-docker`.
- Git and GitHub basics live in `lele-docker/00-prerequisites` instead of a separate `lele-git` repository for now.
- **At most one active technology repository per quarter.** A new technology repository starts only when the previous one has levels `00` to `02` complete.

### Consequences

- Good, because every published repository is useful on day one.
- Good, because the roadmap is predictable.
- Bad, because some subjects wait a long time. This is accepted.
- Revisit Git placement if Git material outgrows a prerequisite section.
