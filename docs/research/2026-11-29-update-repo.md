# Coding-agent compatibility review — 2026-11-29

- Scope: provider context hooks, version-check safety, supported task context, and bundled Impeccable freshness
- Evidence: official provider documentation, checked-in adapters, local fixtures, and the Impeccable upstream release/tag

## Findings and decisions

- **Codex:** the official hook contract includes `UserPromptSubmit` additional context and `PostModelRequest` token usage. Project Starter uses bounded prompt retrieval and prompt-free local token events. Local fixtures verify adapter output and privacy; no live Codex session was opened, so trust and delivery remain unobserved. [Codex hooks](https://learn.chatgpt.com/docs/hooks)
- **Claude Code:** `UserPromptSubmit` supports additional context. The same bounded task orientation is enabled; the current adapter does not capture Claude token counts. [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- **Cursor:** `beforeSubmitPrompt` validates prompts but does not inject context. The shared rule and `start --task` remain the task-specific fallback. Cursor Cloud Agent session startup differs before workspace setup. Its CLI updates automatically by default, so `provider-smoke` does not execute Cursor's `agent` binary. [Cursor hooks](https://cursor.com/docs/hooks) · [Cursor CLI installation](https://prod.cursor.com/docs/cli/installation)
- **Version evidence:** `./scripts/project provider-smoke` runs only version commands for installed Codex and Claude clients and checks local event manifests; it intentionally does not claim hook-delivery or skill-discovery evidence.
- **Impeccable:** upstream skill 4.12.0 / engine 0.1.32 was released 2026-11-28; local copies are skill 4.8.1 / engine 0.1.19. Upstream skill changes include screenshot verification and more specific work/playbook routing. The matching engine package fetch timed out and cannot be obtained through the text-only GitHub connector. Vendor refresh is deferred in [`impeccable-refresh.md`](../upgrades/proposals/impeccable-refresh.md) until the complete engine can be checksum-verified and tested. [Upstream releases](https://github.com/pbakaus/impeccable/releases)
  Follow-up on 2026-11-30: GitHub release metadata lists `universal.zip` at 19,660,552 bytes with SHA-256 `b8bc3b6056ad6ebeebbb35cd7790a2328d5ad04bbcf7e45d1f45b593cb3a3b33`. Direct retrieval failed because this environment could not resolve `github.com`; the published digest was not verified against downloaded bytes and no vendor files were changed. The current Codex hook reference requires JSON on `Stop`; the adapter now returns `{"continue":true}` and a local fixture exercises it.

## Remaining evidence gap

Provider manifests, helper contracts, and installed versions can be checked without launching agents. Actual hook trust, delivery, skill discovery, and linked-worktree resolution still depend on an installed client session. Run that smoke only in an authorized disposable repo when a supported client is available; don't let a routine version check start an agent, authenticate, or mutate global software.

## Follow-up version probe — 2026-11-30

`./scripts/project provider-smoke --json` read Codex CLI `0.172.0` and Claude Code `2.1.332`; Codex, Claude, and Cursor local hook manifests were valid. It did not start an agent. Current Codex docs require JSON output for `Stop`, so the metrics adapter now returns `{"continue":true}` after stop and also on its fail-open error path. The local fixture checks this response. No live event delivery was observed.
