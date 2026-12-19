# Goal

## Active Goal
none

## Next Action
none

## Readiness Blocker

The assigned worktree's effective Git configuration sets `core.hooksPath` to `/dev/null`. The pinned commit-guard installer refuses to install through an external hooks path that does not delegate to the repository's common hooks directory, so the commit-time guard is not active. Resume readiness after the host hook configuration provides a valid delegate, then rerun `python3 tools/commit_guard.py --install` and the published readiness checks. Ordinary work stays blocked until that gate is resolved.
