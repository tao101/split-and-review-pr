# Preflight

Everything the run must establish before it creates anything. Preflight makes no
mutation outside its own state directory: it reads local refs, reads the remote with
`ls-remote`, and queries the forge. It never fetches, never writes a branch, never
writes repo config.

Work through the sections in order — later ones read values earlier ones resolved.
Every resolved value is written to state before Step 1; `references/state.md` owns the
schema. A section that says **stop** ends the run with the named reason and nothing
created.

1. [Identity and resume](#1-identity-and-resume)
2. [Forge and access](#2-forge-and-access)
3. [Trunk](#3-trunk)
4. [Feature branch](#4-feature-branch)
5. [Derived branch names](#5-derived-branch-names)
6. [Worktree survey](#6-worktree-survey)
7. [Tooling](#7-tooling)
8. [CodeRabbit auth and quota](#8-coderabbit-auth-and-quota)
9. [State directory and ref snapshot](#9-state-directory-and-ref-snapshot)
10. [Stop table](#10-stop-table)

## 0. Bundle root

Resolve the skill's own directory before anything else and carry it as `SARP_DIR`. Every later step
runs with the working directory set to the user's repository, so a bundled path that is not anchored
here will not resolve. The skill is installed once and reached from two paths, so neither may be
hard-coded.

```bash
for c in "$HOME/.claude/skills/split-and-review-pr" "$HOME/.codex/skills/split-and-review-pr"; do
  [ -x "$c/scripts/stack-check" ] && { SARP_DIR="$c"; break; }
done
[ -n "${SARP_DIR:-}" ] || { echo "split-and-review-pr: bundle not found or scripts not executable" >&2; exit 1; }
```

A candidate that exists but whose scripts are not executable is a broken install, not a miss: the
loop skips it and the run stops rather than proceeding without the wrappers. Record `sarp_dir` in
state so a resumed run uses the same bundle it started with.

## 0b. Agent definitions

Under Claude Code the skill's subagents are `sarp-verifier`, `sarp-fixer`, `sarp-rewriter`, and `sarp-reader` —
definitions in `references/agents/definitions/` that carry `model: opus` and `effort: medium`. `sarp-agent`
passes `--model` on every call from the role group's selector (`opus` for `claude-opus`, `fable` for
`claude-fable`), and the CLI flag wins over the definition's line (verified 2026-09-21: `--agent sarp-reader
--model fable` answered on `claude-fable-5-1`, the same call without `--model` on `claude-opus-5`), so one
definition per role serves both models and its `model: opus` is only the fallback for a call that names
none. A plain Agent dispatch has no effort parameter, so the definition is the only place that effort can be set
without the Workflow tool, and the Workflow tool is the ultracode surface this skill does not use.
Claude Code reads definitions from `~/.claude/agents/`, so link them there if they are not already:

```bash
for a in sarp-verifier sarp-fixer sarp-rewriter sarp-reader; do
  [ -e "$HOME/.claude/agents/$a.md" ] || ln -s "$SARP_DIR/references/agents/definitions/$a.md" "$HOME/.claude/agents/$a.md"
done
```

A definition that is present but not a link to this skill's file is someone else's `sarp-*` agent:
stop and say so rather than overwrite it. Definitions are read at process start, and `sarp-agent` starts
a fresh `claude -p` per call, so a first-ever install takes effect on the next `sarp-agent` run — no
session restart, no generic dispatch.

Under Codex the same `sarp-agent` path runs, never `spawn_agent`: a `codex` selector needs nothing
installed, and a `claude-*` selector needs the same links above (`~/.claude/agents/` is read by the
`claude` CLI whichever harness drives the run).

## 1. Identity and resume

**If a run directory already exists for this branch, recover before anything else:**

```bash
"$SARP_DIR/scripts/sarp-launch-round" --state "$STATE" --recover     # what is alive, what died, and the machine line
"$SARP_DIR/scripts/sarp-drive" --state "$STATE"                     # run_in_background: adopts the alive, relaunches the dead
```

It lists every round whose process is dead (relaunch it with the same round number) and every round
that finished while nobody was watching (ingest it). A context restart mid-sweep leaves exactly this
state behind — in a real run it killed four running reviews and orphaned three fixers, and the
recovery was improvised. Check each fixer's worktree for uncommitted edits before dispatching new
work into it. A background round the harness stopped "because the system is running low on memory" is
a dead round like any other; the final `machine` line says whether a relaunch would survive right now
(`launch_ok=yes`) or wait (`slots_held`, `mem_free_gib`).


The feature branch is the branch currently checked out. Resolve it and the repository
paths first, because the run directory is named after it. Record the **run checkout** too:

```sh
REPO_ROOT=$(git rev-parse --show-toplevel)        # -> config.repo_root; the one checkout this run may touch
```

This is the worktree the skill was started in, and it is the only checkout the run ever switches,
rebases, resets or runs gates in. When it is a linked worktree — a worktree manager's workspace, a
`git worktree add` — the repository's primary checkout is just another checkout that belongs to
someone else. The bundled scripts read `config.repo_root` from state and work there whatever the cwd.

```sh
FEATURE=$(git symbolic-ref --short -q HEAD) || { echo "STOP: detached HEAD"; exit 1; }
GIT_COMMON=$(git rev-parse --path-format=absolute --git-common-dir)
RUN_ID=$(printf '%s' "$FEATURE" | tr -c 'A-Za-z0-9._-' '-')
RUN_DIR="$GIT_COMMON/split-and-review/$RUN_ID"
```

`git rev-parse --git-common-dir` returns the relative string `.git` when the cwd is the
repository root, so `--path-format=absolute` is required — subagents and fix loops
change directory and a relative state path silently resolves somewhere else. The common
dir, not `--git-dir`, is what every linked worktree shares.

The run id is derived from the branch name and carries no timestamp, so a second
invocation on the same feature branch finds the same directory. That is what makes
resume possible.

If `$RUN_DIR/state.json` exists, decide resumable or stale before doing anything else:

- **Resumable** when all three hold: the recorded status is neither `completed` nor
  `aborted`; the recorded oracle tag still resolves (`git rev-parse --verify --quiet
  "refs/tags/<oracle-tag>"`); and `git rev-parse "$FEATURE"` equals the feature tip
  recorded at freeze. Read the state, skip the rest of preflight, and continue from the
  last confirmed step.
- **Stale** when any of those fails. A moved feature tip is the decisive one: this skill
  never writes to the feature branch, so a tip that moved means the user committed new
  work after the freeze and the recorded layer map no longer covers the whole change.

Do not delete a stale directory — it holds the ledger and the ref snapshot the user may
need. Rename it and start fresh:

```sh
mv "$RUN_DIR" "$RUN_DIR.stale-$(date +%s)"
```

Report which condition made it stale, so a resume that failed for a recoverable reason
(a deleted oracle tag) is distinguishable from real new work on the branch.

## 2. Remote and access

In the default local mode the loop needs no forge at all — layers are local branches reviewed by
local CLIs — so this step only establishes that the **final push** can happen:

```sh
git remote get-url origin                       # a remote must exist for the final feature-branch push
git ls-remote --exit-code --heads origin "$FEATURE" >/dev/null   # 0 = tracked upstream; 2 = never pushed (fine)
```

No remote is not a stop: the run completes locally and the report says the final push was skipped
and why. Any forge works — GitHub, GitLab, Bitbucket, a bare remote.

`gh` is also what the last step uses to update or open the trunk PR; without it, or on a non-GitHub
remote, that step is reported as skipped and the run still completes. Note here whether `gh auth status`
succeeds so the report can say why the PR step will be skipped, if it will.

With `prs:on` the topology is `gh pr create --base`, which is GitHub-only, so add:

```sh
gh repo view --json nameWithOwner,defaultBranchRef,viewerPermission
```

A non-GitHub origin fails this with `none of the git remotes configured for this repository point
to a known GitHub host` (verified against a `gitlab.com` remote, exit 1) — with `prs:on` that is a
stop naming the remote. Push access is `viewerPermission` in `ADMIN`, `MAINTAIN`, or `WRITE`;
`READ` or `TRIAGE` is a stop under `prs:on`, because the layer branches cannot be pushed.

## 3. Trunk

Trunk is only ever read — it is the diff base and never a write target — but resolving
the wrong one produces a split of the wrong change, so it is never guessed.

Resolve in this order and stop at the first that yields a name:

1. The explicit `[trunk-branch]` argument.
2. The repository default branch:
   ```sh
   gh repo view --json defaultBranchRef --jq .defaultBranchRef.name
   ```
   Prefer this over any local heuristic: it is the branch GitHub itself calls default,
   whereas a local probe only reports which names happen to exist in this clone.
3. A local probe, used only when the forge query returned nothing:
   ```sh
   for b in main master develop; do
     git show-ref --verify --quiet "refs/heads/$b" && echo "$b"
     git rev-parse --verify --quiet "refs/remotes/origin/$b" >/dev/null && echo "$b"
   done | sort -u
   ```
   Exactly one candidate is a result. Zero candidates or more than one is a stop naming
   the candidates found — a repo carrying both `main` and `master` is precisely the case
   where a silent pick is wrong.

Then bind the name to a ref that exists, preferring the local branch and falling back to
the remote-tracking ref, and record both SHAs:

```sh
git rev-parse --verify --quiet "refs/heads/$TRUNK" \
  || git rev-parse --verify --quiet "refs/remotes/origin/$TRUNK" \
  || { echo "STOP: trunk '$TRUNK' resolves to no local or remote-tracking ref"; exit 1; }
```

Record `refs/heads/$TRUNK` and `refs/remotes/origin/$TRUNK` separately when both exist
and they differ. Step 7 passes trunk as `--base`, and a stale remote-tracking ref changes
what that review covers.

## 4. Feature branch

Four conditions must all hold. Each is a stop, not a warning.

```sh
git symbolic-ref --short -q HEAD                # detached HEAD -> exit 1, stop
test "$FEATURE" != "$TRUNK"                     # on trunk -> stop
test "$(git rev-list --count "$TRUNK..HEAD")" -gt 0   # nothing to split -> stop
test -z "$(git status --porcelain)"             # dirty -> ask once (below), never proceed silently
```

A detached HEAD has no branch name to derive the integration and layer names from, and
nothing to record as the run's identity.

Being on trunk means the run would have to write to trunk to make progress, which the
skill's authority forbids outright.

Zero commits over trunk means there is no change to split. Report the resolved trunk in
this message — the usual cause is a trunk that resolved to the wrong branch, not an
empty feature branch.

A dirty tree cannot be proceeded past, because the uncommitted work is real work that
belongs to nobody yet: it is not in the diff being classified, so no layer claims it,
and it is in the working tree, so it lands in whichever layer is built first and
contaminates that layer's first review before a single finding is adjudicated. It is
also the one preflight condition that **asks** rather than stops, because only the user
knows what the uncommitted work is — in the real run it was a large database dump the user
chose to discard. Name each path with its size, offer **commit / stash / discard / abort** —
`commit` (all of it, on the feature branch, as one commit the run then splits like the rest) is what
the user actually chose in a real run and the prompt did not offer it — and act on the answer. Never
discard on your own. Ask with the host's blocking question (`AskUserQuestion`; under Codex the blocking
`request_user_input`). `--porcelain` counts untracked files (verified: `?? untracked.tmp`) and ignores
gitignored ones (verified), which is the correct sensitivity here — untracked files are
exactly what CodeRabbit's `--include-untracked` and Codex's working-tree diff pick up.

`ai-reviews/` is the one folder an earlier run leaves in the checkout: the dismissed findings of each
branch (`references/state.md`). `sarp-dismissed` ignores it through the repository's `info/exclude`, so it
never shows here and is never part of a dirty tree. Leave it where it is — do not stash, discard, commit
or tidy it; this run reads it at `set-plan`.

## 5. Derived branch names

Derive with a dash separator, never a slash:

```sh
STACK_ROOT_SHA="$(git rev-parse "$TRUNK_SHA")"    # layer 1's base in local mode; record in state
INTEGRATION="$FEATURE-integration"                # created only with prs:on
# layer k is "<type>/$FEATURE-l$(printf '%02d' k)-<slug>"; type and slug both come from the
# plan's Type and Layer columns, which references/split-plan.md owns. Types differ per layer,
# so the full name list only exists once Step 1 has classified the diff.
LAYER_STEM="$FEATURE-l"
```

Git refuses a ref whose path prefix is an existing ref. With `feat/big-thing` checked
out, `git branch feat/big-thing/integration` fails with `cannot lock ref ...
'refs/heads/feat/big-thing' exists` (verified, exit 128), and `git check-ref-format`
passes that same name (verified) — format validation does not catch it. A dash suffix is
always creatable.

Prove every name is free, locally and on the remote, before the gate. A collision is a
stop, never a reason to reuse the branch: an existing branch by that name holds someone
else's commits, and the build step would push over them.

```sh
git show-ref --verify --quiet "refs/heads/$NAME"     # exit 0 = exists = stop
git ls-remote --heads --exit-code origin "refs/heads/$NAME" >/dev/null
                                                      # exit 0 = exists = stop; exit 2 = free
```

`ls-remote --exit-code` returns 2 for an absent ref (verified), not 1, so test for 0 and
treat any other status as needing the error text reported rather than silently read as
"free".

The layer names are only known after Step 1 classifies the diff. Run this probe over the
integration branch now (only with `prs:on`), and over the full layer name list as soon as the map exists —
before Step 2 presents it, so the gate never approves a map that cannot be built.

## 6. Worktree survey

Enumerate the branches every worktree holds and record the list:

```sh
git worktree list --porcelain | awk '/^branch /{print substr($2,12)}'
```

Assert that no name in `{$INTEGRATION} ∪ {layer names}` appears in that list outside the
current worktree. A held branch is a stop with the worktree path named: propagation
skips worktree-held branches with exit 0 and no warning, so the failure surfaces later
as a layer PR re-showing the layer below it, with nothing in any log pointing back here.

On a first run the derived names cannot be held because they do not exist, and the check
costs nothing. It earns its place on resume, when the layer branches are real and the
user may have checked one out to look at it.

Record the list even when it is just the current worktree — Step 6 re-proves this
invariant and compares against what preflight saw.

Every worktree in that list other than `$REPO_ROOT` is **off-limits for the whole run**: not a place
to `cd`, switch a branch, rebase, run checks, or read a tree from. That includes the primary checkout
when `$REPO_ROOT` is a linked worktree. `stack-check` ISOLATION fails the run if any of them ends up
holding a layer branch, the feature branch, or a commit of the stack.

## 7. Tooling

Resolve the reviewer set first: `reviewers:` on the invocation, defaulting to **`codex`**.
Probe the reviewers that set names, plus the always-required tools. A missing or unauthenticated
tool for a **configured** reviewer is a stop naming that tool, never a quiet degrade to a weaker
run. CodeRabbit is opt-in and is probed only when the set names it (§8).

Resolve the agent selectors next. Every verifier, fixer, rewriter and reader runs through `sarp-agent`,
whichever harness invoked the skill and whichever reviewer wrote the finding, on one selector per role
group: `verifier:` for the read-only roles (verifier, reader) and `fixer:` for the writer roles (fixer,
rewriter). `agents:` sets both; a group's own key wins over it; the default is `codex`. A selector is
`codex`, `claude-opus`, `claude-fable`, or `claude`, which normalises to `claude-opus` — Claude means
Opus unless fable is named. Any other value is a stop naming the token. Record both before the probe
so the probe uses them:

```sh
V="${VERIFIER:-${AGENTS:-codex}}"; F="${FIXER:-${AGENTS:-codex}}"
[ "$V" = claude ] && V=claude-opus; [ "$F" = claude ] && F=claude-opus
"$SARP_DIR/scripts/sarp-state" --state "$STATE" set-config --key verifier_engine --value "$V"
"$SARP_DIR/scripts/sarp-state" --state "$STATE" set-config --key fixer_engine --value "$F"
```

`codex` needs `codex` installed and logged in; `claude-opus` and `claude-fable` need `claude` and the
`sarp-*` definitions (§0b) and run them on that model at medium. A configured engine that is missing is
a **stop** naming the binary — never a quiet switch to another selector. `codex` is still probed
whenever the reviewer set names it.

**Probe the dispatch path, not just the binary.** `sarp-agent` has been on disk through runs that never
called it once; a script with zero execution coverage is an assertion. Run it now, once per distinct
selector, as the reader role on a no-op prompt, and check the selector and model it actually used:

```sh
PROBE="$RUN_DIR/agents/probe.prompt"; mkdir -p "$RUN_DIR/agents"
printf 'This is a dispatch probe for split-and-review-pr.\nDo not read any file.\nDo not run any command.\nReply with exactly one line and nothing else:\nok: reader\n' > "$PROBE"
probe() { # probe <selector>: the reader role forced onto that selector — read-only whichever group it stands in for
  local id meta
  id="$("$SARP_DIR/scripts/sarp-agent" --state "$STATE" --role reader --engine "$1" --prompt-file "$PROBE" --timeout 300 | head -1 | sed 's/^run: //')" \
    || { echo "STOP: sarp-agent probe on $1 failed (see stderr)"; exit 1; }
  meta="$RUN_DIR/agents/$id.meta"
  [ "$(jq -r .selector "$meta")" = "$1" ] || { echo "STOP: probe ran on $(jq -r .selector "$meta"), not $1"; exit 1; }
  grep -q 'ok: reader' "$RUN_DIR/agents/$id.out" || { echo "STOP: probe on $1 returned no 'ok: reader'"; exit 1; }
  case "$1" in claude-*) case "$(jq -r .model "$meta")" in "claude-${1#claude-}"*) : ;; *) echo "STOP: probe on $1 answered on model '$(jq -r .model "$meta")'"; exit 1 ;; esac ;; esac
  echo "$id"
}
probe "$(jq -r .config.verifier_engine "$STATE")" > "$RUN_DIR/agents/probe.id"
[ "$(jq -r .config.fixer_engine "$STATE")" = "$(jq -r .config.verifier_engine "$STATE")" ] \
  || probe "$(jq -r .config.fixer_engine "$STATE")" > "$RUN_DIR/agents/probe-fixer.id"
```

A probe that exits non-zero, whose `.out` does not contain `ok: reader`, or whose `.meta` names another
selector or model, is a **stop** with the stderr line quoted — never a silent fall back to another
selector or to a harness subagent. The fixer group is probed through `--engine` on the reader role: the
binary, the auth, the definition and the model are what the probe is for, and a read-only role cannot
write. `config.verifier_engine` and `config.fixer_engine` are what every verifier, reader, fixer and
rewriter run on; `sarp-state set-verdict` refuses a fix or refutation without a `--agent-run` id from
this path.

```sh
git version                       # >= 2.38 required
jq --version
gh --version                      # only with prs:on
gh auth status                    # only with prs:on
codex --version                   # the default reviewer AND the verifier/fixer engine
codex login status
claude --version                  # for reviewers:claude or any claude-* selector
```

A reviewer set that ends up empty is a stop: the loop has no signal to converge on.

**Machine load.** Record the check concurrency once: `"$SARP_DIR/scripts/run-checks"` derives 25% of
`nproc` itself, and `nproc` honours cgroup limits so the figure is right inside a container too. This
run may occupy the machine for hours and must not starve what else is on it — and other runs of this
skill may already be on it. Nothing to resolve here: `sarp-launch-round` takes a host-wide slot
(`0..parallel-1`, shared by every run) and waits for MemFree ≥ 2 GiB / MemAvailable ≥ 4 GiB before
each round, and `run-checks` does the same before a test suite. If `--recover` prints `launch_ok=no`,
that is the machine, not this run; launch anyway — the launcher waits, it does not fail.

**Session effort (Codex only).** The orchestrator should run at `high`; reviewers and subagents pin `medium`
themselves. Under Claude Code the skill's frontmatter sets it. Under Codex read it and say so:

```sh
grep -E '^model_reasoning_effort' ~/.codex/config.toml    # want "high" for the orchestrating session
```

Anything else is one notice — "session effort is <value>; this skill's orchestrator is designed for
high; start the session with `-c model_reasoning_effort=high` to match" — and the run continues.

**No spend to resolve, but read the window.** Reviewers run against a Claude Code or Codex
subscription, so a run costs quota, not money — there is no budget to set or stop at. What can stop
a run is the subscription's rolling window, so read it now and carry it into the gate:

```sh
"$SARP_DIR/scripts/quota-check" --need "$PROJECTED_REVIEWS"
```

`--need` is layers x expected rounds, which only exists after Step 1, so run it again with the real
number before presenting the plan. `exhausted: true` is a stop before anything is created.
`likely_sufficient: false` is **printed and nothing more** — never a question. The user decided
once, for every run: start, and pause when the window is actually exhausted. The real run asked
this question anyway, which was an interruption the design does not allow.

The projection is deliberately coarse. Consumption per review varies with diff size, so it exists to
catch the clearly-doomed run at the gate, not to schedule the borderline one.

Assert the git floor explicitly rather than eyeballing it:

```sh
v=$(git version | awk '{print $3}')
printf '2.38.0\n%s\n' "$v" | sort -V -C || { echo "STOP: git $v < 2.38"; exit 1; }
```

2.38 is the floor because `git rebase --update-refs` is the whole propagation mechanism
and does not exist below it. This machine reports git 2.43.0, gh 2.63.2, codex-cli
0.150.1, claude 2.1.250.

`codex login status` prints `Logged in using ChatGPT` and exits 0 when authenticated
(verified). `gh auth status` exits 0 and prints the account and token scopes; `repo`
scope is what the push and PR operations need.

Codex releases move daily, so record the version observed rather than checking it against
a pinned one. Record it anyway — a behaviour change between runs is otherwise
unattributable.

## 8. CodeRabbit auth and quota (only when opted in)

```sh
coderabbit --version
coderabbit auth status --agent
```

`auth status --agent` emits one JSON line (verified):

```json
{"type":"status","phase":"auth","status":"authenticated","authenticated":true,
 "user":{"name":"...","email":"...","username":"octocat"},"region":"us",
 "provider":"github","currentOrg":{"name":"octocat"},"organizations":[...]}
```

Gate on `authenticated`. When the binary is absent or `authenticated` is not true, the
run continues **Codex-only**: record the reason in state, say so in the Step 2 plan so
the projection is honest, and never stop for it. This is the one tool whose absence is
not a stop.

Read the quota from inside the repository, because the plan is resolved per repository
by matching `git config remote.origin.url` to a connected org — a repo with no remote
falls back to free even on a signed-in account:

```sh
coderabbit --usage
```

It prints human text, not JSON, and ignores `--agent` (verified — the same table comes
back either way), so parse the labelled lines:

```
Organization  : octocat
Usage billing : inactive
User          : octocat
Your reviews  : 1
Period resets : 2026-09-01
```

The table carries the billing-period count, not the rolling-hour ceiling, which no
command reports directly. Derive the ceiling from the org and billing state against the
rate table — Free 3, OSS 3, Pro 5, Pro+ 10, Enterprise 12 reviews per rolling hour —
and record it as an estimate. `Usage billing : inactive` with no seat is free tier, so
this account is 3 per rolling hour. The only authoritative reading is the live
`rate_limit` error event's `waitTime`, which appears only once you are already limited;
correct the recorded estimate from it when one arrives.

Compute the projection Step 2 must show, and record its inputs:

- Reviews per rolling hour `R` (above), replenishing as individual reviews age out
  rather than as a block reset.
- Layers `L`, known after Step 1.
- Floor of 1 round per layer (a layer that never takes a fix converges on one clean round), 2
  clean rounds after any fix; measured 3–5 rounds per layer on real runs.
- Steered Codex review 36–60 s median (p95 ≤ 111 s) outside a monorepo, ~5 min in a large one;
  Claude ~6 min; CodeRabbit median 320 s / p90 654 s. One full-suite gate per layer at the end.

Wall-clock is set by adjudication (verifiers ~3 min, fixers ~3 min per wave) plus one gate per
layer, not by review time and not by CodeRabbit, because the run never blocks on quota. `R` determines
*coverage*, not duration — over that window about `R × hours` rounds get a CodeRabbit
opinion and the rest run Codex-only. Present it that way, so approving the plan is not
mistaken for approving an hours-long wait for quota.

## 9. State directory and ref snapshot

Create the directory and take the snapshot as the last preflight action, once every
value above has resolved:

```sh
mkdir -p "$RUN_DIR"
git for-each-ref --format='%(objectname) %(refname)' \
  refs/heads refs/tags refs/remotes > "$RUN_DIR/refs.snapshot"
```

The directory sits inside the git common dir, so it is shared by every worktree and can
never be committed into a layer.

The snapshot is the rollback source for every later step: restore with a `git update-ref`
loop over its lines. Take it before anything is created so it captures the repository as
the user handed it over — including the feature branch tip, which is what a clobbered run
is restored to.

Write the resolved values to `state.json` before Step 1 (`sarp-state init` from a config file, then
`set-config --key` for anything resolved later). The config file carries `fix_priority` from `fix:`
(`"P2"`, or `"P3"` for `fix:p3`); `init` adds `"P2"` when it is missing. It carries `loc_target` from `loc:`,
and `init` derives the size band from it: `loc_band_top` (1¼ ×, 500) and `loc_max` (3 ×, 1,200).
`dismissed:off` is written as `"dismissed": false`. Later steps read state and never
re-derive; a value re-derived mid-run can differ from the one the gate approved.

## 10. Stop table

| Check | Command | Stop condition |
|---|---|---|
| Attached HEAD | `git symbolic-ref --short -q HEAD` | exit 1 (detached) |
| Forge is GitHub | `gh repo view --json nameWithOwner,defaultBranchRef,viewerPermission` | non-zero exit / "not a known GitHub host" |
| Push access | same call | `viewerPermission` is `READ` or `TRIAGE` |
| Trunk resolves | `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`, else the main/master/develop probe | no candidate, or more than one from the probe |
| Trunk ref exists | `git rev-parse --verify --quiet refs/heads/$TRUNK` or `refs/remotes/origin/$TRUNK` | neither resolves |
| Not on trunk | `test "$FEATURE" != "$TRUNK"` | equal |
| Has commits | `git rev-list --count "$TRUNK..HEAD"` | `0` |
| Clean tree | `git status --porcelain` | any output |
| Integration name free (local) | `git show-ref --verify --quiet "refs/heads/$INTEGRATION"` | exit 0 |
| Integration name free (remote) | `git ls-remote --heads --exit-code origin "refs/heads/$INTEGRATION"` | exit 0 |
| Layer names free | same two probes over every layer name | exit 0 on any |
| No layer branch in another worktree | `git worktree list --porcelain \| awk '/^branch /{print substr($2,12)}'` | a derived name appears outside the current worktree |
| git >= 2.38 | `printf '2.38.0\n%s\n' "$v" \| sort -V -C` | non-zero |
| gh present and authed | `gh --version`, `gh auth status` | non-zero |
| codex present and authed | `codex --version`, `codex login status` | non-zero |
| coderabbit present and authed | `coderabbit auth status --agent` | never stops — Codex-only, recorded in state |
