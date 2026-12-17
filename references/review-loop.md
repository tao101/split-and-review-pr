# The review loop

Every layer cycles on its own in its own worktree: a round lands, its findings are ingested, verified,
fixed, the round is recorded, and the driver has the next round in flight within a tick. Layers never
wait on each other until the single propagation. `sarp-state record-round` decides when a layer is done.

## Contents

1. [Preconditions — enforced](#1-preconditions--enforced)
2. [The driver](#2-the-driver)
3. [Fingerprinting and duplicates](#3-fingerprinting-and-duplicates)
4. [The pre-filter](#4-the-pre-filter)
5. [Adversarial verification](#5-adversarial-verification)
6. [The triage rubric](#6-the-triage-rubric)
7. [Design intent](#7-design-intent)
8. [Fixer and rewriter dispatch](#8-fixer-and-rewriter-dispatch)
9. [After a fix wave: the quick check and the fix-check](#9-after-a-fix-wave-the-quick-check-and-the-fix-check)
10. [Recording the round](#10-recording-the-round)
11. [Termination: what record-round decides](#11-termination-what-record-round-decides)
12. [The gate](#12-the-gate)
13. [Benchmark-calibrated triage](#13-benchmark-calibrated-triage)

Names used throughout, read from the layer record: `LAYER` (`.branch`), `BASE` (`.base`), `N` (`.n`),
`NN` (`N` zero-padded to two digits), `WT` (the layer's worktree, `sarp-worktrees` layout).

## 1. Preconditions — enforced

`sarp-review-round` asserts the checked-out branch, a clean tree, a resolvable base with commits over it,
and no round in flight, and refuses otherwise with a `status: refused` round file and the reason. A tree
that changes under a running review lands the same way. Refused rounds are never clean and are never
ingested (`sarp-ingest` says so and exits 0). Nothing here is re-implemented by the orchestrator.

While `rounds/<NN>/round.lock` exists nothing touches **that** worktree. Other layers are unaffected.

## 2. The driver

```bash
"$SARP_DIR/scripts/sarp-worktrees" create --state "$STATE" --branches "$ALL_LAYER_BRANCHES"   # once
"$SARP_DIR/scripts/sarp-drive" --state "$STATE"          # background; first call of EVERY turn and after every record-round
"$SARP_DIR/scripts/sarp-state" --state "$STATE" summary  # one line per layer: status, round, streak n/target, pending, to-fix, p2-later
```

`sarp-drive` is the only thing that starts rounds. Every tick it adopts rounds still in flight, launches a
round for every eligible layer up to `parallel` (status `reviewing`/`active`/`confirming`, nothing in
flight, no landed round unrecorded, no pending entry, round under the cap, worktree present and clean),
relaunches a launcher that died — `failed` (an exit file with a reason) or `killed` (no exit file: the
harness's low-memory kill) — at most three times, then records the round `voided` so it can never count
as clean, and exits the moment a round lands. Layers in `gating`, `converged-pending` or `needs-human`
wait on the orchestrator, not on a reviewer, and are not launched. A second instance while one is alive
exits at once, so calling it at the top of every turn is free.

Its exit object: `landed`, `voided`, `in_flight`, `awaiting_adjudication`, `waiting_on_orchestrator`,
`next`. `driver.log` carries one line per event with a level word — `launch | failed | killed | voided
| refused | exit` — and the exit object; under Claude, `Monitor` that file for an `exit` line; under
Codex the driver detaches itself (`SARP_HARNESS=codex`, `--wait-max 2400`, poll with `wait`).

Adjudicate in **waves**, never a layer at a time: ingest every landed round, then one message with every
verifier, then one message with every fixer (one per layer, concurrent across layers).

Gate on the round file's fields, never on exit codes:

| field | meaning |
|---|---|
| `rate_limited: true` | the window is exhausted — the CLI said so **and** `quota-check` agreed — **stop the run**, report the reset |
| `transient: true` | throttle, overload or dropped stream that the launcher already retried; the driver relaunches, never a stop |
| `status: "refused"` | a precondition failed or the tree moved; nothing to ingest; the driver relaunches the same round number |
| `all_completed: false` | a reviewer errored; the round is not clean; relaunched |
| `reviewers.<tool>.degraded` | the reviewer saw less than it should have — not a clean round (`record-round` knows) |

`parallel:` is a host-wide ceiling: the launcher takes one slot file in `$XDG_RUNTIME_DIR/split-and-review/slots`,
shared by every run on the machine, and waits for MemFree ≥ 2 GiB / MemAvailable ≥ 4 GiB. Nothing about
another run is the orchestrator's business.

Steered Codex rounds take 36–60 s median (p95 ≤ 111 s) outside a monorepo, about 5 minutes in a large one;
the only thing that idles a slot is a layer waiting for adjudication, which is why waves.

## 3. Fingerprinting and duplicates

`sarp-state add-findings` (called by `sarp-ingest`; findings never enter on stdin) keys every finding on
`(file, symbol, normalised title)` and, for a new key, compares the stemmed title against every entry on
the same file in the same layer: a near-verbatim retitle (containment ≥ 0.7, or ≥ 0.85 when the symbols
differ) is merged into the existing entry — `recurrence += 1`, `duplicate_of` set, no verifier spent. A
merge into an entry already **fixed**, raised on a later tree, is reopened as `pending` instead: the
fix may not have held, and a verifier decides. Near-misses (≥ 0.35) are returned as `similar:[{id,
verdict,c}]` on the new entry and travel with it to the verifier (§5), so the verdict on a reworded
restatement is `decline-duplicate`, never a third opinion on the same defect.

Titles only; severity and line numbers never enter the key. Calibrated on a 624-entry ledger from a real
run: 145 entries whose own evidence said "restatement of L…" had reached verifiers with `recurrence: 1`.

**Earlier runs count.** What a previous run on this branch dismissed sits in the ledger from `set-plan` on,
as `D-NNN` entries with layer `prior` (`references/state.md`, "Dismissed findings across runs"). They are
matched like any other entry, whatever layer the finding is raised on: an exact or near-verbatim repeat is
merged and dropped (`sarp-ingest` logs `dup-of D-…` and counts it), a looser match arrives in `similar`
and the verifier answers `duplicate_of: D-…`. Nothing about them is re-verified.

## 4. The pre-filter

`sarp-ingest --state --layer --round` applies, in order, before a verifier is spent on anything:

| # | rule | verdict |
|---|---|---|
| 1 | exact or near-verbatim repeat (§3), of this run's entries or of a `D-NNN` dismissal from an earlier run | dropped; `recurrence += 1`; logged `dup-of <id>` on stderr |
| 2 | **not the diff** — no file cited, file not in `git diff <stack root>..<reviewed head>`, cited lines > 10 from every hunk (a pure removal counts as a hunk at the lines around it), or the reviewer's own severity is `pre_existing` | `decline-scope`, policy; final — `set-verdict` refuses `fix`, `fix-later`, `pending` and `needs-human` on it unless `--decided-by user` |
| 3 | **P3** — from the reviewer's label, or the severity word mapped at ingest (`low`, `trivial`, `nit`…). Only on a `fix:p3` run (`config.fix_priority` `P3`) does P3 go on to the verifier | `decline-priority`, policy |
| 4 | **copy** — wording, labels, docs prose, comments (path or phrase); off with `copy:on`. On a `fix:p3` run, a code comment or docstring is P3 material, not copy | `decline-copy` |
| 5 | **ancestry** — `git blame` of the first cited line at the reviewed head: reachable from the stack root → `pre-existing`; from the layer base → `lower-layer`; else `this-layer`. A cited range that covers a line the layer changed, or sits within 3 lines of one it removed, is `this-layer` regardless (`lower-layer` when a lower layer made that change) | `pre-existing` and not P0/P1 → `decline-scope`, final like rule 2; `lower-layer` or `cross_layer` → `routed` |
| 6 | anything else | printed as a survivor: `{id, file, symbol, title, priority, tool, ancestry, reopened, similar, fix_history}` — `fix_history` is what this run already fixed on the same file (`id, title, fix_commit, fix_subject`, newest last) |

A P0/P1 on a pre-existing line still reaches a verifier, because a branch can expose an old defect; the
verifier's `in_layer_diff` settles it. A round without a resolvable head turns rules 2 and 5 off and says
so on stderr. The stderr summary counts every drop by rule.

**P0 through P2 are verified; P3 and lower is ignored** (P3 is verified too on a `fix:p3` run). P0: security, data loss or corruption, a
crash, wrong data written. P1: wrong behaviour a caller can reach, a silent failure, a broken contract.
P2: a correctness risk the change introduced with a plausible but undemonstrated failure — an unhandled
error path in new code, a resource left open, validation omitted. P3: a real, low-impact problem in the
changed code with a concrete fix — a misleading name, dead or duplicated code, a comment that contradicts
the code, a needless cost with an obviously cheaper form, a missing test for a branch the change added.
Pure taste is not even P3. On the default floor none of this reaches a verifier; on a `fix:p3` run the
verifier refutes the pure taste and confirms the rest. Claude findings carry a severity word, mapped at ingest; an unlabelled finding
reaches the verifier, which assigns the priority in its block.

## 5. Adversarial verification

Batch survivors **by file, up to four per verifier**; never several verifiers on one finding. Dispatch:

```bash
"$SARP_DIR/scripts/sarp-agent" --state "$STATE" --role verifier --prompt-file <f> --cwd "$WT"   # background, one message for the wave; runs on config.verifier_engine
```

with `references/agents/finding-verifier.md` as the prompt, substituting `FINDING` (with its ledger `id`),
`LAYER_BRANCH`, `LAYER_BASE`, `STACK_ROOT` (`config.stack_root_sha`), `ANCESTRY` (the survivor's
`ancestry`) and `FIX_FLOOR` (`config.fix_priority`: `P2` unless the run was launched with `fix:p3`); append
the survivor's `similar` list to `FINDING` as `SIMILAR: <id> <verdict> <title>` lines and its `fix_history`
as `FIX_HISTORY: <id> <fix_commit> <fix_subject> — <title>` lines (`FIX_HISTORY: none` when it is empty).
The first stdout line is `run: <id>`; keep it — every verdict below cites it. **Join results on `id`
only.** The verifier's block: `id, verdict (confirmed|refuted|needs-human), priority, claim, file, symbol,
in_layer_diff (yes|lower-layer|no), intent, evidence, [duplicate_of], [loop_of], [scope_creep], [changed_line]`.
`changed_line` is the diff line that causes the failure; a `confirmed` on `ANCESTRY: pre-existing` or `unknown` without one is `in_layer_diff: no`. Its `evidence` must quote the
ANCESTRY line or the command that overturned it.

| verifier says | record |
|---|---|
| `confirmed`, P0/P1, `in_layer_diff: yes` | `--verdict fix --agent-run <id>` |
| `confirmed`, P2, `in_layer_diff: yes` (P3 as well on a `fix:p3` run) | `--verdict fix-later --agent-run <id>` (the P2 batch; §11) |
| `confirmed`, P3 by the verifier's rating, on the default floor | a nitpick, not fixed: `--verdict decline-nitpick --agent-run <id>`, evidence the verifier's (`decline-priority` instead when the entry carried no P0–P2 label). On an entry the reviewer labelled P0–P2, the evidence must say why the claimed failure cannot happen; a downgrade that only says "low impact" goes back to a verifier, it is not recorded |
| `confirmed`, `in_layer_diff: lower-layer` | `--verdict routed`; re-ledger on the owning layer |
| `confirmed`, `in_layer_diff: no` | `--verdict decline-scope --agent-run <id>` — no line of the diff causes it; the failure would exist with the branch reverted. Ignored at any priority: `set-verdict` refuses `fix` and `fix-later` that cite this verifier run for this id |
| `refuted` with `duplicate_of:` | `--verdict decline-duplicate --duplicate-of <id>` (a `D-NNN` id from an earlier run is a valid target) |
| `refuted` with `scope_creep: yes` | `--verdict decline-scope --decided-by verifier --agent-run <id>`, evidence the verifier's: it asks for an addition, and nothing the branch introduced breaks without it |
| `refuted` with `loop_of:` | `--verdict decline-loop --agent-run <id>`, evidence naming the earlier entry and its fix commit: doing what the finding asks would undo that fix (A→B→A) |
| `refuted` | `--verdict decline-invalid --agent-run <id>` |
| `needs-human` with a recommended option (incl. "leave it") | take it, `--decided-by policy`, evidence names the alternatives |
| `needs-human`, no recommended option | `--verdict needs-human --agent-run <id>`; deferred to the checkpoint |

A `confirmed` whose evidence restates the finding instead of naming a failure (for a P3, a concrete
improvement) is `refuted`. `set-verdict`
refuses `fix`, `fix-later`, `decline-invalid` and `needs-human` without `--agent-run`, and refuses
`decline-priority` on a P0–P2 entry, and on a P3 entry when the run's floor is `P3`; it refuses `decline-loop`
without `--agent-run` too. Re-verification never happens: an adjudicated fingerprint stays
adjudicated for the run, the union gate included, and a dismissed one for the next run on the branch as well.

**Loops.** The reviewer does not know what the loop already fixed, so it can ask for the opposite of an
earlier fix: round 3 says "guard this read", the fixer guards it, round 5 says "the guard hides errors,
remove it". Fixing that is A→B→A and the layer never converges. The verifier is the one place that sees
both sides — the finding and `FIX_HISTORY` — and it refutes a finding that would put the code back the way
it was before a fix an earlier finding was confirmed for (`loop_of: <id>`). It does not refute a real
regression: a failure the fix introduced that the earlier state did not have is `confirmed`, and its
evidence says what the earlier fix must keep, so the fixer corrects it without flipping it back.

Independence is structural: the verifier gets the finding and the layer, never the reviewer's reasoning
or the other verdicts, and starts from refutation. Never poll several agents on one finding.

## 6. The triage rubric

| verdict | fires when | evidence the entry owes |
|---|---|---|
| `fix` / `fix-later` | confirmed, in this layer's diff, correction needs no decision outside the layer | the failure scenario |
| `routed` | confirmed, `lower-layer` | the layer named |
| `decline-scope` | not required to correct something this branch introduced, at any priority: pre-existing code, or scope creep (an addition nothing breaks without) | why the branch did not cause it |
| `decline-invalid` | refuted | the refuting fact and where it was read |
| `decline-duplicate` | restates an adjudicated entry | `duplicate_of` |
| `decline-priority` | P3 by the reviewer's label on the default floor; never on a `fix:p3` run | the label or the verifier's rating |
| `decline-copy` | text a person reads, not behaviour | the path or phrase |
| `decline-nitpick` | true but not worth a fix: the verifier rates it P3 on the default floor, or it names no concrete failure (P0–P2) or no concrete improvement (P3 on a `fix:p3` run) | what was checked |
| `decline-loop` | doing what it asks would undo a fix this run already made for a confirmed finding (A→B→A) | the earlier entry and its fix commit |
| `blocked` | the fixer could not make it green, touched pre-existing code, or a cycle | what was tried |

Gate on the failure, never on the severity. Scope creep — improving code the layer merely touched,
generalising for a caller that does not exist, hardening behaviour that predates the layer — is
`decline-scope`. A refuted finding is settled: never brought to the user, never re-verified. Two things
that were wrongly escalated in a real run and are plainly `fix`: a regression from this loop's own earlier
fix, and a propagation conflict (`references/propagate.md`). A finding that only matters if layers ship
incrementally is `decline-scope`.

## 7. Design intent

The loop must not undo a deliberate decision. Intent is proven by an artifact — a comment stating the
decision, a test asserting the behaviour, a commit message with the rationale, a guard that only makes
sense as a decision. "The code currently does X" is the finding's premise, not evidence. On `intent: none
found` for a fix that changes observable behaviour, spend one lookup before dispatching a fixer:

```bash
git log --no-merges -L "$START,$END:$FILE" | head -80
git log --no-merges -S "$SYMBOL_NAME" --oneline
```

Proven intent plus a trade-off engineers could disagree about: keep the author's choice (`decline-scope`,
policy, naming the artifact) unless the verifier proved concrete harm. Intent the finding plainly
supersedes: fix, quoting the artifact.

## 8. Fixer and rewriter dispatch

```bash
"$SARP_DIR/scripts/sarp-state" --state "$STATE" fixplan --layer "$N"
```

returns what to fix now, grouped by file: confirmed `fix` entries without a commit and, when the layer is
`converged-pending` or `confirming`, the `fix-later` batch; per file `prior_fixes`, `rewrite` and
`rewritten_before`. One fixer per file, `--check-paths` naming the files it will touch:

```bash
"$SARP_DIR/scripts/sarp-agent" --state "$STATE" --role fixer --prompt-file <f> --cwd "$WT" --check-paths <files> > <out>
```

with `references/agents/finding-fixer.md`, substituting `FINDING`, `LAYER_BRANCH`, `LAYER_FILES` (the
layer record's `files`). `sarp-agent` runs it on `config.fixer_engine` (the rewriter too), prepends `ALLOWED_CHECK`, runs the fixer at `nice -n 10` with
`SARP_NO_SUITE=1`. Fixers run in **that layer's worktree**, serialised within a layer, concurrent across
layers, never while its `round.lock` exists.

**`rewrite: true`** — the file already took three fixes in this layer. The next patch is not another
patch: dispatch `--role rewriter` with `references/agents/file-rewriter.md` (`FILE`, all its `FINDINGS`,
the `FIX_HISTORY`, `LAYER_BRANCH`, `LAYER_FILES`), record each fix with `--rewrite`, and after the
fix-check the layer continues. A later confirmed finding on a rewritten file parks the layer
`needs-human` with the history; the driver moves on. In the analysed runs 59% of fixes landed on a file
the same layer had already fixed (one layer: 45 fixes on one file over 40 rounds).

A fixer that returns `blocked` has reverted its own work; record `blocked`. `touched_preexisting: yes`
becomes `blocked` automatically.

## 9. After a fix wave: the quick check and the fix-check

No suite. After the wave, in the worktree:

```bash
"$SARP_DIR/scripts/run-checks" --repo-dir "$WT" --scope quick          # lint + typecheck, seconds, no lock; SARP_GATE=none skips it
"$SARP_DIR/scripts/sarp-review-round" --layer "$LAYER" --base "$BASE" --round "${R}f" \
    --out "$RUN_DIR/rounds/$NN" --state "$STATE" --commit HEAD             # fix-check: reviews the fix commit only
```

A P0–P2 the fix-check raises against the fix goes straight back to the fixer in this round; the batch is
amended. A P3 it raises (a `fix:p3` run only) is left for the confirmation round, which confirms and batches it. Only a clean
fix-check stays. Then record the fix on each entry:

```bash
"$SARP_DIR/scripts/sarp-state" --state "$STATE" set-verdict --id "$ID" --verdict fix --agent-run "$RUN" \
    --fix-commit "$SHA" --fix-subject "<subject>" --fixer-out <out> [--rewrite]
```

`--fixer-out` is the fixer's block; a block missing `id`/`status`/`touched_preexisting`, or whose `check:`
runs a suite, is refused and the fix is thrown away. A quick check that fails reverts that file's batch
(`git stash push -u -- <paths>`) and re-dispatches once with the output added to `FINDING`; a second
failure is `blocked`. Full suites run once, at the gate (§12): a real run spent 8.6 hours in 511 per-fix
gates, and fixers running whole suites were the "don't use all my CPUs" incident.

## 10. Recording the round

```bash
"$SARP_DIR/scripts/sarp-state" --state "$STATE" record-round --layer "$N" --repo-dir "$WT" < "$RUN_DIR/rounds/$NN/round-$R.json"
```

Refused while any finding is `pending`, for a duplicate `(layer, round)`, for a round object missing
`round/tree/head/seconds/all_completed/findings`, and above `config.rounds` (the layer becomes `capped`).
It prints `{status, clean, streak, target, line, next}` and appends `line` to `progress.log`; do exactly
what `next` says. A round that applied no fix makes no commit; a fix wave commits once per file batch
with a subject naming the layer and round.

## 11. Termination: what record-round decides

**clean** = every reviewer `completed` and not `degraded`, not `refused`/`transient`/`rate_limited`, and
the round left nothing `fix`, `pending`, `blocked` or `needs-human` — `fix-later` and every `decline-*`
leave a round clean. **streak** = consecutive clean rounds with the same patch-id (`git diff BASE..HEAD |
git patch-id --stable`, invariant under propagation). **target** = 1 for a layer that never took a `fix`,
2 otherwise. A reviewer's silence is not evidence — median overlap between two runs over the same code
is 0.00 — but on a layer that never produced a real finding the second round found nothing in 47% of all
rounds analysed; the second clean round is kept where a fix happened.

Statuses, in the order a layer moves through them:

| status | meaning | what happens next |
|---|---|---|
| `reviewing` | streak short of target | the driver launches the next round |
| `converged-pending` | streak reached, `fix-later` entries waiting | `fixplan` → one fixer wave → fix-check → `set-layer --status confirming` |
| `confirming` | one round must be clean after a fix wave (P2 batch or gate fix) | the driver launches exactly one round; clean with new `fix-later` entries → `converged-pending` (another batch); clean otherwise → `gating` (or `converged` if the gate already passed on this tree); not clean → `reviewing` |
| `gating` | reviewers silent; the full suite has not passed on this tree | §12 |
| `converged` | gate passed on the reviewed tree | terminal |
| `capped` | `config.rounds` reached without convergence | terminal; reported, never asked |
| `needs-human` | a fix after a rewrite, or three failed gate cycles | terminal until the checkpoint |
| `blocked` | structural failure | terminal |

There is no batch limit: the layer batches until a confirmation round confirms nothing new (P2, and P3 on a
`fix:p3` run), and the round cap is what ends a layer whose reviewers never stop finding (`capped`,
reported). A→B→A is stopped before it becomes a fix, at the verifier (`decline-loop`, §5), and the third fix
on one file is the last per-finding fix it gets (§8); `record-round` itself does not look for cycles.

## 12. The gate

When `record-round` says `gating`, in the worktree, once:

```bash
"$SARP_DIR/scripts/run-checks" --repo-dir "$WT" --scope full > "$RUN_DIR/rounds/$NN/gate.json"   # or --scope ci
"$SARP_DIR/scripts/sarp-state" --state "$STATE" gate-result --layer "$N" --repo-dir "$WT" < "$RUN_DIR/rounds/$NN/gate.json"
```

- **passed** on the tree the last round reviewed → `converged`. Passed on a changed tree (a gate fix
  landed) → `confirming`; the driver runs one round.
- **failed** → one ledger entry per failing check (`tool: gate`, verdict `fix`, evidence the output tail),
  `gate_cycles += 1`; `fixplan` lists them; a fixer wave (`--decided-by policy` is allowed for gate entries,
  no agent run needed) and the full suite again. After three failed cycles the layer is `needs-human`.
- `no_checks_found` counts as passed for the state machine and is named in the report.

`run-checks` takes the repository-wide checks lock for `full`/`ci` and caps runners at 25% of threads; a
layer waits for the lock rather than failing.

## 13. Benchmark-calibrated triage

Six real reverted bug-fixes, 67 findings, 18 judges: Claude at `max` (the level was `max` when measured; it is now pinned to `medium`) 53 findings (21 serious, 12 nitpick, 20
scope creep, 0 false, 40% precision); Codex 7 findings, all serious, 100% precision. Zero false findings
means a survivor of the changed-files test is very likely real: spend verification on **whether it
matters here**, not on whether it is true. Across thirteen real runs 55–100% of raw Codex findings were
P2/P3 and 30–50% of verified findings were refuted; 95 of 153 "refutations" in one run were P3 relabels,
which is why priority is settled at ingest.
