# CI Validation Scope

The repository's `.github/workflows/formatting.yml` installs pre-commit and runs `pre-commit run --all-files` for pull requests. The configured hooks are formatting, basic YAML/whitespace checks, and a DeepSpeed-Chat source license check. They do not launch training or inference examples, so a green workflow is not runtime evidence for those examples.

Evidence:

- `DeepSpeedExamples:.github/workflows/formatting.yml` sha256:7e4f0f0cf08202df66835f08aa379fc00a7f2c6261a6e2f0d4aeee44084aaf86
- `DeepSpeedExamples:.pre-commit-config.yaml` sha256:d62fb4c00954c213bd748d7cb28416eac17b316bdeec6fc3e2582b824b381b41
