# fable-pipeline

A token-efficient, multi-agent build pipeline for **Claude Code**. You run one command,
answer a short interview, approve a plan, and a team of subagents builds the feature to
100% done: explored, planned, implemented in parallel git worktrees, merged, verified,
critically reviewed, and shipped as a PR.

It is built so the main agent barely reads any code. Cheap models do the heavy reading,
a strong model plans, medium models build in parallel, and the most expensive model is
used exactly once for the final review. That keeps token use low and quality high.

```
  YOU ──/pipeline "task"──▶ Orchestrator (Fable 5)
        Phase 0  Interview      critical Q&A, no assumptions
        Phase 1  Branch         isolated feature branch
        Phase 2  Explore   ──▶  2-3x explore     (Sonnet 5, read-only, parallel)
        Phase 3  Plan      ──▶  1x planner       (Fable 5, writes docs/plan-*.md)
        Phase 4  Approve        you sign off on the plan
        Phase 5  Implement ──▶  N x implementer   (Fable 5, own worktree each, 21st.dev)
        Phase 6  Merge          orchestrator merges worktrees + wires up
        Phase 7  Verify loop    tsc + lint + build, fix-loop up to 3x
        Phase 8  Review    ──▶  1x reviewer       (Opus 4.8, diff vs acceptance criteria)
        Phase 9  Ship           push branch + open PR
```

## What's in the box

| Component | File | Role | Model |
|-----------|------|------|-------|
| Command | `commands/pipeline.md` | Orchestrator, runs all 9 phases | Fable 5 |
| Agent | `agents/explore.md` | Read-only codebase scout, parallel | Sonnet 5 |
| Agent | `agents/planner.md` | Splits work into independent workstreams | Fable 5 |
| Agent | `agents/implementer.md` | Builds one workstream in its own worktree | Fable 5 |
| Agent | `agents/reviewer.md` | Critical final gate before PR | Opus 4.8 |

## Requirements

- **Claude Code** (the CLI). The pipeline is a Claude Code plugin.
- **git** with worktree support (git 2.5+, standard everywhere).
- A project that has `npm run lint` and `npm run build` scripts, or edit the verify phase
  in `commands/pipeline.md` to match your stack (the pipeline is JS/Next-flavored by
  default but the phases are generic).

### Optional but recommended dependencies

- **21st.dev MCP** (a.k.a. "magic" MCP) for pulling UI components instead of hand-writing
  them. The `implementer` agent lists `mcp__21st__*` in its `tools:` line. Run `/mcp` in
  Claude Code to see your server's real name and edit that line to match. Without it the
  implementer simply hand-writes UI; everything else still works.
- **`ui-ux-Max-pro` skill** as the standard workflow for all UI/UX work. The implementer
  invokes it before building components. If you don't have it, remove the `Skill` reference
  or swap in your own UI skill.

### Models

The agents pin models via frontmatter: `claude-sonnet-5`, `claude-fable-5`,
`claude-opus-4-8`. These are the author's environment model IDs. If your account exposes
different names, edit the `model:` field in each `agents/*.md` and the `commands/pipeline.md`
frontmatter. The pipeline logic is model-agnostic; only the cost/quality tradeoff changes.

## Install (recommended: as a plugin)

```
# 1. Add this repo as a marketplace
/plugin marketplace add manu-rchl/fable-pipeline

# 2. Install the plugin
/plugin install fable-pipeline@fable-pipeline

# 3. Restart Claude Code if prompted, then check it's there
/help          # you should see the /pipeline command
```

To update later, push changes to the repo, then:

```
/plugin marketplace update fable-pipeline
```

## Install (manual, no plugin system)

Copy the two folders into your project's `.claude/`:

```
mkdir -p .claude/agents .claude/commands
curl -sSL https://raw.githubusercontent.com/manu-rchl/fable-pipeline/main/commands/pipeline.md   -o .claude/commands/pipeline.md
# then copy each agents/*.md into .claude/agents/
```

Or just clone and copy:

```
git clone https://github.com/manu-rchl/fable-pipeline
cp -r fable-pipeline/agents/*   your-project/.claude/agents/
cp    fable-pipeline/commands/* your-project/.claude/commands/
```

## Usage

From your project root in Claude Code:

```
/pipeline redesign the landing page, clean & minimal, follow docs/brief.md, complete rebuild on branch redesign/minimal
```

Then answer the intake interview, approve the plan when shown, and let it run. It stops
and asks whenever a wrong guess would be costly, and it will not proceed on a red build.

A **design brief** is optional but recommended for UI work. See
`docs/examples/brief-landing-minimal.md` for a full worked example and
`docs/brief-template.md` for a blank starting point. Drop your brief in `docs/`, point
`/pipeline` at it, done.

## Why it saves tokens

- The orchestrator dispatches and collects short reports; it does not hold file context.
  Subagent context is discarded when each finishes, so the main window stays small.
- Right model per job: Sonnet greps, Fable plans and builds, Opus reviews once.
- Explore agents return briefs under ~400 words, never file dumps.
- Implementers reuse `ui-ux-Max-pro` + 21st.dev components instead of writing UI from zero.
- Worktrees keep workstreams independent, so merges are trivial and nothing is re-read to
  untangle conflicts.

## Customization knobs

- Simpler task: tell the orchestrator "skip explore, 2 workstreams max".
- Higher stakes: raise the review loop in `commands/pipeline.md` Phase 8 from 2 to 3.
- Different base branch: change the default `main` in Phase 1.
- Non-JS stack: edit the verify commands in Phase 7.

## Roadmap

- [ ] Optional Linear/Airtable ticketing step before planning
- [ ] Stack presets (Next, Vite, Python) for the verify phase
- [ ] A `/pipeline-lite` variant that skips explore for small changes

## License

MIT. See [LICENSE](./LICENSE).
