# Plan: Refresh the readiness report after onboarding and self-improvement upgrades

- Owner: Codex
- Created: 2026-11-28
- Status: complete
- Scope: Add a low-cost, context-aware agent capability and performance-feedback review to the existing improvement loop, then refresh the HTML readiness report to match the updated repository.

## Goal

The periodic project-logic workflow looks for project-specific agent knowledge gaps, asks once for optional recent examples where an agent missed expectations, and turns verified evidence into a scoped project improvement. The readiness report accurately describes the full current system and its remaining gaps.

## Non-goals

- Always-on model calls, background agents, model training, or external feedback services.
- Generalizing from a hypothetical or unverified anecdote into shared policy.
- Replacing project-owned instructions, provider settings, hooks, permissions, or quality gates.

## Assumptions and decisions needed

- Reuse the existing 30-day/on-demand `update-project-logic` workflow rather than add a new command or scheduler.
- Treat user examples as evidence to investigate; preserve only sanitized summaries through existing friction/eval/proposal paths.
- Use the repository's existing `.lavish/theme.css` and `.lavish/theme.js` for the standalone report.

## Steps

- [x] Extend the shared self-review workflow with project-aware capability-gap discovery and one optional user-feedback question.
- [x] Update provider entrypoints, operating docs, evaluation fixtures, and targeted contract checks.
- [x] Rebuild the readiness HTML with current onboarding, self-improvement, compatibility, skill, and gap evidence.
- [x] Run focused and full checks, inspect the rendered page and diff, and complete the plan.

## Acceptance criteria

- [x] A due or requested review examines project needs, current skills/roles/checks, and evidence before recommending capability changes.
- [x] The review asks for recent agent-performance examples once; no example or no response does not block repository-based review.
- [x] Feedback is diagnosed before action, summarized without raw transcripts, and verified through an appropriate check/eval or kept as open friction/proposal.
- [x] The HTML report distinguishes what was added, what works, what is deliberately gated, and what remains unmeasured.

## Verification

```bash
PASS bash scripts/check-project-logic-skill.sh
PASS bash scripts/check-presentation.sh
PASS bash scripts/check-catchup.sh
PASS bash scripts/check-upgrades.sh
PASS bash scripts/check-design.sh
PASS HTML structure/link validation (32 unique IDs; all relative references resolve)
PASS ./scripts/project check
PASS ./scripts/project release-check
PASS git diff --check
```

Rendered in Chrome from the local file. The section link updated the URL hash; CUA stopped exposing a scrollable window, so viewport movement could not be observed. The report contract check verifies every navigation link has a unique target and uses ordinary anchors.

## Risks and recovery

- Risk: a one-off anecdote could produce generic skill sprawl. Mitigation: inspect project evidence, diagnose the cause, and keep unsupported/general changes as proposals. Roll back through Git if checks or report review expose a regression.
