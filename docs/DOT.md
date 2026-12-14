# DeepSpeedExamples Worker Instructions

## Scope
Work only on the active Milestone Work linked from [docs/GOAL.md](GOAL.md) and defined in [docs/MILESTONES.md](MILESTONES.md). Preserve existing example directories (`applications/`, `benchmarks/`, `compression/`, `deepnvme/`, `evaluation/`, `inference/`, `scripts/`, `training/`).

## Verification
- Run `python3 tools/commit_guard.py` against the staged index (or commit via the installed `commit-msg` hook) to verify required repository entrypoints.
- For Python script changes, run `python3 -m py_compile <changed_files>` or the example's documented check.
- Do not run full GPU training suites unless explicitly requested by the task.

## Safety & Handoff
- Never force-push or rewrite history on shared branches.
- Publish changes as a non-draft PR through the registered TAS route and hand off to the existing TAS merge scope.
