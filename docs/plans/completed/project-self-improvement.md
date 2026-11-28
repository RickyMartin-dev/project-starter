# Plan: Make Project Starter improve itself safely over time

- Owner: Codex
- Created: 2026-11-28
- Status: complete
- Scope: Dogfood the starter's learning and freshness workflow, expose a recurring review signal, and keep provider entrypoints aligned without adding an always-on model or external service.

## Goal

Project Starter reviews itself against current coding-agent and model practice on a modest cadence, makes evidence-backed low-risk improvements, and surfaces higher-risk proposals for review.

## Non-goals

- No automatic code-writing agent, model API, remote memory, or unattended policy promotion.
- No model pinning or tool installation based on release recency alone.
- No changes to global user tools, credentials, permissions, or provider settings.

## Assumptions and decisions

- Run the self-review monthly and after meaningful harness changes or repeated workflow failures; expose the due state through the existing start and weekly upgrade-summary paths.
- Make one shared project-logic prompt canonical and route Codex, Claude Code, and Cursor entrypoints to it.
- Record active model identity only when the current harness explicitly exposes it; otherwise mark it unknown.
- Evaluate new practices against the repository's low-setup, low-token, and human-review goals.

## Steps

- [x] Research current official guidance, installed provider versions, model update behavior, and the bundled Impeccable engine version.
- [x] Add self-hosting rules, a monthly deterministic freshness signal, and a shared three-provider project-logic workflow.
- [x] Add positive and negative workflow cases plus contract checks for routing and freshness behavior.
- [x] Run focused freshness/provider checks and the starter/release gates, inspect the final diff, and archive the task snapshot.

## Acceptance criteria

- [x] A self-review explicitly evaluates Project Starter itself against its mission and current provider/model evidence.
- [x] A dated current-practice review becomes due after 30 days and appears in local and weekly suggestion surfaces without calling a model or editing policy.
- [x] Codex, Claude Code, and Cursor share one canonical workflow; unavailable model/version information stays unknown rather than guessed.
- [x] All repository checks pass and generated records describe remaining version gaps.

## Verification

```bash
bash scripts/check-upgrades.sh
bash scripts/check-project-logic-skill.sh
./scripts/project suggest-upgrades --json
./scripts/project check
./scripts/project release-check
git diff --check
```

Focused freshness/provider/instruction/manifest checks passed. `./scripts/project check` passed; `./scripts/project finish` reported both starter and release gates passing and saved `raw/project-snapshots/projectstarter-c3c767d8/2026-11-28T201613Z-codex-task.md` to the configured archive.

## Risks and recovery

- A recurring review prompt could create busywork. Keep it monthly, signal-only, and relevant to agent/model changes; reject additions with no project fit.
- A newer model can be worse on a specific task. Preserve fixture checks and human review; do not weaken safeguards based on model claims.
- Roll back with Git; no global tools or target projects are changed.
