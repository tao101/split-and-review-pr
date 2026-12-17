# State and the ledger

**`"$SARP_DIR/scripts/sarp-state"` is the only writer and the only reader.** The orchestrator never runs
`jq` or `cat` against `state.json`: in real runs that produced quoting failures, lost writes, a field
named `fp` where `stack-check` read `fingerprint`, 90-key ad-hoc config blobs and forty patch files in
the state directory. What the orchestrator reads per turn is `sarp-state summary`; after a compaction,
`sarp-state resume`; a single value, `sarp-state get '<jq expr>'`. Every command writes tmp-then-rename.

- [Where state lives](#where-state-lives)
- [Commands](#commands)
- [state.json](#statejson)
- [The layer record](#the-layer-record)
- [The round record](#the-round-record)
- [The ledger](#the-ledger)
- [Dismissed findings across runs](#dismissed-findings-across-runs)
- [Claim, act, confirm](#claim-act-confirm)
- [Resuming](#resuming)
- [The progress log](#the-progress-log)
- [Retention](#retention)

## Where state lives

```bash
SARP_ROOT="$(git rev-parse --path-format=absolute --git-common-dir)/split-and-review"
RUN_ID="$(date -u +%Y%m%dT%H%M%SZ)-$(git rev-parse --short HEAD)"
RUN_DIR="$SARP_ROOT/$RUN_ID"; mkdir -p "$RUN_DIR"
```

`--path-format=absolute` because the run changes directory; `--git-common-dir` because inside a linked
worktree `--git-dir` is per-worktree. One run keeps one state tree whichever worktree drives it.

`$RUN_DIR` holds `state.json`; `progress.log` (written by `record-round`, `gate-result` and `finish`);
`driver.log`, `driver.lock`, `driver.start`, `driver.state.json`, `driver.out` (the driver's); `agents/`
(`<id>.prompt`, `<id>.out`, `<id>.meta` per `sarp-agent` run — the evidence behind every verdict);
`dismissed.log` (anything `sarp-dismissed` complained about); and,
until `finish`, `rounds/<NN>/` (round files, launch files, reviewer output, `codex-home`, `gate.json`).

One thing lives outside the git directory, in the run checkout: `ai-reviews/<feature branch>/`, the
dismissed findings the next run on the branch reads ([below](#dismissed-findings-across-runs)).

## Commands

`sarp-state --help` is authoritative. The ones the loop uses:

| command | what it does |
|---|---|
| `init < config.json` | creates the state; refuses to overwrite |
| `set-plan < {layers,config}` | the layer map from Step 1 |
| `set-config --key K --value V` | one allow-listed key (`repo_root`, `stack_root_sha`, `oracle_tag`, `oracle_sha`, `feature_branch`, `feature_tip`, `reviewers`, `parallel`, `rounds`, `loc_target`, `files_target`, `copy`, `prs`, `steer`, `timeout`, `fix_priority` (frozen once a round is recorded), `loc_band_top`, `loc_max` (both follow `loc_target` when it is set), `dismissed`, `dismissed_dir`, `trunk_pr`, `verifier_engine`, `fixer_engine`, `agent_engine` (legacy, read as a fallback for both), `harness`, `gate`, `checkpoint`, `pr_summary`, `phase`, `run_id`, `layer_ceiling_enforced`, `union`, `integration_branch`); anything else is refused |
| `note TEXT` | a free-form annotation in `.notes` — where every observation that used to become a config key goes |
| `add-findings --layer N --round R --from-round <round.json>` | called by `sarp-ingest` only; normalises priority, dedups, reopens |
| `annotate --id ID --key ancestry\|note --value V` | one field on one entry (`sarp-ingest` writes `ancestry`) |
| `set-verdict --id ID --verdict V …` | the only way a verdict enters; refusals below |
| `pending [--layer N]`, `deferred`, `declined-titles [--layer N]` | reads for dispatch, the checkpoint, the reviewer's do-not-repeat list (a layer's list includes earlier runs' dismissals on its files; the union gate's includes all of them) |
| `import-dismissed` | seeds the ledger with what earlier runs on this branch dismissed (`D-NNN`, layer `prior`); idempotent; run by `set-plan`, and by `add-findings` if nothing has run it yet |
| `fixplan --layer N` | what to fix now, by file, with `rewrite` flags |
| `record-round --layer N --repo-dir <wt> < round.json` | records, decides `clean`/streak/status, writes `progress.log`, saves new dismissals to `ai-reviews/` |
| `gate-result --layer N --repo-dir <wt> < run-checks.json` | the full-suite outcome → `converged` / `confirming` / gate entries / `needs-human` |
| `set-layer --layer N [--status S …]` | `confirming` after a P2/P3 batch; PR fields with `prs:on`; statuses are validated |
| `rehome-layer`, `rename-fingerprint` | plan repairs |
| `summary`, `resume`, `get` | reads |
| `finish` | retention |

`set-verdict` refusals (exit 4): `decline-priority` on a P0–P2 entry, or on a P3 entry when
`config.fix_priority` is `P3` (unless `--decided-by user`);
`decline-duplicate` without `--duplicate-of <existing id>`; `fix` / `fix-later` / `decline-invalid` /
`decline-loop` / `needs-human` without `--agent-run <id>` whose `agents/<id>.out` exists (unless `--decided-by user`, or the
entry is a gate failure); a `--fixer-out` block missing `id`, `status` or `touched_preexisting`, or whose
`check:` runs a whole suite; `fix` / `fix-later` / `pending` / `needs-human` on an entry `sarp-ingest`
dropped at the diff gate (`decline-scope` with evidence starting `not this branch's change:` or
`pre-existing:`), and `fix` / `fix-later` with an `--agent-run` verifier whose block for that id says
`in_layer_diff: no` (both unless `--decided-by user`): only the diff is reviewed.
`touched_preexisting: yes` turns the verdict into `blocked`. A `fix` with
`--fix-commit` increments the layer's `fix_counts[file]`; `--rewrite` records the file as rewritten; a
`fix` on a rewritten file parks the layer `needs-human`.

## state.json

```jsonc
{
  "config": {
    "run_id": "20260909T090500Z-9f2c1ab",
    "phase": "review",                 // preflight | plan | build | review | propagate | union | handback
    "sarp_dir": "/home/me/.claude/skills/split-and-review-pr",
    "repo_root": "/path/to/the/checkout/the/run/started/in",   // the ONE checkout the run may touch
    "trunk": "main", "stack_root_sha": "<trunk commit the layers are built on>",
    "feature_branch": "feat/billing-rewrite", "feature_tip": "<sha before Step 8>",
    "oracle_tag": "sarp-oracle-<run>", "oracle_sha": "<sha>",
    "integration_branch": null,        // set only with prs:on
    "reviewers": ["codex"], "parallel": 8, "rounds": 60, "union_rounds": 30, "loc_target": 400, "files_target": 8,   // both caps frozen once a round is recorded
    "loc_band_top": 500, "loc_max": 1200,   // derived by init from loc_target (1.25x, 3x); stack-check LAYER-SIZE reads them; a state without them keeps the older 2x band and no maximum
    "copy": false, "prs": false, "steer": true, "layer_ceiling_enforced": true,
    "fix_priority": "P2",          // lowest priority verified and fixed; init adds "P2" when the config omits it ("P3" with fix:p3); a state without the key reads as "P2"
    "dismissed": true,             // false with dismissed:off: ai-reviews/ is neither read nor written
    "dismissed_loaded": {"at": "…", "imported": 4, "dir": "<checkout>/ai-reviews/<branch>"},   // written by import-dismissed, never by hand
    "verifier_engine": "codex", "fixer_engine": "claude-opus",   // one selector per role group (codex | claude-opus | claude-fable), each probed at preflight with its model, never assumed
    "harness": "claude",               // claude | codex
    "split_invariants": [],            // { asserts, layers, breaks_if } — the union gate reads these first
    "checkpoint": null, "trunk_pr": null, "finished_at": null
  },
  "layers": [], "rounds": [], "ledger": [], "notes": [],
  "union": null,                       // the union gate's record, created on first --layer union (below)
  "snapshot": ["<sha> refs/heads/…"],  // taken once in Step 1: `git for-each-ref --format='%(objectname) %(refname)'`
  "created": "2026-09-09T09:05:00Z"
}
```

The snapshot is the restore loop's input when a blocker is reported: `sarp-state get '.snapshot[]'`
piped to `git update-ref "$ref" "$sha"`.

## The layer record

```jsonc
{
  "n": 2, "name": "02-parser",
  "branch": "sarp/<run>/02-parser", "base": "sarp/<run>/01-schema",   // bare local names; layer 1's base is the stack root
  "files": ["src/parse.rs", "src/parse_test.rs"], "loc": 214, "size_reason": null,
  "status": "reviewing",   // active | reviewing | converged-pending | confirming | gating | converged
                           // | capped | needs-human | blocked | merged | landed  (record-round and gate-result move it)
  "streak": 1, "streak_target": 2, "last_round": 4,
  "fix_counts": {"src/parse.rs": 3},       // per file, incremented by every fix verdict with a commit
  "rewritten_files": ["src/parse.rs"],     // set by --rewrite; a later fix here parks the layer
  "p2_batches": 1,                         // converged-pending entered this many times (fix-later batches; no limit, the round cap ends the layer)
  "gate_cycles": 0, "gate_tree": "<tree the full suite passed on>", "gate_status": "passed",
  "needs_human_reason": null, "capped_at": null,
  "pr_number": 481, "pr_url": "…", "head_sha": "…"                   // prs:on only
}
```

`files` is the authoritative membership list: `LAYER_FILES` for fixers, attribution in the report.

## The union record

`--layer union` is accepted by every command that takes a layer id. Its record is `.union`, not a `.layers`
entry (so `sarp-drive` never launches it), created by the first `add-findings` or `record-round`:

```jsonc
{ "status": "reviewing", "base": "<config.stack_root_sha>", "branch": "<top layer branch>",
  "streak": 0, "streak_target": 2, "last_round": 2, "fix_counts": {}, "rewritten_files": [],
  "gate_tree": null, "gate_status": null, "capped_at": null }
```

Its ledger entries are `U-001`, `U-002`, …, with `"layer": "union"`; `add-findings --layer union` matches
against **every** layer's entries and `declined-titles --layer union` prints every layer's declines. The
cap is `config.union_rounds` (default 30), applied by `record-round` exactly like a layer's.

## The round record

Exactly what `record-round` stores:

```jsonc
{
  "layer": 2, "round": 4,
  "tree": "<git rev-parse HEAD^{tree} when the round started>", "head": "<sha>",
  "seconds": 47, "all_completed": true, "rate_limited": false, "transient": false,
  "status": "completed",           // completed | refused | voided
  "reviewers": {"codex": {"status": "completed", "finding_count": 2, "degraded": false, "reset": null, "error": null}},
  "raw_findings": 2,
  "patch_id": "<git patch-id --stable of base..head; null when unresolvable>",
  "clean": false,                  // decided here; see review-loop.md §11
  "recorded_at": "2026-09-09T10:11:04Z"
}
```

`clean` is the deciding field and is computed by `record-round` from the round and the ledger; the raw
count is stored so it can never be mistaken for it. A `refused` or `voided` round is stored so the
history is complete and is never clean.

## The ledger

One entry per logical finding, for the whole run; the union gate matches against every layer's entries.

```jsonc
{
  "id": "L2-007", "fingerprint": "<sha1 of file|symbol|normalised title, 16 chars>",
  "layer": 2, "file": "src/parse.rs", "symbol": "parseConfig", "title": "Unchecked index access in parseConfig",
  "body": "…", "tool": "codex", "priority": "P1",
  "first_seen_round": 3, "last_seen_round": 5, "recurrence": 2,
  "duplicate_of": null,            // on a merged repeat: the entry it was merged into
  "similar": [{"id": "L2-003", "verdict": "decline-invalid", "c": 0.41}],   // near-misses handed to the verifier
  "ancestry": "this-layer",        // this-layer | lower-layer | pre-existing | unknown (sarp-ingest)
  "reopened": 1,                   // times a fixed entry was re-raised on a later tree and sent back to a verifier
  "verdict": "fix",                // pending | fix | fix-later | decline-scope | decline-priority | decline-copy
                                   // | decline-duplicate | decline-invalid | decline-nitpick | decline-loop | routed | blocked | needs-human
  "decided_by": "verifier",        // user | policy | verifier | prior-run (a D-NNN entry seeded from ai-reviews/)
  "agent_run": "verifier-20260909T101104Z-4821",   // the sarp-agent run whose .out is the evidence
  "evidence": "Verifier reproduced the out-of-range read with a 0-length config section.",
  "fix_commit": "2512a42…", "fix_subject": "fix(02-parser): bound-check section index in parseConfig",
  "left_alone": "none", "touched_preexisting": "no",   // from the fixer's block
  "gate_cycle": null               // gate entries only (tool "gate", file = the check name)
}
```

**Fingerprint.** `file | symbol | title` with the title lowercased, non-alphanumerics squeezed to single
spaces, trimmed, cut at 80 characters, sha1, first 16 hex characters. Severity and line numbers never
enter it. Beyond the exact key, `add-findings` merges a same-file, same-layer entry whose stemmed title
contains the new one (≥ 0.7; ≥ 0.85 when the symbols differ) and reports the rest at ≥ 0.35 as
`similar`. A merge into a `fix` entry raised on a later tree reopens it (`verdict: pending`, `reopened`
+1) rather than swallowing the re-raise.

**recurrence** separates a finding raised once from one raised every round; an entry reaching 3 is named
in the report as a persistent disagreement without reopening its verdict. **evidence** is the whole
defence of the verdict; for a decline it is the only thing standing between this run and the same
argument next month. **fix_commit** and **fix_subject** are both kept because propagation rewrites the
SHA (verified: `c1cb5dd` became `2512a42`) while the subject stays a stable handle. The set of
`fix_commit` values is what the reconstruction oracle replays.

## Dismissed findings across runs

A finding dismissed on a branch stays dismissed on the next run of that branch. Two scripts do it and
nothing is done by hand: `sarp-dismissed` (the files) and `sarp-state` (the ledger).

**Where.** `<run checkout>/ai-reviews/<feature branch, slashes as dashes>/<layer>.md` — one Markdown file
per layer context, named `NN-<layer name>.md`, and `whole-pr.md` for the union gate. The folder is local:
the first write adds `/ai-reviews/` to the repository's `info/exclude` (shared by every worktree), so the
files never reach a diff, a commit, a PR, the preflight dirty-tree check or a review round's clean-tree
check. A branch folder that git tracks is left alone and the fact is logged to `dismissed.log`.

**What is saved.** Ledger entries with verdict `decline-invalid`, `decline-nitpick`, `decline-loop`,
`decline-scope` when a verifier or the user decided it, and `decline-duplicate` when the entry it points at
is one of those or came from an earlier run. Not saved: `decline-priority` and `decline-copy` (the rule
re-applies itself every run), the mechanical scope declines of `sarp-ingest` (outside the hunks,
pre-existing line — the next run's diff decides those again), and anything fixed, routed, blocked or open.
`record-round` appends after every round and `finish` once more; an entry is written once, keyed on its
fingerprint, and a file is only ever appended to.

**The file.** A short header, then per finding a heading (the title), where it was, how it was raised, the
date and kind of dismissal, the evidence, and one machine line:

```markdown
## Unchecked index access in parseConfig

- Where: `src/parse.rs` · `parseConfig`
- Raised: P1 by codex
- Dismissed: 2026-12-13 as not a real issue (refuted) (decided by verifier)
- Why: every caller passes a section list checked non-empty in loadConfig (src/load.rs:41)

<!-- sarp-dismissed {"fingerprint":"…","branch":"…","context":"02-parser","file":"…","symbol":"…","title":"…","verdict":"decline-invalid","kind":"decline-invalid","evidence":"…","run":"…","dismissed_at":"…"} -->
```

Only the `<!-- sarp-dismissed {…} -->` line is read back; the lines above it are for the person reading.
**To have a finding reviewed again, delete its entry** (heading through that line) or the whole file; to
start a branch from nothing, delete its folder. Folders of merged branches are the user's to clean up.

**The next run.** `set-plan` calls `import-dismissed`: every saved entry for the branch enters the ledger
as `D-NNN` with `"layer": "prior"`, its saved verdict, `"decided_by": "prior-run"` and the old evidence.
The layer plan of the new run does not matter — matching is on file, symbol and title, exactly as within a
run (§ The ledger): an exact or near-verbatim repeat merges into the `D-` entry (`recurrence` counts the
re-raises) and never reaches a verifier; a looser one arrives in `similar` and the verifier's
`duplicate_of: D-NNN` is recorded as `decline-duplicate`. `declined-titles` hands a layer the `D-` entries
on its files, and the union gate all of them. `D-` entries are no layer's: they never count in a round's
`clean`, in a layer's numbers, or in the PR's "findings raised"; `summary` and the PR show them on their
own line.

`dismissed:off` (`config.dismissed: false`) turns the import and the export off for the run.

## Claim, act, confirm

Before any act with an effect outside `$RUN_DIR` that is not idempotent — creating a PR, pushing, the
propagation rebase, moving the feature branch — write a claim with `sarp-state note "claim: <op> <args>
<expected>"`, act, then read reality back and write `sarp-state note "confirm: <op> <what landed>"`.
`gh pr create` is the riskiest instance: a blind retry opens a second PR. Probes, on resume:

| op | probe | landed when |
|---|---|---|
| `create_pr` | `gh pr list --head "$BR" --state all --json number,url,baseRefName,headRefOid` | exactly one row with the claimed base |
| `create_branch` | `git rev-parse --verify --quiet "refs/heads/$BR"` | prints the claimed SHA |
| `push` | `git ls-remote --exit-code origin "refs/heads/$BR"` | exit 0 and the SHA matches |
| `propagate` | `git merge-base --is-ancestor "$NEW_BASE_SHA" "$TOP_BRANCH"` | exit 0 |
| `ready` / `merge` | `gh pr view "$N" --json state,isDraft` | already at the claimed target |

A claim with no confirm means re-probe reality, never blindly re-act. Before propagating, confirm no
rebase is half finished: `test -d "$(git rev-parse --path-format=absolute --git-dir)/rebase-merge"`.

## Resuming

Pick `ls -1 "$SARP_ROOT" | sort | tail -1`. Resume it when `config.finished_at` is null, its
`config.feature_branch` is the branch this invocation was asked to split, and `git rev-parse
refs/tags/<oracle_tag>` still equals `config.oracle_sha`; otherwise start a new run id. Never resume a
`<run>.stale-*` directory — it is a leftover `finish` removes. Then:

```bash
"$SARP_DIR/scripts/sarp-state" --state "$STATE" resume                 # phase, next action, driver, open items
"$SARP_DIR/scripts/sarp-launch-round" --state "$STATE" --recover       # dead rounds, machine line
"$SARP_DIR/scripts/sarp-state" --state "$STATE" get '.layers[] | "\(.branch) \(.head_sha)"'   # validate every ref
```

Per ref: equal to the record — continue; missing but the object exists — `git branch "$br" "$sha"`;
missing locally but on origin — fetch it; a descendant of the record — this run's own later work,
accept it; a non-descendant — a rewrite this run did not make: stop with the snapshot restore loop;
zero commits over its base — structural failure, blocker; oracle tag missing or moved — blocker, and
never re-tag. A resume that recreated any ref passes a fresh `stack-check` before the run continues.

## The progress log

`record-round` appends one line per round; `gate-result`, `finish` and the layer-parking events append
theirs. The shape:

```
2026-09-09T10:11:04Z L2 r4 clean=false raw=2 fix=1 declined=1 p2-later=0 streak=0/2 status=reviewing secs=47
2026-09-09T10:40:12Z L2 gate passed on 0d8a474fc679 -> confirming
```

`tail -f "$RUN_DIR/progress.log"` is how the user watches an unattended run; the orchestrator never
writes it by hand and never narrates the same facts to the chat.

## Retention

```bash
"$SARP_DIR/scripts/sarp-state" --state "$STATE" finish
```

Run unconditionally at the end of Step 8. Keeps `state.json` and `progress.log`; deletes `rounds/`, the
agent prompts (the `.out`/`.meta` evidence stays), the driver's lock and state files, and every
`<run>.stale-*` sibling; stamps `config.finished_at`. The whole tree sits inside the git directory, so it
never reaches a diff or a PR and `git gc` ignores it; the record itself is the user's to delete:

```bash
rm -rf "$(git rev-parse --path-format=absolute --git-common-dir)/split-and-review/<run-id>"
```

`finish` never deletes `ai-reviews/`: the dismissed findings are what the next run on the branch starts
from. A branch's folder is safe to delete once the branch is merged.

With `coderabbit` in the reviewer set, restore `coderabbit.baseBranch` to the value recorded at
preflight, or unset it. Never delete `~/.coderabbit/reviews/`.
