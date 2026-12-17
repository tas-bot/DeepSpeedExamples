# Repository relations
Repository: DeepSpeedExamples

## tas-repository-standard
- Status: confirmed
- Relationship: consumer of shared repository-readiness guidance and the standard commit-guard runner
- Responsibility: DeepSpeedExamples owns its GOAL, MILESTONES, DOT guidance, and target rule data; tas-repository-standard owns the shared runner, baseline rule definitions, and applicability catalog.
- Canonical sources: DeepSpeedExamples:AGENTS.md; DeepSpeedExamples:COMMIT_GUARD.json; tas-repository-standard:skills/repository-standard-maintenance/SKILL.md; tas-repository-standard:commit_guard.baseline.json; tas-repository-standard:registry/standards.yaml
- Change rule: when the shared bundle or applicability profile changes, reapply the pinned rollout and verify this repository's entrypoints and guard against the shared skill; preserve repository-specific purpose and work evidence.
- Evidence: DeepSpeedExamples:AGENTS.md sha256:a5357acf267251192fb2bca7eab6621a9a0afba8706f26791d3648009c0a5b88
- Evidence: DeepSpeedExamples:COMMIT_GUARD.json sha256:1cec5cdfd129803b67e5e68cdadb16680c859c15e2735f8e5a0931d8b026da23
- Evidence: tas-repository-standard:skills/repository-standard-maintenance/SKILL.md sha256:a74791d3546e22fe64d318a1799b581a39f9695da17199f9d269da772bd43b7e
- Evidence: tas-repository-standard:commit_guard.baseline.json sha256:1cec5cdfd129803b67e5e68cdadb16680c859c15e2735f8e5a0931d8b026da23
- Observation: commit-guard hook installation was refused because global core.hooksPath is /dev/null and does not delegate to the repository common hooks directory; no hook files were changed.

## contracts
- Status: confirmed
- Relationship: provider of the repository environment schema and deterministic marker scanner used to generate this repository's environment declaration
- Responsibility: DeepSpeedExamples owns REPO_ENVIRONMENT.json; contracts owns its schema and scanner.
- Canonical sources: DeepSpeedExamples:REPO_ENVIRONMENT.json; contracts:schemas/v1alpha1/repository-environment.schema.json; contracts:scripts/repo_env_scan.py
- Change rule: when the environment schema or marker scanner changes, regenerate and verify the declaration using the contracts-owned scanner; declarations are evidence, not runtime pins.
- Evidence: DeepSpeedExamples:REPO_ENVIRONMENT.json sha256:996e7e94173f1b20a33908a0071c3703bf1e7cb049447f06872fd4ea3f9e7660
- Evidence: contracts:schemas/v1alpha1/repository-environment.schema.json sha256:e2e21cf170e54f7e1f9c02fd5b59cad0453822b65bb26bdef0f62f363f90d2ed
- Evidence: contracts:scripts/repo_env_scan.py sha256:6015f90a4e9ba59b2151d88a0440b319abdb22e2e09980080da2cb0dc126ce4d
