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
| 2027-03-31 | [`lele-docker`](https://github.com/lele4all/lele-docker) | Topics `01-containers` to `04-docker-compose` at levels 00–02, Git basics in `01-containers/00-prerequisites`, and the first guided project |
| 2027-04-23 | [`lele-kubernetes`](https://github.com/lele4all/lele-kubernetes) | Topics `01-cluster-basics` to `05-packaging-and-delivery` at levels 00–02 on Kind, and the guided project that deploys the LeLe Shop catalog service |

The ecosystem foundation (`lele-playground` and `.github`) is complete.

Reaching `lele-docker` level 02 closes the **first milestone**. After it, external pull requests are accepted
([ADR-0008](docs/adr/0008-contribution-model.md)).

## Next: scaffolds

Each repository is scaffolded once its proposal is approved. Content follows the work-in-progress limit above.

| Repository | Proposal | Scaffold | Content |
| --- | --- | --- | --- |
| [`lele-kubernetes`](https://github.com/lele4all/lele-kubernetes) — Kind first, Minikube best effort | Approved | Published | In progress: `01-cluster-basics` levels 00–02 available (see Now and the [catalog](CATALOG.md)) |
| `lele-aws` — local emulation first; real AWS with cost notes | To write | After approval | When a content slot is free |
| `lele-terraform` — local providers before real cloud | To write | After approval | When a content slot is free |

## Later (not scheduled)

1. `lele-ai` — LLMs, RAG, agents, AI-assisted engineering.
2. `lele-cnapp` / `lele-devsecops` — cloud-native security.
3. `lele-architecture` — system design and case studies, growing alongside the technology repositories.
4. Integrated e-commerce project — combines the repositories above; host repository to be decided.

## Out of scope for now

- A documentation website (plain Markdown is enough; [ADR-0006](docs/adr/0006-documentation-tooling-and-diagrams.md)).
- Monetization features.
- Repositories for technologies outside the current priorities.
