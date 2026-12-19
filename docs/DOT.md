# Worker Guide

## Work entry

Start with [the current goal](GOAL.md) and its [milestones](MILESTONES.md). Follow the linked Work ID and acceptance condition when one is ready. The current readiness blocker is recorded in GOAL.md; do not start ordinary repository work while it remains unresolved.

## Example change procedure

For an RDSP example or recipe change, keep `training/rdsp/examples/` and `training/rdsp/recipes/` aligned. The consumer test `training/rdsp/tests/unit/test_examples.py` checks model, stage layout, batch settings, loss, and DeepSpeed configuration parity. From `training/rdsp`, run `python3 -m pytest -q tests/unit/test_examples.py` after installing the package's development dependencies; expect the three example cases to pass.

For other examples, follow the nearest README and use that example's own dependencies and acceptance checks. Requirements vary across folders, and many training or benchmark paths need GPUs, external model weights, or multi-node resources; do not claim those paths were verified without the required environment.

## Repository checks and handoff

The pull-request formatting workflow runs `pre-commit run --all-files` from the repository root. Use focused tests for the changed example and preserve any broader checks required by its own documentation. Record the command and result, then publish a non-draft PR through the configured TAS route for the existing merge scope.
