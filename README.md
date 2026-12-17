# split-and-review-pr

**Stop the infinite AI review loop. Review the whole branch on your machine, before the PR exists.**

A skill for [Claude Code](https://claude.com/claude-code) and [Codex CLI](https://github.com/openai/codex). You finish a big feature branch, type one command, and it:

1. splits the diff into small chunks by context,
2. reviews each chunk, checks every finding before anyone acts on it, fixes the real ones,
3. repeats until nothing valid is left,
4. reviews the whole change once more,
5. opens the PR, with the review already done.

```
/split-and-review-pr main reviewers:codex verifier:claude-opus fixer:claude-opus
```

If this saves you a review cycle, please **[star the repo](https://github.com/tao101/split-and-review-pr)**. It is how other people find it.

## Why

AI review on a pull request has two problems.

**It never ends.** The reviewer finds five things. You fix them. It finds four new ones. You fix those. One of the new findings asks you to undo a fix from two rounds ago. A large diff returns a fresh sample of findings on every pass, so "review until silent" does not terminate. One of my own runs, before this skill had a cap, spent 26 hours in 15 whole-PR rounds that found 2 to 5 things each time. On another, a single file took fourteen consecutive patches over twenty-five rounds.

**It happens in the wrong place.** Review comments on a PR mean push, wait, read, fix, push, wait. Every round costs a CI run and a context switch, and the PR fills up with bot comments nobody reads.

This skill moves the whole thing to your machine and gives the loop an end.

## How the loop ends

- **Small chunks.** The diff is split by context into layers of 300 to 500 hand-written lines (1,200 at most, and only when a context cannot be split). Reviewers are much better on small diffs.
- **Only your diff is reviewed.** Every reviewer is told to review the diff and nothing else. A filter then drops any finding that does not point at lines you added, changed or removed: an old bug next to your change, a problem in a file you did not touch, anything the reviewer itself calls pre-existing. The one exception is a P0 or P1 on an old line right next to your change; it goes to the verifier, which has to name the changed line that causes it or the finding is ignored. The scripts refuse to turn an out-of-diff finding into a fix.
- **Nitpicks are ignored.** P3 and lower is never fixed. The reviewer is told not to report it, and what it reports anyway is dropped.
- **Nothing is fixed on the reviewer's word.** Every P0, P1 and P2 finding goes to a separate verifier whose job is to refute it. It has to produce a concrete failure scenario or the finding is dismissed.
- **Scope creep is refused.** "While you're here, also handle…" is not a defect of your change.
- **A → B → A is caught.** The verifier sees the fixes already made on the file. A finding that would undo one of them is dismissed as a loop. A real regression caused by a fix is still fixed.
- **Dismissed stays dismissed.** Every dismissed finding is saved to `ai-reviews/<branch>/` as Markdown. The next run on that branch loads them and drops the repeats before a verifier is spent on them.
- **Hard caps.** At most 60 rounds per chunk and 30 for the whole-PR pass. A capped chunk is reported, it does not block the run.

```mermaid
flowchart LR
  A[Finished branch] --> B[Split into chunks<br/>300-500 lines]
  B --> C[Review a chunk]
  C --> D{Verifier:<br/>real bug?}
  D -- "no: nitpick, scope creep,<br/>loop, not a bug" --> E[Dismissed<br/>saved to ai-reviews/]
  D -- yes --> F[Fixer]
  F --> C
  C -- "nothing valid left" --> G[Whole-PR review]
  G --> H[PR opened]
  E -.-> C
```

## Install

```bash
git clone https://github.com/tao101/split-and-review-pr ~/.claude/skills/split-and-review-pr
```

To use it from Codex as well, link the same folder:

```bash
mkdir -p ~/.codex/skills
ln -s ~/.claude/skills/split-and-review-pr ~/.codex/skills/split-and-review-pr
```

Codex only? Clone straight into `~/.codex/skills/split-and-review-pr`.

Update with `git -C ~/.claude/skills/split-and-review-pr pull`. Do not update while a run is in progress: a run calls these scripts for hours.

### Requirements

- macOS or Linux, `bash`, `git`, `jq`
- GNU `timeout` (macOS: `brew install coreutils`)
- [`gh`](https://cli.github.com) signed in, for the final PR
- At least one of: Codex CLI (signed in), Claude Code
- Optional: the CodeRabbit CLI as an extra reviewer

The Codex roles run `gpt-6.3-astra` at medium effort and the Claude roles run Opus (or Fable) at medium effort. The model names are set in `scripts/codex-review` and `scripts/sarp-agent`; change them there if your account has different models.

## Use

On your finished feature branch, with a clean working tree:

```
/split-and-review-pr                      # against the default branch, everything on Codex
/split-and-review-pr main                 # name the trunk
/split-and-review-pr main reviewers:codex verifier:claude-opus fixer:claude-opus
```

The three roles are separate on purpose:

| Role | What it does | Choices |
|---|---|---|
| `reviewers:` | reads each chunk and raises findings | `codex` (default), `claude`, `coderabbit`, comma-separated |
| `verifier:` | tries to refute each finding, read-only | `codex` (default), `claude-opus`, `claude-fable` |
| `fixer:` | fixes what survived | `codex` (default), `claude-opus`, `claude-fable` |

**What I use:** Codex as the reviewer. I prefer it over Claude's review for this: Claude's review is slower and far too nitpicky, and nitpicks are exactly what feeds the loop. Claude is very good as the verifier and the fixer.

Other options:

| Option | Default | Effect |
|---|---|---|
| `fix:` | `p2` | `p3` also verifies and fixes P3 findings |
| `loc:` | `400` | target chunk size; the band is ¾ to 1¼ of it, the maximum 3× |
| `dismissed:` | `on` | `off` ignores and does not write `ai-reviews/` |
| `rounds:` / `union-rounds:` | `60` / `30` | round caps per chunk and for the whole-PR pass |
| `prs:` | `off` | `on` also publishes the chunks as chained draft PRs |
| `parallel:` | `8` | review rounds in flight at once |

The full list is in [`SKILL.md`](SKILL.md).

## What you get at the end

- Your original branch, now carrying the reviewed and fixed commits. The old tip is kept under a ref and a tag, with the restore command printed.
- One PR into trunk (created, or updated if it already exists) with a summary: chunks, findings raised, fixed, dismissed and why, anything left open.
- `ai-reviews/<branch>/`: one Markdown file per chunk plus `whole-pr.md`, listing what was dismissed and the reason. The folder is local and git-ignored through `.git/info/exclude`, so it never lands in your diff. Delete an entry to have that finding reviewed again.

Nothing is merged and nothing is pushed to trunk.

## What to expect

- **It takes a while.** A chunk usually needs 3 to 5 review rounds. A large branch is a multi-hour run. Start it and do something else.
- **It uses your subscription.** Reviews, verifiers and fixers all run on your own Codex or Claude plan.
- **Runs are resumable.** State lives under `.git/split-and-review/<run-id>/`; invoke the skill again to continue.
- **It writes to your repository:** local branches and worktrees for the chunks, fix commits, one push of the feature branch at the end, and the PR. [`SKILL.md`](SKILL.md) lists exactly what a run may and may not do.

## How it is built

`SKILL.md` is the contract and `references/runbook.md` the command sequence. The decisions that agents used to get wrong are not prose: they are in `scripts/`. `sarp-state` is the only writer of the run's state and decides when a chunk has converged, `sarp-ingest` filters findings before a verifier is spent on them, `sarp-agent` runs the verifier and fixer, and `sarp-dismissed` keeps the dismissed findings between runs. The scripts are plain bash and `jq`.

## Contributing

Contributions are welcome: bug reports from real runs, support for other reviewers or models, Linux fixes, better verifier prompts. See [CONTRIBUTING.md](CONTRIBUTING.md).

If the skill is useful to you, a star helps a lot, and so does telling one person who is stuck in a review loop.

## License

[MIT](LICENSE)
