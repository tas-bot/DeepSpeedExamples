# Worker guidance

Read [Purpose](../PURPOSE.md), [Goal](../GOAL.md), [Milestones](../MILESTONES.md), and the repository's [acceptance criteria](../EVAL.md) before changing an example. Follow the shared [TAS repository standard catalog](https://github.com/jinno0/tas-repository-standard/blob/1aa386135fb9fc0de84f4c3dc0be733f26af8e83/registry/standards.yaml) through [AGENTS.md](../AGENTS.md). This guide does not start a driver or authorize work when the goal has no ready Work ID.

## Working procedure

1. Select only the ready Work ID named by `GOAL.md`. If the goal is `none`, stop ordinary product work and report through the task's existing result path.
2. Follow the affected example's README and dependency files. Keep model, dataset, GPU, and cluster requirements with that example; do not treat this repository as having one root-wide environment or test command.
3. Update the affected example's own instructions and tests when its command or public behavior changes. Use the smallest focused check from `EVAL.md`; documentation-only work does not require the product suite.
4. Run the declarative commit guard with its normal commit hook when Git's configured hook path delegates to the repository hooks. If an external hook path does not delegate, preserve it and report the integration requirement.
5. Publish a non-draft PR through the configured TAS route and hand it to the existing merge scope. Do not merge it from the worker session.

## Local example: RDSP stage synchronization

For a change to the stage engine's forward synchronization behavior, inspect `training/rdsp/src/ray_deepspeed_pipeline/deepspeed_adapter.py`, preserve the invariant that the stage engine's forward does not synchronize the device, and update `training/rdsp/tests/unit/test_stage_engine_sync.py` for the affected behavior. Run `python -m pytest tests/unit/test_stage_engine_sync.py` from `training/rdsp`; the focused test should pass when optional DeepSpeed is installed and can skip when it is absent. The user-facing behavior is documented in `training/rdsp/README.md`.
