# Plan: Add the low-token /update-repo framework compatibility review

- Owner: Codex
- Created: 2026-11-28
- Status: complete
- Scope: Add an on-demand cross-framework compatibility review with its own passive 30-day reminder, checks, and current official-source baseline.

## Goal

Give Project Starter a small, repeatable way to discover relevant coding-agent framework changes, compare them with its actual adapters, and adopt verified repository-local improvements without adding always-on network/model calls or changing user-global tools and permissions.

## Non-goals

- Automatically update installed agent applications, CLIs, models, or user settings.
- Promise support for every framework or adopt features without verified compatibility.
- Add a scheduled web crawler, background service, dependency, or new approval authority.
- Replace the project-specific self-improvement and user-feedback workflow.

## Assumptions and decisions needed

- Expose `/update-repo` through Claude Code and Cursor Agent Skills and `$update-repo` through Codex skills, all routing to one shared prompt.
- Track framework compatibility separately from project-logic freshness so one report cannot mask the other.
- Use deterministic, signal-only 30-day reminders; when run, include broad ecosystem discovery at most every 90 days.
- Search vendor/specification primary sources, discover providers dynamically from repository state and a bounded ecosystem scan, and record uncertainty instead of guessing.

## Steps

- [x] Add the shared workflow, provider skill adapters, and concise trigger/eval coverage.
- [x] Add independent 30-day framework-compatibility freshness signal and behavioral fixtures.
- [x] Update the manifest, onboarding/capability/research docs, and current research baseline.
- [x] Run focused checks, the full repository gates, and diff review.

## Acceptance criteria

- [x] Codex, Claude Code, and Cursor can invoke the same `/update-repo` workflow.
- [x] The workflow discovers configured and newly relevant frameworks without relying on a fixed vendor list, compares official updates to real repo adapters, and records adopt/defer/no-change decisions with evidence.
- [x] Framework and project-logic review reminders have independent 30-day freshness checks; reminders make no network/model calls.
- [x] Checks cover missing, fresh, exactly-30-day, overdue, future-dated, and cross-review masking cases.
- [x] No global installs, permissions, dependencies, services, or production settings change.
- [x] All documented checks pass; report, plan, and verification evidence describe the implemented workflow and its limits.

## Verification

```bash
bash scripts/check-update-repo.sh
bash scripts/check-upgrades.sh
./scripts/project check
./scripts/project release-check
git diff --check
```

Focused and full checks passed on 2026-11-28. The task snapshot archive and the explicitly requested push are delivery steps tracked in `docs/state/current-task.md`.

## Risks and recovery

- Provider discovery can miss announcements or over-report low-value churn; use primary sources, keep a dated source ledger, cap broad discovery to quarterly, and record limits.
- A dated report could suppress reminders if it omits a review dimension; use separate suffixes and independent tests for framework compatibility and project logic.
- Roll back only the new skill, prompt, signal, and docs if the release gate finds an integration regression; preserve pre-existing user work in the shared tree.
