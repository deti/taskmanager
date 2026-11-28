# Project Context

<!--
Fleet reads this file at every agent dispatch (crew, officer, captain, specialist).
Keep it under 200 lines. Plain markdown, no YAML frontmatter.
Replace every `<placeholder>` bullet. Delete this comment before committing.
-->

## Product

Describe what this project is, who it serves, and why it exists.

- `<product name>`
- `<domain or industry>`
- `<primary user persona>`
- `<one-sentence value proposition>`
- `<current stage: prototype | alpha | beta | GA>`

## Stack

List the technologies, runtimes, and tooling that shape every code change.

- Manifests: `pyproject.toml`
- Lockfiles: `uv.lock`
- Checks (see `.solve.yaml`): `make lint`
- CI: no GitHub Actions workflow
- Docker: none

## Constraints

Capture non-negotiables: SLAs, compliance, deployment targets.

- `<performance SLA, e.g. p95 < 200ms>`
- `<security / compliance requirements, e.g. SOC2, HIPAA>`
- `<deployment target, e.g. AWS us-east-1, on-prem>`
- `<supported client versions or browsers>`
- `<known hard limits, e.g. max request size, rate caps>`

## Team / ownership

Name the humans and crews responsible for the code.

- `<primary owner handle>`
- `<crews active in this repo>`
- `<external partner projects / federations>`
- `<on-call rotation or escalation path>`
- `<review policy, e.g. 2 approvers for releases>`

## Current focus

State the active initiatives so agents align with present priorities.

- `<active initiative or milestone>`
- `<known blocker or risk>`
- `<next release target and date>`
- `<deferred work, link to .fleet/long-tail/>`
- `<open federation or cross-repo threads>`
