# Reviewers

- [Traps](#traps)
- [Harness facts that shape every invocation](#harness-facts-that-shape-every-invocation)
- [Codex (the default reviewer)](#codex-the-default-reviewer)
- [Claude — reviewer opt-in; agent selector](#claude--reviewer-opt-in-agent-selector)
- [CodeRabbit (opt-in)](#coderabbit-opt-in)
- [Several runs on one machine](#several-runs-on-one-machine)
- [Quota policy](#quota-policy)
- [Reviewer configuration files](#reviewer-configuration-files)

## Harness facts that shape every invocation

Verified on Claude Code 2.1.250, 2026-08-29, in a real run:

- A foreground Bash tool call is capped at **10 minutes**. A steered Codex round is usually under two
  minutes, a monorepo or Claude round 5–6, and a wave of them runs for as long as the driver keeps
  refilling — so nothing is launched in the foreground: `sarp-drive` in the background starts every round.
- `run_in_background: true` re-invokes the session when the command finishes. `nohup`, `setsid`,
  `disown`, and a trailing `&` do not — the harness never sees the process, so its completion wakes
  Children of a finished background task keep running, reparented (verified 2026-09-06) — which is how
  `sarp-drive` can exit on a landing while the rounds it started run on.
  nothing. That is how a run stalled for 13 hours.
- A text message with no pending tool call **ends the turn**. Background work continues, but the
  loop that would have consumed its result is gone.
- `--append-system-prompt` does **not** steer `/code-review`: a canary instruction plus an explicit
  "already adjudicated, omit" list changed nothing in the output. Ledger suppression happens on this
  side, by fingerprint, not inside the reviewer.
- Under Codex the long command is `exec_command` on `sarp-drive` with `SARP_HARNESS=codex` (the driver
  detaches itself; `--wait-max 2400`) polled with `wait`, never `sleep` or `tail`: three real sessions
  spent 29–50 minutes each in literal `sleep` calls, and a driver started with `--wait-max 40` had its
  child launchers killed at every exec exit. Subagents are `sarp-agent` calls, never `spawn_agent`
  (two harness-spawned "verifiers" ran 5.6 hours each and one turned into a fixer). Questions use the
  blocking `request_user_input`; the async form fired once and nobody saw it. Codex's `workspace-write`
  sandbox blocks network for child processes unless `network_access = true`; `claude -p` and `gh` need it.
- A skill's frontmatter `model:` overrides the session model for the skill's own execution — the
  harness function is `resolveSkillModelOverride`. Verified: with `--model fable` on the session, a
  probe skill declaring `model: opus` was answered by `claude-opus-5`, and the same session without
  the skill answered on `claude-fable-5-1`. This is how the orchestrator is pinned — to `opus` at
  `high`; the reviewers and `sarp-*` subagents are `medium` on their own invocations. Under Codex the
  session model and effort follow `~/.codex/config.toml` and the keys are ignored. On `claude -p --agent
  sarp-<role>` the `--model` flag wins over the definition's `model:` (verified 2026-09-21: `--model fable`
  answered on `claude-fable-5-1`, no flag on `claude-opus-5`), which is how `sarp-agent` runs one
  definition per role on either `claude-opus` or `claude-fable` and pins the model on every call.
- The Workflow tool is the ultracode orchestration surface (the harness defines ultracode as
  "xhigh + dynamic workflow orchestration"). This skill does not use it: subagents go through the
  `sarp-agent` as background calls, several in one message, on one selector per role group
  (`verifier:` for verifier and reader, `fixer:` for fixer and rewriter, `agents:` for both): `codex` by
  default, `claude-opus` or `claude-fable` = the `sarp-*` definitions on that `--model` at `effort:
  medium`, `claude` = `claude-opus`.
- `pkill -f "<wrapper name>"` matches the shell that issued it when the pattern appears in that
  shell's own command line. Kill by recorded pid, never by pattern.

## Traps

Each guard belongs inside the recipe that runs the command, not in a note beside it.

| Tool | Trap | Guard |
|---|---|---|
| codex | Exit code is always 0 — with findings, with none, and with a `--base` that does not exist. | Never branch on `$?`. Assert the base resolves before the run and scan the last agent message after it (both below). |
| codex | The review prompt runs `git diff <merge_base>` two-dot, merge-base to **working tree** (openai/codex#17160, open). An uncommitted edit is reported as a finding on the layer. | `test -z "$(git status --porcelain)"` immediately before the run; abort, do not clean. |
| codex | Without a stdin redirect it prints `Reading additional input from stdin...` and hangs forever. | End every invocation with `</dev/null`. |
| codex | `--output-schema` is accepted, exits 0, and is silently ignored — the output is still markdown prose. | Parse the markdown shape below. Never ask for structured findings. |
| codex | `codex review [PROMPT]` is mutually exclusive with `--base`, `--uncommitted` and `--commit`, though the `--help` usage line advertises the combination: `error: the argument '--base <BRANCH>' cannot be used with '[PROMPT]'`. | Custom review instructions go in `AGENTS.md`. Never pass a prompt argument. |
| codex | Severity is non-deterministic between identical runs — the same defect came back P1 then P2, and its line range 5-5 then 4-6. | Never use codex severity or line range as a dedup key or as a fix/won't-fix gate. |
| codex | The run is not hermetic: it loads and executes the plugins and skills enabled in `~/.codex/config.toml` (a `ce-code-review` SKILL.md ran inside a review). Two machines do not review alike and a slow plugin lengthens the round. | `--ignore-user-config` skips `config.toml`; auth still resolves from `CODEX_HOME`, but the model default does not, so pin it with `-m`. That flag does not suppress `~/.codex/AGENTS.md`. |
| claude | `--permission-mode dontAsk` alone **denies** the read-only shell calls the review needs, and the review then continues and returns anyway, having seen less. | Always pass the read-only `--allowedTools` allowlist. Treat a result mentioning denied or blocked calls as `degraded`, never as a clean round. |
| claude | Without a stdin redirect it warns `no stdin data received in 3s` and stalls before starting. | End every invocation with `</dev/null`. |
| claude | The positional argument is a **target branch, not a base**. `/code-review medium L2` reviews L2 and infers L2's parent itself — or falls back to the trunk when it cannot (measured 2026-12-17 on a stack with no remote: it ran `git diff main...L2`, so layer 1's defect and a pre-existing one came back on layer 2). `claude-review` therefore spells the range out in the prompt: only `git diff <merge-base>..HEAD`, findings anchored on its lines. | Check the layer out, pass the layer branch, and confirm the reported scope matches `<base>..<layer>`. |
| claude | The session default model is inherited by anything that does not name one, and the user's default is not the model that should review. | `claude-review` pins `--model opus` and refuses any other; `sarp-agent` passes `--model` from the group's selector (`opus` or `fable`) on every call and discards a result whose `modelUsage` is another family. |
| claude | A drifting review level silently changes the termination gate, because a zero-finding round is read as evidence of convergence. `ultra` is also user-triggered and separately billed. | The level is pinned to `medium` in the wrapper. `--level medium` is tolerated; every other value, `max` and `ultra` included, exits 4. |
| claude | An exhausted subscription window fails the run, and a failed review is indistinguishable from a clean one to a caller that only counts findings. | The wrapper returns `status: "rate_limited"` with the reset time and exit 3. Never let it advance the convergence streak. |
| claude | A subscription 429 and a concurrency 429 share `rate_limit_error`, and a review's **own prose** can say "rate limit" or "resets". A wrapper that grepped the result stopped a real run three times on one layer (2026-09-05: the review text itself contained the word "resets") while `quota-check` showed 40-60% headroom. | Classify only a **failed** run (`is_error`, `api_error_status`, stderr), never prose. Limit wording is confirmed with `quota-check` before `rate_limited`; a throttle, 529, 5xx or dropped connection is `status: "transient"`, exit 6, and `sarp-launch-round` retries it. |
| codex | The failure reason arrives as `turn.failed` in the `--json` event stream; stderr is empty, so a wrapper reading stderr reported `codex exited 1: ` and nothing else. | Read `turn.failed.error.message` and `error` items. "You've hit your usage limit" → `rate_limited` (exit 3); "rate limit exceeded", "server overloaded", "stream disconnected", "exceeded retry limit" → `transient` (exit 6). |
| claude | Findings are prose with an embedded fenced JSON block, and the review may quote an example block earlier in its reasoning. | Parse the **last** ` ```json ` block in `.result`, never the first. |
| coderabbit | Exit 0 on a critical finding. | Read `status` on the `complete` event. |
| coderabbit | `status: "review_skipped"` also reports `findings: 0` and exits 0, so a layer with no diff against its base is indistinguishable from a clean layer. | Treat any `status` other than `review_completed` as "no review happened" and re-derive the base. |
| coderabbit | `--base <name>` resolves `origin/<name>` in preference to the local branch, so a stale remote silently hijacks a layer's base. | Assert the two refs are equal before the run, or pass `--base-commit <sha>`, which cannot be hijacked. |
| coderabbit | A resolvable `--base` writes `coderabbit.baseBranch` into the repo's git config. | Expected, not a fault. Do not treat the config change as repo contamination and do not revert it mid-run. |
| coderabbit | `--light` does not stretch quota: "--light reduces optional review work, but it uses the same review limit as a normal review." | Never spend a scarce review on `--light` expecting a cheaper one. |
| coderabbit | `-c/--config` **replaces** config discovery — `-c AGENTS.md` silently stops loading `.coderabbit.yaml`. | Never pass `-c`. The repo config is discovered on its own. |
| coderabbit | `--show-prompts` cannot combine with `--agent` (hard error, exit 1). | Pick one. Automation needs `--agent`. |
| coderabbit | `fingerprint` has only 24 distinct values across the whole local cache and spans unrelated titles. It is an internal bucket, not an identity. | Build the ledger's fingerprint from `fileName` plus a normalized `title`. |

## Codex (the default reviewer)

**Run it hermetic and steered — always.** `codex-review --home <dir> --declined-file <f>` builds a
per-round `CODEX_HOME`: `auth.json` symlinked from the real home, a two-line `config.toml` (model,
`model_reasoning_effort = "medium"`, model `gpt-6.3-astra`), and an `AGENTS.md` whose `## Code Review Rules` carry the P0–P2
definitions (P0–P3 when `config.fix_priority` is `P3`: `sarp-review-round` then passes `--fix-floor P3`), the copy rule, and every adjudicated finding on the layer, what earlier runs on the branch dismissed included. Measured 2026-09-05 on the
same review: **27 s steered against 96 s unsteered**; the unsteered run executed ten plugin, skill and
MCP commands mid-review from the user's config, the steered one executed two `git`/`sed` reads and
honoured the do-not-repeat list. Never add `--ignore-rules` in this mode: it discards the rules file.
Place the home under the run directory, not `/tmp` — Codex refuses to create its PATH helpers there.


The precision reviewer: 7 findings, 7 serious, zero nitpicks, zero false positives in the six-bug
benchmark, so a round produces almost nothing to decline and little to verify. Measured across 633
steered rounds on six real runs: 36–60 s median, p95 ≤ 111 s outside a monorepo; ~5 min median in a
large monorepo. The wrapper's default timeout is 900 s; pass `--timeout` for a monorepo. Across
thirteen runs 55–100% of what it raised was P2/P3, which `sarp-ingest` settles before a verifier.
It draws on the ChatGPT window. Its findings are refuted and fixed through `sarp-agent` on the role group's selector (`codex` by default — gpt-6.3-astra at medium, sandboxed by role; `claude-opus` or `claude-fable` for the `sarp-*` definitions on that model; `verifier:` and `fixer:` choose per group), as are everyone's — a fresh context with a refute-first prior, never the reviewing session.


Use `codex exec review`, not `codex review`. The top-level `codex review` has no `--json` and no
`-o/--output-last-message`, so it offers no machine-readable surface at all. `codex exec review` adds
`-m`, `--json`, `-o`, `--output-schema`, `--ephemeral`, `--ignore-user-config`, `--ignore-rules` and
`--skip-git-repo-check`. Sandbox `read-only` and approval `never` are hardcoded for review; there is no
`-s` or `-a` flag to set.

`codex exec review` accepts neither `-C/--cd` nor `--add-dir`. Change directory first.

```bash
cd "$repo"
test -z "$(git status --porcelain)" || { echo "sarp: dirty tree, refusing codex review"; exit 1; }
git rev-parse --verify --quiet "${base}^{commit}" >/dev/null \
  || { echo "sarp: base $base does not resolve"; exit 1; }

codex exec review --json --base "$base" -o "$out/codex-last.md" \
  </dev/null >"$out/codex-events.jsonl" 2>"$out/codex-stderr.txt"

if grep -qiE 'base branch .* does not exist|merge base and review diff cannot be computed' \
     "$out/codex-last.md"; then
  echo "sarp: codex did not resolve base $base"; exit 1
fi
```

`--base` accepts a branch name or a raw commit SHA.

### Reading the result

`--json` emits six event types: `thread.started`, `turn.started`, `turn.completed`, `item.started`,
`item.updated`, `item.completed`. Findings are not objects in this stream — they are markdown inside an
`item_type: "agent_message"` item. `-o` writes that same final message to a file, which is why the recipe
uses it: parse the file, and use the event stream only to detect a `turn.failed`. `turn.completed.usage`
is all zeros on review runs, so the stream carries no quota telemetry.

Findings are emitted in a stable shape — a summary line, a `Full review comments:` or `Review comment:`
header, then one entry per finding, each a header line followed by a 2-space-indented body:

```
- [P<n>] <title> — <absolute_path>:<start>-<end>
```

The separator is an em dash (U+2014) with a space on each side. This extractor matched every finding
across three runs:

```bash
grep -oP '^- \[(P\d)\] (.+?) — (\S+?):(\d+)-(\d+)$' "$out/codex-last.md"
```

Codex essentially never returns clean — a three-line docs-only README change still produced a P2. Zero
findings from codex is evidence that something did not run, and the base assertions above are what
distinguish the two.

## Claude — reviewer opt-in; agent selector

The `claude` CLI run headless. It is an external process, so it behaves identically whether this
skill is driven from Claude Code or from Codex — do not reach for an in-session review skill, which
exists under only one of the two harnesses.

```bash
"$SARP_DIR/scripts/claude-review" --base "$PARENT_BRANCH"
```

The wrapper runs, verified today:

```bash
claude -p "/code-review medium <layer-branch>" \
  --output-format json --permission-mode dontAsk --model opus \
  --allowedTools "Read Glob Grep Bash(git *) Bash(grep *) Bash(find *) Bash(ls *) Bash(cat *) Bash(head *) Bash(wc *) Bash(sed *) Bash(rg *)" \
  </dev/null
```

Every part of that line is load-bearing:

- `</dev/null` — without it the CLI waits on stdin and warns `no stdin data received in 3s`.
- `--allowedTools` — `--permission-mode dontAsk` alone **denies** the read-only shell calls the
  review needs and then continues anyway. Verified: a run without the allowlist reported
  "several later Bash calls (`grep`/`find`/`git ls-tree`) were denied by don't-ask mode". The
  review still returns, just having seen less. With the allowlist above, zero denials.
- The positional argument is a **target branch, not a base.** `/code-review medium L2` reviews L2 and
  resolves L2's parent itself. Verified on a three-layer stack: it rejected `git diff main...L2`
  as wrong because `alpha.js` belongs to L1, and scoped to `git diff L1..L2` unprompted.
- The session effort is **`--effort medium`**, passed on every `claude -p` call, so the reviewer
  never runs at the session default. This is separate from the `/code-review medium` level, which is
  the review's own depth setting and is also pinned to `medium`. Both knobs are medium.
- The model is **pinned to `opus`**. The user's session default is a different model that must never
  do review work; the wrapper accepts `--model opus` for older call sites and refuses every other
  value with exit 4 — verified for `fable`, `sonnet`, and `haiku`.
- The level is **pinned to `medium`** and is not a tunable. The wrapper accepts `--level medium` so an
  older call site still works and refuses every other value with exit 4, rather than quietly
  running a different review than the loop assumes. `ultra` is unreachable by construction — it is
  user-triggered and separately billed, and this skill never launches it.

### Reading the result

Findings arrive as the **last** fenced ` ```json ` block inside `.result`, in the ReportFindings
shape `{file, line, summary, failure_scenario}`. Take the last block: the review may quote an
example earlier in its reasoning. `.is_error` carries its
status; there is no per-hour quota to track.

The wrapper adds two fields the others do not have:

- `cross_layer` — true when the finding's file is outside `git diff <base>..<layer>`. This is not an
  error. The Claude reviewer follows callees downward, which is exactly how it catches what a
  per-layer diff hides: in the verified experiment a handler in layer N had its injection sink in
  layer N-1, and it traced `svc.js:3 → app.js:2` and reported it. The CodeRabbit CLI, reviewing the
  same stack with `--base pr1`, returned `findings: 0`. Route a `cross_layer` finding to the owning
  layer rather than fixing it in this one.
- `degraded` — true when the result mentions denied or blocked tool calls (Claude), or when the
  summary reads truncated / "unable to complete" / zero findings with an error on stderr (Codex). A
  degraded review saw less than it should have; `record-round` never counts it as a clean round. A
  real run recorded 111 degraded rounds of 351 as clean before this was mechanical.
- `status: "refused"` on the round file — `sarp-review-round` found a dirty tree, the wrong branch,
  an unresolvable base, a round in flight, or a tree that changed under the review. The reason is in
  the file and in `driver.log`; nothing is ingested; the driver relaunches the same round number.

### Throughput and yield

Reviews draw on a Claude Code subscription, so they cost quota rather than money and there is nothing
to track. Calibrate wall-clock from the six-bug benchmark (measured at `max`, before the level was
pinned to `medium`; expect `medium` to be faster and to raise fewer findings): `max` reviews of 11-34 line diffs took
**5.7 minutes each**; a five-line diff took 71 seconds, which is the floor. The reachable limit is
the plan's rolling window — `rate_limited` is a stop that names the reset, not a quiet round, and it is only returned once `quota-check` has confirmed the window is gone; every other failure that can pass is `transient` and retried by the launcher.

Expect roughly **40% of findings to be actionable here** — the benchmark's 53 Claude findings were
21 serious, 12 nitpick, 20 scope creep, and **zero false**. Nothing hallucinated; the volume is real
issues that mostly are not this layer's business. Budget triage effort accordingly, and apply the
changed-files test in `references/review-loop.md` §14 before spending a verifier.

### It does not verify itself

`self_verified` is false in practice. Measured across six benchmark runs and one local run, headless
`/code-review` at the pinned level spawns **zero** subagents and emits no CONFIRMED/PLAUSIBLE verdicts. Treat the
wrapper's findings as unverified claims and let this skill's own adversarial gate decide them. The
field exists so that a CLI change which starts self-verifying becomes visible rather than assumed.

## CodeRabbit (opt-in)

`--committed` restricts the review to committed history. Omit it and CodeRabbit reviews tracked
working-tree changes as well, so a stray edit is attributed to the layer.

```bash
cd "$repo"
if git rev-parse --verify --quiet "origin/${base}^{commit}" >/dev/null; then
  test "$(git rev-parse "${base}^{commit}")" = "$(git rev-parse "origin/${base}^{commit}")" \
    || { echo "sarp: origin/$base differs from $base and would hijack the review base"; exit 1; }
fi
started=$(date +%s%3N)

coderabbit review --agent --committed --base "$base" >"$out/cr-events.ndjson"
```

`--base` genuinely scopes the review. On a synthetic `main -> pr1 -> pr2` stack, `--base pr1` returned
`{"type":"complete","status":"review_completed","findings":1,"reviewedFiles":["src/pr2.js"]}` while
`--base main` reviewed both files. This is what makes per-layer review possible.

An unresolvable base gives
`{"type":"error","errorType":"unknown","message":"...was not found locally or as 'origin/...'","recoverable":false}`
and exit 1.

### Reading the result

`--agent` emits NDJSON on stdout with seven event types: `review_context`, `status`, `finding`,
`heartbeat`, `complete`, `error`, `action_required`. `heartbeat` events are keep-alives — reset the
timeout timer and otherwise ignore them. Budget the timeout from measured duration across 661 local
reviews: median 320s, p90 654s.

Stdout `finding` events are thin. They carry only `type`, `severity`, `fileName`, `codegenInstructions`
and `suggestions` — no line numbers, no title, no `indicatorTypes`, no `commentCategory`. Line
information exists only as prose inside `codegenInstructions`. Use these events for live progress, then
take the finding set from disk.

The full records are written to `~/.coderabbit/reviews/<repoHash>/<branchHash>/reviews/<epochMs>/<uuid>.json`,
one file per finding, each carrying `fileName`, `title`, `startLine`, `endLine`, `lineRange`, `type`,
`indicatorTypes`, `commentCategory`, `severity`, `comment`, `codegenInstructions`, `fingerprint`,
`suggestions`, `diff`, `originalLines`, `modifiedLines`, `hasChangesInRange`, `fileStatus`,
`actionStatus`, `id` and `timestamp`. The hashes are opaque, and the same directory also holds
`git.json`, `incrementalDiff.v2.json`, `internalState.json` and sometimes `diff.json`, so select by UUID
filename and by the epoch captured before the run rather than globbing `*.json`:

```bash
find ~/.coderabbit/reviews -mindepth 5 -maxdepth 5 -type f -regextype posix-extended \
  -regex '.*/reviews/[0-9]+/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\.json' \
  | awk -F/ -v s="$started" '$(NF-1)+0 >= s'
```

Some cache directories hold only those metadata files and no UUID records, so an empty selector result
is a normal outcome rather than a broken extraction. The `complete` event decides which it was.

`coderabbit review findings` replays the last review from cache for free, in rich plain text with line
anchors, and is the right way to re-read a round without spending quota. It does not accept `--agent`,
and it ignores `--dir` in 0.7.5, so run it from the repository directory.

### Severity semantics

Stdout events carry `severity` but not `indicatorTypes`, so a live filter can only key on severity.
That is safe: the two never disagree in the cache, in either direction (2928 of 2928).

`refactor_suggestion` is always severity `major` (273 of 273). Severity alone therefore cannot mean
must-fix: scope creep arrives labelled major. Gate on `indicatorTypes` together with severity.

`commentCategory` is present on only about 30% of findings, so it can narrow a decision but can never be
required. Its values are `MAINTAINABILITY_AND_CODE_QUALITY`, `FUNCTIONAL_CORRECTNESS`,
`STABILITY_AND_AVAILABILITY`, `DATA_INTEGRITY_AND_INTEGRATION`, `SECURITY_AND_PRIVACY` and
`PERFORMANCE_AND_SCALABILITY`.

### Rate-limit and capacity events

```json
{"type":"error","errorType":"rate_limit","message":"Rate limit exceeded","recoverable":true,
 "metadata":{"isProUser":false,"waitTime":"57 minutes","orgAttributed":false,
 "onDemandReviewAvailable":false,"cliReviewPolicyMode":"normal"}}
```

Exit 1. `waitTime` is a human string ("57 minutes"), not a number of seconds — never feed it to `sleep`.

A review of too many files fails with an error event carrying an optional `candidates` list (max 25) and
`candidatesNote`. The CLI neither retries nor partitions; the caller must re-run against a narrower path
set. The Free limit is 150 files per review.

## Several runs on one machine

Nothing in a run is private to the subscription or the host: another `split-and-review-pr` run on a
different branch, or any other session, draws on the same rolling window and the same RAM. Three facts
shape how the scripts behave, all verified 2026-09-05:

- **Throttles are ordinary, exhaustion is rare.** Two runs at `parallel:8` with the Claude reviewer are
  16 concurrent `/code-review` sessions; the API answers some with a 429 `rate_limit_error` that
  has nothing to do with the window. The wrappers return `transient` and `sarp-launch-round` retries
  the round (60 s, 120 s, ... capped at 600 s, five attempts). Only a failure whose wording says the
  window is exhausted **and** a `quota-check` that agrees becomes `rate_limited`.
- **The harness kills background tasks on free memory, not available memory.** Claude Code's bundle
  stops a background command "because the system is running low on memory" when Bun's `os.freemem()`
  — which on Linux is `/proc/meminfo` MemFree, not MemAvailable — drops under 1 GiB (flag
  `tengu_bg_low_mem_mb`, default 1024). On a host with 20 GiB of page cache MemFree sits at 3-7 GiB
  and dips under 1 GiB under a burst; a real run lost five rounds that way in one afternoon, one of
  them a retry that was killed before the reviewer started. Each `claude -p /code-review` process
  holds ~0.4-0.55 GiB RSS; a test suite ~1.8 GiB. So `sarp-launch-round` and `run-checks` wait for
  MemFree ≥ 2 GiB and MemAvailable ≥ 4 GiB (`SARP_MIN_FREE_GIB`, `SARP_MIN_AVAIL_GIB`) before
  starting, and a killed round is relaunched after `--recover` (its `machine` line prints `launch_ok`).
- **Concurrency is capped host-wide, not per run.** Slot files `0..parallel-1` under
  `$XDG_RUNTIME_DIR/split-and-review/slots` are flock'd for the duration of a review and shared by
  every run on the machine (`SARP_SLOTS` overrides the count). A run whose slots are all held waits —
  it does not fail, does not degrade, and does not report the other run.

What a run never does about another run: look for its processes, wait for it to finish, kill anything,
or ask the user to choose between waiting and retrying. The paused run that motivated this section did
all four.

## Quota policy

CodeRabbit is the only reviewer with a rolling-hour ceiling. Codex and Claude are billed by tokens
and are limited only by the subscription's rolling window, so the capacity arithmetic below applies to
CodeRabbit alone and does not gate a default `codex,claude` run.

Codex imposes no throughput limit on this account: `chatgpt_plan_type: pro`, a single 7-day rate window,
`secondary: null`, so there is no 5-hour gate — only a weekly volume cap. Run codex every round.
Measured review duration is about 195s.

CodeRabbit is rate-limited per developer per **rolling** hour, and this account is Free with no seat and
usage billing inactive, so 3 per hour. Capacity returns as individual reviews age out, not as a block
reset, so waiting is never a discrete event to wait *for*. Run CodeRabbit whenever capacity is estimated
free; when a `rate_limit` event arrives instead, record the skip and finish the round on codex alone.

The plan is resolved per repository by matching `git config remote.origin.url` against a connected
organization. A repository with no remote falls back to Free 3/hr even while signed in; being unpushed
does not matter, only the origin URL does.

There is no free probe for remaining capacity. `coderabbit --usage` reports the current **billing
period** — organization, user, reviews used, and a monthly reset date — and says nothing about the
rolling hour. A review with no diff is skipped for free and is evaluated before the quota check, so it
returns `review_skipped` rather than a rate-limit signal. The cheap estimate is the local review cache,
where each directory name is the epoch-ms of a review performed on this machine:

```bash
cutoff=$(( ($(date +%s) - 3600) * 1000 ))
ls -d ~/.coderabbit/reviews/*/*/reviews/*/ | awk -F/ -v c="$cutoff" '$(NF-1)+0 >= c' | wc -l
```

Treat that count as an estimate, not a balance: it misses reviews this developer ran on another machine
and it may count attempts that never consumed quota. It is worth reading before committing a round to
CodeRabbit; the authoritative answer is still the `rate_limit` event.

## Reviewer configuration files

Create either file **only when it does not already exist**. An existing `.coderabbit.yaml` or `AGENTS.md`
is used exactly as it is and is never edited, never appended to, and never reordered.

CodeRabbit discovers `.coderabbit.yaml` or `.coderabbit.yml` at the repository root and uploads its
contents to the server, where all of its semantics are evaluated — `path_filters` does not reduce what
the CLI uploads. `reviews.profile` takes exactly `quiet`, `chill` or `assertive`, defaulting to `chill`.
`version:` is not a recognized key. Write only:

```yaml
reviews:
  profile: assertive
```

Assertive is right here because the nitpick filter is mechanical and free, so maximum recall costs
nothing per scarce review.

Codex loads `AGENTS.md`, and a `## Code Review Rules` section demonstrably suppresses low-value
findings — a run that produced a P2 returned zero findings once the section was present. When the
repository root has no `AGENTS.md`, create one containing:

```markdown
## Code Review Rules

- Report only defects that change behaviour: incorrect logic, unhandled failure and error paths,
  security and data-integrity risks, concurrency and resource bugs, and broken external contracts.
- Do not report formatting, naming, import order, comment wording, or documentation phrasing.
- Do not propose refactors, abstractions, renames, or restructuring of code that works.
- Do not propose new features, new configuration, new tests, or hardening that the change did not ask for.
- Anchor every finding to a line the change touches. Do not report on unchanged surrounding code:
  a pre-existing problem the change did not introduce or expose is out of scope even when real.
- State the concrete input or state that produces the wrong result. Omit any finding you cannot ground that way.
```

The global `~/.codex/AGENTS.md` is honoured too — proven with a canary — and `--ignore-user-config` does
not suppress it, since that flag only skips `config.toml`. A repository-root `AGENTS.md` overrides the
global file where the two conflict, which is what makes the file above sufficient. This skill never
creates, edits, or reads around the global file.

Validate a `.coderabbit.yaml` after creating one, and again on any run that finds a pre-existing config,
so a malformed file is caught before it costs a review:

```bash
coderabbit config validate
```

Exit 0 means valid. Exit 1 covers both invalid and no-config-found, so check for the file's existence
separately rather than reading intent into the exit code.
