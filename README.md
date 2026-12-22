# LeLe Playground

<p align="center">
  <img src="docs/assets/lele-playground-logo.png" alt="lele-playground logo: an open book drawn as a network of nodes above building blocks with a play button, with the text lele-playground, Let's Learn!" width="280">
</p>

**LeLe = Let's Learn.**

LeLe is an open-source educational ecosystem created to help students and technology professionals learn technology
through practice, build real-world engineering skills, and succeed in technical interviews. Each technology has its own
repository with progressive levels, from prerequisites to real-world projects, plus hands-on exercises, challenges, and
interview questions focused on understanding, not memorization.

**lele-playground is your starting point.** Here you will find how LeLe works, the learning paths, the catalog of all
repositories, the roadmap, and how to contribute.

*Learn by doing. Build by practicing. Grow by sharing.*

## What you will find in LeLe

- **Structured learning paths** that move from prerequisites to expert topics.
- **Practical exercises and challenges** with clear acceptance criteria.
- **Real-world projects** that simulate professional engineering environments.
- **Professional practices:** testing, CI/CD, security, architecture decisions, and documentation.
- **Interview preparation** focused on reasoning, not memorization.

## Start here

| If you want to... | Go to |
| --- | --- |
| See every available repository | [Catalog](CATALOG.md) |
| Follow a guided sequence of topics | [Learning paths](docs/learning-paths/README.md) |
| Know what is coming next | [Roadmap](ROADMAP.md) |
| Understand the goals of LeLe | [Vision](docs/vision.md) |
| Learn how repositories are organized | [Repository layout](docs/conventions/repository-layout.md) |
| See how the ecosystem fits together | [Ecosystem architecture](docs/architecture/ecosystem.md) |
| Read the decisions behind LeLe | [Architecture Decision Records](docs/adr/README.md) |
| Contribute or ask a question | [Contributing](https://github.com/lele4all/.github/blob/main/CONTRIBUTING.md) |

All documentation is indexed in [docs/README.md](docs/README.md).

## How every learning repository is structured

Each topic progresses through the same levels:

| Level | Purpose |
| --- | --- |
| `00-prerequisites` | What you need before starting |
| `01-beginner` | Core concepts and first hands-on steps |
| `02-intermediate` | Everyday professional usage |
| `03-advanced` | Production concerns: security, performance, reliability |
| `04-expert` | Internals, trade-offs, and architecture-level decisions |
| `05-real-world-projects` | Complete projects that combine everything |

## Learning environment

LeLe prefers **free and local** environments: Docker Compose, Kind, Minikube, and a local AWS emulator ([ADR-0013](docs/adr/0013-local-aws-emulation.md)).
When real cloud resources are required, the material states the expected cost and includes cleanup steps.

## Using AI assistants

AI assistants are welcome as learning and contribution tools. Instructions for AI coding agents live in [AGENTS.md](AGENTS.md).

## License

- Code: [MIT License](LICENSE)
- Educational content and documentation: [Creative Commons Attribution 4.0 International](LICENSE-DOCS)
