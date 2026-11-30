# Plan: Close readiness gaps with bounded agent automation

- Owner: Codex
- Created: 2026-11-29
- Status: active
- Scope: Add evidence-producing, provider-aware automation for task orientation, local performance metrics, adopter onboarding, runtime checks, due reviews, and design-skill freshness.

## Goal

Make the six reported readiness gaps actionable through low-setup repository tooling, verify what can be tested locally, and update the readiness report with evidence and honest limits.

## Non-goals

- Do not store prompts, transcripts, credentials, or user data in metrics.
- Do not integrate into a real neighboring/user repository or overwrite existing provider settings.
- Do not run a paid/hosted agent benchmark or install/update global client binaries.
- Do not add a service, background model, or always-on network scheduler.
- Do not claim performance gains before matched task evidence exists.

## Decisions

- Use Codex `UserPromptSubmit` and `PostModelRequest` hooks for task-specific context and token telemetry; use Claude Code `UserPromptSubmit` for context. Cursor prompt-submit cannot inject context, so retain session-start plus explicit shared-rule fallback.
- Record only provider, hashed turn key, model label, event status, numeric token counts, elapsed time, and local git-diff counts in ignored state.
- Make provider version checks explicit and bounded; no agent run or authentication is required.
- Measure adoption using isolated synthetic repositories and preserve the existing read-only-first integration boundary.
- A due review signal should make the coding agent start the relevant bounded review on its next substantive task; no service or unscheduled agent is added.
- Compare Impeccable's upstream release against all local provider copies and retain local safety changes before deciding whether to refresh.

## Steps

- [x] Add safe task-orientation and Codex metrics hook adapters with fixtures and local summary command.
- [x] Add measurable synthetic onboarding evidence and bounded installed-client version smoke checks.
- [x] Strengthen the due-review action in shared instructions and refresh provider/research documentation.
- [x] Review Impeccable upstream and record a scoped, evidence-backed deferral because the official archive could not be retrieved and verified.
- [x] Update the readiness HTML, docs, manifest/checks, verification log, and checkpoint.
- [x] Run project checks, design checks, finish/archive, and review measured evidence.
- [ ] Commit the reviewed changes on the validation branch and complete the authorized push to `main`.

## Acceptance criteria

- [x] No hook stores or emits raw prompt/transcript data; prompt context is bounded and sanitization is tested.
- [x] Codex metrics can be summarized and annotated locally; unsupported providers are explicitly unmeasured.
- [x] Synthetic existing-project trial reports preservation/conflicts/time and leaves the target unchanged until an explicit merge.
- [x] Provider smoke checks identify installed versions without starting agent sessions.
- [x] Due review instructions are concrete and context-aware, with no background network/model calls.
- [x] Impeccable version decision includes a comparison and preserves local safeguards; binary refresh remains deferred pending retrieval and checksum verification.
- [x] Readiness report reflects verified status and unresolved human/provider evidence.

## Verification

```bash
./scripts/project check
bash -n scripts/project scripts/*.sh
git diff --check
./scripts/project finish --summary "Verified readiness-gap automation and recorded its evidence limits."
```

`project check` passed after the final hook/metrics fixtures. `project finish` reran the starter and release gates successfully and reported `Second-brain archive: saved`. The final synthetic inventory measured 338.45 ms; Codex CLI 0.172.0 and Claude Code 2.1.332 were read without starting sessions. No live provider, matched-task, or real adopter evaluation was run.

## Risks and recovery

- Prompt hooks receive user text in memory; parse only for local lexical retrieval, never persist or echo it.
- Codex hook schemas can evolve; keep adapters fail-open and fixture-test accepted event shapes.
- A provider version probe may be unavailable or time out; report it as unavailable without failing core checks.
- If upstream design files remove a project safety control, do not vendor them; record the exact local delta and keep the update deferred.
