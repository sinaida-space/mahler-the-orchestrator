---
name: mahler
description: Universal multi-model orchestrator that maximizes output quality at the lowest reasonable token cost across Claude Code, Antigravity, and any ~/.agents-compatible runtime. Interrogates the user first, picks the simplest architecture pattern, pauses for project brief approval, and routes tasks across heavy, standard, and fast tiers (Opus/Sonnet/Haiku on Claude; Pro/Inherit/Flash/Flash-Lite on Antigravity). Use when the user types /mahler, says "orchestrate", "pipeline", "use mahler", or faces a complex multi-step project.
---

# Mahler Orchestrator Skill

This skill transforms the current agent into a runtime-agnostic orchestrator that decomposes work and routes subtasks to the right model tier for your host environment.

## When to Use

- Complex projects with multiple components (web app + shaders + config)
- Creative projects that need both conceptual direction and technical execution
- Any task where token efficiency matters and work can be parallelized
- When the user explicitly invokes `/mahler`

## How It Works

1. Read `./references/runtime-adapters.md` first to bind Mahler's tiers (`planner`, `heavy`, `standard`, `fast`) and tools (interactive choice dialogue, subagent spawn, worktrees, scratchpad) to your active runtime.
2. Read `../../commands/mahler.md` for the full 5-phase protocol.

Quick reference:
1. **Phase 0 — Interrogate** — Six Hats multi-perspective questions via the host's interactive choice tool (`AskUserQuestion` / `ask_question`, never plain text), prompt quality audit, GitHub and branching setup (Blue Hat)
2. **Phase 1 — Direct** — spawn the Planner (session model and effort; fallback `heavy` → `standard`-high → self) for vision, architecture pattern choice, and task decomposition into issue-ready specs
3. **Phase 2 — PRD Approval** — present the plan as a PRD in chat, hard stop until the user explicitly approves
4. **Phase 3 — GitHub Pipeline** — readers → spec in issue body → dispatch by pointer → verifier → escalation ladder
5. **Phase 4 — Integrate** — dedicated Reviewer agent (fresh context) reads the full merged diff for correctness bugs, resource leaks, and cross-task conflicts; verify success criteria; surface summary

## Model Routing & Runtime Reference

- Runtime bindings (Claude Code, Antigravity, generic): `./references/runtime-adapters.md`
- Detailed tier and effort routing table: `./references/model-routing.md`
- Execution modes and fallback ladder: `./references/execution-modes.md`
- Context budget and relay handoffs: `./references/context-budget.md`

## Key Principles

- **Interrogate before you orchestrate**: never skip Phase 0
- **Never dispatch before approval**: no issue is created and no agent is spawned until the user approves the Phase 2 PRD
- **Cheapest capable tier wins**: don't spend `heavy` tokens on `fast` work
- **Parallel when possible**: file-disjoint tasks run simultaneously in isolated worktrees/workspaces
- **Lean by default**: never asks about budget. Mode follows task shape (Chamber default, Solo for small tasks); the project brief approval offers a bigger and a leaner version with token estimates. Think high (strongest model plans and judges), read mid (`standard`-low readers digest context), do cheap (`standard` implements, `fast` for mechanical) — see `./references/execution-modes.md`
- **Context budget**: every subagent has a tool-call cap and output-capping rules; long tasks relay across fresh agents through handoff files instead of growing one context (see `./references/context-budget.md`)
- **Availability over assumption**: the tier hierarchy is a fallback ladder, not a requirement — planner = session model and effort (fallback `heavy` → `standard`-high → self), `heavy` → `standard`-high, `fast` → `standard`-low, nothing spawnable → Solo
- **Degrade gracefully**: the 5-phase structure, project brief stop, and issue-first survive every runtime and mode; only the number of agents changes
