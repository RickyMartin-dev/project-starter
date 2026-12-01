# Project-specific agent logic review — 2026-11-29

- Scope: dogfood Project Starter's orientation, evaluation, onboarding, and review loops
- User feedback intake: asked once about a recent agent miss; the user replied “None to add.” No incident or correction was added from this review.

## Changes made

- Codex and Claude Code now inject bounded, request-specific history and due-review actions on prompt submission. Cursor's prompt hook does not support context injection, so its instruction/start path remains.
- Codex hooks can collect local, prompt-free model token fields and turn timing. A controlled baseline template prevents instrumentation from being presented as proof of savings or quality gains.
- Existing-repo catch-up now has a synthetic duration/preservation/conflict benchmark and a separate real-adopter measurement worksheet. No unrelated repo was modified.
- Due reviews are explicit before-code-change actions when surfaced to supported prompt hooks; no background agent or scheduler was added.

## Limits and follow-up

- No matched real task set has measured correctness, retry reduction, user rating, or token/time differences. Metrics annotate outcome/process/cleanliness; user rating is optional and never inferred.
- Synthetic catch-up measured 337.67 ms on one local run with six expected conflict surfaces, preserved state, and no secret sentinel leak. First verified change and human review time remain unmeasured.
- Actual provider event delivery and skill discovery were not exercised. See [`2026-11-29-update-repo.md`](2026-11-29-update-repo.md).
- Impeccable's current upstream release cannot be adopted safely until its complete engine package is available for verification.

The project should stay lightweight: keep measured work local, deterministic, and opt-in where it touches prompts or provider runtimes. Use a matched task set and an authorized adopter before adding more instrumentation, services, or automatic merges.
