---
status: accepted
date: 2026-12-20
decision-makers: LeLe maintainer
---

# 0006 — Documentation tooling and diagrams

## Context and Problem Statement

Documentation can be published as plain Markdown on GitHub or as a generated site (MkDocs, Docusaurus).
Diagrams can be images, generated files, or text.

## Considered Options

1. Plain Markdown rendered by GitHub, diagrams in Mermaid.
2. MkDocs Material site from day one.
3. Docusaurus site.

## Decision Outcome

Chosen option: **1**.

- Plain Markdown on GitHub. Adopt MkDocs Material only when navigation across repositories clearly requires it.
- Diagrams in Mermaid, using C4 notation for architecture views and sequence diagrams for interactions.
- Mermaid's native `C4Context` syntax is experimental and lays out poorly, so C4 views are drawn as Mermaid flowcharts that follow C4 notation (element type labels and the standard C4 colors).

### Consequences

- Good, because there is no build, hosting, or theme to maintain.
- Good, because diagrams are reviewable as text and render natively on GitHub.
- Bad, because cross-repository search and navigation are limited to GitHub features.
