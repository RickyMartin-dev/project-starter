# Current task

## Status

In progress: verify an update from a pre-Hermes Project Starter checkout, then push the reviewed changes to `origin/main`.

- Owner: Codex
- Plan: [`docs/plans/active/pre-hermes-upgrade.md`](../plans/active/pre-hermes-upgrade.md)

## Current decisions

- Upgrade a same-history older checkout by fast-forwarding the complete `main` history, not transplanting only the latest diff.
- The first Hermes-specific scanner exception entered history at `8095410`; `5bed5a1` is a clean pre-Hermes ancestor baseline for compatibility validation.
- No Hermes tool or reference checkout should be required after the update. Push all reviewed changes to `origin/main` after the old-base simulation and release checks pass.

## Work completed and next action

- Added an older-checkout upgrade procedure to `docs/adopting-existing-repo.md`.
- Identified `5bed5a1` as the pre-Hermes baseline and confirmed it is an ancestor of current `main`.
- Next: commit all requested pending changes, fast-forward a temporary worktree from `5bed5a1` to the reviewed commit, run gates without `resources/hermes-agent/`, push `origin main`, and save this task snapshot.

## Previous completed task: Project Starter self-improvement loop

- Plan: [`docs/plans/completed/project-self-improvement.md`](../plans/completed/project-self-improvement.md)
- Added the shared project-logic prompt, a 30-day freshness reminder, self-hosting guidance, dated official-practice research, provider routing checks, and an Impeccable refresh proposal.
- Focused checks and starter/release gates passed; its sanitized snapshot was archived at `raw/project-snapshots/projectstarter-c3c767d8/2026-11-28T201613Z-codex-task.md`.

## Previous completed task: catch-up workflow and safe harness onboarding

- Plan: [`docs/plans/completed/existing-project-onboarding.md`](../plans/completed/existing-project-onboarding.md)

## Prior completed work

- Read the existing adoption guide, provider capability inventory, starter command implementation, harness adapters, project logic skill, and automated contract checks.
- Confirmed the adoption gap: the guide describes a manual merge, while `start` only summarizes top-level stack signals and there is no guided cross-provider catch-up workflow.

## Decisions

- Use a read-only inventory command plus one canonical prompt and thin provider entrypoints.
- Do not ship a blind overlay installer. The onboarding agent should inspect the target, preserve existing harness configuration, and leave ambiguous conflicts for owner review.

## Completed work and evidence

- Added `./scripts/project catchup [--target PATH] [--json]` with capped, ignore-aware path inventory and Git/hook metadata. It does not read target file contents or execute project code.
- Added a fixture check for path spaces, nested target scope, standard and custom hooks, secret-content exclusion, no target mutation, and list caps; `bash scripts/check-catchup.sh` passed.
- Added the shared `prompts/catchup.md`, Codex `$project-catchup` skill, and Claude/Cursor `/catchup` command adapters.
- Reworked the safe-adoption guide and updated the README, capability inventory, architecture/brief, command docs, manifest, and contract checks.
- `./scripts/project check`, `./scripts/project release-check`, `bash -n scripts/project scripts/check-catchup.sh`, and `git diff --check` passed.
- `./scripts/project finish` passed both full gates, recorded two sanitized fixed-friction entries, generated the automatic handoff, and confirmed the shared snapshot archive saved `raw/project-snapshots/projectstarter-c3c767d8/2026-11-28T192733Z-codex-task.md`.

## Limits

- No target repository was named, so onboarding integration was validated against fixture repositories rather than applied to another project. The workflow remains read-only until a user explicitly requests integration.
- Skill validator could not run because Python PyYAML is not installed; frontmatter parsed with Ruby YAML and the repository gate checks the skill scaffold/routing.
