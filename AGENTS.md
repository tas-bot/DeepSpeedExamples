# Agent Instructions

## Repository entry points

- Purpose: [PURPOSE.md](PURPOSE.md)
- Current goal and task pointer: [docs/GOAL.md](docs/GOAL.md)
- Work and acceptance state: [docs/MILESTONES.md](docs/MILESTONES.md)
- Worker procedures and focused checks: [docs/DOT.md](docs/DOT.md)

This repository is a collection of examples, not a self-running service. TAS owns dispatch and stop/resume state; do not add a repository-local daemon or schedule. The repository's plan and acceptance sources are GOAL.md and MILESTONES.md; there is no separate ORDER.md, EVAL.md, or LOOP.md.

## Shared operating standard

Use the [TAS standards catalog](https://github.com/jinno0/tas-repository-standard/blob/main/registry/standards.yaml) and the [repository-standard-maintenance skill](https://github.com/jinno0/tas-repository-standard/blob/1aa386135fb9fc0de84f4c3dc0be733f26af8e83/skills/repository-standard-maintenance/SKILL.md) for shared repository requirements. Keep DeepSpeedExamples-specific purpose, work, checks, and hardware constraints in the linked local sources instead of copying shared rules.

For repository changes, follow Contracts [task-outcome-acceptance](https://github.com/jinno0/contracts/blob/main/registry/principles/task-outcome-acceptance.yaml) and [tas-fleet-scope](https://github.com/jinno0/contracts/blob/main/registry/principles/tas-fleet-scope.yaml): use the configured TAS publication route and hand a non-draft PR to the existing merge scope. Do not merge directly.
