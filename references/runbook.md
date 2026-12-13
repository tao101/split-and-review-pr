# Runbook — the command sequence, nothing else

Load this after `SKILL.md`; reload **this** plus `sarp-state resume` after a compaction, never the long
references. Every `$VAR` comes from `state.json` through `sarp-state get`; `$SARP_DIR` from `config.sarp_dir`.
**Every command runs with cwd `$REPO_ROOT`** (`config.repo_root`) or inside a layer worktree — never
another checkout. Every script answers `--help`; never read a script's source.

## Preflight → plan → build
```bash
"$SARP_DIR/scripts/sarp-launch-round" --state "$STATE" --recover     # only if a run dir exists: dead rounds + machine line
"$SARP_DIR/scripts/quota-check" --need "$PROJECTED"                  # print; exhausted = stop
git tag "sarp-oracle-$RUN" "$FEATURE"; git for-each-ref > "$RUN_DIR/refs.snapshot"
"$SARP_DIR/scripts/sarp-agent" --state "$STATE" --role reader --prompt-file <probe>   # preflight §7: probes config.verifier_engine (and fixer_engine via --engine when it differs)
# change model: sarp-agent --role reader (one per ~2k lines), then the plan (set-plan also loads the branch's ai-reviews/ dismissals); announce, do not ask
git restore --source="$ORACLE" --staged --worktree -- <paths>        # per layer, forward from $STACK_ROOT_SHA
"$SARP_DIR/scripts/run-checks" --scope quick                          # per layer, concurrent, no suite
"$SARP_DIR/scripts/run-checks" --scope full                           # top layer only
git diff --quiet "$ORACLE" "$TOP_LAYER"                               # must exit 0
"$SARP_DIR/scripts/stack-check" --state "$STATE"
```

## Review pipeline (until every layer is converged / capped / needs-human)
```bash
"$SARP_DIR/scripts/sarp-worktrees" create --state "$STATE" --branches "$ALL_LAYER_BRANCHES"   # once
# Claude: run_in_background, then Monitor $RUN_DIR/driver.log for an `exit` line.  Codex: exec_command, poll with wait.
"$SARP_DIR/scripts/sarp-drive" --state "$STATE"                                   # Claude
SARP_HARNESS=codex "$SARP_DIR/scripts/sarp-drive" --state "$STATE" --wait-max 2400   # Codex (auto-detaches)
"$SARP_DIR/scripts/sarp-state" --state "$STATE" summary                           # the only status read
# on each wake — every landed round, ONE wave:
"$SARP_DIR/scripts/sarp-ingest" --state "$STATE" --layer "$N" --round "$R"        # prints survivors: id file symbol title priority ancestry similar fix_history
"$SARP_DIR/scripts/sarp-agent" --state "$STATE" --role verifier --prompt-file <f> --cwd <worktree>   # one background call per file-batch (<=4), ONE message; first line `run: <id>`
"$SARP_DIR/scripts/sarp-state" --state "$STATE" set-verdict --id "$ID" --verdict fix|fix-later|decline-invalid|decline-loop|needs-human --agent-run "$RUN" --evidence "..."
"$SARP_DIR/scripts/sarp-state" --state "$STATE" set-verdict --id "$ID" --verdict decline-duplicate --duplicate-of "$OTHER" --evidence "..."   # verifier said duplicate_of; loop_of -> decline-loop --agent-run; scope_creep -> decline-scope --agent-run
"$SARP_DIR/scripts/sarp-state" --state "$STATE" fixplan --layer "$N"              # what to fix now, by file; rewrite:true => --role rewriter
"$SARP_DIR/scripts/sarp-agent" --state "$STATE" --role fixer --prompt-file <f> --cwd <worktree> --check-paths <files>   # ONE message, one per layer at a time; save its block to <out>
"$SARP_DIR/scripts/run-checks" --repo-dir <worktree> --scope quick                # lint + typecheck only; no suite (SARP_GATE=none skips)
"$SARP_DIR/scripts/sarp-review-round" --layer "$LAYER" --base "$BASE" --round "${R}f" --out "$RUN_DIR/rounds/$NN" --state "$STATE" --commit HEAD   # fix-check
"$SARP_DIR/scripts/sarp-state" --state "$STATE" set-verdict --id "$ID" --verdict fix --agent-run "$RUN" --fix-commit "$SHA" --fixer-out <out> [--rewrite]
"$SARP_DIR/scripts/sarp-state" --state "$STATE" record-round --layer "$N" --repo-dir <worktree> < "$RUN_DIR/rounds/$NN/round-$R.json"   # prints status + next
"$SARP_DIR/scripts/sarp-drive" --state "$STATE"                                   # background again; the layer is back under review within one tick
# status converged-pending: fixplan -> one fixer wave for the P2 batch -> fix-check -> set-layer --status confirming -> driver runs ONE round (new P2 there = another batch)
# status gating: the full suite, once
"$SARP_DIR/scripts/run-checks" --repo-dir <worktree> --scope full > "$RUN_DIR/rounds/$NN/gate.json"; \
"$SARP_DIR/scripts/sarp-state" --state "$STATE" gate-result --layer "$N" --repo-dir <worktree> < "$RUN_DIR/rounds/$NN/gate.json"
#   failed: fixplan lists gate entries (tool gate) -> fixer wave -> set-verdict fix --decided-by policy --fix-commit -> run-checks full again (<=3 cycles)
#   passed: converged, or confirming (a gate fix changed the tree) -> the driver runs one round -> converged
```
`record-round` decides clean / streak / status and prints `next`; `summary` shows it. Never compute a
streak, a patch-id or a cap; never launch a round by hand.

## Checkpoint → propagate (once: driver idle, every layer terminal)
```bash
"$SARP_DIR/scripts/sarp-state" --state "$STATE" deferred               # ask all at once (blocking question), or no-op
#   answers -> set-verdict --decided-by user; fixes -> fixer -> record-round -> driver until converged again
"$SARP_DIR/scripts/sarp-worktrees" remove-all --state "$STATE"
git rebase --update-refs --reapply-cherry-picks --empty=keep --onto "$NEW_LOW" "$OLD_LOW_SHA" "$TOP_LAYER"
#   conflict -> sarp-agent --role fixer resolves; green `run-checks --scope quick` or abort+restore
"$SARP_DIR/scripts/stack-check" --state "$STATE"
```

## Union gate → hand back (Step 8 is unconditional)
```bash
git switch "$TOP_LAYER"                                               # in $REPO_ROOT; the round script needs the branch checked out
# at most config.union_rounds (30) rounds; record-round --layer union decides gating|capped; never raise the cap
"$SARP_DIR/scripts/sarp-review-round" --layer "$TOP_LAYER" --base "$TRUNK_SHA" --round "$U" --out "$RUN_DIR/rounds/union" --state "$STATE" --union   # background + wait
"$SARP_DIR/scripts/sarp-ingest" --state "$STATE" --layer union --round "$U"   # → sarp-agent verifiers → set-verdict
#   confirmed → fixer on the OWNING layer's worktree, quick check, one fix-check (--commit), set-verdict --fix-commit; NO record-round on the owner, no re-gate
#   then one propagation (above) and the next union round
"$SARP_DIR/scripts/sarp-state" --state "$STATE" record-round --layer union --repo-dir "$REPO_ROOT" < "$RUN_DIR/rounds/union/round-$U.json"
"$SARP_DIR/scripts/run-checks" --scope full > gate.json; "$SARP_DIR/scripts/sarp-state" --state "$STATE" gate-result --layer union --repo-dir "$REPO_ROOT" < gate.json
# capped is an outcome: Step 8 runs on it and the report carries the residual
git update-ref "refs/sarp/$RUN/feature-original" "$FEATURE_ORIG"
git switch "$FEATURE" && git reset --hard "$TOP_LAYER" && git push --force-with-lease="$FEATURE:$FEATURE_ORIG" origin "$FEATURE"
"$SARP_DIR/scripts/stack-check" --state "$STATE"
"$SARP_DIR/scripts/sarp-pr" --state "$STATE" --summary-file "$RUN_DIR/pr-summary.md" --title "<type>(<scope>): <what>"   # skipped = a report line
"$SARP_DIR/scripts/sarp-state" --state "$STATE" finish                # saves dismissals to ai-reviews/<branch>/; deletes rounds/, locks, stale siblings; keeps state.json + progress.log
# report = sarp-pr --dry-run body + open items (needs-human, capped, fix-later left open)
```
