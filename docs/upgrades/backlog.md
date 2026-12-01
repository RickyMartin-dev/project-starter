# Upgrade backlog

This backlog is intentionally small and evidence-oriented. Run `./scripts/project suggest-upgrades` before adding a new item.

| State | Upgrade | Evidence needed | Owner | Recheck |
| --- | --- | --- | --- | --- |
| deferred | Refresh bundled Impeccable to a verified release | [`proposals/impeccable-refresh.md`](proposals/impeccable-refresh.md); obtain the matching engine package, verify checksums, preserve provider-specific skill metadata and local hooks | maintainer | when upstream engine artifact is available locally |
| candidate | Measure time to first verified change for an adopting project | baseline task and repeatable evaluator | adopting project owner | before considering orchestration |

Do not delete rejected ideas; archive them with the reason and evidence so future agents do not rediscover the same dead end.
