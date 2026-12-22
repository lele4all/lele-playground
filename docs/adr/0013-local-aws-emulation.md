---
status: accepted
date: 2026-12-22
decision-makers: LeLe maintainer
---

# 0013 — Local AWS emulation

## Context and Problem Statement

LeLe teaches AWS without a cloud account until a learner chooses to use one. The Master Prompt names LocalStack as the
local AWS environment, and the roadmap said "LocalStack first". That changed in 2026:

- On 23 March 2026 LocalStack retired its Community image. `localstack/localstack:latest` now needs a personal account
  and an auth token, and the free Hobby plan is for non-commercial use by a single user
  ([pricing and packaging changes](https://blog.localstack.cloud/2026-upcoming-pricing-changes/)).
- On 11 November 2026 AWS released [AWS Emulator](https://aws.amazon.com/blogs/aws/test-your-applications-against-aws-locally-with-aws-emulator/),
  a free, open-source (CC0) local emulator that needs no account and aims to return the same results and errors as AWS.

`lele-aws` (from level `00`) and `lele-terraform` (from level `03`) both need an AWS endpoint on the learner's laptop and in CI.
One shared choice keeps learners on one tool and one setup.

## Decision Drivers

- Free and local first, with no account for the first levels (Master Prompt §11).
- Fidelity: learners should see the errors real AWS returns, not an emulator's approximations.
- CI must run on pull requests from forks, so it cannot depend on a token or a secret.
- LeLe may offer paid learning experiences later (Master Prompt §17); its tooling must allow that.
- Resilience: the emulator market already changed once, so lessons must not depend on one product.

## Considered Options

1. AWS Emulator as the default, Moto server as the tested fallback, LocalStack optional.
2. LocalStack Hobby as the default.
3. Moto server as the default.

## Decision Outcome

Chosen option: **1**.

- **Lessons are emulator-agnostic.** They use the standard AWS CLI and SDKs, and point them at an emulator only through
  environment variables (`AWS_ENDPOINT_URL` and related settings), set in one sourced profile per emulator. Removing the
  profile targets real AWS with the same commands.
- **AWS Emulator is the supported default.** It is installed from the signed AWS package on Linux and WSL2, with telemetry
  turned off; macOS uses the Docker image built from the AWS Dockerfile, best effort.
- **Moto server is the tested fallback**, for any flow that AWS Emulator does not support yet. A lesson that needs it says so.
- **LocalStack is optional.** A profile is provided, but no lesson and no CI job depends on it.
- **Each repository runs a weekly compatibility check** of the operations its lessons use, on both supported emulators,
  and lists known gaps. The first check, on 22 December 2026, ran 26 operations from the `lele-aws` first milestone:
  AWS Emulator 1.0.1358 passed all 26; Moto 5.2.7 passed 23 and accepted configurations that AWS rejects (missing queue
  policies and missing Lambda role permissions).

### Consequences

- Good, because no learner and no CI job needs an account, a token, or a card for emulator-based levels.
- Good, because AWS Emulator rejects the same mistakes AWS does, which is what learners need to practise.
- Good, because a change in one emulator costs one profile and one ADR update, not a rewrite.
- Bad, because AWS Emulator is new and its fidelity varies by service. The weekly check and the Moto fallback limit the impact.
- Bad, because no emulator evaluates IAM policies completely. Lessons say what the emulator does not check, and level `03`
  repeats key exercises on real AWS.
- Neutral: this departs from the Master Prompt's mention of LocalStack. The Master Prompt's goal, free and local first, is kept.

## More Information

- Detailed results, profiles, and the compatibility check: `lele-aws` ADR-0003 and its `emulator/` folder.
- [LocalStack: the road ahead](https://blog.localstack.cloud/the-road-ahead-for-localstack/),
  [AWS Emulator fidelity](https://docs.aws.amazon.com/emulator/latest/userguide/fidelity.html),
  [Moto server mode](https://docs.getmoto.org/en/latest/docs/server_mode.html).
- Related: [ADR-0011](0011-repository-creation-and-work-in-progress-limit.md).
