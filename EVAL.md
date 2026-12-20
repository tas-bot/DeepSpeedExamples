# Acceptance

## Repository changes

- Preserve the behavior and documented prerequisites of the affected example.
- For code changes, run the focused test or check documented by that example. This repository has no single root-level test command; its subprojects own their test and dependency instructions.
- For documentation-only changes, check the edited Markdown links and command references. Do not run an unrelated model-training or benchmark workload as a documentation check.
- GPU and multi-node results require the hardware and data stated by the relevant example; do not claim them from a CPU-only check.

## RDSP example

`training/rdsp/pyproject.toml` configures pytest and the local RDSP tests. For a change to stage-engine synchronization, run `python -m pytest tests/unit/test_stage_engine_sync.py` from `training/rdsp`. The test must pass when DeepSpeed is installed; pytest may skip the module when that optional dependency is absent.
