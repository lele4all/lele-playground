# AGENTS.md

Instructions for AI coding agents (any provider) working in LeLe repositories.
Human contributors should read the [contribution guide](https://github.com/lele4all/.github/blob/main/CONTRIBUTING.md).

## Project context

- LeLe (Let's Learn) is an open-source educational ecosystem and a professional engineering portfolio.
- `lele-playground` is the entry point. Technology repositories follow the `lele-<subject>` naming pattern.
- Approved decisions are recorded as ADRs in [docs/adr/](docs/adr/README.md). Read them before proposing changes.

## Rules

1. **Write all repository content in English.**
2. **Do not change approved decisions silently.** If a task conflicts with an ADR, stop and explain the conflict and its impact.
3. **Inspect before proposing.** Never assume a repository's structure; read it first.
4. **Propose before implementing significant changes**, and work incrementally.
5. **Prefer free and local environments** (Docker Compose, Kind, Minikube, and a local AWS emulator per [ADR-0013](docs/adr/0013-local-aws-emulation.md)). If real cloud resources are needed, state expected costs and include cleanup steps.
6. **Do not add technologies, dependencies, or repositories that the task does not need.**
7. **Validate your work.** Run the relevant checks (see below). Never claim a command or test ran if it did not.
8. **Never commit secrets**, credentials, or personal data.
9. **Do not add maturity labels** (Planning, Beta, Stable, Deprecated).

## Content conventions

- Follow [docs/conventions/repository-layout.md](docs/conventions/repository-layout.md) for structure and levels `00`–`05`.
- Follow [docs/conventions/content-style-guide.md](docs/conventions/content-style-guide.md) for writing.
- Follow [docs/conventions/naming.md](docs/conventions/naming.md) for repositories, folders, and files.
- Diagrams are written in Mermaid using C4 notation where it fits.

## Workflow

- Trunk-based development: short-lived branches from `main`.
- Commit messages follow Conventional Commits (`docs:`, `feat:`, `fix:`, `ci:`, `chore:`).

## Checks in this repository

```bash
npx markdownlint-cli2 "**/*.md"
lychee --config lychee.toml --offline .
```

The `docs-quality` GitHub Actions workflow runs the same checks, including external links.

## Reporting

When you finish a task, summarize what changed, why, the files touched, the checks you ran with their results,
known limitations, and suggested next steps.
