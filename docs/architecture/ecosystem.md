# Ecosystem Architecture

How the LeLe repositories fit together. Diagrams use Mermaid flowcharts with C4 notation and colors
([ADR-0006](../adr/0006-documentation-tooling-and-diagrams.md)).

## System context

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Student or professional learning by doing"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Curates content and decisions"])

    subgraph org["GitHub organization lele4all"]
        playground["<b>lele-playground</b><br/>[Software System]<br/>Catalog, learning paths, roadmap, ecosystem ADRs"]
        dotgithub["<b>.github</b><br/>[Software System]<br/>Community files and templates"]
        tech["<b>Technology repositories</b><br/>[Software System]<br/>One per subject, e.g. lele-docker"]
        arch["<b>lele-architecture</b><br/>[Software System]<br/>System design and case studies"]
    end

    local["<b>Local environment</b><br/>[External System]<br/>Docker Compose, Kind, Minikube, AWS Emulator"]
    cloud["<b>Cloud providers</b><br/>[External System]<br/>AWS first; Azure and GCP later"]

    learner -- "Starts here" --> playground
    learner -- "Learns and practices" --> tech
    maintainer -- "Maintains" --> org
    playground -- "Links to" --> tech
    playground -- "Links to" --> arch
    tech -- "Runs exercises on" --> local
    tech -. "Optional, with cost notes" .-> cloud

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef system fill:#1168bd,color:#fff,stroke:#0b4884
    classDef external fill:#999999,color:#fff,stroke:#6b6b6b
    class learner,maintainer person
    class playground,dotgithub,tech,arch system
    class local,cloud external
```

## Repository responsibilities and dependencies

```mermaid
flowchart TB
    dotgithub[".github<br/>community files, templates"]
    playground["lele-playground<br/>navigation, conventions, ecosystem ADRs"]
    docker["lele-docker"]
    k8s["lele-kubernetes"]
    aws["lele-aws"]
    tf["lele-terraform"]
    arch["lele-architecture<br/>system design, case studies"]
    shop["Integrated e-commerce project"]

    dotgithub -. "inherited by" .-> playground
    dotgithub -. "inherited by" .-> docker
    playground -- "conventions and catalog" --> docker
    docker --> k8s --> aws --> tf
    arch -. "design references" .-> shop
    docker --> shop
    k8s --> shop
    aws --> shop
    tf --> shop
```

| Repository | Owns | Must not contain |
| --- | --- | --- |
| `.github` | Community health files, issue and PR templates, organization profile, reusable workflows | Learning content |
| `lele-playground` | Catalog, learning paths, roadmap, conventions, ecosystem-wide ADRs | Technology tutorials |
| `lele-<subject>` | Learning content for one subject, its projects, its own ADRs | Copies of other repositories' content |
| `lele-architecture` | System design, case studies, interview-level architecture | Technology tutorials |

## Dependency rules

- `lele-playground` links to every repository; other repositories link back only to the playground and to their direct prerequisites.
- A technology repository never copies content from another; it links to it.
- Conventions change only in `lele-playground` and through an ADR.
