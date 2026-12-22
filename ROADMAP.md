# Roadmap

This roadmap is **indicative**. LeLe has one primary maintainer with about 10–15 hours per week,
so scope is deliberately small and dates may move.

## Rules that shape the roadmap

These rules come from [ADR-0011](docs/adr/0011-repository-creation-and-work-in-progress-limit.md).

- **A repository is created only after its proposal is approved.** It starts as a scaffold: README, ADRs, CI,
  topic folders, and an outline of levels `00` to `02` with the planned lessons.
- **At most two technology repositories have content in progress at the same time.** Another one starts content
  only when one of them completes levels `00` to `02`.
- **Content order follows the learning priorities:** Docker, Kubernetes, AWS, Terraform, Git and GitHub, Artificial Intelligence, CNAPP and Security.
- **Git basics are taught inside `lele-docker/01-containers/00-prerequisites`**, not in a separate repository, for now.

## Now

| Target | Repository | Scope |
| --- | --- | --- |
| 2027-04-23 | [`lele-kubernetes`](https://github.com/lele4all/lele-kubernetes) | Topics `01-cluster-basics` to `05-packaging-and-delivery` at levels 00–02 on Kind, and the guided project that deploys the LeLe Shop catalog service |

## Done

| Date | Repository | Scope |
| --- | --- | --- |
| 2026-12-20 | `.github` and [`lele-playground`](https://github.com/lele4all/lele-playground) | Ecosystem foundation: community files, ADRs, catalog, conventions |
| 2026-12-20 | [`lele-docker`](https://github.com/lele4all/lele-docker) | **First milestone** (target was 2027-03-31): topics `01-containers` to `04-docker-compose` at levels 00–02, Git basics in `01-containers/00-prerequisites`, and the catalog service guided project, with green CI |

Closing the first milestone opens external pull requests ([ADR-0008](docs/adr/0008-contribution-model.md)); see the
[contribution guide](https://github.com/lele4all/.github/blob/main/CONTRIBUTING.md).
It also frees a content slot under the work-in-progress limit: `lele-kubernetes` keeps one, and the other is
available to the next approved proposal. New `lele-docker` content beyond level 02, such as
`05-container-security`, continues without taking a slot.

## Next: scaffolds

Each repository is scaffolded once its proposal is approved. Content follows the work-in-progress limit above.

| Repository | Proposal | Scaffold | Content |
| --- | --- | --- | --- |
| [`lele-kubernetes`](https://github.com/lele4all/lele-kubernetes) — Kind first, Minikube best effort | Approved | Published | Levels 00–02 available in all five topics, with the guided project (see the [catalog](CATALOG.md)); first milestone close pending |
| [`lele-aws`](https://github.com/lele4all/lele-aws) — local AWS emulator first ([ADR-0013](docs/adr/0013-local-aws-emulation.md)); real AWS from level 03 with cost notes | Approved | Published | Takes the slot `lele-docker` freed; first milestone target 2027-07-31 |
| [`lele-terraform`](https://github.com/lele4all/lele-terraform) — Docker provider first, local AWS emulator, then real AWS with cost notes | Approved | Published | When `lele-kubernetes` frees its slot (about May 2027); first milestone target 2027-07-30 |

## Later (not scheduled)

1. `lele-ai` — LLMs, RAG, agents, AI-assisted engineering.
2. `lele-cnapp` / `lele-devsecops` — cloud-native security.
3. `lele-architecture` — system design and case studies, growing alongside the technology repositories.
4. Integrated e-commerce project — combines the repositories above; host repository to be decided.

## Out of scope for now

- A documentation website (plain Markdown is enough; [ADR-0006](docs/adr/0006-documentation-tooling-and-diagrams.md)).
- Monetization features.
- Repositories for technologies outside the current priorities.
