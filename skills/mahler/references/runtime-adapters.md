# Runtime Adapters

Mahler's 5-phase protocol (Interrogate → Plan → Project Brief Hard Stop → Issue-First Pipeline → Fresh-Context Review) is identical across every agent runtime. Only three things change between hosts: **concrete model names**, **tool names**, and **scratchpad paths**.

Before Phase 1, identify the active host runtime and bind Mahler's abstract tiers and primitives using the tables below.

## Capability Tier Mapping

Mahler plans with three universal capability tiers (`heavy`, `standard`, `fast`) plus the `planner` role. Map each tier to the host runtime's real model parameters:

| Mahler tier | Role | Claude Code | Antigravity | Other runtimes (Codex, Cursor, OpenCode, Gemini CLI) |
|---|---|---|---|---|
| `planner` | Vision, architecture pattern, decomposition, specs | Session model and effort (`opus` → `sonnet` high → self) | Session model (`inherit`, fallback `pro` → self) | Strongest reasoning model available |
| `heavy` | Shaders/GLSL, complex architecture, hard debugging, algorithms | `opus` | `pro` (or `inherit` when the session is already flagship) | Top reasoning tier |
| `standard` | Web/UI, APIs, tests, docs, TouchDesigner Python, bulk readers, Reviewer | `sonnet` | `inherit` or `flash` (use `inherit`/`pro` for Reviewer; `flash` for readers) | Mid-tier general model |
| `fast` | Mechanical edits, formatting, config, locate/grep, command verifiers | `haiku` | `flash_lite` (fallback `flash`) | Cheapest fast model |

### Effort Axis

Mahler routes **effort** (`low`, `medium`, `high`) independently of model tier:

- **Claude Code:** pass `effort` explicitly at dispatch (`low`, `medium`, `high`). Never default to `xhigh`/`ultrathink`.
- **Antigravity and hosts without a separate effort parameter:** do not invent unsupported flags. Carry the effort level in the dispatch brief and pair it with the matching tier (`low` → `flash_lite`/`flash` with strict execute-and-report rules; `medium` → `flash`/`inherit` following a complete spec; `high` → `pro`/`inherit` with explicit reasoning and verification rules).

### Availability Fallback Ladder (all runtimes)

Never assume a tier exists because a doc names it. Settle the ladder from the session's actual model and from any rejected spawn:

1. `planner` unavailable → drop to `heavy`, then `standard` at high effort, then perform Phase 1 inline.
2. `heavy` unavailable → `standard` at high effort (flag math/architecture tasks as elevated-risk).
3. `fast` unavailable → `standard` at low effort.
4. No subagent spawning available (or single-model runtime) → **Solo mode** (same 5 phases, same project brief stop, same tracking issue, single-pass execution + self-review).

A failed spawn updates the ladder for the entire session. Never retry an unavailable model per task.

## Tool & Primitive Mapping

| Mahler primitive | Claude Code | Antigravity | Generic / other runtimes |
|---|---|---|---|
| Interactive choice dialogue (Phase 0 & Phase 2) | `AskUserQuestion` | `ask_question` | Host interactive choice tool (fallback: numbered options in chat) |
| Spawn subagent | `Agent` (`model`, `effort`) | `invoke_subagent` (`TypeName: "self"`, `Role`, `Model`) | Native subagent tool (fallback: Solo mode) |
| Read-only bulk reader | `Agent` (`sonnet`, `low`) | `invoke_subagent` (`TypeName: "research"`, `Model: "flash"`) | Read-only subagent |
| Parallel file-disjoint groups | `Agent` with `isolation: "worktree"` | `invoke_subagent` with `Workspace: "share"` or `"branch"` (or `run_workflow` for large parallel fan-outs) | Separate git worktrees or branches |
| Message an active subagent | `SendMessage` | `send_message` | Host agent messaging channel |
| Role briefs (`agents/*.md`) | Auto-loaded from `.claude-plugin` | Read `../../agents/<role>.md` and pass into `invoke_subagent` or `define_subagent` | Read `agents/<role>.md` into subagent prompt |
| Scratchpad reports | `<session-scratchpad>/reports/<name>.md` | `<Artifact Directory Path>/scratch/reports/<name>.md` | Non-repo scratch directory (e.g. `/tmp/mahler-reports/<session>/`) |
| Prose check (Reviewer Step 0) | `~/.agents/skills/typography/scripts/typocheck.py` (fallback `~/.claude/skills/typography/scripts/typocheck.py`) | Same | Same if installed; skip silently otherwise |

## Path Resolution

All references inside Mahler use paths relative to the repository root (`skills/mahler/references/...`, `commands/mahler.md`, `agents/...`), never host-only variables such as `${CLAUDE_PLUGIN_ROOT}`:

- When loaded from `~/.claude/skills/mahler/` (Claude Code plugin): repo root is `~/.claude/skills/mahler/`.
- When loaded from `~/.agents/skills/mahler/SKILL.md` (universal symlink to `skills/mahler/`): `./references/...` is directly inside the skill folder, and `../../commands/mahler.md` and `../../agents/*.md` resolve cleanly through the symlink to the repo root.
