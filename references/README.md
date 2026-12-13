# references — which file to open, and when

- `runbook.md` — the whole command sequence in order; reload this (with `sarp-state resume`) after a compaction.
- `preflight.md` — before Step 1: trunk, stack root, dirty tree, tooling, the `sarp-agent` probe, the stop table.
- `split-plan.md` — Step 1: the change model, seams, layer sizing, the plan record.
- `split-build.md` — Step 3 (and 4 with `prs:on`): forward reconstruction, the quick gate, the losslessness oracle.
- `review-loop.md` — Step 5: driver, ingest, verification, fixers and the rewriter, what `record-round` decides, the gate.
- `propagate.md` — Step 6: the one cascading rebase, its post-conditions, conflicts, rollback.
- `finalize.md` — Steps 6b–8: checkpoint, union gate, moving the branch, `sarp-pr`, `finish`, the report.
- `state.md` — the schema: layer, round and ledger records, verdicts, refusals, resume, retention, and the dismissed findings kept between runs (`ai-reviews/`).
- `reviewers.md` — each reviewer CLI's flags, output, timing, quota and traps; harness facts.
- `agents/` — the prompts (`finding-verifier.md`, `finding-fixer.md`, `file-rewriter.md`, `change-reader.md`) and the fallback definitions.
