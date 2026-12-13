# Split plan

Owns Step 1's analysis and Step 2's proposal: what changed, what of it counts, where the seams are,
what order the layers take, when a layer is split further, and what the user approves.

- [The objective](#the-objective)
- [Inputs](#inputs)
- [Understand the change before splitting it](#understand-the-change-before-splitting-it)
- [Enumerate the change set](#enumerate-the-change-set)
- [Classify churn before sizing anything](#classify-churn-before-sizing-anything)
- [Where excluded churn lands](#where-excluded-churn-lands)
- [Seam detection](#seam-detection)
- [Foundation-first order](#foundation-first-order)
- [Size guardrails](#size-guardrails)
- [Cohesion, not just size](#cohesion-not-just-size)
- [When a file must be divided](#when-a-file-must-be-divided)
- [The two grouping failures to check for](#the-two-grouping-failures-to-check-for)
- [Self-check before proceeding](#self-check-before-proceeding)
- [The plan the user approves](#the-plan-the-user-approves)
- [Announcing the plan](#announcing-the-plan)

## The objective

**Split so the reviewers have the best possible chance of finding every bug.** That is the only goal
this file serves. Tidy PRs, even layer sizes and a pleasing dependency graph are worth nothing on
their own, and where any of them conflicts with defect detection they lose.

Four consequences, each of which decides a real boundary:

1. **Keep an invariant inside one layer.** A defect is visible only when the code that establishes a
   property and the code that relies on it are in the same review. This is measured, not theoretical:
   with a command-injection sink in layer 1 and its caller in layer 2, `--base pr1` returned
   `findings: 0` — the sink was never reviewed by anyone. A boundary that cuts an invariant hides
   exactly the class of bug that costs most.
2. **Smaller and cohesive, because attention is the scarce resource.** All eight frontier models in
   SWE-PRBench degraded monotonically as context grew, and a structured 2,000-token diff beat a
   2,500-token enriched one. The reviewer's ceiling is attention, not tokens.
3. **Tests ride with their subject**, or the reviewer cannot tell whether the change is covered.
4. **Weight by risk, not by size.** A feature whose `risk` names data loss, authentication, money or
   migration is held to the target rather than the band, and gets every configured reviewer. A
   formatting layer can be large; a payment path cannot.

Where an invariant cannot be kept whole — the feature genuinely spans layers — that is not a failure,
but it must be **recorded, not forgotten**. Write it to `split_invariants` on the plan with the layers
it spans and what it asserts. The union gate reads that list and looks there first, which turns the
one structural blind spot in this design into a named, targeted search instead of a generic sweep.

## Inputs

The freeze tag already exists when this file is read. Everything below reads it; nothing below writes
a ref, a branch, or a file in the repo.

```bash
TRUNK=<trunk from state>            # e.g. main
ORACLE=<oracle tag from state>      # refs/tags/sarp-oracle-<run>
BASE=$(git merge-base "$TRUNK" "$ORACLE")
LOC_TARGET=400 ; FILES_TARGET=8     # the skill's loc: and files: arguments override these
LOC_LOW=$((LOC_TARGET*3/4)) ; LOC_TOP=$((LOC_TARGET*5/4))   # the goal band, 300-500: where a layer usually sits; above LOC_TOP needs a size_reason
LOC_MAX=$((LOC_TARGET*3))                                   # 1,200: the most a layer may hold, and only when its context cannot be split
FILES_MAX=$((FILES_TARGET*2))                               # top of the file band without a size_reason
```

`BASE` is the merge base, not trunk's tip. The change set to be split is the branch's own work, so a
commit that is on trunk and not on the branch must never appear in a layer. Every command here uses
`$BASE..$ORACLE`, which is what `git diff $TRUNK...$ORACLE` resolves to.

## Understand the change before splitting it

**Read the diff and work out what it does before any seam is drawn.** Everything below — reference
edges, co-change, churn classification, size — refines a decomposition. It cannot produce one. A
split derived from mechanical signals alone is how agents score 0.43-0.46 on semantic grouping while
producing splits that apply perfectly: the two named failure modes, lumping unrelated hunks that
share a file and scattering a feature's support code, are both failures of comprehension that no
graph detects.

Dispatch this as `"$SARP_DIR/scripts/sarp-agent" --role reader --prompt-file <f> --cwd "$REPO_ROOT"` (read-only, on `config.verifier_engine` — the reader shares the read-only group's selector; never a harness subagent) with
`references/agents/change-reader.md` as the prompt — never the Workflow tool, never the session
default model. It reads
the whole diff and the surrounding files; the orchestrator keeps only the returned change model. That
is the point — comprehension is the most context-heavy work in the run and the least useful to
retain.

```sh
git diff --stat "$BASE".."$ORACLE" | tail -1     # decide whether one reader or several
git log --format='%s' "$BASE".."$ORACLE"          # the author's own account of the work
```

One reader for a change set it can hold at once. Above roughly 2,000 changed lines, dispatch readers
in parallel over disjoint top-level path groups, then one synthesiser — also with the change-reader
prompt — over their returned models to reconcile features that span groups. Never split a reader's
scope in a way that puts a definition and its only consumer in different readers.

The model comes back as `features`, `shared_foundation`, `incidental`, `uncertainties`. Layers are
then **features in dependency order**, with `shared_foundation` beneath them and `incidental` trailing
— which is the same foundation-first shape the graph produces, arrived at from intent rather than
from imports, and therefore able to keep a feature whole when the graph would have cut it.

**Where comprehension and mechanism disagree, comprehension proposes and mechanism vetoes.** A layer
boundary that reads well but produces a layer that cannot build is wrong, and Step 3's green gate
will say so. A boundary the graph dislikes but that keeps a feature whole is right, and survives.

Carry every `uncertainties` entry into the plan and onto the layer it affects. It is the honest input
to the escalation channel later: if a round shows the reading was wrong, the alternative is already
written down with what would have settled it.

## Enumerate the change set

```bash
git status --porcelain --untracked-files=all    # must print nothing
git diff --name-status -M -C "$BASE..$ORACLE"
```

Preflight already refused a dirty tree, so `git status` printing nothing is a re-assertion, not a
duplicate: it catches a tree that went dirty between preflight and here, and it is the proof that the
committed diff is the whole change set. If it prints anything, stop and report — an unstaged edit that
enters the split is invisible in every later diff-based check, and the losslessness oracle compares
trees, so it will not catch it either.

`-M -C` is not optional. Without rename detection a moved file reads as a delete plus an unrelated add,
which inflates the LOC budget by the file's whole length twice and hides the fact that the two paths
are one unit that cannot be separated across layers.

## Classify churn before sizing anything

Sizing an unclassified diff is the most common way a plan comes out wrong: one regenerated lockfile or
one formatter pass makes a 300-line change look like a 9,000-line change and forces splits that no seam
justifies. Classify first, then size what is left.

```bash
#!/usr/bin/env bash
# CLASS<TAB>LOC<TAB>PATH for every path changed between $BASE and $ORACLE.
set -euo pipefail
GEN=(':(exclude,glob)**/*.lock' ':(exclude,glob)**/*-lock.json' ':(exclude,glob)**/*.lockb'
     ':(exclude,glob)**/__snapshots__/**' ':(exclude,glob)**/*.snap'
     ':(exclude,glob)**/dist/**' ':(exclude,glob)**/build/**' ':(exclude,glob)**/*.generated.*'
     ':(exclude,glob)**/*.pb.go' ':(exclude,glob)**/*_pb2.py' ':(exclude,glob)**/vendor/**')
kept=$(git diff --name-only -M -C "$BASE..$ORACLE" -- . "${GEN[@]}")
printf 'CLASS\tLOC\tPATH\n'
git diff --numstat -M -C -z "$BASE..$ORACLE" |
while IFS=$'\t' read -r -d '' add del path; do
  # a rename record is add<TAB>del<TAB><NUL>old<NUL>new<NUL>: path is empty, two more fields follow
  if [ -z "$path" ]; then IFS= read -r -d '' _old; IFS= read -r -d '' path; fi
  if   ! grep -qxF -- "$path" <<<"$kept";                 then cls=generated; loc=0
  elif [ "$add" = '-' ];                                  then cls=binary;    loc=0
  elif [ $((add+del)) -eq 0 ];                            then cls=rename;    loc=0
  elif git diff -w --quiet "$BASE..$ORACLE" -- "$path";   then cls=format;    loc=0
  else                                                         cls=code;      loc=$((add+del)); fi
  printf '%s\t%s\t%s\n' "$cls" "$loc" "$path"
done
```

The order of the tests is load-bearing. A generated file is excluded whatever else is true of it. A
binary file has no line counts to test, so it is settled before any line-based test runs. A pure rename
scores 0/0 only while rename detection is on, which is why the counts come from one `-M -C` pass over
the whole diff rather than a per-file `git diff -- <path>`: scoping a diff to a single path loses the
rename pairing and reports the file as a whole-file add.

The `GEN` list is a starting point, not the repo's answer. Extend it from what the repo actually
generates — a `.gitattributes` `linguist-generated` marker, a `Makefile` or `package.json` codegen
target, or a header comment saying the file is generated. State any path you added to the list in the
plan, because excluding a path the user considers hand-written silently removes it from the budget.

Only `code` rows count toward the LOC and file budgets:

```bash
# pipe the classifier above into this
awk -F'\t' 'NR>1 && $1=="code" {n++; l+=$2} END{print "files:", n+0, " LOC:", l+0}'
```

## Where excluded churn lands

Excluded churn does not count toward a budget and still has to land in exactly one layer — the
losslessness oracle compares whole trees and fails on any path left behind. It lands in the lowest
layer that needs it to build or to make sense, and in the final layer when no layer needs it:

- A lockfile rides with the dependency change that produced it. Splitting them means the lower layer
  installs a manifest its lockfile does not describe.
- A snapshot or golden file rides with the code whose output it records.
- A binary asset rides with the lowest layer that references it.
- A rename lands at or below the lowest layer that references the new path, because every layer at or
  above that point fails to build without it.
- A formatting-only file has no dependent and no layer requires it, so it goes in the final layer.
  Putting cosmetic churn in a foundation layer buries load-bearing lines the reviewers are there for.

## Seam detection

The features from the change model are the candidate seams. What follows tests and refines them; it
does not discover them from scratch.

The primary rule is Google's, and it decides every case it covers: *if code in one layer depends on code
in another, the dependency must be in the same layer or a lower one.* Dependencies flow downward. Derive
the layers from the dependency direction between the changed files themselves. Directory names are
evidence about intent, never the seam — a repo whose `utils/` imports from `features/` will produce a
broken stack if `utils/` is assumed to be the bottom.

Build the graph over the changed files only, then topologically sort it:

```bash
mapfile -t FILES < <(git diff --name-only -M -C --diff-filter=d "$BASE..$ORACLE")
for f in "${FILES[@]}"; do
  stem=$(basename "$f"); stem=${stem%%.*}
  git grep -l -F -e "$stem" "$ORACLE" -- "${FILES[@]}" 2>/dev/null |
    sed "s|^$ORACLE:||" | grep -vxF "$f" |
    while read -r importer; do echo "$f $importer"; done
done | tsort
```

`tsort` prints dependencies before dependents, which is bottom-of-the-stack first. It exits 1 and prints
`input contains a loop:` followed by the members of the cycle. A real cycle means those files cannot be
separated: put the whole cycle in one layer and say so in the plan.

The stem match is a heuristic and it over-matches on short or ubiquitous stems — `index`, `utils`,
`types`, `main`, `test`. Drop any stem that matches more than half the changed files rather than
believing it, and confirm the surviving edges by reading the actual import or reference lines. Where the
language has a real resolver available in the repo (a TypeScript project reference graph, `go list`,
`importlib`, a bundler's module graph), prefer it — the stem grep exists because no such tool is
guaranteed to be installed.

The secondary heuristic is the concern shift: a new layer starts where the work changes character —
backend to frontend, core logic to tests, implementation to documentation. Use it only to place files the
dependency graph leaves unordered, never to override an edge the graph found.

## Foundation-first order

A dependency order over a typical feature branch collapses to:

> migrations and schema → shared types → core services → API surface → UI → docs and flag flip
>
> Tests are not a stage. Each layer carries the tests for its own code; only docs, formatting and
> tooling churn trail the stack.

Expect this shape and be suspicious when the graph disagrees, but the graph wins. Forcing this order over
a real edge produces a layer that cannot build, which Step 3's green gate will reject as a split defect
and send back here. When the collapse does not happen — a change with no schema, or one whose types
genuinely depend on a service — say so in the plan rather than inventing an empty layer to fill the shape.

## Size guardrails

Seams first. Size is a trigger for splitting a layer further, never a target to hit and never a reason to
merge two layers that have a dependency edge between them.

**The goal is 300 to 500 hand-written lines per layer; a layer may hold up to 1,200 when its context
cannot be split, and no more.** Size is a trigger for looking for a seam, never a reason to cut a
coherent change in two: a type and the code that consumes it, a schema with its migration and
repository, a component with its tests and the hook it introduces, a refactor and every call site it
touches — these review better as one layer than as two halves the reviewer has to hold together in
their head. Split a layer that has grown past 500 lines at an internal dependency edge or an
internal concern shift, the same two rules applied inside the layer. If neither rule finds a boundary,
the layer is one unit: keep it whole up to 1,200 lines, and write down why on the layer record
(`size_reason`). Past 1,200 the layer is split anyway, at the best boundary there is.

The evidence band, honestly:

- SmartBear/Cisco (2,500 reviews, 3.2M LOC): keep LOC under review under 200 and never over 400; defect
  density collapses above 200; reviewers wear out after about 60 minutes.
- Google: 100 lines is a reasonable change, 1,000 is too large, and 200 lines spread over 50 files is
  also too large — file count is an independent constraint on the same budget.
- LinearB (8.1M PRs): elite under 100 lines, good 100–155, fair 156–228.
- Graphite: only 24% of 1,000+ line PRs receive any review comment at all, and per-file reviewer time
  drops sharply past 8 files.
- SWE-PRBench (350 PRs, 8 frontier models): detection of human-flagged issues is 15–31% and every model
  degrades monotonically as context is enriched — a 2,000-token structured diff beat a 2,500-token
  full-context prompt across all eight. Smaller, structured diffs help the machine reviewers this skill
  actually uses, not only human ones.
- Counter-evidence: MSR 2022 (845,316 PRs plus 401,790 Gerrit/Phabricator reviews) found only a weak
  size-to-merge-time correlation, r_s = 0.26, and concluded that splitting does not reduce the total time
  to review or merge. Splitting buys reviewability and defect detection. It does not buy wall-clock, and
  the plan should not promise it.

The guardrail is a band, a reason above it, and a maximum (`loc:` moves all three: ¾ ×, 1¼ × and 3 ×):

- **Under 300 lines** — fine when that is where the seams fall. Do not merge two layers across a
  dependency edge to reach the band; do fold a small layer into a neighbour it has no edge against
  and shares a context with.
- **300 to 500 lines, at most 8 files** — the goal band. Keep the layer whole; this is where a cohesive
  change sits comfortably for both a human and a machine reviewer.
- **500 to 1,200 lines, or up to 16 files** — only when the context cannot be split: the layer is one
  related change with no internal dependency edge or concern shift to cut at. Record the justification
  in the layer's `size_reason`: which files depend on which, and what a reviewer of either half would
  be missing. Without a recorded reason, `stack-check` fails the plan (`layer_ceiling_enforced: true`),
  because an oversized layer that nobody could justify is the most common way a split goes wrong — a
  real run kept twelve of twenty-four layers over 800 lines by accident, one at 3,910 lines because a
  single 1,856-line test file "covered both modules", and those layers drew 10–29-minute reviews and
  eight to eleven findings a round.
- **Over 1,200 lines** — not a layer. Split it: at the weakest internal edge, along a test file's
  `describe` blocks, or by dividing one file's hunks (below). `stack-check` fails a layer over the
  maximum whatever its `size_reason` says, with one exception for the unit that truly cannot be
  divided — one generated-style file with no internal seam, one atomic rename: its `size_reason` must
  begin `indivisible:` and say why no cut exists. That is rare; a layer that is merely cohesive is not
  indivisible.
- **Test files are the usual false reason.** A subject-plus-test pair over 500 lines is almost never
  cohesive at the test file's level: divide the test file along its `describe` blocks and keep each
  block with the source seam it exercises. Test blocks are independent by construction, so this is the
  safest division in the whole plan. Keep a test file whole only when its blocks genuinely exercise one
  seam, and say so in `size_reason`.

400 is close to where the literature actually lands rather than above it, and 300–500 keeps a layer
there. An earlier 400–800 band was a concession to a per-hour reviewer quota that no longer applies and
let layers drift large (real runs carried layers of 1,500 to 3,900 lines on a one-line `size_reason`);
with reviewers bounded only by wall-clock, the finer split is affordable and it is what the evidence
supports. 8 files is Graphite's
measured inflection, past which per-file reviewer attention drops sharply.

These bound a split whose seams are already found. Tightening them makes the split finer-grained but
cannot invent seams that are not there.

## Cohesion, not just size

Size bounds a layer. Cohesion decides what belongs in it. A 400-line layer over eight unrelated files
is harder to review than 700 lines over two related ones, because the reviewer pays a fresh context
switch per file and the machine reviewers degrade on exactly that — all eight models in SWE-PRBench
got worse as context was enriched rather than better. Group first, then apply the budget.

Three grouping signals, cheapest first. They are inputs to a judgment, not a formula.

**1. Test and subject travel together. This is a rule, not a preference.**

```sh
# foo.ts <-> foo.test.ts | foo.spec.ts | __tests__/foo.ts | test_foo.py | foo_test.go | foo_spec.rb
```

A test never lands in a later layer than the code it exercises. Reviewing an implementation without
its test hides the question that matters most — whether the change is actually covered — and the
benchmark's single largest Claude advantage was catching missing tests on four of six bugs. A
trailing "tests" layer throws that away for every layer beneath it. Tests for code **not** touched by
this change are ordinary churn and may sit anywhere.

**2. Reference edges.** The import and symbol graph already fixes the layer *order*; it also groups.
A tight cluster of changed files that reference each other is one unit — splitting it puts a
definition and its only consumer in different PRs, and neither review sees the pair.

**3. Historical co-change.** What the graph cannot see: conceptual pairs with no import between them.

```sh
git log -n 400 --format='%H' --name-only --diff-filter=d | awk '
  /^[0-9a-f]{40}$/ { for(i=0;i<n;i++) for(j=i+1;j<n;j++){ a=f[i]; b=f[j];
                     if(a>b){t=a;a=b;b=t} pair[a"\t"b]++ } n=0; next }
  NF { f[n++]=$0 }
  END { for (p in pair) if (pair[p] > 3) printf "%4d  %s\n", pair[p], p }' | sort -rn
```

Verified on a real 894-commit repository, this surfaced `install.sh` with `uninstall.sh` at nine
co-changes — a pair with no reference edge between them that plainly belongs in one review. Use it to
*keep files together*, never to force them apart: two files that never co-changed may still be one
change today.

**The budget scales with cohesion.** A layer that is one cohesive cluster may use the full 300–500
band and go past it, up to 1,200, with a recorded `size_reason`. A layer whose files are only
co-located — same directory, no references, no shared history — is held near 300, because its reviewer
gets no compounding context from one file to the next. When cohesion and size disagree, cohesion wins
up to the maximum; above 500 the win has to be written down.

**On the ideal size for the Claude reviewer specifically: it has not been measured, and this skill
does not pretend otherwise.** What is known is directional. The six-bug benchmark scored 100% strict
recall at 11-34 line diffs over one or two files. SWE-PRBench's set averaged 218 added lines over 9
files and frontier models found 15-31% of human-flagged issues. Attention dilution, not a token
limit, is what degrades a review, and it starts far below any context window. So the target is set
where the human-review literature lands and the machine evidence points the same way — smaller and
more cohesive is better, with no measured cliff to sit just under. Treat 400 as a well-founded
default, not a discovered optimum.

## When a file must be divided

Dividing one file's hunks across layers is the last resort. Its costs are specific: the file appears in
two PRs and neither review sees it whole, the reviewers anchor findings at line numbers that shift under
the layer below, and Step 3 has to fall back through `git apply --recount` and then 3-way to land the
later hunks at all.

Divide a file only when the dependency direction differs *inside* it — one hunk is consumed by a low
layer and another hunk consumes a high layer — so leaving it whole would force a real edge to point
upward. A migration file that both creates a table layer 1 needs and adds a column only layer 3 uses is
the clear case.

Prefer an oversized layer whenever the file is a coherent unit: one class, one component, one migration,
one function's implementation. A budget breach is a number in a table the user can accept; a half-file in
each of two PRs is two reviews that each see something that does not compile in isolation.

## The two grouping failures to check for

Coding agents produce near-perfect *applyable* splits and reach only 0.43–0.46 ARI on semantically
correct hunk grouping (AtomicCommitBench). The splits will apply. Roughly half the grouping decisions will
be wrong unless checked. Two named modes account for most of it:

**Same-file lumping** — every hunk of a file is assigned to one layer because they share a path, not
because a dependency edge put them there. It looks like a layer whose membership matches a directory
listing. Catch it by checking, for every file whose changed hunks add more than one exported symbol,
whether those symbols are consumed by more than one layer. If they are, the file is a division candidate
and the assignment needs a stated reason beyond the path.

**Support-hunk drift** — an import line, a helper, a type export, a config key, or a test fixture added to
serve a change in layer N is filed with a different layer. Drifting *upward* breaks the build and Step 3's
green gate catches it. Drifting *downward* builds fine and reviews wrong: the foundation layer carries
code nothing in it uses, and the reviewer has no way to judge it. Catch that direction here: every symbol
a layer adds must have at least one reference in that layer or above it. A symbol added in layer N with
no reference at or above N is drift — move it up to its first consumer.

Both checks run against the map before any branch is built. Neither is caught by anything downstream.

## Self-check before proceeding

```bash
# 1. every changed path assigned exactly once (layers/*.files = one path per line, per layer)
comm -3 <(git diff --name-only -M -C "$BASE..$ORACLE" | sort) <(cat layers/*.files | sort)   # empty
cat layers/*.files | sort | uniq -d                                                          # empty
# 2. no file depends on a file in a higher layer: the tsort order and the layer order agree
# 3. every layer within budget, or breaching it with a written reason
# 4. every added symbol has a consumer at or above its layer
```

Check 1 has to be empty in both directions. A path missing from every layer fails the losslessness oracle
in Step 3 after the branches are built; a path in two layers produces a conflict during propagation.

## The plan the user approves

One table, one budget projection, one quota line, one stated deployment assumption, one list of what
you are unsure about.

The deployment assumption is a sentence, not a question: *"The layers deploy together as one trunk
PR; a finding that only matters if they ship incrementally is out of scope."* It is stated here so
that no reviewer's "what if layer 22 deploys before layer 23" finding can stop the run later — one
did, for two hours, in a real run.

The quota line comes from `"$SARP_DIR/scripts/quota-check" --need <layers x expected rounds>` and is
stated plainly, because starting a run that will pause halfway is a legitimate choice the user is
entitled to make knowingly:

```
Quota: seven_day 93% used, 7% headroom, resets in 9h25m. Projected need ~21 reviews (~2h).
       Likely to pause partway and resume after the reset.
```

`likely_sufficient: false` never stops the run — it is information, and pausing partway is a normal
outcome. `exhausted: true` never reaches here: preflight already stopped.

**Each layer carries its own conventional type.** The type describes what *that layer* does, not
what the whole branch does — a stack is normally several `feat` layers with a `test` or `chore` layer
on top, and typing them all `feat` throws away the one signal a reader gets before opening the diff.

Derive it from what the layer contains, not from the branch name:

| Layer contains | Type |
|---|---|
| a new capability, or a migration that enables one | `feat` |
| corrected behaviour in code that already existed | `fix` |
| an urgent correction against a release branch | `hotfix` |
| tests only | `test` |
| documentation only | `docs` |
| behaviour-preserving restructure | `refactor` |
| formatting, lockfiles, config, tooling churn | `chore` |
| build or CI wiring | `build` / `ci` |

Ambiguous between `feat` and `fix` resolves to **`fix`**, matching the repository's commit
convention. A layer that would need two types is two layers, unless splitting it breaks the seam.

The type prefixes the branch and opens the commit subject and PR title:

```
<type>/<feature-stem>-lNN-<slug>          feat/saved-views-l02-shared-view-types
<type>(<scope>): <layer name>             feat(views): shared view types
```

`<scope>` is the dominant module in the layer's file set. A layer spanning modules omits it.

**The `Layer` column is the name of record.** It is content-derived — say what the layer *is*, in
the vocabulary of the change, not `part-1`. It becomes the branch name, so slugify it the same way
every time:

```sh
slug() { printf '%s' "$1" | tr '[:upper:]' '[:lower:]' \
         | sed -e 's/[^a-z0-9]\+/-/g' -e 's/^-*//' -e 's/-*$//' | cut -c1-40; }
# "views API routes"  ->  views-api-routes
# layer 4, type feat, of `saved-views`
#   ->  feat/saved-views-l04-views-api-routes
```

Truncation at 40 characters keeps the full ref inside the limits every git host enforces, and the
`lNN` ordinal is what makes the branch sort and read in stack order regardless of the slug. A slug
that collides with another layer's after truncation is a stop, not a silent rename — `references/preflight.md`
proves every derived name is free before any branch is built.

| # | Type | Layer | Files | LOC | Cohesion | Excluded churn | Seam | Why here |
|---|------|-------|-------|-----|----------|----------------|------|----------|
| 1 | `feat` | saved-views schema | 3 | 180 | refs+tests | `migrations/*.sql.snap`, `package-lock.json` | nothing in the change set imports these; both later layers read the new table | migration must land before anything queries it |
| 2 | `feat` | shared view types | 2 | 95 | refs+tests | — | `types/view.ts` is imported by layers 3, 4 and 5 | every consumer above depends on it; it depends on nothing changed |
| 3 | `feat` | view service | 4 | 410 | refs+tests | — | imports layer 2, imported by layer 4 only | core logic, one coherent unit at 410 LOC |
| 4 | `feat` | views API routes | 5 | 260 | refs+tests | — | imports layer 3; concern shift backend → HTTP surface | routes cannot resolve without the service |
| 5 | `feat` | views UI | 9 | 480 | refs+tests | `public/icons/view.svg` (binary) | imports layer 4's client; no changed file imports it | leaf of the graph |
| 6 | `chore` | docs and formatting | 7 | 240 | co-located | `src/legacy/*.ts` (formatting-only, 11 files) | concern shift: nothing depends on these | no tests here — each layer above carries its own; held near the target because these files share no references |

Totals under the table: hand-written LOC, file count, and the excluded-churn count that the budget does
not include. A layer over budget is marked in the table and explained in the row.

**Round and wall-clock projection.** A layer that never takes a fix converges on one clean round; one that
does needs two consecutive clean rounds after its last fix, plus one confirmation round after each P2 batch or
a gate fix (batches repeat until none is left; a `fix:p3` run batches P3 too, so expect more rounds) — so the floor is `1 × layers` rounds, the measured norm 3–5 per layer, and the cap `rounds: ×
layers`. Steered Codex runs a round in 36–60 s (about 5 minutes in a large monorepo) and is not throttled
on this account; adjudication and the one full-suite gate per layer set the wall-clock. CodeRabbit is the wall-clock constraint: it is rate-limited per developer per
rolling hour, capacity ages back in review by review rather than resetting in a block, and its reviews run
a median of 320s (p90 654s). Read the remaining capacity before projecting:

```bash
now=$(date +%s)
find ~/.coderabbit/reviews -mindepth 4 -maxdepth 4 -type d -printf '%f\n' |
  awk -v now="$now" '$1 ~ /^[0-9]+$/ && (now - $1/1000) < 3600' | wc -l
```

That counts the reviews cached in the last rolling hour across every repo, which is the same scope the
limit applies to. It is an estimate — the authoritative signal is the `waitTime` on a live `rate_limit`
error — so present it as one. `coderabbit --usage` does **not** answer this question: it reports the
billing period, not the rolling hour. Project from the plan's hourly cap: CodeRabbit will cover about
three rounds per elapsed hour of the run and the remaining rounds are Codex-only, which is the designed
behaviour, not a degradation. Give the user the floor in rounds, the Codex-only time for that floor, and
the number of hours over which CodeRabbit coverage will be spread.

**What I am unsure about.** A required section, not an optional one — the human gate exists precisely
because the grouping is the weak step. List every judgement that could be wrong and what it would cost:
a cycle `tsort` reported and how you resolved it, an edge that rests on a stem match you could not confirm
by reading the import, a file you divided across layers, a layer kept whole over budget, a path you added
to the generated-file exclusions, and any file whose position came from the concern-shift heuristic
because the dependency graph left it unordered. Say "none" only when it is true.

## Announcing the plan

Print the table and continue. There is no approval step: the run is unattended, and a pause before
any work exists is the interruption with the least information behind it.

What replaces the gate is the escalation channel. Where the classification could not settle a
boundary — a file two layers both plausibly own, a seam that could be cut either of two ways — do
not guess silently and do not stop now. Record the alternative on the layer, proceed with the reading
you can defend, and if a later round shows it was wrong, that becomes a `needs-human` question at the
point it actually blocks, with the concrete consequence in hand rather than a hypothetical.

`exhausted: true` from the quota probe is still a stop, and it happens in preflight before anything
is created.

