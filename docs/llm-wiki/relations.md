# Repository relations
Repository: DeepSpeedExamples

## tas-repository-standard
- Status: confirmed
- Relationship: consumer/provider
- Responsibility: DeepSpeedExamples owns its example content and local worker guidance; tas-repository-standard owns the shared repository standard and maintenance skill.
- Canonical sources: tas-repository-standard:registry/standards.yaml; tas-repository-standard:skills/repository-standard-maintenance/SKILL.md; DeepSpeedExamples:AGENTS.md
- Change rule: When the shared standard changes, apply its pinned repository-standard-rollout skill and run the bundled wiring checker; keep DeepSpeedExamples-specific steps in docs/DOT.md.
- Evidence: DeepSpeedExamples:AGENTS.md sha256:a4bb02aeb5a31c09e977603ce558399d45d36c21edfc7f91865737ac0116e454
- Evidence: DeepSpeedExamples:docs/DOT.md sha256:01793d6482ad6b160e7f2cae87c0e63f089535ca64b290eaa6ca007dd7714d1f
- Evidence: tas-repository-standard:skills/repository-standard-maintenance/SKILL.md sha256:a74791d3546e22fe64d318a1799b581a39f9695da17199f9d269da772bd43b7e

## tas_autopilot
- Status: confirmed
- Relationship: operator/operated
- Responsibility: DeepSpeedExamples owns its goal and Work definitions; tas_autopilot validates the published GOAL-to-MILESTONES pointer and owns common dispatch behavior.
- Canonical sources: DeepSpeedExamples:docs/GOAL.md; DeepSpeedExamples:docs/MILESTONES.md; tas_autopilot:tas_autopilot/control_plane/repo_intent.py
- Change rule: When the goal pointer or Work format changes, verify the exact published revision with the TAS repo-intent validator and preserve existing dispatch gates.
- Evidence: DeepSpeedExamples:docs/GOAL.md sha256:e17ac96b996989eace0d4f2b347ec83e4d1cb0c104ab296ed622c72f346f8326
- Evidence: DeepSpeedExamples:docs/MILESTONES.md sha256:2160c499c96b25beb32d7aa544b0f687a8c5bbb26e8b490524353709bcf5eec6
- Evidence: tas_autopilot:tas_autopilot/control_plane/repo_intent.py sha256:ade0cd677cbd049872447b918f8eb2aa6945ffc2477a7acb6230018b60005ee8
