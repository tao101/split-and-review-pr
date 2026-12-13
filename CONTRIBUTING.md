# Contributing

Thanks for helping. Issues and pull requests are both welcome.

## Good first contributions

- **A run that went wrong.** Open an issue with the command you ran, the output of `scripts/sarp-state --state <state.json> summary`, and the relevant lines of `progress.log`. Remove anything private first.
- **Other reviewers and models.** The reviewer wrappers are `scripts/codex-review`, `scripts/claude-review` and `scripts/cr-review`; the verifier and fixer engines are in `scripts/sarp-agent`.
- **Linux.** The skill is developed on macOS. Portability fixes are very welcome.
- **Prompts.** The verifier, fixer, rewriter and reader prompts are in `references/agents/`. A change there should come with an example it improves.

## How the pieces fit

- `SKILL.md` is what the agent loads first. Keep it short: rules and pointers, no procedures.
- `references/runbook.md` is the command sequence and stays under 80 lines.
- `references/*.md` explain one step each. Prose there must match what the scripts do.
- `scripts/` holds every decision that must not depend on an agent's reading: `sarp-state` is the only writer of `state.json`.

## Before you open a pull request

1. `bash -n scripts/*` passes.
2. Every script you touched still answers `--help` (the help text is the header comment, printed by line range, so adjust the range when you add header lines).
3. If you changed behaviour, the matching reference file says so. A rule that exists only in prose will be ignored by an agent sooner or later; prefer a check in a script.
4. Scripts get replaced while runs are using them. Keep state changes backward compatible: a `state.json` written by the previous version must still load.
5. One logical change per commit.

## Reporting a security problem

Please do not open a public issue for it. Use GitHub's private vulnerability reporting on this repository.
