# Worker Instructions

Use the Work linked from [GOAL.md](../GOAL.md) as the task boundary. Read the relevant example's README and focused tests before changing behavior; keep each example's prerequisites and commands with its owning directory. Do not introduce a new scheduler, daemon, or dispatch path for this examples repository.

## RDSP stage-engine sync test

For `rdsp-stage-engine-sync-test-doc`, update [training/rdsp/README.md](../training/rdsp/README.md) with the existing CPU/Gloo test procedure and link it from the top-level [README.md](../README.md). Preserve the test invariant in `training/rdsp/tests/unit/test_stage_engine_sync.py`: the stage engine's forward does not synchronize the device, and explicit throughput timer settings remain intact. This serves RDSP example users and maintainers.

Run `cd training/rdsp && python3 -m pytest tests/unit/test_stage_engine_sync.py` with DeepSpeed test dependencies installed; expect both focused tests to pass without skips. Do not run GPU training or download models for this Work. For documentation-only changes, verify the links and run `git diff --check`.
