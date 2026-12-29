---
name: orchestrate
description: "Run the Claude-plan/review and Codex-execute loop from plan to PR and an optional risk-gated deploy. Use for autonomous or supervised multi-step delivery, resuming an orchestrate run, or reviewing its handoff."
allowed-tools: Read, Glob, Grep, Edit, Write, Bash
---

# Orchestrate — dual-brain shipping loop

Claude plans and reviews; Codex critiques, implements, and applies review edits. The shell driver automates steps 2–4 and stops at a durable review handoff. Claude owns steps 5–7.

## Modes and gates

- Hands-off (default): continue through local work and stop only at a real approval or the review handoff.
- `--supervised`: gate plan, execution, review edits, and deploy.
- `--dry-run`: print commands and make no changes.
- Installs, network/live-tenant calls, migrations, first push/PR, secrets, and deploy always require the applicable approval.

### Temporary model overrides

The dashboard's **model overrides** panel (or `orchestrate-status overrides set|get|clear`) stores temporary, machine-wide runtime state in `~/.orchestrate/overrides.json`; every override has a TTL (default four hours, maximum 72 hours) and applies only when a new critique or implementation step begins. Overrides replace the selected role's prior entry, take precedence over configured/environment effort while active, and are visibly recorded on the run. `critique` may use a provider-specific Claude model with tools disabled and no Codex fallback; `implement` remains Codex-only. The driver currently has no distinct `fix` model invocation, so fixes are intentionally not overrideable yet. Treat this localhost control as trusted-local-user state, never as repository configuration.

For an in-session gate, call `PushNotification` once with an actionable sentence, then use `AskUserQuestion` for Approve/Reject/Edit. Remote Control is the phone path. The driver instead uses `ORCH_NOTIFY_CMD` (an executable path) or repo-local `notify_cmd` (a string path or argv array) from `.ai/orchestrate.toml`; the message is appended as one argument. It never uses a shell. macOS Notification Center is only a desktop fallback.

## Preconditions

1. Confirm repo/branch/WIP with `git status`; never direct-push or force-push the default branch.
2. Confirm `codex --version` and `gh auth status`.
3. Locate and read repo memory when `.ai/memory-map.json` exists. Use memctl only for durable project facts, never loop checkpoints.
4. Read `.ai/orchestrate.toml` if present. Absence means deploy is human-gated.
5. The loop state is `~/.orchestrate/runs/<id>.json`; implementation artifacts are under `~/.orchestrate/artifacts/<id>/`.
6. **Dashboard emitter + server — bootstrap, don't skip silently.** On a machine that has
   `~/.claude/skills/orchestrate/dashboard/`, running without emitting is a bug (the user watches
   localhost:4600 and sees nothing). Two separate things:
   - **Emitter:** if `command -v orchestrate-status` fails, symlink it onto PATH
     (`ln -sf ~/.claude/skills/orchestrate/dashboard/orchestrate-status ~/.local/bin/`).
   - **Server:** if `curl -s -o /dev/null -w '%{http_code}' localhost:4600` isn't `200`, (re)start it
     in the background:
     `nohup ~/.claude/skills/orchestrate/dashboard/orchestrate-dashboard >/tmp/orch-dashboard.log 2>&1 &`.
   Both tools resolve symlinks to their real location, so PATH symlinks are safe for either.
   If the dashboard dir doesn't exist at all (e.g. skill-only plugin install), the loop works fine
   without it — telemetry no-ops. On the FIRST run only, offer the optional layers with one
   `AskUserQuestion` (live dashboard / + watchdog / no thanks) and point to the package's
   `install.sh` or README "What do you actually need?". Respect a no: never re-ask in later runs.

## PR delivery

Keep one active PR per dependency chain. Prepare dependent changes locally and wait until all
prerequisite PRs have passed required checks and reviews and merged before pushing or opening the
dependent PR. Independent PRs may proceed in parallel. Batch known fixes into one push per review
round. Before every push, refresh the PR target branch, reconcile upstream changes, and verify the
combined result locally. Confirm the prerequisite PR status before starting the push-capable
driver or invoking `--resume`.

## Steps 1–4 — plan and execute

1. Write or validate `PLAN-<topic>.md` — **always spec-driven**, per `references/spec-template.md` (context, files in scope, numbered fixes with file paths, runnable acceptance, out-of-scope, commit subject). Planner: Fable 5 (medium) when available; otherwise draft with gpt-5.6-sol at ultra (read-only) and validate in-session before proceeding. No implementation without a complete spec. For unfamiliar or multi-area scope, fan out read-only Explore subagents for repo reconnaissance before writing the spec — the spec quality ceiling is the recon quality.
2. Critique it with Codex in `read-only`; fold valid findings into execution.
3. Implement on `orch/<topic>` in `workspace-write`, run tests/lint/build, and capture the exact Codex session ID. In a linked worktree Codex does not stage or commit; the driver does so after implementation. In normal mode verification may therefore follow Codex's local commit, but it always precedes push.
4. Before push, the driver scans the implementation result for `⛔ APPROVAL-REQUEST: <action> — <why>`. This marker blocks push/PR; in a non-worktree run Codex may already have committed locally. After any approval, the driver independently runs configured `test_cmd`, `build_cmd`, and `eval_cmd` commands. One failure resumes the exact Codex session for a single repair, then the driver reruns the full verify gate. The gate offers `Approve and continue` or `Reject and stop`. Timeout preserves `awaiting_approval`; resume from the recorded cwd without rerunning Codex:

```bash
scripts/orchestrate.sh --resume --timeout 0 <topic> PLAN-<topic>.md
```

After verification, the driver checks that the verified branch contains the current target tip,
including on resume. Reconcile missing upstream changes locally and rerun verification before
publishing. If an approved run is blocked before a remote write, it pauses and retains its
approval. Resolve the blocker and use the same `--resume` command from the recorded worktree
to rerun verification. A new approval request during repair ends that continuation and requires
a new authorization. The driver uses the default branch as its PR target and stops if the target
cannot be refreshed or an existing open PR has a different base. Once the gates pass, the driver
pushes `orch/<topic>`, opens or locates the PR, writes `HANDOFF-CLAUDE-review-<topic>.md`, records
its absolute path plus PR and session metadata in run JSON, notifies once, and stops.

## Review entry — steps 5–7

Invoke `/orchestrate review <topic>` in the repo. From another cwd use `/orchestrate review <topic> --repo /absolute/repo/path`.

1. Resolve the repo root, then select the single run JSON whose topic matches and whose recorded repo/worktree belongs to that git common directory. If zero or multiple match, stop and request the exact run ID; topic alone must never guess across repos.
2. Require `status=handoff`, a PR number/URL, implementation session ID, review metadata, and a readable absolute baton path. Verify the baton topic/PR/branch agrees with run JSON and `gh pr view <url>`, and confirm the baton base against `baseRefName`; reject stale or mismatched metadata.
3. After the explicit user review command, run `orchestrate-status resume --id <id> --reason "explicit user review resume"`, then set step 5 active. The resume transition clears stale watchdog state while preserving PR/review metadata; a bare `step` is rejected while the run is still in `handoff`. The Live-status rule "emit at each real transition" applies to the review leg too: step 5 `done` after the verdict, step 6 `active`/`done` per fix round, step 7 `active` at the deploy decision — and the review-count metrics below are mandatory, not optional.
4. Review `gh pr diff <url>` for correctness, taste, security, tests, and contract. Categorize blocking/notable/nit. For large diffs (>~500 lines or ≥3 REQUIRED coverage lenses), fan the review into parallel subagent lenses (correctness / security / tests) and synthesize into the single verdict — never ship parallel verdicts. At the end of each review pass, record integer outcome counts with `orchestrate-status metric --id <id> --key review.blocking --value N` and `--key review.notable --value N`.
5. With no blocking findings, continue to step 7. Otherwise increment `review.iteration` in run JSON and resume the exact implementation session:

```bash
codex exec resume <session-id> -c model_reasoning_effort=medium \  # medium is intentional: fixes are smaller than the implement
  "Address these findings and run relevant checks; do not push. <findings>" \
  </dev/null > /tmp/orch-fix.md
```

6. Apply the round's known accepted findings together. Refresh the PR's actual target branch,
   reconcile upstream changes, and run the applicable local checks on the combined result. Commit
   linked-worktree edits outside the sandbox, push the round once to the same PR with applicable
   approval, and repeat review. Stop and escalate at `maxIterations` (default 3) or a stricter
   repo limit.
7. For deploy, apply `/risk-assess` plus `references/auto-deploy-safety.md`. Merge/deploy only when user-set `deploy_authorized=true`, risk is low, CI is green, the PR is mergeable, and a deploy mechanism is configured. Otherwise hand deploy to the user.
8. **Terminal emit — mandatory.** However steps 5–7 end, close the run on the dashboard:
   refresh the recorded PR first from the verified `gh pr view` result with
   `orchestrate-status pr --id <id> --number <n> --url <url> --state <state>`, where state is
   `OPEN|CLOSED|MERGED|UNKNOWN`; never infer merge from run completion. Then emit
   `orchestrate-status done --id <id>` after a merge/deploy or a clean hand-back to the user,
   `done --status failed` (or `fail`) on the iteration cap or an abandoned round. Leaving the run
   in `handoff`/`running` after the work is finished is the false-"stalled" bug.

## Live status

The driver emits automatically. For in-session runs (server + emitter bootstrap is precondition 6):

```bash
ID="$(basename "$PWD")-<topic>"   # FRESH id per topic/round — never reuse a prior round's id
LOG=~/.orchestrate/artifacts/$ID/run.log; mkdir -p "$(dirname "$LOG")"   # THIS run's own log
orchestrate-status start --id "$ID" --repo <repo> --topic <topic> --title "<title>" --branch orch/<topic> --log "$LOG"
orchestrate-status step --id "$ID" --n <1-7> --state active|done   # at each real transition
orchestrate-status pr --id "$ID" --number <n> --url <url>
orchestrate-status gate --id "$ID" --question "Deploy?" --option "Merge & deploy:primary" --option "Leave PR open"
choice=$(orchestrate-status wait --id "$ID" --timeout 0)
orchestrate-status done --id "$ID"   # ALWAYS terminal: done, or `step --state fail` + `fail`
```

Emit discipline is not optional telemetry hygiene — it is what the card renders:
- **Fresh id per round.** A new topic or a new round on the same topic gets a new `start` with a new
  id (suffix a round number if the topic repeats). Reusing an old id makes the card show the old
  branch and step forever.
- **Lifecycle emit, always.** Planning/execution stops at durable `handoff`; do not immediately emit
  `done` or create a second review run. The explicit review command resumes that same run, and its
  completed review leg ends with exactly one `done` (or `fail`). Aborted work must also close honestly.
- The dashboard infers "stalled" from time-since-last-emit; a completed round MUST emit done/fail,
  and a new round MUST start a new id, or the card will misreport.
- **Own log, always.** Pass `--log` on `start` (or `step`) pointing at THIS run's log file, and
  tee/redirect the run's codex output into it — the console viewer shows only the run's recorded
  log and has no fallback, so a run without one has no console view.
- **Heartbeat through long legs.** In-session runs get a lenient stall threshold (~15 min of
  silence), but when you background a leg expected to run longer (a big codex exec, a long test
  run), wrap it with a heartbeat so the card stays live:
  `( while kill -0 $LEG_PID 2>/dev/null; do orchestrate-status heartbeat --id "$ID"; sleep 60; done ) &`

Also call `PushNotification` and `AskUserQuestion` for in-session gates; the localhost dashboard is optional desktop status, not the phone transport.

## Guardrails and output

- Default to `workspace-write`; use bypass mode only in a disposable worktree.
- Resume the recorded session ID, never a most-recent-session shortcut.
- Never store secrets in plans, batons, run JSON, notifier configuration, or output.
- Report mode, step reached, branch/PR, critique changes, recorded blocking/notable review counts and iteration, risk/deploy state, and one concrete next action.

References: `references/auto-deploy-safety.md`, `references/loop-mechanics.md`, `references/desktop-mcp-bridge.md`, and `dashboard/README.md`.
