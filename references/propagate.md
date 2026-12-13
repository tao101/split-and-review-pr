# Propagate a converged layer up the stack

- [When to propagate](#when-to-propagate)
- [Preconditions, re-proven at the moment of the rebase](#preconditions-re-proven-at-the-moment-of-the-rebase)
- [The command](#the-command)
- [Post-conditions, all four, before anything is pushed](#post-conditions-all-four-before-anything-is-pushed)
- [Pushing](#pushing)
- [Conflicts](#conflicts)
- [Rollback](#rollback)
- [What a force-push does to review state](#what-a-force-push-does-to-review-state)


## When: once, after every layer has converged

Not after each fix, not after each layer, not per sweep: **once**, when `sarp-drive` reports nothing
in flight and nothing awaiting adjudication, every layer is converged or converged-pending, and the
checkpoint answers are applied. Then this runs from the **lowest layer that changed** and carries every
layer's fix commits up the stack in a single cascade. Verified: fixes committed concurrently in layers
1 and 3, one rebase, both present, ancestry intact.

**First, remove every layer worktree.** `"$SARP_DIR/scripts/sarp-worktrees" remove-all --state "$STATE"`,
then `git worktree list` shows no `.sarp-wt-` path — only the run checkout and whatever other checkouts
the user keeps (a primary checkout, workspaces of a worktree manager), which this run never enters. The rebase
itself runs in the run checkout, `config.repo_root`. `--update-refs` silently skips a branch that is
checked out anywhere else — exit 0, no warning, the ref simply absent from its "Updated the
following refs" list — and the stack is then broken in a way only `stack-check` reveals. The
worktrees are recreated at the new SHAs only if a layer is reopened afterwards (a checkpoint answer, a union-gate fix).

Which layer is lowest-changed comes from the round records: the lowest `n` whose latest round has
`verdicts.fix > 0`. If no layer changed this sweep there is nothing to propagate; skip to the next
sweep.

## When to propagate

Once, after every layer has converged and the checkpoint is applied. Never after an individual fix,
never after an individual layer, never mid-pipeline.

Reviews do not need it. A layer is reviewed against its own diff, and a fix committed below it leaves
that diff — and its `git patch-id --stable` — unchanged (verified, including across a line shift in a
shared file). So a converged layer stays converged when the layers below it change, upper layers keep
reviewing while lower ones are fixed, and a real run's belief that "every layer above needs rebuilding
before its rounds are valid" was simply wrong and cost it idle slots. What a lower fix could break
above it is exactly what the union gate reviews, on the merged whole, after this single propagation.

The arithmetic that also argues for once: a stack of `D` layers with `F` fix commits each costs one
propagation this way, `D` if done per converged layer, `D × F` if done per fix, and every extra one
rewrites each layer above the one that was fixed with a fresh chance of a conflict in a layer nobody
has reviewed yet.

## Preconditions, re-proven at the moment of the rebase

State from an earlier step is not evidence. Re-prove all five immediately before the rebase, in this
order, and stop on the first failure.

```bash
LAYER=layer1                                   # the layer that just converged
LAYERS=(integ layer1 layer2 layer3)            # bottom to top, from state.json
SNAP="$(git rev-parse --git-common-dir)/split-and-review/$RUN/refs-$(date +%s).txt"

# 1. clean worktree
[ -z "$(git status --porcelain)" ] || { echo "STOP: dirty worktree"; exit 1; }

# 2. no layer branch is checked out in any worktree, this one included
HELD=$(git worktree list --porcelain | sed -n 's,^branch refs/heads/,,p')
for b in "${LAYERS[@]}"; do
  grep -qx "$b" <<<"$HELD" && { echo "STOP: $b is checked out in a worktree"; exit 1; }
done

# 3. detach, so the rebase cannot skip a branch it is supposed to move
git switch --detach

# 4. the converged layer's local tip is exactly what was just pushed
#    ls-remote reads the remote WITHOUT touching refs/remotes/* — see Pushing for why that matters
[ "$(git rev-parse "$LAYER")" = "$(git ls-remote origin "refs/heads/$LAYER" | cut -f1)" ] \
  || { echo "STOP: $LAYER local tip != remote tip"; exit 1; }

# 5. a snapshot taken THIS round, not reused from an earlier one
git for-each-ref --format='%(objectname) %(refname)' refs/heads refs/tags > "$SNAP"
```

Step 2 is broader than the documented hazard and step 3 is the reason. Verified on git 2.43.0 today:
`--update-refs` silently skips an intermediate layer branch that is checked out **in the current
worktree** exactly as it skips one held by another worktree — the rebase prints no
`Updated the following refs` line at all, exits 0, and leaves that layer on its old base with both
its ancestry links broken. Detaching first removes the whole class.

## The command

```bash
git rebase --update-refs --reapply-cherry-picks --empty=keep \
  --onto "$LAYER" "$OLD_BASE_SHA" "$TOP_BRANCH"
```

- `$LAYER` — the converged layer's branch, now carrying its fix commits. This is the new base.
- `$OLD_BASE_SHA` — the SHA that branch held *before* this layer's first fix commit. Record it when
  the layer's review loop starts; it cannot be recovered afterwards.
- `$TOP_BRANCH` — the topmost layer branch. Everything between the old base and it moves.

On success the rebase leaves HEAD on `$TOP_BRANCH` and prints `Updated the following refs with
--update-refs:` followed by every intermediate layer it moved. Absence of that list when
intermediate layers exist means it moved none of them — treat it as a failure, not a no-op.

Every flag is load-bearing.

- **`--update-refs`** is what moves the intermediate layer branches. Without it only `$TOP_BRANCH`
  moves, every layer between stays anchored to the pre-fix base, and each upper PR re-shows the
  whole lower stack. Its blast radius is every branch whose tip lies inside
  `$OLD_BASE_SHA..$TOP_BRANCH`, which is why this run's freeze point lives in `refs/tags/` — refs
  outside `refs/heads/` are immune to it.
- **`--reapply-cherry-picks` and `--empty=keep`** together. Without them, a fix on a lower layer
  that duplicates a change a higher layer already made causes git to print
  `dropping <sha>... -- patch contents already upstream`; that layer collapses onto its parent, ends
  with zero commits over its base, and GitHub auto-closes its PR as merged. Exit 0, no warning.
- **`--onto <newBase> <oldBaseSHA>`** rather than a bare `git rebase`. Naming the old base is what
  confines the rewrite to the layers above the fix; letting git infer it pulls in commits the fix
  never touched.

## Post-conditions, all four, before anything is pushed

**1 and 2 — ancestry intact and no layer empty.** An empty layer is not cosmetic: zero commits over
its base is exactly the state that makes GitHub auto-close its PR.

```bash
for i in $(seq 1 $((${#LAYERS[@]}-1))); do
  lo="${LAYERS[$i-1]}"; hi="${LAYERS[$i]}"
  git merge-base --is-ancestor "$lo" "$hi" \
    || { echo "STOP: $lo is not an ancestor of $hi"; exit 1; }
  [ "$(git rev-list --count "$lo..$hi")" -gt 0 ] \
    || { echo "STOP: $hi is empty over $lo"; exit 1; }
done
```

**3 — the reconstruction oracle.** Replay the ledger's fix commits onto the frozen tag on a scratch
branch and require the result to equal the top of the stack. The run's whole output is then
accounted for: the frozen feature branch, plus changes each attributable to a recorded finding, and
nothing else.

```bash
git switch --detach
git branch -f sarp-replay "$ORACLE_TAG"
git switch sarp-replay
git cherry-pick $FIX_SHAS            # every fix commit the ledger recorded, in order, all layers
git diff --quiet sarp-replay "$TOP_BRANCH" \
  || { echo "STOP: replay does not reproduce the stack"; exit 1; }
```

Its one blind spot: **a bad fix commit passes.** The oracle only asks whether every change is
attributable, and a change that destroys behaviour is as attributable as one that repairs it. So
pair it with a net-deletion check against the freeze.

```bash
git diff --numstat "$ORACLE_TAG" "$TOP_BRANCH" | awk '$1!="-"{d+=$2} END{print d+0}'
```

The `$1!="-"` guard skips files git reports as binary, which print `-` in both columns. The result
must be `0`, or every deleted line must trace to a finding that was verified real and classified
`fix`. The pairing exists because deleting the complained-about code satisfies the reviewer and the
replay oracle at the same time while removing behaviour nobody agreed to remove. That is a
regression wearing a fix commit's message.

**4 — every PR's base still points at its intended parent.** The rebase moves SHAs; a base retarget
that never happened, or one GitHub applied on its own, shows up here and nowhere else.

```bash
for i in $(seq 1 $((${#LAYERS[@]}-1))); do
  want="${LAYERS[$i-1]}"; br="${LAYERS[$i]}"
  got=$(gh pr view "$br" --json baseRefName -q .baseRefName)
  [ "$got" = "$want" ] || echo "STOP: PR for $br has base $got, expected $want"
done
```

## Pushing

**Pushing happens only with `prs:on`.** In the default local mode the layer branches are never
on the remote, so propagation ends at `stack-check`; the one push of the run is the feature branch
in `references/finalize.md`.

With `prs:on`: push each layer bottom to top, one branch per command, with the expected value spelled out:

```bash
git push --force-with-lease="$br:$EXPECTED_SHA" origin "$br"
```

`$EXPECTED_SHA` is the value that branch held in the snapshot this run took before the rebase — the
SHA this run itself last pushed. Never a bare `--force`, and never any force on a branch this run
did not create.

The explicit value is not a stylistic preference. Verified today: a bare `--force-with-lease`
compares the remote against `refs/remotes/origin/<branch>`, so running `git fetch` in between arms
the lease with whatever someone else just pushed and the push then destroys their commit — the run
reported `(forced update)`, exit 0, and the other commit was gone. With the recorded SHA supplied,
the same push was rejected with `! [rejected] <branch> -> <branch> (stale info)` even after a fetch.
Read the remote with `git ls-remote`, which answers without writing to `refs/remotes/*`.

**A rejected lease means someone else moved that branch. Stop.** Do not fetch and retry, do not
retry with a wider lease, do not force. Leave every branch already pushed this round where it is,
record a `needs-human` residual naming the branch, the SHA this run expected, and the SHA
`git ls-remote` reports, and end the propagation.

## Conflicts

A conflicting propagation exits 1 and prints `CONFLICT (content)`; `git status --porcelain` shows
`UU` rows and `git rev-parse --git-path rebase-merge` names an existing directory. Unlike the review
CLIs, this exit code is load-bearing — act on it.

```bash
git rebase --abort
```

Abort immediately, before inspecting anything. Verified: abort returns every layer ref to its
pre-rebase value. Then restore from the snapshot anyway — the abort is what handles the normal case,
the snapshot is what handles an abort that fails or a run killed mid-rebase.

Then resolve it — a conflict is code, not a decision. Dispatch a `sarp-fixer` with: the two sides
(`git diff --name-only --diff-filter=U`, the `<<<<<<<`/`>>>>>>>` hunks), the lower layer's fix
commit and its ledger entry (what it corrected and why), and the upper layer's description (what it
is for). The fixer produces a resolution that keeps the lower fix's correction *and* the upper layer's
behaviour, continues the rebase, and runs `run-checks --scope quick` in the checkout. Accept the
resolution only when that check is green and `stack-check` passes afterwards; record the resolution on
the upper layer's ledger as a `fix` with `--decided-by policy`. The full suite is not run here: the union
gate's `gating` step runs it once on the propagated top tip.

Only a conflict the fixer cannot make green is recorded as `blocked`, with the SHA from the
`could not apply <sha>...` line — and even then the rebase is aborted and refs restored so every
*other* layer keeps moving. A real 29-layer run left a conflict in one test file waiting for a person
for four hours while the whole stack sat still.

## Rollback

Snapshot before, restore after:

```bash
git for-each-ref --format='%(objectname) %(refname)' refs/heads refs/tags > "$SNAP"

# restore — detach FIRST
git switch --detach
while read -r sha ref; do git update-ref "$ref" "$sha"; done < "$SNAP"
git for-each-ref --format='%(objectname) %(refname)' refs/heads refs/tags | diff -q - "$SNAP"
```

Verified: the loop reproduces every ref exactly, including recreating a branch that had been deleted,
and the trailing `diff -q` is the proof. Detaching first is required — `git update-ref` on the
branch HEAD currently points at rewrites the ref but leaves the index and worktree holding the old
content, so the tree instantly reads dirty with staged adds, which then trips the clean-worktree
gate that guards every review.

Restoring costs nothing beyond the time already spent: propagation is idempotent, so once the cause
is fixed a clean re-run of the same command reports up to date and moves nothing extra.

## What a force-push does to review state

A force-push marks the review threads on a PR outdated. Outdated is not resolved: the thread stays
open and still needs a human to close it.

That matters here only for threads a person left on a layer PR while the run was in flight. This
skill reviews locally and posts no threads, so propagation cannot outdate any review state it
produced. The durable record of every verdict is the ledger, which lives under
`git rev-parse --git-common-dir` and is therefore untouched by any rebase, abort, or ref restore.

What propagation does change on each layer PR: the commit list, the diff, and a force-push entry in
the timeline. Whether an existing human **approval** also gets dismissed is a branch-protection
setting on the repository, not something the push controls — do not assume either way, and do not
turn a layer PR to ready-for-review on the assumption that an approval survived.
