# Repository Layout Convention

Every `lele-*` learning repository follows this layout. Consistency lets learners move between repositories without relearning navigation.

## Top level

```text
lele-<subject>/
├── README.md              # Overview, prerequisites, topic index, how to run
├── AGENTS.md              # Instructions for AI coding agents
├── LICENSE                # MIT (code)
├── LICENSE-DOCS           # CC BY 4.0 (educational content)
├── .editorconfig
├── .markdownlint.jsonc
├── docs/
│   └── adr/               # Decisions specific to this repository (MADR)
├── <NN>-<topic>/          # One folder per topic, ordered
│   ├── 00-prerequisites/
│   ├── 01-beginner/
│   ├── 02-intermediate/
│   ├── 03-advanced/
│   ├── 04-expert/
│   ├── 05-real-world-projects/
│   └── interview/         # Technical interview questions for this topic
└── .github/workflows/     # docs-quality (calls the shared workflow) and repository-specific checks
```

Community files (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, issue and pull request templates) are inherited
from the organization [`.github`](https://github.com/lele4all/.github) repository. Do not copy them into each repository.

## Levels are applied per topic

Levels live **inside each topic**, not at the repository root ([ADR-0005](../adr/0005-learning-content-structure.md)).
A topic may skip levels that do not apply; it must never invent new ones.

| Level | Learner outcome |
| --- | --- |
| `00-prerequisites` | Has the tools and background knowledge to start |
| `01-beginner` | Understands core concepts and completes first hands-on tasks |
| `02-intermediate` | Uses the technology in everyday professional work |
| `03-advanced` | Handles production concerns: security, performance, reliability |
| `04-expert` | Understands internals and makes architecture-level trade-offs |
| `05-real-world-projects` | Delivers a complete project in a realistic environment |

## Inside a level

```text
01-beginner/
├── README.md       # Learning objectives, expected outcomes, estimated time
├── <lesson>.md     # Explanations and commented examples
├── exercises/      # Guided exercises with solutions in <details> blocks
└── challenges/     # Requirements and acceptance criteria, no initial solution
```

## Projects

Every project folder contains:

- `README.md` with problem statement, how to run, and expected results.
- **Engineering Decisions:** problem, selected technology, alternatives, trade-offs, reasons, limitations, future improvements.
- Architecture diagrams in Mermaid (C4 context and container at minimum).
- **Interview Talking Points:** how to present the project in a technical interview.
- Automated tests appropriate to the project.
- Cost notes and cleanup steps if real cloud resources are used.
