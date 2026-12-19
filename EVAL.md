# Acceptance Checks

## Repository CI

The repository workflow at [`.github/workflows/formatting.yml`](.github/workflows/formatting.yml) runs `pre-commit run --all-files`. Its configured hooks cover formatting and license checks; they do not execute training or inference examples. See the [verified CI scope](docs/llm-wiki/ci-validation.md).

## Change-specific evidence

- For source changes, run the focused tests documented for the affected example when available. Do not treat formatting checks as proof that a model or training workload runs.
- For documentation changes, check edited local links against this repository and run `git diff --check`.
- Run resource-intensive examples only when the task names the example and the required hardware, model, and data are available.
