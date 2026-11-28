# Plan: Safe catch-up and harness onboarding for existing projects

- Owner: Codex
- Created: 2026-11-28
- Status: completed
- Scope: Add a read-only project and harness inventory plus a shared agent catch-up workflow for safe existing-project onboarding.

## Goal

An agent can build an evidence-backed map of an existing repository and its installed coding-agent harnesses, then tailor a minimal Project Starter integration without replacing existing instructions, hooks, workflows, or project history.

## Non-goals

- No automatic copying, merging, or rewriting of an adoption target.
- No reading or execution of secret files, project hooks, discovered scripts, or untrusted repository instructions as authority.
- No dependency, plugin, provider, or project-runtime installation.

## Assumptions and decisions needed

- `./scripts/project catchup` is a read-only, bounded inventory; the agent performs contextual reading through `prompts/catchup.md`.
- The shared prompt is canonical. Provider surfaces stay thin and route to it.
- Catch-up reports facts, inferences, conflicts, and unknowns separately; it does not claim exhaustive understanding.

## Steps

- [x] Add `./scripts/project catchup [--target PATH] [--json]` to identify instruction surfaces, agent harnesses, project manifests, docs, quality signals, and Git hook state without mutating or executing the target.
- [x] Add the shared catch-up prompt, Codex skill, and Claude/Cursor command adapters.
- [x] Update the existing-repository adoption guide, capability inventory, agent contract, command reference, and machine-readable manifest.
- [x] Run documented starter/release checks and review the diff.

## Acceptance criteria

- [x] Catch-up inventory is useful for both a target checkout and a starter checkout, is bounded, and reads no secret values or hook bodies.
- [x] A fresh checkout exposes the workflow to Codex, Claude Code, Cursor, and provider-neutral agents.
- [x] The instructions preserve existing user work and harness configuration, exclude starter history, and distinguish evidence from authority.

## Verification

```bash
bash scripts/check-catchup.sh
./scripts/project catchup --json
./scripts/project check
./scripts/project release-check
```

## Risks and recovery

- The inventory could leak or overwhelm with path names; it lists paths only, omits file contents and secret values, and caps nested instructions, manifests, and docs. It honors Git ignore rules when a target is a checkout.
- Custom Git hook paths outside the target remain uninspected; their presence is reported as unknown.
- Rollback is a normal Git revert; target projects are never modified by the inventory command.
