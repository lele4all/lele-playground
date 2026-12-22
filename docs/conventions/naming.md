# Naming Conventions

## Repositories

- Organization: `lele4all`.
- Pattern: `lele-<subject>`, lowercase, hyphen-separated, singular technology name (`lele-docker`, `lele-springboot`).
- Exception: the organization `.github` repository, whose name is required by GitHub ([ADR-0002](../adr/0002-hybrid-repository-strategy-and-naming.md)).

### Third-party trademarks

When a repository name contains a third-party trademark ([ADR-0014](../adr/0014-third-party-trademarks-in-names-and-logos.md)):

- Keep `lele-` first and the technology name last (`lele-docker`, never `docker-lele`).
- Add a `Trademarks` section to the README that says the project is independent and names the trademark owner.
- Keep the third-party name and any look-alike of its symbol out of the logo.
- Do not use the third-party name in a domain name or social media handle.

## Folders and files

- Lowercase, hyphen-separated: `02-networking`, `multi-stage-builds.md`.
- Ordered content uses a two-digit prefix: `01-`, `02-`, ...
- Level folders use the exact names `00-prerequisites` to `05-real-world-projects`.
- Root community files keep their conventional uppercase names (`README.md`, `LICENSE`, `AGENTS.md`).

## ADRs

- File name: `NNNN-short-title.md` with a four-digit sequence (`0007-trunk-based-development.md`).
- Numbers are never reused, even if an ADR is superseded.

## Branches and commits

- `main` is the trunk. Branches are short-lived: `docs/<topic>`, `feat/<topic>`, `fix/<topic>`, `ci/<topic>`.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/).
