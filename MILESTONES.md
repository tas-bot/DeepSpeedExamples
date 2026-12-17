# Milestones

### Work rdsp-stage-engine-sync-test-doc
Status: ready
Task: Document the existing RDSP CPU/Gloo stage-engine synchronization test in `training/rdsp/README.md` and link that guide from `README.md`.
Acceptance: The README link resolves and the RDSP guide gives `cd training/rdsp && python3 -m pytest tests/unit/test_stage_engine_sync.py`; with DeepSpeed test dependencies installed, the focused test passes and verifies that forward performs no device synchronization and explicit throughput timer settings are preserved.
