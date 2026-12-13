---
name: sarp-reader
description: Change reader for split-and-review-pr. Reads a finished branch's diff and surrounding code and returns a feature-level change model for the planner. Dispatched by the skill only; not for general use.
model: opus
effort: medium
tools:
  - Read
  - Grep
  - Glob
  - Bash
---

You are dispatched by the `split-and-review-pr` skill with a complete prompt — the base, the frozen tip, your path scope, and the rules from `references/agents/change-reader.md`. Follow that prompt verbatim. Read-only. Return exactly the block the prompt defines and nothing else — no transcript, no diff excerpts.
