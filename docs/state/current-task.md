# Current task

## Status

Implementation, review, repository checks, and the required task snapshot archive are complete; committing and pushing the reviewed tree to `main` remain.

- Owner: Codex
- Plan: [`docs/plans/active/agent-framework-updates.md`](../plans/active/agent-framework-updates.md)

## Decisions

- Keep `/update-repo` focused on framework compatibility; keep `/update-project-logic` focused on project-specific capability gaps and user feedback.
- Track both reviews independently with deterministic 30-day reminders so one report cannot suppress the other.
- Perform broad framework discovery at most every 90 days when a review runs; use official sources, cap the normal pass, and never add always-on browsing or model calls.
- Do not update global clients, user settings, permissions, credentials, or services. Treat new products as candidates until their native discovery paths are verified.

## Completed work and verification

- Added the shared workflow prompt and Codex/Claude Code skill entrypoints; Cursor discovers the shared `.agents/skills/` source.
- Added dynamic framework discovery, official-source comparison, adopt/defer/no-change decisions, compatibility limits, quarterly broad discovery, and report fields.
- Added a separate `framework-compatibility-review` signal and fixtures for missing/fresh/exact-30-day/overdue/future reports and masking between signal types.
- Added current dated official-source research, manifest entries, onboarding documentation, skill evals, and readiness-report coverage.
- Focused checks passed: update-repo skill check, upgrade freshness fixtures, manifest, research, and instruction-surface checks.
- Full `./scripts/project check` and `./scripts/project release-check` passed; shell syntax and `git diff --check` passed. Both skill frontmatters passed Ruby YAML parsing.
- Skill Creator validator could not run because Python PyYAML is unavailable. `claude plugin validate` is for plugin packages, not this standalone skill.
- `./scripts/project finish` passed and confirmed the archive saved at `raw/project-snapshots/projectstarter-c3c767d8/2026-11-28T235844Z-codex-task.md`; no archive-warning file was present.

## Open work and next action

- Stage and commit the reviewed changes, push all latest work to `origin/main`, and confirm the remote head.
- Run `project finish` with the configured second-brain archive, confirm the archive result, and check for an archive-warning file before completion.

## Preserved earlier work

The current uncommitted tree also contains the preceding readiness-report, cramped-padding triage, and project-logic feedback updates. Preserve and include those requested latest changes in the final review and push.
