# Worker Instructions

## Start with the current work

Read [the active goal](GOAL.md) and its linked entry in [milestones](MILESTONES.md). Follow that Work's scope and acceptance conditions. Use [the repository README](../README.md) and the nearest example README for the actual example interface.

## Change and verify examples

- Keep edits within the selected example and preserve its documented model, data, and hardware assumptions.
- The repository CI check is `pre-commit run --all-files`, as configured in [the formatting workflow](../.github/workflows/formatting.yml). For source changes, also use focused tests documented by the affected example; this CI workflow does not run training or inference.
- For documentation changes, verify edited relative links resolve in this checkout and run `git diff --check`.
- Training and inference scripts may download models or datasets and launch accelerator workloads. Run only the task's named example when its stated resources are available.

## Handoff

Use the task's configured TAS publication route for repository changes. Do not push directly to a default branch or merge the task's PR yourself.
