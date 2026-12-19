# Milestones

## Commit-guard readiness

Status: blocked

The repository-owned guard files are provisioned, but the worktree's host-level `core.hooksPath=/dev/null` prevents safe installation of the managed `commit-msg` hook. Resume after an authorized host configuration supplies a delegate to the repository common hooks directory; then verify hook installation and the published readiness entry before enabling ordinary work.
