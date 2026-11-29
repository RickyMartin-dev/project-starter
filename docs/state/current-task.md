# Current task

## Status

Complete: framework compatibility review workflow implemented, verified, committed, and pushed to `origin/main` as `f60f5f1`.

- Owner: Codex
- Plan: [`docs/plans/completed/agent-framework-updates.md`](../plans/completed/agent-framework-updates.md)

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
- Commit hook and push hook both passed the full release checks; `main` and `origin/main` are aligned at `f60f5f1`.
- Final `project finish` passed its local gates and wrote the repository handoff, but the post-push archive attempt and its retry were blocked by filesystem permission on the external vault lock. The earlier task snapshot is saved; `.agent-state/second-brain-archive-warning.md` records the failed refresh.

## Open work

- No implementation or release work remains. Re-run `/update-repo` when its signal is due or when a relevant framework change needs review.

## Preserved earlier work

This commit also includes the preceding readiness-report, cramped-padding triage, and project-logic feedback updates that were already in the working tree and explicitly requested for the latest push.
