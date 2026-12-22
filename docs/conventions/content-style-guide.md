# Content Style Guide

## Language and tone

- Write in **English**, in a clear and direct style. Prefer short sentences and active voice.
- Address the learner as "you". Avoid jargon before it is explained.
- Be accessible without removing technical depth.

## Every lesson

1. **Learning objectives** — what the learner will be able to do.
2. **Explanation** — the concept, why it matters, and where it is used in practice.
3. **Example** — runnable and commented.
4. **Exercise** — something to do, with a hidden solution.
5. **Further reading** — official documentation first.

## Code and commands

- Every command and code sample must have been executed by the author.
- Pin tool and image versions in examples (`postgres:17`, not `postgres:latest`).
- Show expected output when it helps the learner confirm success.
- Never include real secrets. Use obviously fake values and `.env.example` files.

## Exercises and challenges

- **Exercises** guide the learner step by step. Put solutions inside `<details><summary>Solution</summary>...</details>`.
- **Challenges** give requirements and acceptance criteria only. Reference solutions, if any, live in a separate `solutions/` folder.

## Cloud and cost

- Prefer local alternatives first (Docker Compose, Kind, Minikube, and the local AWS emulator from [ADR-0013](../adr/0013-local-aws-emulation.md)).
- When real cloud resources are used, add a **Cost** note with an estimate and a **Cleanup** section.

## Diagrams

- Use Mermaid so diagrams render on GitHub and are reviewable as text.
- Use C4 notation (context, container, component) for architecture views; sequence diagrams for interactions.

## Interview preparation

- Explain the reasoning behind answers, not just the answers.
- Include follow-up questions an interviewer is likely to ask.

## Attribution and AI

- Credit third-party sources and respect their licenses.
- AI-assisted content is allowed but must be reviewed and validated by a human before publication.
