# Onboarding benchmark: synthetic existing project

- Run date: 2026-11-30
- Command: `python3 scripts/benchmark-onboarding.py --json`
- Target: disposable synthetic project in a temporary directory

## Result

- Read-only inventory duration: 337.67 ms (single run; machine-local, not a general performance guarantee).
- Existing tracked and untracked work: preserved; fixture was dirty before and remained dirty after.
- Expected conflict surfaces: six; all six were observed: shared `AGENTS.md`, Codex hooks, Claude settings, Cursor hooks, GitHub quality workflow, and active `.githooks`.
- Sensitive file content: not emitted.
- Integration: not applied; target remained read-only.
- Time to first verified change: not measured.
- Owner review effort: not measured because the fixture has no human owner.

This is evidence that one bounded inventory is fast and non-mutating on a small non-empty fixture. It does not measure a real adopter's integration time or review effort. Use `docs/experiments/onboarding-measurement.md` for an authorized adopter study.

## Follow-up run — 2026-11-30

The fixture was rerun after adding observed-conflict coverage and a release-check assertion. Inventory completed in 362.49 ms; all six conflicts were observed, dirty target state and file hashes were unchanged, the sensitive sentinel did not appear in output, and no integration was applied. First verified change and owner review effort remain unmeasured.

## Final repeat — 2026-11-30

After correcting the human-readable benchmark output, a final JSON run completed in 338.45 ms. All six expected conflict surfaces were present, the dirty worktree remained dirty with the same file hashes, no sensitive sentinel appeared, and no integration was applied. This is one local synthetic run, not an adopter estimate.
