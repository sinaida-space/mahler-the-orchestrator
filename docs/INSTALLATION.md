# Installation Guide

## Prerequisites

- Any supported coding agent: Claude Code, Antigravity, or any agent that discovers `~/.agents/skills/*/SKILL.md`
- Git and GitHub CLI (`gh`) for the issue-first pipeline

## Option 1: universal setup (recommended)

Keep one clone in `~/.claude/skills/mahler` and symlink the skill folder into `~/.agents/skills/mahler`. Claude Code loads the full plugin; Antigravity and every `~/.agents`-compatible agent load the exact same live skill with zero drift.

```bash
# Clone into ~/.claude/skills/mahler
mkdir -p ~/.claude/skills ~/.agents/skills
git clone https://github.com/sinaida-space/mahler-the-orchestrator.git ~/.claude/skills/mahler

# Link for Antigravity and any ~/.agents-compatible agent
ln -sfn ~/.claude/skills/mahler/skills/mahler ~/.agents/skills/mahler
```

## Option 2: universal skills only (without Claude Code)

If you do not use Claude Code, clone anywhere (for example `~/mahler-the-orchestrator`) and symlink `skills/mahler` into `~/.agents/skills/mahler`:

```bash
git clone https://github.com/sinaida-space/mahler-the-orchestrator.git ~/mahler-the-orchestrator
mkdir -p ~/.agents/skills
ln -sfn ~/mahler-the-orchestrator/skills/mahler ~/.agents/skills/mahler
```

Keep the full repository intact so relative paths to `commands/mahler.md` and `agents/*.md` resolve cleanly through the symlink.

## Verify Installation

### Claude Code

Start a new Claude Code session and run:

```bash
claude plugin list
```

You should see `mahler@skills-dir` listed as loaded, and `/mahler` available as a command.

### Antigravity and other `~/.agents` runtimes

Start a new session and check that `mahler` appears in your available skills list. Ask the agent to “orchestrate with Mahler” or “use `/mahler`”.

## Troubleshooting

### Skill or plugin not found

- Make sure the symlink points to `.../skills/mahler` (the folder containing `SKILL.md`), so `~/.agents/skills/mahler/SKILL.md` exists.
- For Claude Code, verify the repository root sits at `~/.claude/skills/mahler` with `.claude-plugin/plugin.json`.
- Start a new session so the runtime rescans skills and plugins.

### Model not available

- Mahler never assumes a fixed model list.
- The Planner starts on the session’s own model and effort, and falls back down the tier ladder (`heavy` → `standard` at high effort → Solo mode) only if a spawn is rejected. See `skills/mahler/references/runtime-adapters.md`.

---

## What Gets Installed

| Component | Purpose |
|---|---|
| `skills/mahler/SKILL.md` | Universal skill entry point (`~/.agents/skills/mahler`) |
| `commands/mahler.md` | Full 5-phase orchestrator protocol (`/mahler` in Claude Code) |
| `skills/mahler/references/runtime-adapters.md` | Model tier, tool, worktree, and scratchpad mappings per host |
| `agents/*.md` | Planner, Senior Developer, Developer, Assistant, and Reviewer briefs |
| `skills/mahler/references/*.md` | Interrogation, architecture patterns, routing, modes, context budget, pipeline |

## Next Steps

1. Read the [README](../README.md) for an overview
2. Check [ROUTING.md](ROUTING.md) for the universal tier decision tree
3. Review [INTERROGATION.md](INTERROGATION.md) for Phase 0 best practices
