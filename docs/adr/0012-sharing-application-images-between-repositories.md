---
status: accepted
date: 2026-12-20
decision-makers: LeLe maintainer
---

# 0012 — Sharing application images between repositories

## Context and Problem Statement

LeLe uses one e-commerce domain, the LeLe Shop, across repositories. Its first service, the catalog service, is written
and containerized in [`lele-docker`](https://github.com/lele4all/lele-docker/tree/main/04-docker-compose/02-intermediate/guided-project).
[`lele-kubernetes`](https://github.com/lele4all/lele-kubernetes) deploys the same service, and later repositories
(`lele-aws`, the integrated project) will too. Each consumer needs the application without copying its code, and
learners need a version that does not change under their lessons.

`lele-docker` [ADR-0005](https://github.com/lele4all/lele-docker/blob/main/docs/adr/0005-container-ci-checks-and-image-scanning.md)
says no image is pushed to a registry before its advanced levels, so a decision is needed at the ecosystem level.

## Decision Drivers

- One source of truth for each application: fixes are made once.
- Learners and CI in consumer repositories must get the same, unchanging application.
- Free for a public open-source project.
- Supply-chain safety: consumers must be able to verify what they run.

## Considered Options

1. Copy the application source into every repository that uses it.
2. Consumers build the image from a pinned Git tag of the owning repository.
3. The owning repository publishes versioned images to GitHub Container Registry, and consumers pin them.

## Decision Outcome

Chosen option: **3**, because it is how teams share services in practice, it keeps consumer CI fast, and GitHub
Container Registry (GHCR) is free for public images.

- **Ownership:** the repository that holds an application's source owns its image. `lele-docker` owns the catalog service
  until the host repository of the integrated project is decided.
- **Name:** `ghcr.io/lele4all/lele-shop-<service>`, starting with `ghcr.io/lele4all/lele-shop-catalog`.
- **Publishing:** only from a release workflow in the owning repository, triggered by a semantic version tag
  (`catalog-v1.0.0`). It builds `linux/amd64` and `linux/arm64`, scans the image with the same pinned Trivy as the
  rest of CI, and pushes the version tag. Images are public. There is no `latest` tag.
- **Consuming:** consumers pin the version tag **and** the digest (`lele-shop-catalog:1.0.0@sha256:…`). A new version
  reaches a consumer only through a reviewed pull request there.
- **Learner fallback:** every consumer lesson also shows how to build the image locally from the owning repository,
  so nothing depends on the registry being reachable.
- **Exception to `lele-docker` ADR-0005:** that repository amends its ADR-0005 when it adds the release workflow. The
  rest of its rule stays: lessons do not push images before the advanced levels.

### Consequences

- Good, because the catalog service has one codebase, and every repository runs the exact same bytes.
- Good, because digests make the supply chain verifiable, which later lessons on image signing can build on.
- Bad, because consumers depend on another repository's release. Pinned digests mean a bad release never reaches them on its own.
- Bad, because the owning repository gains a release workflow with write access to packages. It runs only on tags,
  with `packages: write` limited to that job.

## More Information

- [Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) in the GitHub documentation.
- Related: [ADR-0005](0005-learning-content-structure.md) (one e-commerce domain), [ADR-0011](0011-repository-creation-and-work-in-progress-limit.md).
