---
status: accepted
date: 2026-12-22
decision-makers: LeLe maintainer
---

# 0014 — Third-party trademarks in names and logos

## Context and Problem Statement

`lele-docker`, `lele-kubernetes`, `lele-terraform`, and `lele-aws` contain trademarks that belong to other organizations.
Should they keep these names, and what may their logos show?

The owners' published policies, read on 2026-12-22, are strict:

- **AWS:** do not "hyphenate AWS Marks with any other words" or use them in product names or logos
  ([section 7](https://aws.amazon.com/trademark-guidelines/)). Plain-text descriptive use is accepted (section 13).
- **Kubernetes:** a trademark "should not be used as part of your product name", hyphenated, or placed in a logo
  ([The Linux Foundation](https://www.linuxfoundation.org/legal/trademark-usage)).
- **Terraform:** no HashiCorp trademarks in a product name, and no HashiCorp design elements in a logo
  ([HashiCorp](https://hashicorp.com/en/trademark-policy)).
- **Docker:** no marks in the title of a program or product
  ([Docker](https://www.docker.com/legal/trademark-guidelines/)). A reply from Docker relayed in
  [moby/moby#26556](https://github.com/moby/moby/issues/26556) accepts repository names of the form `xyz-Docker`.

We found no statement in these policies on whether an educational repository counts as a product.
This record is the maintainer's reading of the policies, not legal advice.

## Decision Drivers

- Learners should understand what a repository teaches from its name.
- Nobody should think that LeLe is an official or endorsed project.
- The fix should be proportionate to a free, educational project with one maintainer.

## Considered Options

1. Keep the four names, add independence notices, and remove third-party marks from the logos.
2. Rename only `lele-aws`, for example to `lele-cloud`.
3. Rename `lele-aws`, `lele-kubernetes`, and `lele-terraform`, for example to `lele-cloud`, `lele-orchestration`, and `lele-iac`.

## Decision Outcome

Chosen option: "Keep the four names", because they describe the subject taught, and the notices and neutral logos address
the main source of confusion. The rules for new repositories are in the [naming conventions](../conventions/naming.md).

### Consequences

- Good, because names stay clear and existing links keep working.
- Good, because the logos no longer contain third-party names or a symbol similar to the Kubernetes wheel.
- Bad, because a strict reading of the AWS, Linux Foundation, and HashiCorp policies does not allow these names. An owner may
  ask for a rename, and renaming later costs more than renaming now.

## More Information

Review this decision if a trademark owner contacts the project, if LeLe starts to offer paid learning experiences, or if a
policy changes. Naming pattern: [ADR-0002](0002-hybrid-repository-strategy-and-naming.md).
