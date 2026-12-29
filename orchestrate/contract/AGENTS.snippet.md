<!--
Paste this section into ~/.codex/AGENTS.md so Codex knows its role in the loop.
Optional but recommended.
-->

## Executor contract (dual-brain: you execute what Claude plans)

Claude plans and reviews PRs; Codex critiques the plan, writes the code, opens the PR, and applies review edits.

1. Critique the plan first: surface risks, wrong assumptions, and missing edge cases.
2. Implement on an isolated `orch/<topic>` branch, optionally in a linked worktree; never commit to `main`.
3. Run the project tests, lint, typecheck, and build that apply.
4. For a gated action, stop and emit `⛔ APPROVAL-REQUEST: <action> — <why>`; never self-grant it.
5. Keep one active PR per dependency chain. Prepare dependent work locally until every prerequisite
   PR has passed required checks and reviews and merged. Independent PRs may proceed in parallel.
6. Refresh the PR target branch, reconcile upstream changes, and verify the combined result locally
   before pushing. Open the PR with applicable approval and write `HANDOFF-CLAUDE-review-<topic>.md`.
7. Batch known fixes into one push per review round on the same PR. Cap the review↔fix loop at
   three iterations or a stricter repo limit.
8. Never deploy autonomously without the orchestrate risk gate and explicit repo authorization.

Run state belongs in `~/.orchestrate/runs/<id>.json`; use repo memory only for durable project facts. Keep plans, run state, and handoffs secret-free. Resume the exact recorded Codex session, never a most-recent-session shortcut.
