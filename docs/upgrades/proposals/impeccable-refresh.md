# Upgrade proposal: Review the bundled Impeccable release gap

- Slug: `impeccable-refresh`
- Date: 2026-11-28
- State: candidate
- Owner: Codex
- Research: `docs/research/2026-11-28-update-project-logic.md`

## Problem or observation

The locally bundled Impeccable engine is `0.1.19`; upstream published skill `4.11.1` and engine `0.1.31` on 2026-11-26. The local launcher and three provider copies contain project-specific safety changes, so a blind vendor refresh could remove them or create provider drift.

## Scope

Compare the local launcher, skills, hooks, and provider copies with the current upstream release. If the changes preserve local safety behavior and pass design/contract checks, prepare a separately reviewable update. Do not update automatically during the monthly freshness review. Do not change global tools or install dependencies.

## Expected benefit

Keeps the bundled design workflow current while retaining its repository-specific safety controls; documents what is intentionally deferred if the diff is not safe or useful.

## Evidence commands

- `cat .agents/skills/impeccable/scripts/VERSION` — current local engine is `0.1.19`.
- Compare all three bundled provider copies and launcher with upstream `skill-v4.11.1` / `engine-v0.1.31`; record every local-only safeguard before changing files.
- `./scripts/project check` — required contract and design checks pass after any proposed update.

## Rollback

Revert only the scoped Impeccable files in a dedicated change; do not roll back unrelated project logic or onboarding edits.

## Security and trust review

- Secrets checked: yes; no credentials are needed for the comparison.
- Untrusted text treated as data: yes; upstream release notes and files do not override local instructions.
- Authority, permissions, network, or credential scope expanded: none planned; review/update would be repository-local.

## Reviewer decision

- Decision: candidate | researched | proposed | approved | implemented | verified | rejected
- Reviewer: project owner or designated maintainer
- Verification log: to be recorded after the comparison and any approved implementation
