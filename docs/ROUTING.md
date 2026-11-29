# Model routing decision tree

When Mahler decomposes your project into subtasks, each task gets two independent assignments: a **capability tier** (`fast`, `standard`, or `heavy`) and an **effort level** (`low`, `medium`, or `high`). Each runtime maps the three tiers to its real models using `skills/mahler/references/runtime-adapters.md`.

## Runtime Tier Mapping

| Tier | Claude Code | Antigravity | Other runtimes |
|---|---|---|---|
| **Fast** | `haiku` | `flash_lite` | Cheapest fast model |
| **Standard** | `sonnet` | `inherit` / `flash` | Mid-tier general model |
| **Heavy** | `opus` | `pro` | Strongest reasoning model |

## Quick Decision Tree

```
Is this mechanical? (formatting, config, boilerplate, file ops)
  → YES → fast (cheapest)
  → NO ↓

Is this standard implementation? (web features, tests, docs, API)
  → YES → standard
  → NO ↓

Is this complex? (shaders, architecture, algorithms, hard debugging)
  → YES → heavy (strongest)
  → NO → standard (default)
```

## Fast tier: lightweight assistant

**Use for:**
- File operations (create, rename, copy)
- Formatting (indentation, linting)
- Boilerplate generation
- Config files (`package.json`, `tsconfig.json`)
- Simple refactors and cleanup
- Copying established patterns

**Why:**
- Lowest token cost
- Fast execution on predictable, mechanical steps
- Zero design ambiguity

**Examples:**
- Generate a `.gitignore`
- Rename variables across a file
- Add a missing import
- Format code

---

## Standard tier: developer and bulk reader

**Use for:**
- Web development (React, Vue, JS, CSS, HTML)
- API integration and REST endpoints
- Writing tests (unit, integration)
- Documentation and README files
- TouchDesigner Python scripts
- Standard component architecture
- Bulk codebase reading (returning short digests)
- Phase 4 diff review (at high effort)

**Why:**
- Handles day-to-day engineering reliably at moderate token cost
- Strong on web patterns, API contracts, and structured summaries

**Examples:**
- Build a React component
- Write unit tests
- Create API endpoints
- Document a shader parameter
- Map a codebase before planning

---

## Heavy tier: senior developer

**Use for:**
- GLSL shader development (vertex, fragment, compute)
- Complex shader math (transformations, lighting, effects)
- System architecture and design decisions
- Performance optimization strategies
- Hard debugging (race conditions, memory leaks)
- Algorithm design (compression, encoding, rendering)
- Novel problem-solving

**Why:**
- Highest reasoning depth for mathematical and architectural work
- Reserved strictly for tasks where standard-tier models would loop or miss edge cases

**Examples:**
- Write a custom fragment shader with audio-reactive math
- Optimize a real-time rendering pipeline
- Debug a subtle concurrency bug
- Design a system for 10 000+ real-time particles

---

## Real project example: interactive projection

```
Project: Real-time audio-responsive shader projection

Task 1: React component wrapper for WebGL canvas
  → Tier: standard (sonnet / flash), effort: medium

Task 2: Fragment shader with audio input uniforms
  → Tier: heavy (opus / pro), effort: high

Task 3: Audio input preprocessing (Web Audio API)
  → Tier: standard (sonnet / flash), effort: medium

Task 4: package.json configuration
  → Tier: fast (haiku / flash_lite), effort: low (inline)

Task 5: README and documentation
  → Tier: standard (sonnet / flash), effort: medium
```

---

## The Prime Directive

**Always assign the cheapest tier that can *reliably complete* the task.**

- Keep CSS styling on `standard` rather than `heavy`
- Keep config edits and renames on `fast` rather than `standard`
- When uncertain between two tiers, start lower and escalate on observed failure

---

## Escalation

If an agent returns an error or incomplete result:
- First failure: raise effort on the same tier before changing models
- `fast` task failing on capability → move up to the `standard` tier
- `standard` task hitting a capability wall → move up to the `heavy` tier
- Planner model unavailable → drop one rung (`heavy` → `standard` at high effort → orchestrator itself)

---

## Reference Token Split

Assuming a 1 000 000 token budget:

| Tier | Share | Best For |
|---|---|---|
| Fast (40%) | 400k | Mechanical work, cleanup, command verification |
| Standard (40%) | 400k | Standard features, tests, bulk reading, review |
| Heavy (20%) | 200k | Complex shaders, architecture, hard debugging |

Treat this as a starting baseline. Your actual split follows the shape of each project.
