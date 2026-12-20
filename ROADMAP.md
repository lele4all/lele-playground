# Roadmap

This roadmap is **indicative**. LeLe has one primary maintainer with about 10–15 hours per week,
so scope is deliberately small and dates may move.

## Rules that shape the roadmap

- **One active technology repository at a time.** A new one starts only when the previous one has levels `00` to `02` complete
  ([ADR-0004](docs/adr/0004-repository-creation-and-implementation-order.md)).
- **Order follows the learning priorities:** Docker, Kubernetes, AWS, Terraform, Git and GitHub, Artificial Intelligence, CNAPP and Security.
- **Git basics are taught inside `lele-docker/01-containers/00-prerequisites`**, not in a separate repository, for now.

## Now

| Target | Repository | Scope |
| --- | --- | --- |
| 2027-03-31 | [`lele-docker`](https://github.com/lele4all/lele-docker) | Topics `01-containers` to `04-docker-compose` at levels 00–02, Git basics in `01-containers/00-prerequisites`, and the first guided project |

The ecosystem foundation (`lele-playground` and `.github`) is complete.

Reaching `lele-docker` level 02 closes the **first milestone**. After it, external pull requests are accepted
([ADR-0008](docs/adr/0008-contribution-model.md)).

## Later (not scheduled)

Each item starts only when the previous technology repository satisfies the creation rule.

1. `lele-kubernetes` — Kind and Minikube first.
2. `lele-aws` — LocalStack first; real AWS usage with cost notes.
3. `lele-terraform` — local providers and LocalStack before real cloud.
4. `lele-ai` — LLMs, RAG, agents, AI-assisted engineering.
5. `lele-cnapp` / `lele-devsecops` — cloud-native security.
6. `lele-architecture` — system design and case studies, growing alongside the technology repositories.
7. Integrated e-commerce project — combines the repositories above; host repository to be decided.

## Out of scope for now

- A documentation website (plain Markdown is enough; [ADR-0006](docs/adr/0006-documentation-tooling-and-diagrams.md)).
- Monetization features.
- Repositories for technologies outside the current priorities.
