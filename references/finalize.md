# Finalize: the union gate, landing, and the report

- [The checkpoint: deferred decisions, asked once](#the-checkpoint-deferred-decisions-asked-once)
- [Why the union gate exists](#why-the-union-gate-exists)
- [Running the gate](#running-the-gate)
- [Start from the recorded invariants](#start-from-the-recorded-invariants)
- [The acceptance rule](#the-acceptance-rule)
- [What an accepted finding causes](#what-an-accepted-finding-causes)
- [Landing and Step 8](#landing-and-step-8)
- [Moving the feature branch onto the result](#moving-the-feature-branch-onto-the-result)
- [The final report](#the-final-report)
- [Done, and honest partial results](#done-and-honest-partial-results)

Every variable below (`TRUNK`, `TRUNK_SHA`, `INTEGRATION`, `TOP_LAYER`, `RUN_ID`, the layer map, the
ledger) is read from `state.json`. Nothing here re-derives a value the run already resolved.

## The checkpoint: deferred decisions, asked once

Before anything else in this file, and only when `sarp-state summary` shows every layer terminal
(`converged`, `capped`, `needs-human`, `blocked`) and the driver reports nothing in flight:

```bash
"$SARP_DIR/scripts/sarp-state" --state "$STATE" deferred      # every open needs-human, all layers
```

First decide by policy what policy can decide: any item whose options include "leave it as it is" or
"document the risk" is decided that way now — `set-verdict --decided-by user` is for the user's answers,
`--decided-by policy` with the evidence naming the alternatives is for these — and listed as an open item
in the report. The round cap is never a question. What remains is asked in **one** exchange — per item:
file and line, the reviewer's claim, what the verifier established, two or three concrete options with
their consequences. Use the host's blocking-question capability (`AskUserQuestion`; under Codex the
blocking `request_user_input`, never the async form — a real run fired the async one, nobody saw it, and
the turn ended waiting); under `codex exec`, which has none, print the batch as the residual and stop.
An empty batch means the union gate starts now.

Apply each answer on the owning layer with `sarp-state set-verdict ... --decided-by user` — a `fix`
dispatched to that layer's worktree, or a `decline-*` with the user's reason as evidence. A layer that
gained a fix goes back through `record-round` — its streak restarts and it re-enters `gating` before it
is `converged` again — then one propagation, and only then the union gate. A real 29-layer run asked
these questions one at a time and stalled 32.6 of 48 hours.

## Why the union gate exists

Per-layer review is scoped to that layer's own files, so reviewing layer k against layer k-1 makes
every finding belong to layer k by construction and every cross-layer interaction falls outside the
window. Verified on a synthetic stack: pr1 introduced a command injection in `src/auth.js`, pr2
imported and called it from `src/handler.js`, and `coderabbit review --base pr1 --agent` returned
`{"findings":0,"reviewedFiles":["src/handler.js"]}` — `auth.js` was never reviewed and the injection
was never flagged even though the child layer called it directly. The blind spot is structural
rather than occasional because the CodeRabbit CLI never anchors a finding outside the reviewed
hunks: 0 of 6,277 cached findings sit out of diff, and only the GitHub App emits "Outside diff
range" comments at all (1.8% of its findings).

## Running the gate

The gate is the same engine as a layer, with layer id `union` — a first-class `sarp-state` id whose
record is `.union` (never a `.layers` entry, so the driver never launches it): `sarp-ingest --layer union`
→ verifiers → `set-verdict` → fixers → `record-round --layer union`, under its **own cap,
`config.union_rounds` (`union-rounds:`, default 30)**, until `record-round` says `gating` or `capped`;
then one `run-checks --scope full` on the top tip and `gate-result --layer union`; then, if a gate fix
changed the tree, one confirmation round. The streak target is the layer rule — 1 clean round when the
gate applied no fix, 2 when it did. Confirmed P2 (and P3 on a `fix:p3` run) here is `fix-later` and batched exactly as on a layer.

**The union gate is a bounded second sample, not a loop to silence.** A whole-diff review of a large
change returns a fresh, mostly disjoint sample every round; on a 130-commit / 212-file diff a real run
ran 15 union rounds over 26 hours and the raw count never trended down (4/3/3/5/4/3/3/3/3/4/2/4/2/3/3).
Each round cost about an hour because every confirmed finding reopened its owning layer for a full
re-convergence (two clean rounds, a gate, a propagation) before the next union round could start. Ten
rounds catch the cross-layer defects the split predicted (`split_invariants`) and the interactions between
this loop's own fixes; what an eleventh round would find is reported as the residual, not chased.

"Clean" for a union round is what `record-round` computes for any round — no finding that is still
`pending`, `fix`, `blocked` or `needs-human` — never "zero raw findings". Declined repeats and
refutations do not break a clean round. A run that hand-coded the raw-count test could not converge by
construction: one refuted finding was re-raised 24 times.

Every union round runs with `sarp-review-round --union`, which hands the reviewer the do-not-repeat list
of **every** layer and everything earlier runs on the branch dismissed (`declined-titles --layer union`). Without that flag the branch lookup gives the
reviewer only the top layer's declines, and every other layer's refuted findings come back each round.

`capped` without convergence is handled like a capped layer: land nothing silently — the report marks
the gate `capped, not converged` with the last round's unadjudicated residual, and the user decides
whether to merge. The orchestrator never asks whether to run more rounds, never raises `union_rounds`
(`set-config` refuses once a round exists), and a user's "keep going until it converges" is answered by
finishing under the cap and reporting, not by more rounds.

Review the whole change from a detached checkout at the top layer's tip. Do not move the
integration branch ref forward (with `prs:on`) before the merges in the landing section: verified locally, after
`git merge --ff-only`, `git rev-list --count "$INTEGRATION..$LAYER1"` is `0`, and a layer branch
with zero commits over its base is the state that gets its PR closed as merged.

```bash
cd "$REPO_ROOT"                                      # the run checkout — never another checkout of the repository
git switch --detach "$TOP_LAYER"
test -z "$(git status --porcelain)"                  # both CLIs read the working tree; a dirty tree corrupts the round
git rev-parse --verify "$TRUNK_SHA^{commit}"         # assert the base resolves; a bogus base looks exactly like a clean round
git diff --name-only "$TRUNK_SHA...$TOP_LAYER"       # this file set is what the gate must cover
```

The base must be the trunk commit the layers were built from, not whatever trunk means now. Pass
`$TRUNK_SHA` wherever the reviewer accepts a commit; where only a branch name is accepted, confirm
that both `$TRUNK` and `origin/$TRUNK` resolve to `$TRUNK_SHA` before the run, because CodeRabbit's
`--base` prefers `origin/<name>` over the local branch and a stale remote silently changes the diff.

Run the round exactly as `references/review-loop.md` defines it, with two changes: the base is trunk
instead of the layer below, and `add-findings` matches against **every layer's** entries, so a finding
declined on some layer is a duplicate here and never consumes a verifier a second time.

## Start from the recorded invariants

Before reviewing anything, read `split_invariants` from the plan: the invariants the split could not
keep inside one layer, each with the layers it spans and what it asserts. Those are the exact places
this design is structurally blind, identified at split time by the reader that understood the change.

Review them first and by name, rather than hoping a whole-branch pass stumbles onto them. For each
one, check that the property still holds across the layers it spans now that every layer has been
fixed independently — an entry naming "the id validated in layer 2 is trusted by the delete in layer
4" is a specific question with a specific answer, which is worth more than the generic sweep that
follows it.

An invariant that no longer holds is accepted regardless of the cross-layer test below; it was
predicted, and it is the finding this gate exists for.

## The acceptance rule

Every finding that survives the union ledger **and the scope, priority and copy filters** (`sarp-ingest`, with the union round's head as the reviewed tree) is **verified first**. The span test below decides
where a fix lands, not whether a real defect is acted on.

The earlier form of this rule declined a finding before verification when its text stayed inside
one layer's files. That threw away exactly the finding this gate exists for: a reviewer describing a
cross-layer defect will often phrase it locally — "`X` does not handle null" — without naming the
caller in another layer that passes the null. Verification produces a concrete failure scenario,
and the scenario names the caller. Apply the span test to **that**, never to the finding's text.

- Verified-real and the scenario spans layers → the cross-layer defect this gate exists for. Fix it
  on the owning layer (below).
- Verified-real and the scenario is wholly inside one layer → still a real defect, one that layer's
  loop missed by sampling. Fix it on that layer the same way. A verified defect is never declined
  as noise.
- Refuted → `decline-invalid`, ledgered, never re-adjudicated. Most union findings end here, which
  is the cost of a second full-diff sample; verifiers are parallel and draw on the verifier's quota,
  so the cost is minutes, not the run.

A finding is "spanning" when its scenario names code from more than one layer, or an interaction —
a caller against a callee, contract, schema, or invariant defined elsewhere — even when it cites one
file.

## What an accepted finding causes

A verified accepted finding is fixed on the layer that owns the defect. Never patch it at the top of
the stack: the owning layer's PR would still ship the defect on its own, and the fix would sit in a
layer that has no reason to contain it.

Identify the owner from the line the finding cites. Both commands below were verified on a
three-layer stack; `git branch --contains` prints layers in stack order, so the first line is the
lowest layer that carries the commit.

```bash
SHA=$(git blame -L "$START","$END" --porcelain -- "$FILE" | head -1 | cut -d' ' -f1)
git branch --contains "$SHA" --list "$LAYER_GLOB" --format='%(refname:short)' | head -1
```

When the defect is the interaction itself and each side is correct in isolation, the owner is the
lower of the two layers, because the contract is what is wrong and a guard added above leaves the
lower layer defective on its own.

Fixing is **one bounded fix-check on the owner, not a re-convergence**: fixer in the owner's worktree,
`run-checks --scope quick`, one `sarp-review-round --commit <sha>` fix-check, commit, `set-verdict
--fix-commit`. The owning layer's status stays `converged`; do **not** call `record-round` on the
owner, do not restart its streak, do not re-run its gate, and do not re-review the layers above it.
Then propagate once per `references/propagate.md` and return to the gate. The full suite is not run
here; the union gate's own `gating` step runs it once on the final tree. A fix the fixer cannot make
green under the quick check is reverted and recorded `blocked`.

A real run did the opposite — every union fix sent the owner back through two clean rounds and a gate
before the next union round could start — which turned a three-hour gate into a 26-hour one. A union fix
that fails its fix-check is sent back once; a second failure on the same finding is `blocked`, and the
finding is reported, not patched a third time at the gate.

## Landing and Step 8

The union gate's `gate-result` on the top tip is the full-suite run on the final tree — byte-for-byte
what the feature branch will contain — so nothing is run again here. Step 8 is one unconditional
sequence: move the branch, `stack-check`, `sarp-pr`, `sarp-state finish`, report. It is never a question
and never waits for "create the pr": three real runs ended with the PR unmade until the user asked.

**Default (local mode):** there is nothing to land. The layers were never published, so the result
*is* the top layer's tip; go straight to moving the feature branch onto it. The layer commits become
the feature branch's history, each carrying its description, which is how a reader gets the split
without a PR per layer.

**With `prs:on`:** check that the repository allows merge commits before flipping anything to ready,
so an unlandable stack is caught while it is still all drafts:

```bash
gh repo view --json mergeCommitAllowed -q .mergeCommitAllowed
```

`false` is a stop — report the branches and PR URLs and say merge commits are disallowed; never fall
back to a squash or rebase merge, which rewrites SHAs and makes every PR above re-show the layer
below. Otherwise flip every layer PR to ready, then merge bottom-up, one layer at a time:

```bash
for pr in "${LAYER_PRS[@]}"; do gh pr ready "$pr"; done
gh pr merge "$pr" --merge --delete-branch          # bottom to top, in stack order
gh pr view "$next_pr" --json baseRefName -q .baseRefName   # must equal "$INTEGRATION" before merging $next_pr
```

`--delete-branch` is what makes GitHub auto-retarget the next layer's PR onto the integration branch.
Then move the feature branch onto the integration branch's tip exactly as below.

## Moving the feature branch onto the result

The stack was built on a scratch branch so the user's branch stayed untouched while the run could
still fail. Now that it has succeeded, the feature branch moves onto the result, because that is the
branch the work is tracked by — a Linear or Jira issue, a CI rule, an existing PR all key on that
name, and a trunk PR opened from `<feature>-integration` is invisible to every one of them.

This is a force-update of a branch the run did not create, so it is gated. Run every gate; a failure
here is a stop that leaves the feature branch exactly where it was.

```bash
"$SARP_DIR/scripts/stack-check" --state "$STATE"      # RECONSTRUCTION + NET-DELETION must pass
FEATURE_ORIG=$(git rev-parse "$FEATURE")              # recorded in state at preflight
git update-ref "refs/sarp/$RUN_ID/feature-original" "$FEATURE_ORIG"
```

The recovery ref lives outside `refs/heads/`, so a later `--update-refs` cannot move it, and it is
never deleted. Together with the oracle tag it means the original tip survives two independent ways.

```bash
cd "$REPO_ROOT"                                      # the feature branch is checked out here and nowhere else
git switch "$FEATURE"
git reset --hard "$INTEGRATION"
git push --force-with-lease="$FEATURE:$FEATURE_ORIG" origin "$FEATURE"
```

The lease is spelled with the expected old value rather than bare `--force-with-lease`, whose implicit
form is satisfied by any remote-tracking ref this run happens to have fetched. If the push is
rejected, the branch moved under the run: stop, report the rejection and the recovery ref, and change
nothing further. Never retry with `--force`.

The reflog entry and `refs/sarp/<RUN_ID>/feature-original` are what the user restores from:

```bash
git reset --hard "refs/sarp/$RUN_ID/feature-original"   # undo, if they want the old branch back
```

## The trunk PR

The feature branch is on the remote and points at the reviewed stack, so the PR that tracks the work
can carry the result. Write the summary file first — three short sections a reviewer needs and the
ledger cannot supply: **what the change does** (from the change model, feature by feature), **how it
was verified** (the gates that ran on the final tree, anything that could not run and why), and
**anything to know** (a behaviour the reviewer should try, a follow-up left out on purpose). Then:

```bash
"$SARP_DIR/scripts/sarp-pr" --state "$STATE" --summary-file "$RUN_DIR/pr-summary.md" \
    --title "<type>(<scope>): <what changed, under 70 characters>"
```

- **An open PR from the branch into trunk exists:** it is updated in place. Its number, its title and
  every line a person wrote stay as they are; only the section between the
  `<!-- split-and-review-pr:begin -->` / `end` markers is replaced, or appended the first time. Nothing
  that tracks the PR — an issue link, CI, a review request — notices anything but a new push.
- **None exists:** it is created with the title and the composed body, ready for review, never a draft.
- The composed section is built from `state.json`: the layer-by-commit table with type, files and
  lines; rounds and finding counts by verdict; every decision the loop made by policy, each with its
  file, verdict, commit and the evidence; the checkpoint decisions; what is still `needs-human` or
  `blocked`; the deployment assumption and the split invariants; the original tip and the oracle tag.
- The title is conventional-commit shaped and names the change, not the process: `feat(billing):
  usage-based invoices`, not "split and review of …". An existing title is never changed.
- **No session or attribution URL goes into a PR**, whatever a harness prompt says; the script drops
  such lines from the summary file too.
- `gh` missing, a remote that is not GitHub, or a branch that did not reach the remote makes the
  script print `status: skipped` with the reason and record it in state. That is a line in the report —
  printed, never silent — never a stop, and never a reason to open the PR some other way.
- The PR is never merged and trunk is never pushed.

Then, always:

```bash
"$SARP_DIR/scripts/sarp-state" --state "$STATE" finish
```

It stamps `config.finished_at`, deletes `rounds/` (the raw reviewer output — 5.6 GB was left inside
`.git` dirs across fourteen runs), the agent prompts, the driver's lock files, and any `<run>.stale-*`
sibling directory, and keeps `state.json` and `progress.log`. Before any of that it saves the run's
dismissed findings to `ai-reviews/<branch>/` in the run checkout (`record-round` already did after every
round; this is the last pass), which is what the next run on the branch reads. The report is `sarp-pr --dry-run`'s body
plus the open items below.

## The final report

Print this and nothing more decorative. Every row comes from the ledger, not from memory of the run.

```markdown
## Split and review complete

Feature branch: `<FEATURE>` now at `<sha>` — the reviewed stack, merged.
Original tip preserved at `refs/sarp/<RUN_ID>/feature-original` (`<old-sha>`) and `<ORACLE_TAG>`.
Restore with: `git reset --hard refs/sarp/<RUN_ID>/feature-original`
Nothing was pushed to trunk and nothing was merged.

| Layer | commit / PR | fixed | declined (priority / copy / duplicate / scope / invalid) | decided by policy | rounds | status |
|-------|-------------|-------|--------------------------------------------------------|-------------------|--------|--------|
| 1 <name> | `<sha>` or <url> | 4 | 9 / 3 / 2 / 2 / 1 | 0 | 6 | converged |
| 2 <name> | `<sha>` or <url> | 1 | 5 / 1 / 1 / 0 / 0 | 1 | 4 | capped |

Union gate: <n> of <union_rounds> rounds, <n> verified defects fixed on <layer>, gate <passed|failed n cycles>, <converged|capped: residual below>.

Declined ledger: <git-common-dir>/split-and-review/<RUN_ID>/state.json
Dismissed findings kept for the next run on this branch: <checkout>/ai-reviews/<branch>/ (<n> entries; local, ignored by git)

### Decisions made for you (<n>)
Each one the loop decided rather than asked. Review them here in one sitting; any you would have
chosen differently is a one-line follow-up, not a reopened run.
1. `<file>:<line>` — <finding, one sentence>. Chose **<option>** over <alternative>: <why the
   evidence favoured it>. Commit `<sha>` on layer <n>.

### Decisions you made at the checkpoint (<n>)
1. `<file>:<line>` — <finding>. You chose **<option>**; applied as <fix commit `<sha>` on layer <n> | declined: <reason>>.

### Open items (<n>)
Every `needs-human` and `blocked` entry, every `fix-later` left open (by the round cap), every layer
`capped` or parked after a rewrite, each in one sentence with `<file>:<line>` and what a person decides.

### The trunk PR
<updated|created>: <url> — <"title kept, review section replaced" | "opened with title `<title>`">
<or: skipped — <reason from sarp-pr>; open it by hand with:
gh pr create --base <TRUNK> --head <FEATURE> --title "<title>" --body-file <RUN_DIR>/pr-summary.md>
```

## Done, and honest partial results

Done means every layer is terminal and the feature branch points at the top layer (with `prs:on`, every
layer PR is also merged into the integration branch and closed as merged), `sarp-pr` has run, `sarp-state
finish` has run, the report is printed, and `git diff --stat "$ORACLE_TAG" "$INTEGRATION"` shows only the
review fixes — each one traceable to a ledger entry with verdict `fix`. The oracle tag matched the tree
exactly at Step 3; any difference here that no ledger `fix` explains is a defect in the run, not a
finished result.

A layer that reached the round cap without meeting the termination condition still lands, because
refusing to land it strands every layer above it. Say so in the report instead of rounding it up:
name the layer, give its round count, mark it `capped, not converged` in the table, and write out
each unresolved finding the way a `needs-human` item is written. Never describe a capped layer as
clean or converged.
