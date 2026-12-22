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
| 2027-07-31 | [`lele-aws`](https://github.com/lele4all/lele-aws) | First milestone: levels 00–02 on a local AWS emulator, in the content slot freed by `lele-docker` |

## Done

| Date | Repository | Scope |
| --- | --- | --- |
| 2026-12-20 | `.github` and [`lele-playground`](https://github.com/lele4all/lele-playground) | Ecosystem foundation: community files, ADRs, catalog, conventions |
| 2026-12-20 | [`lele-docker`](https://github.com/lele4all/lele-docker) | **First milestone** (target was 2027-03-31): topics `01-containers` to `04-docker-compose` at levels 00–02, Git basics in `01-containers/00-prerequisites`, and the catalog service guided project, with green CI |
| 2026-12-22 | [`lele-kubernetes`](https://github.com/lele4all/lele-kubernetes) | **First milestone** (target was 2027-04-23): topics `01-cluster-basics` to `05-packaging-and-delivery` at levels 00–02 on Kind, and the guided project that deploys the LeLe Shop catalog service with Helm and passes `helm test` in CI |
| 2026-12-22 | [`lele-terraform`](https://github.com/lele4all/lele-terraform) | **First milestone** (target was 2027-07-30): topics `01-terraform-basics` to `04-testing-and-quality` at levels 00–02, and the guided project that rebuilds the LeLe Shop catalog as tested modules, applied and destroyed in CI with Terraform and OpenTofu |

Closing a repository's first milestone opens it to external pull requests
([ADR-0008](docs/adr/0008-contribution-model.md)); see the
[contribution guide](https://github.com/lele4all/.github/blob/main/CONTRIBUTING.md).
It also frees a content slot under the work-in-progress limit. `lele-docker` freed the slot that `lele-aws` takes,
and `lele-kubernetes` freed the slot that `lele-terraform` used. `lele-terraform` closed its milestone too, and
`lele-ai` is the approved proposal that takes that slot. New content beyond level 02 in a finished repository, such as
`lele-docker/05-container-security`, continues without taking a slot.

## Next: scaffolds

Each repository is scaffolded once its proposal is approved. Content follows the work-in-progress limit above.

| Repository | Proposal | Scaffold | Content |
| --- | --- | --- | --- |
| [`lele-aws`](https://github.com/lele4all/lele-aws) — local AWS emulator first ([ADR-0013](docs/adr/0013-local-aws-emulation.md)); real AWS from level 03 with cost notes | Approved | Published | Takes the slot `lele-docker` freed; first milestone target 2027-07-31 |
| [`lele-ai`](https://github.com/lele4all/lele-ai) — applications that use language models, on a small local model first; hosted providers optional | Approved | Published | Takes the slot `lele-terraform` freed, once a local model passes the repository's model check; first milestone target 2027-02-28 |

## Later (not scheduled)

1. `lele-cnapp` / `lele-devsecops` — cloud-native security.
2. `lele-architecture` — system design and case studies, growing alongside the technology repositories.
3. Integrated e-commerce project — combines the repositories above; host repository to be decided.

## Out of scope for now

- A documentation website (plain Markdown is enough; [ADR-0006](docs/adr/0006-documentation-tooling-and-diagrams.md)).
- Monetization features.
- Repositories for technologies outside the current priorities.
