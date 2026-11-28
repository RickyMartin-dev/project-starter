# Plan: Verify upgrade from a pre-Hermes Project Starter checkout

- Owner: Codex
- Created: 2026-11-28
- Status: complete
- Scope: Verify that a pre-Hermes Project Starter checkout can update to current `main` safely and run its gates without the optional Hermes reference checkout.

## Goal

A user with an older checkout has a documented full-history update path, and a simulated fast-forward from the last pre-Hermes baseline passes the current starter/release gates without requiring Hermes files or tools.

## Non-goals

- Selective cherry-picking of the latest file diff onto an unrelated or diverged repository.
- Installing or enabling Hermes tools, plugins, or a reference checkout.

## Assumptions and decisions needed

- The first Hermes-specific scanner exception entered history at `8095410`; `5bed5a1` is its parent and an ancestor of the current branch.
- A same-history update should fast-forward the whole branch, including intermediate scanner changes; the tests should confirm the checkout works with no `resources/hermes-agent/` directory.

## Steps

- [x] Document the safe update path and its history/divergence boundary.
- [x] Simulate a fast-forward from the pre-Hermes baseline and run full gates without the Hermes checkout.
- [x] Review the complete diff, commit all requested changes, and push `main`.

## Acceptance criteria

- [x] An older same-history checkout fast-forwards to current `main` and passes the release gate without Hermes-specific local tools or files.

## Verification

```bash
git worktree add --detach /private/tmp/projectstarter-pre-hermes-78ae7af 5bed5a1
git -C /private/tmp/projectstarter-pre-hermes-78ae7af merge --ff-only main
cd /private/tmp/projectstarter-pre-hermes-78ae7af
./scripts/project check
./scripts/project release-check
git diff --check
```

Result: fast-forwarded `5bed5a1` to `78ae7af`; `./scripts/project check` and `./scripts/project release-check` passed with no `resources/hermes-agent/` directory. The temporary worktree was removed. On `main`, both gates passed again and the pre-push hook passed; commits `78ae7af` and `f54d158` were pushed to `origin/main`. The local and remote tips matched at `f54d158b5b067c48af269383a59d05fc15734048`. `./scripts/project finish` passed and saved `raw/project-snapshots/projectstarter-c3c767d8/2026-11-28T210010Z-codex-task.md`.

## Risks and recovery

- A diverged branch may not fast-forward; preserve local work and use the catch-up workflow for an intentional merge. Do not reset or force-push.
- Remove the temporary worktree after verification. Any change can be reverted on `main` with a normal Git revert.
