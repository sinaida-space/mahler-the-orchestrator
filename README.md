![Mahler: The Orchestrator](assets/mahler-header.png)

# Mahler: The Orchestrator

A universal multi-model orchestrator skill and plugin for Claude Code and Antigravity, plus any agent that reads `~/.agents/skills/`. It routes your creative and technical work to the model tier that fits each task.

---

## Why Mahler?

**Gustav Mahler** conducted orchestras by bringing out the best in each musician. He didn’t ask the violins to play tuba parts. This orchestrator does the same thing across your agent’s model ensemble.

The name is also a small tribute to my ballet life. I love the *Adagio* from Mahler’s 5th Symphony. That piece is about finding beauty in complexity, which feels right for this tool.

---

## The problem it solves

You’re on a limited token budget. You have a complex project: maybe a shader paired with a web app and an interactive TouchDesigner piece. If you throw everything at your strongest model, you burn tokens on tasks that don’t need that power.

**Mahler solves this by:**
- Asking the right questions *first* (fewer tokens spent on wrong directions)
- Choosing the simplest architecture that fits, so a one-call task never becomes a three-agent pipeline
- Breaking your project into subtasks, only as far as that architecture needs
- Routing each task to one of three universal tiers, mapped per runtime:
  - **Heavy** (`opus` on Claude, `pro` on Antigravity) for shaders and architecture
  - **Standard** (`sonnet` on Claude, `inherit` or `flash` on Antigravity) for web features and test suites
  - **Fast** (`haiku` on Claude, `flash_lite` on Antigravity) for boilerplate and config files
- Orchestrating with the strongest model your session offers for planning

Result: each task runs on the tier suited to it.

---

## How it works: five phases

### Phase 0: Interrogation
Before writing a single line of code, Mahler asks you pointed questions through an interactive choice dialogue:
- What exactly are we building?
- What's out of scope?
- What constraints matter? (platform, performance, aesthetic)
- How do we know it's done?
- Are there decision forks to resolve?

This phase keeps the work from starting in the wrong direction.

### Phase 1: Planning
The Planner synthesizes your answers and produces:
- A creative/technical vision
- **An architecture pattern for the task**: a single model call, a reflection loop, a fixed chain, a multi-agent split, or a knowledge-graph-backed setup. Mahler picks the cheapest one that fits and moves up only for a named reason. Most tasks are a single call or a short chain, and saying so stops an agent fleet spawning by reflex.
- A decomposition plan, only as deep as the pattern needs
- Model and effort routing for each task

The Planner runs on the strongest model your session can spawn, resolved at run time through `skills/mahler/references/runtime-adapters.md` (for example `opus` → `sonnet` high → Mahler itself on Claude Code, or `inherit` → `pro` → Mahler itself on Antigravity). Model aliases resolve to the newest release of each family, so new models are picked up without changing Mahler.

### Phase 2: PRD approval
Mahler turns the plan into a short spec with scope, architecture, task table, token estimate, and execution mode, and then stops. Nothing is built and no agent is spawned until you approve it.

### Phase 3: Execution
Tasks run through a GitHub-issue-first pipeline, each on the right capability tier:
- Heavy (`opus` / `pro`) → Shaders, complex algorithms, architecture decisions, hard debugging
- Standard (`sonnet` / `inherit` or `flash`) → Web features, tests, docs, API integration
- Fast (`haiku` / `flash_lite`) → File operations, formatting, boilerplate, config changes

Each agent gets a focused brief and has to earn its spawn overhead: work smaller than a spawn is done inline, adjacent tasks merge, and one verifier covers a group rather than one per task.

### Phase 4: Integration
A fresh-context reviewer runs the project's own checks (build, lint, tests) against the merged result, then reads the full diff for cross-task conflicts. Findings become fix commits. Then Mahler verifies everything against your Phase 0 success criteria. Mahler keeps a person in charge by design. You approve the plan before any agent starts, and the review checks the whole result against your own criteria.

---

## Choosing an architecture

Mahler treats “how many agents” as the wrong question. Before decomposing anything, it names the shape the task actually needs:

| Task shape | Pattern |
|---|---|
| One well-scoped output, checkable in one pass | single model call |
| Output needs revising against a rubric | reflection loop |
| A fixed sequence of narrow transforms | chain, with a gate between each step |
| Genuinely independent concerns | multi-agent, one per file-disjoint group |
| The same facts are read across sessions or by several tasks | knowledge graph |

It starts at the cheapest pattern and moves up only when a specific failure demands it.

**Knowledge graphs.** Mahler does not carry a graph itself, but when a job needs to remember entities and relationships across sessions, it can scaffold one as part of the plan: a typed JSON or SQLite store (not Neo4j, for the scale these projects hit), with provenance on every edge and additive writes. This lands as its own approved task in the plan, with the entities and edges it will hold spelled out.

---

## Installation

### Quick start (Claude Code + universal `~/.agents/skills/`)

1. **Clone the repository** into `~/.claude/skills/mahler`:
   ```bash
   git clone https://github.com/sinaida-space/mahler-the-orchestrator.git ~/.claude/skills/mahler
   ```

2. **Link into `~/.agents/skills/`** so Antigravity and other `~/.agents`-compatible agents share the exact same live skill:
   ```bash
   mkdir -p ~/.agents/skills
   ln -sfn ~/.claude/skills/mahler/skills/mahler ~/.agents/skills/mahler
   ```

3. **Start a new session** in Claude Code, Antigravity, or any `~/.agents`-compatible agent and invoke `/mahler` (or ask to orchestrate with Mahler).

### What you get

- **`/mahler` command and skill** → Launches the full 5-phase workflow across runtimes
- **Runtime adapter** (`skills/mahler/references/runtime-adapters.md`) → Maps tiers, dialogue tools, subagents, worktrees, and scratchpads to Claude Code, Antigravity, or generic hosts
- **Five agent briefs** (`agents/`) → Planner, Senior Developer (`heavy`), Developer (`standard`), Assistant (`fast`), and fresh-context Reviewer

---

## Example: building an interactive shader web app

You want to create an interactive web app that displays real-time shader animations. Here's how Mahler handles it:

### Phase 0: Interrogation
*Mahler asks:*
- Target: desktop, mobile, or both?
- Performance: 60fps? 30fps?
- Shader language: GLSL? Custom uniforms?
- What data does it visualize?
- Should it respond to user input (mouse, touch, audio)?

### Phase 1: Planning
*The Planner suggests:*
- Visual direction: “Generative light patterns responding to input”
- Architecture: multi-agent, since the shader math, the React wrapper, and the animation loop are genuinely independent work on different files
- Decomposition:
  - Task 1 (Sonnet): React component + WebGL canvas setup
  - Task 2 (Opus): Fragment shader with math-heavy uniforms
  - Task 3 (Sonnet): Animation loop + performance optimization
  - Task 4 (Haiku, inline): Config file + boilerplate, smaller than a spawn and folded into Task 1

### Phase 2: PRD approval
Mahler shows the scope, the architecture call, the task table with token estimates, and waits for your yes.

### Phase 3: Execution
Three agents work in parallel:
- Sonnet builds the React wrapper (and the config)
- Opus writes the shader
- Sonnet does the animation loop

### Phase 4: Integration
Run the build and tests against the merged result, review the full diff, test performance, iterate if needed.

**Result:** A polished interactive app, with each part built on the model suited to it.

---

## Model routing reference

| Tier | Claude Code | Antigravity | Typical work |
|---|---|---|---|
| **Fast** | `haiku` | `flash_lite` | File operations, formatting, boilerplate, config files, renaming, cleanup |
| **Standard** | `sonnet` | `inherit` / `flash` | Web development (React, JS, CSS, HTML), APIs, tests, docs, TouchDesigner Python, bulk readers |
| **Heavy** | `opus` | `pro` | GLSL shaders and math, complex algorithms, system architecture, hard debugging, optimization |

See `skills/mahler/references/runtime-adapters.md` for other runtimes and the availability fallback ladder.

---

## For your creative practice

If you work with interactive projections, TouchDesigner, shaders, and web, this tool is built for you. Mahler understands:
- Real-time performance constraints (60 fps is non-negotiable)
- The interplay between art and technology
- When to prioritize visual polish vs. technical elegance
- Your creative decisions matter as much as the code

---

## Limitations

- Works natively in Claude Code and Antigravity, plus any agent that discovers `~/.agents/skills/*/SKILL.md`.
- Multi-model switching needs a runtime with multiple tiers. On a single-model runtime, Mahler keeps the same 5-phase workflow in Solo mode.
- The Planner uses the session’s own model and effort, and falls back down the tier ladder only if a spawn is rejected.
- The prose check in review uses the [typography skill](https://github.com/sinaida-space/tardis_type) when it is installed, and is skipped without it.
- Mahler routes the work, and your creative decisions drive the direction.

---

## What’s Included

- **Installation guide** → `docs/INSTALLATION.md`
- **Model routing decision tree** → `docs/ROUTING.md`
- **Interrogation protocol** → `docs/INTERROGATION.md`
- **Runtime adapters** → `skills/mahler/references/runtime-adapters.md`
- **Example workflows** → `examples/`

---

## Questions?

If Mahler doesn’t work as expected or you have ideas for improvement, [open an issue](https://github.com/sinaida-space/mahler-the-orchestrator/issues).

---

## About

Designed by **Sinaida Krivchenko**, a new media artist working with interactive projections, TouchDesigner, GLSL shaders, and AI agents.

- [Website](https://sinaida.eu/)
- [Instagram](https://www.instagram.com/theswansarenotwhattheyseem/)
- A small tribute to Gustav Mahler and the ballet dancers who taught me to see rhythm in complexity

---

**Ready to orchestrate?** Start a session in Claude Code or Antigravity (or any `~/.agents`-compatible agent) and invoke `/mahler`.

## License

Apache 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).

© 2026 Sinaida Krivchenko · [sinaida.eu](https://sinaida.eu)

This repo is a production mirror.

I develop in a private repo and publish releases here. Issues and ideas are welcome: I read them and carry them over. Pull requests stay open as suggestions; I carry good changes over by hand and then close the PR.

<!-- Je suis le spectre d'une rose que tu portais hier au bal. Théophile Gautier, 1837 -->
