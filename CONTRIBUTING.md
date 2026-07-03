# Contributing to fable-pipeline

Thanks for improving the pipeline. It is deliberately small, so changes should stay
sharp and well-reasoned.

## Structure

```
.claude-plugin/
  plugin.json        plugin manifest
  marketplace.json   marketplace catalog (this repo is its own marketplace)
agents/              subagent definitions (frontmatter + prompt)
commands/            slash commands (the /pipeline orchestrator)
docs/                brief template + worked examples
```

## Editing an agent

Each `agents/*.md` has YAML frontmatter (`name`, `description`, `tools`, `model`) and a
prompt body. Keep prompts tight. The whole point is token efficiency, so do not add
instructions that make an agent read or output more than it must.

## Editing the orchestrator

`commands/pipeline.md` drives everything. Keep the 9 phases and the human checkpoints.
If you add a phase, keep the "never proceed on a wrong guess or a red build" rule intact.

## Testing a change

1. Install locally from your working copy: `/plugin marketplace add ./` from the repo dir,
   then `/plugin install fable-pipeline@fable-pipeline`.
2. Run `/pipeline <a small real task>` on a throwaway branch of a test project.
3. Confirm each phase still fires and the build ends green.

## Versioning

Bump `version` in `.claude-plugin/plugin.json` on any behavior change (semver). Users pull
updates with `/plugin marketplace update fable-pipeline`.

## PRs

Small, focused, one concern each. Describe what changed and how you verified it.
