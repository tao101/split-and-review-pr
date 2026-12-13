# Building the layers and opening the draft stack

Steps 3 and 4. Everything below reads the approved layer map, the trunk name, the integration
branch name, and the oracle tag out of state; none of it is re-derived here.

- [The shape](#the-shape)
- [Reading from the freeze](#reading-from-the-freeze)
- [Each layer's pathspec](#each-layers-pathspec)
- [Building a layer](#building-a-layer)
- [Splitting one file across layers](#splitting-one-file-across-layers)
- [The per-layer green gate](#the-per-layer-green-gate)
- [The losslessness oracle](#the-losslessness-oracle)
- [Pushing and opening the drafts](#pushing-and-opening-the-drafts)
- [The PR body](#the-pr-body)
- [Recording each PR into state](#recording-each-pr-into-state)

## The shape

The stack is rooted on the frozen trunk commit (`stack_root_sha`; with `prs:on`, an integration branch at that same commit), and each layer branch is created from the layer
below it and given one commit that materializes that layer's subset of the frozen diff. The feature
branch is an input only: never check it out, never rebase it, and never run `git rebase -i` on it —
the stack is built forward beside it, not carved out of it.

## Reading from the freeze

`git rebase --update-refs` force-updates any *branch* that points into the rebased range, which is
why the freeze point is the tag `sarp-oracle-<run>` created in Step 1 and not a branch. Every
command below reads from that tag.

```bash
ORACLE_TAG=sarp-oracle-<run>   # from state
TRUNK=<trunk>                  # from state
INTEGRATION=<integration>      # from state
```

With `prs:on`, create the integration branch at the trunk tip if it does not exist yet, and leave it there — it
carries no commits of its own until the layer PRs merge into it in Step 8.

```bash
git show-ref --verify --quiet "refs/heads/$INTEGRATION" || git branch "$INTEGRATION" "$TRUNK"
```

## Each layer's pathspec

```bash
git diff --name-status -M "$TRUNK" "$ORACLE_TAG"
```

A rename prints as one row with two paths (`R100  old  new`). Both paths belong to the pathspec of
the layer that owns the rename; carrying only the new path leaves the old file in the
reconstruction and fails the oracle.

A file git treats as binary (`git diff --numstat` prints `-` for both counts) cannot be divided.
It belongs wholly to one layer.

## Building a layer

`$BASE` is the trunk commit the run froze (`stack_root_sha`) for layer 1 and the layer below it for every other layer. With `prs:on`, layer 1 is based on the integration branch instead, which sits at that same commit.

```bash
cd "$REPO_ROOT"                                    # layers are built in the run checkout, never in another checkout
git switch --create "$LAYER" "$BASE"
git restore --source="$ORACLE_TAG" --staged --worktree -- <paths...>
git commit -m "<layer title>"
```

`git restore` refuses to run without a pathspec (`fatal: you must specify path(s) to restore`), and
it reproduces deletions and renames exactly.

Never use `git checkout "$ORACLE_TAG" -- <paths>`. It silently does not delete files the source
branch deleted and leaves the old path of a rename behind, so the tree diverges and the oracle then
fails for a reason that looks random.

The equivalent patch form materializes the same paths, and is the one to use whenever the layer is
built by applying a patch rather than by restoring paths:

```bash
P="$STATE_DIR/$LAYER.patch"
git diff --binary "HEAD..$ORACLE_TAG" -- <paths...> > "$P"
[ -s "$P" ] || { echo "no delta for $LAYER's paths — the map is wrong, stop"; exit 1; }
git apply --index "$P"
```

`--binary` is mandatory even when no binary path is expected in the layer, because a patch produced
without it fails on the first one with `error: cannot apply binary patch to '<file>' without full
index line`. The size check is not decoration: empty input makes `git apply` fail with
`error: No valid patches in input` and exit 128, which reads as a broken command rather than as an
empty layer. Diffing from `HEAD` rather than from trunk absorbs whatever the layers below already
landed in those files.

## Splitting one file across layers

Extract the file's remaining delta, cut it down to the hunks this layer owns, keep the `---` and
`+++` header lines, and rewrite every retained hunk header to exactly `@@ -0,0 +0,0 @@`.

```bash
P="$STATE_DIR/$LAYER-<file>.patch"
git diff "HEAD..$ORACLE_TAG" -- <path/to/file> > "$P"
# edit $P down to this layer's hunks, each header rewritten to: @@ -0,0 +0,0 @@
git apply --recount --index "$P"
```

`--recount` recomputes the counts, which is what absorbs the line drift left by hunks that earlier
layers already applied. The header must keep its four numbers; a bare `@@` fails with
`error: No valid patches in input`.

When `--recount` fails with `patch does not apply`, the context has drifted too far to recount and
three-way is the fallback:

```bash
git apply -3 --index "$P"
```

## The per-layer green gate

Run the checks the project already defines. Do not add a test harness, a linter, or a config file to
make a gate exist — an absent tool is not a failing gate.

```bash
ls package.json Makefile Cargo.toml go.mod pyproject.toml Gemfile 2>/dev/null
[ -f package.json ] && jq -r '.scripts | keys[]' package.json
[ -f Makefile ] && grep -oE '^[a-zA-Z][a-zA-Z0-9_-]*:' Makefile | tr -d :
```

That inventory is for the report. The gate itself is the bundled runner, which does the same
detection, applies the concurrency cap, bounds every runner with a timeout, and returns one JSON
object:

```bash
CHECKS="\"$SARP_DIR/scripts/run-checks\" --scope quick --repo-dir \"$ROOT\""   # per layer, during the build
```

`quick` is lint and typecheck — no lock, so the layers gate concurrently — and it catches the split
defects the build can produce: a layer that does not typecheck is not self-consistent. The **top
layer** alone gets `--scope full`, because its tree is the whole change. Each layer's own full suite
runs exactly once more: when its reviewers are silent and `record-round` says `gating`, never per fix
(`references/review-loop.md` §12). A real run ran 24 full suites one at a time here and spent 69
minutes before its first review; none of the 24 failed. Another spent 8.6 hours in 511 per-fix gates.

```bash
"$SARP_DIR/scripts/run-checks" --scope full --repo-dir "$ROOT"     # top layer only
```

Use it rather than composing a command string per project. It caps every runner it drives at **25%
of CPU threads** — a run that lasts hours must leave the machine usable — and forces test runners to
exit so a leaked handle cannot outlive the run and hold its memory. It also reports
`leaked_runners`, which is a defect to surface, never to ignore.

`status: "no_checks_found"` is **not** a pass. A project with no checks cannot prove a layer is
self-consistent; record that on the layer instead of a green it never earned.

One pass over the whole stack:

```bash
git rebase --exec "$CHECKS" "$TRUNK" "$TOP_LAYER" || { git rebase --abort; exit 1; }
```

Verified on git 2.43.0: when every exec succeeds this leaves each layer's SHA unchanged, and the
first failure exits 1 and leaves a rebase in progress on a detached HEAD — which is why the abort
sits on the same line rather than in a later step.

Switch-and-run instead:

```bash
for LAYER in "${LAYERS[@]}"; do
  git switch --quiet "$LAYER" || exit 1
  ( eval "$CHECKS" ) || { echo "green gate failed: $LAYER"; exit 1; }
done
```

Prefer the one-pass form while the stack is still local: it is a single walk that cannot skip a
layer and it halts exactly at the first bad one. Prefer the loop when a check needs per-branch setup
(dependency install, migration, code generation), when a check reads the branch name (the rebase
form runs on a detached HEAD), or once the PRs exist — an abort discards the whole pass, not just
the failing layer.

When a layer will not go green, abort any rebase in progress, record the failing layer and the check
output in state, and go back to the map. The layer branches are local and unpushed at this point, so
there is nothing to undo on the remote; leave them in place for the repaired map to overwrite.

## The losslessness oracle

```bash
git diff --quiet "$ORACLE_TAG" "$TOP_LAYER" || git diff --name-status -M "$ORACLE_TAG" "$TOP_LAYER"
```

Exit 0 means the top layer's tree is identical to the frozen feature branch. Anything else means the
reconstruction dropped or duplicated something, and the listing that follows names it. Read
deletions and renames first, because that is where the loss almost always is:

- `A <path>` — the stack has a file the feature branch does not: a deletion no layer carried, or the
  old half of a rename whose pathspec listed only the new path.
- `D <path>` — the feature branch has a file no layer added: a path missing from every layer's
  pathspec.
- `M <path>` — a file split across layers where some hunks were never applied.

This must exit 0 before the feature branch is moved or anything is pushed. `$TOP_LAYER` is the last layer branch, never the
integration branch.

## Pushing and opening the drafts — only with `prs:on`

In the default local mode nothing in this section runs. The layers stay as unpushed local branches;
neither reviewer reads a PR, and the run's one push is the feature branch at the end. Skip to "The
layer description", which applies in both modes.

With `prs:on`: the base has to exist on the remote before a PR can name it, so the integration branch
is pushed first and each layer is pushed before its own PR is created.

```bash
git push --set-upstream origin "$INTEGRATION"
```

Then, bottom to top, one layer at a time:

```bash
git push --set-upstream origin "$LAYER"
gh pr create --draft --head "$LAYER" --base "$BASE" \
  --title "[$K/$N] <layer name>" --body-file "$BODY"
```

`--head` is required even when the branch is already checked out and pushed: without it `gh` falls
back to prompting about pushing or forking, which hangs an unattended run.

## The layer description

Every layer carries this description as its **commit message body** — the subject is the
conventional `<type>(<scope>): <layer name>` line, the body is the template below. Author-prepared,
annotated changes measurably lower defect density, and in local mode the commit message is the only
place a reader of the final feature branch will see the split explained. With `prs:on` the same text
is also the PR body, written to a file and passed with `--body-file`.

Every section below carries content only the author of the split knows; a restatement of what the
diff already shows fills the template without doing its work.

```markdown
## What this layer does

<Two to four sentences in the vocabulary of the change, not of the diff. Name the behaviour that
exists after this layer that did not exist before it.>

## What this layer deliberately does not do yet

- <gap> — lands in [3/5] <layer name>
- <gap> — lands in [4/5] <layer name>

## The seam

<Why the boundary sits here, and which way the dependency runs: what this layer depends on below it,
and what depends on it above.>

## Read this first

1. `<path>` — <the specific question to ask of this file>
2. `<path>` — <the specific question to ask of this file>

## Stack

1. #<n> <layer name> ← base `<integration>`
2. #<n> <layer name> **(this PR)**
3. #<n> <layer name>
```

Every gap in the second section names the layer that closes it. Unnamed, an intentional hole reads
as a defect, and each finding it draws costs a verifier subagent and a ledger row.

The stack list cannot be complete until every PR exists. Create the PRs with branch names in that
section, then backfill the numbers once the whole stack is open:

```bash
gh pr edit "$PR_NUMBER" --body-file "$BODY"
```

## Recording each layer into state

Confirm and record one layer completely before creating the next one's PR.

```bash
gh pr view "$LAYER" --json number,url,baseRefName,headRefOid
```

Record the layer's branch, PR number, PR URL, base, and head SHA into that layer's entry in state
from this output rather than from what `gh pr create` printed — the read is the confirm half of
claim → act → confirm.

Before creating any layer's PR, treat a number already in state for that layer as final and skip the
create. When state has no number but the branch is pushed, query the remote before creating,
because a crash between the create returning and the state write leaves a real PR that a second
create would duplicate:

```bash
gh pr list --head "$LAYER" --state open --json number,url,baseRefName
```
