---
status: accepted
date: 2026-12-20
decision-makers: LeLe maintainer
---

# 0011 — Repository creation and work-in-progress limit

Supersedes [ADR-0004](0004-repository-creation-and-implementation-order.md).

## Context and Problem Statement

[ADR-0004](0004-repository-creation-and-implementation-order.md) allowed at most one active technology repository per
quarter. A new one could start only when the previous one had levels `00` to `02` complete.

That rule assumed a slow writing pace. In practice, `lele-docker` reached levels `00` to `02` in most topics within days,
and only the first guided project is left before its milestone. Under ADR-0004, `lele-kubernetes`, `lele-aws`, and
`lele-terraform` would wait for months although writing is no longer the bottleneck.

The real limits are different:

- **Review and verification time.** Every command is run by the maintainer before publication.
- **Maintenance.** Each repository adds version churn: Kubernetes ships about three minor releases a year,
  and AWS services and Terraform providers change continuously.
- **Design.** A repository without an approved proposal (topics, tools, local environment, costs) would force decisions
  to be invented while writing.

## Decision Drivers

- Sustainable scope for one maintainer with about 10–15 hours per week.
- Learning priorities: Docker, Kubernetes, AWS, Terraform, Git and GitHub, AI, CNAPP and Security.
- Every published repository must give learners a clear path, even before its lessons exist.
- Avoid abandoned, half-written repositories.

## Considered Options

1. Keep ADR-0004: one active technology repository per quarter.
2. Remove the limit: write levels `00` to `02` of every new repository in parallel.
3. Separate repository creation from content work: create scaffolds once a proposal is approved,
   and limit how many repositories have content in progress at the same time.

## Decision Outcome

Chosen option: **3**, because it makes the next repositories visible now while keeping review and maintenance
within the maintainer's capacity.

- **A technology repository is created only after its proposal is approved.** The proposal defines topics, tools,
  the local learning environment, and any cloud costs.
- **Creating a repository means publishing its phase 0 scaffold:** README with the topic table, repository ADRs,
  CI, topic folders, and an outline of levels `00` to `02` that lists the planned lessons.
  Empty lesson files and placeholder pages are not allowed.
- **Work-in-progress limit: at most two technology repositories with content in progress at the same time.**
  A repository is "in progress" from its first lesson pull request until levels `00` to `02` are complete in every topic
  that plans them. Another repository starts content only when one of the two reaches that point.
- **Content order follows the learning priorities:** `lele-docker` and `lele-kubernetes` take the two slots first,
  then `lele-aws` and `lele-terraform`. Scaffolds may be published in any order once their proposals are approved.
- **Catalog and roadmap.** This clarifies [ADR-0009](0009-progress-without-maturity-labels.md): the
  [catalog](../../CATALOG.md) lists a repository only once at least one level is available.
  Scaffolded repositories appear in the [roadmap](../../ROADMAP.md).
- **Kept from ADR-0004:** `.github` and `lele-playground` came first, then `lele-docker`. Git and GitHub basics
  live in `lele-docker/01-containers/00-prerequisites` instead of a separate `lele-git` repository for now.

### Consequences

- Good, because learners and visitors see the full path of the next subjects early.
- Good, because the limit counts real work in progress instead of calendar quarters.
- Good, because proposals come before structure, so no decision is invented while scaffolding.
- Bad, because a scaffolded repository has no lessons for a while, which is the problem ADR-0004 tried to avoid.
  Mitigation: the level outline gives it a clear path, and the catalog does not list it until a level is available.
- Bad, because three scaffolds add CI, Dependabot, and link-check upkeep before they hold content.
  This is accepted; the shared workflow from [ADR-0010](0010-reusable-workflows-in-organization-repository.md) keeps it small.
- Revisit if a repository with content in progress has no merged lesson for eight weeks:
  then no new repository starts content until it moves again.
- Revisit Git placement if Git material outgrows a prerequisite section.

## More Information

- Supersedes [ADR-0004](0004-repository-creation-and-implementation-order.md).
- Clarifies [ADR-0009](0009-progress-without-maturity-labels.md).
