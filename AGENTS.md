# Agent instructions

Use the repository's published goal and milestone to select work. Read [Purpose](PURPOSE.md), [Goal](GOAL.md), [Milestones](MILESTONES.md), [Acceptance](EVAL.md), and [worker guidance](docs/DOT.md) before making a repository change. Keep work within the selected example and its documented dependencies, tests, and operational requirements.

- 共通運用の仕組みへの接続: Follow the [TAS repository standard catalog](https://github.com/jinno0/tas-repository-standard/blob/1aa386135fb9fc0de84f4c3dc0be733f26af8e83/registry/standards.yaml) and its [repository-standard-maintenance skill](https://github.com/jinno0/tas-repository-standard/blob/1aa386135fb9fc0de84f4c3dc0be733f26af8e83/skills/repository-standard-maintenance/SKILL.md). This file is the AI work entry point; do not add a repository-local driver or change dispatch state.

When a task changes code or documentation, use the configured TAS publication route and hand off a non-draft PR to the existing merge scope. Do not land directly on a remote default branch or merge the PR from the worker session.
