# Learning Path: Containers to Cloud

From running your first container to provisioning cloud infrastructure as code.
This path follows LeLe's learning priorities and grows as each repository is published.

## Who it is for

Developers with basic programming knowledge who want to build, package, deploy, and operate applications professionally.

## Sequence

```mermaid
flowchart LR
    git["Git and GitHub basics<br/>(lele-docker/01-containers/00-prerequisites)"] --> docker["Docker<br/>(lele-docker)"]
    docker --> k8s["Kubernetes<br/>(lele-kubernetes)"]
    k8s --> aws["AWS<br/>(lele-aws)"]
    aws --> tf["Terraform<br/>(lele-terraform)"]
```

| Step | Repository | Recommended levels | Environment |
| --- | --- | --- | --- |
| 1. Git and GitHub basics | [`lele-docker` → `01-containers/00-prerequisites`](https://github.com/lele4all/lele-docker/tree/main/01-containers/00-prerequisites) | 00 | Local |
| 2. Docker | [`lele-docker`](https://github.com/lele4all/lele-docker) | 01–02 | Local (Docker) |
| 3. Kubernetes | `lele-kubernetes` | 01–02 | Local (Kind, Minikube) |
| 4. AWS | [`lele-aws`](https://github.com/lele4all/lele-aws) | 01–02 | Local AWS emulator, no account; real AWS from level 03 with cost notes |
| 5. Terraform | `lele-terraform` | 01–02 | Docker provider first, no cloud account; AWS on a local emulator from level 03, real AWS with cost notes |

Steps without a published repository are listed so you can see where the path leads.
Check the [catalog](../../CATALOG.md) for what is available today.

## Expected outcome

At the end of this path you can containerize an application, run it on Kubernetes, and provision the AWS infrastructure
it needs with Terraform, while explaining your decisions in an interview.
