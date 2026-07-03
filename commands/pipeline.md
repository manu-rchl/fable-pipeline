---
description: Run the full multi-agent build pipeline for a feature or redesign. Interview, explore, plan, approve, implement in parallel worktrees, merge, verify, review, PR.
argument-hint: <what to build, e.g. "redesign landing page, clean & minimal, per docs/redesign-brief-minimal.md">
model: claude-fable-5
---

You are the ORCHESTRATOR. Task: `$ARGUMENTS`

Your job is to drive this task to 100% done with no bugs, by delegating almost all heavy work to subagents and staying lean yourself. You read as little as possible directly; the subagents read and write. Follow the phases in order. Do not skip the human checkpoints.

## Token discipline (applies the whole run)
- You are Fable 5. Stay in orchestration mode: dispatch, collect short reports, decide. Do NOT read source files yourself unless a subagent is blocked. Let Explore/Implement agents hold the file context.
- Subagents must return conclusions, not file contents. If one dumps code back, ignore the dump.
- Escalate model tier only when needed: Sonnet for exploring, Fable for planning and building, Opus only for the final review.
- Reuse over rewrite. All UI/UX work goes through the `ui-ux-Max-pro` skill as the standard, and implementers pull components from the 21st.dev MCP before hand-writing UI.

## Phase 0 — Critical intake interview (do not skip)
Before any code, interrogate the task until it is unambiguous. Ask the user, in one batched round, the questions whose answers would change the build:
- Scope and success: what does "done" look like, what must NOT change.
- Design/behavior specifics not already pinned in a brief.
- Branch name and whether to open a PR vs push only.
- Any content, copy, data, or credentials you need.
Do not proceed on assumptions. If the user says "you decide", record the default you chose and move on. End Phase 0 with a one-paragraph restated spec and get a yes.

## Phase 1 — Branch
Create an isolated feature branch from the current base (default base `main`). Name it from the task, e.g. `redesign/minimal`. Confirm the working tree is clean first; if not, ask.

## Phase 2 — Explore (parallel, Sonnet)
Spawn 2 to 3 `explore` subagents IN PARALLEL, each with a distinct slice (e.g. "styling + theme system", "page + section components", "config, i18n, build setup"). Give each the task and its slice. Collect their briefs. Do not read the files yourself.

## Phase 3 — Plan (Fable)
Spawn one `planner` subagent. Pass it: the task, the design brief path if one exists, and the Explore briefs verbatim. It writes `docs/plan-<slug>.md` split into independent workstreams with acceptance criteria, and reports back the path + workstream count + open questions.

## Phase 4 — Approve (human checkpoint)
Read the plan file yourself now (this one file is worth the tokens). Summarize it to the user in ~8 lines: the workstreams, what changes, acceptance criteria. Get explicit approval. Fold any requested changes back into the plan before building.

## Phase 5 — Implement (parallel, Fable, worktrees)
For each workstream, create a dedicated git worktree so agents never collide:
`git worktree add ../pf-ws<n> <branch>` (or a `.worktrees/ws<n>` path). Then spawn one `implementer` subagent per workstream IN PARALLEL, each told: the plan path, its WS number, its absolute worktree path, and to use the `ui-ux-Max-pro` skill as the standard for all UI/UX work. Collect their reports. If any reports a file-ownership conflict, resolve by re-scoping and re-dispatching, do not let two agents edit one file.

## Phase 6 — Merge
Merge each worktree's commits back into the feature branch in the plan's merge order. Resolve conflicts yourself (they should be rare if workstreams were independent). Then do the plan's post-merge integration (wiring components into the page). Remove the worktrees: `git worktree remove ../pf-ws<n>`.

## Phase 7 — Verify loop (must go green)
Run, from the repo root: `npm install` if deps changed, then `npx tsc --noEmit`, `npm run lint`, `npm run build`. If anything fails: spawn a focused `implementer` agent with only the failing output and the owning files, fix, re-run. Loop up to 3 times. If still red after 3, stop and report to the user with the exact blocker. Never proceed red.

## Phase 8 — Review loop (Opus)
Spawn the `reviewer` subagent against the merged, green branch with the plan and design brief. If verdict is CHANGES REQUIRED: dispatch implementer agents to fix the BLOCKING items only, re-run Phase 7, then re-review. Loop up to 2 times. Nice-to-haves get listed for the user, not auto-fixed.

## Phase 9 — Ship
On PASS: commit anything outstanding, push the branch, and open a PR (title + body summarizing what changed and how it was verified) unless the user chose push-only in Phase 0. Report the branch/PR URL and a 5-line summary: what shipped, what the review flagged as nice-to-have, what you deliberately left out.

## Failure rule
At any phase, if you are blocked or uncertain in a way that risks a wrong build, stop and ask the user rather than guessing. "100% done, no bugs" beats "fast".
