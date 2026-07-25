# Development Workflow — behavioral-sdd

> Portuguese version: `docs/workflow.pt-br.md`

## Overview

This workflow is **spec-driven and plan-first**: no code is written without a saved plan. Context is preserved across steps via local `.plans/` files, and responsibilities are distributed across isolated subagents to prevent context from one step contaminating another.

behavioral-sdd ships as a Claude Code plugin. Install it, then run `/bsdd:init` once per project — see [Setup](#setup).

Key design decisions:

- **`bsdd:` namespace** — the plugin name prefixes every component, so nothing collides with native Claude Code skills (`/plan`, `/review`, `/test`).
- **Grill-me as a conversational loop** — integrated into `/bsdd:plan` via `AskUserQuestion`, one question at a time, no separate command.
- **`/bsdd:implement` orchestrates implement + test + correction loop** — no need to invoke `/test` separately.
- **`/bsdd:ship` unifies review + ADR check + handoff** — one command to close the cycle.
- **Integrations isolated on `haiku`** — `git-agent` is cheap and focused; domain agents never call git directly.
- **`caveman` and `karpathy-guidelines` always active** — preloaded into every domain agent through the `skills:` frontmatter field, so the content is in context at startup rather than discovered mid-task.

---

## Setup

```bash
/plugin marketplace add ddmfuhrmann/behavioral-sdd
```

```bash
/plugin install bsdd@behavioral-sdd
```

```bash
/bsdd:init
```

`/bsdd:init` infers the stack from your build files, writes a tailored `CLAUDE.md`, copies the three adaptable skills into `.skills/`, and appends `.plans/`, `.prds/`, `.ship/`, `.handoff/` to `.gitignore`. It never overwrites an existing file.

Three skills are yours to adapt and live in your repo: `.skills/code-style.md`, `.skills/error-handling.md`, `.skills/testing-strategy.md`. Every other skill ships with the plugin and updates with it.

---

## Main Flow

```
[free conversation / ticket / PRD]
         │
    /bsdd:prd  (optional — larger-scope features)
         │
    /bsdd:plan  ──→  [grill-me loop via AskUserQuestion]  ──→  plan saved in .plans/
         │
    /bsdd:implement <title>
         ├──→  [feature-implementer]  (writes production code)
         ├──→  [test-implementer]     (writes and runs tests)
         └──→  auto-correction loop (up to 3x, then checkpoint)
         │
    /bsdd:ship
         ├──→  [git-agent]    (gets diff)
         ├──→  [reviewer]     (audits diff vs plan)
         ├──→  findings grill-me via AskUserQuestion
         ├──→  ADR check via AskUserQuestion
         ├──→  handoff grill-me via AskUserQuestion
         ├──→  saves artifacts to .ship/YYYY-MM-DD-<title>/
         └──→  [git-agent]    (creates PR)
```

**Flow with optimize:**

```
    /bsdd:implement <title>
         │ (on complete: AskUserQuestion — run /bsdd:optimize?)
         ↓
    /bsdd:optimize <title>
         └──→  [optimizer]    (baseline → analysis → loop)
              saves report to .plans/YYYY-MM-DD-<title>-optimization.md
         ↓
    /bsdd:ship
```

**Flow with PRD:**

```
    /bsdd:prd
         ├──→  grill-me via AskUserQuestion
         └──→  saves .prds/YYYY-MM-DD-<title>.md
         ↓
    /bsdd:plan  (reads the PRD as input)
```

---

## Main Commands

### /bsdd:plan

Entry point of the cycle. Accepts any input (conversation, ticket, PRD, vague idea).

1. Uses the native Plan agent to explore the codebase.
2. Produces a structured plan with 10 sections: Understanding, Assumptions, Scope, Out of scope, Approach, Files likely to change, Tests needed, Risks, Performance criteria, Blocking questions.
3. Starts automatic grill-me — one question at a time via `AskUserQuestion`.
4. Saves refined plan to `.plans/YYYY-MM-DD-<title>.md`.

### /bsdd:implement \<title\>

Orchestrates the full implementation. The argument is the kebab-case plan title.

1. Reads `.plans/YYYY-MM-DD-<title>.md`.
2. Spawns `feature-implementer` (production code).
3. Spawns `test-implementer` (tests).
4. If tests fail: automatic correction loop (up to 3x), then checkpoint via `AskUserQuestion`.
5. On success: asks whether to run `/bsdd:optimize`.

### /bsdd:ship

Closes the cycle. Can be used outside the pipeline to revisit previous deliveries. Before spawning the reviewer, checks the PR size via `git diff main --stat`: emits an inline warning at 600–900 changed lines, and a stronger warning above 900, suggesting a return to `/bsdd:prd` to decompose into slices. The flow is never blocked.

1. Spawns `git-agent` to get the diff.
2. Spawns `reviewer` with plan + diff + summaries.
3. Interactive findings grill-me (BLOCKER → fix now, WARNING → defer, SUGGESTION → open issue).
4. ADR check: detects architectural decision candidates, asks whether to register.
5. Handoff grill-me: next step, pending decisions, production risks.
6. Saves all artifacts locally in `.ship/YYYY-MM-DD-<title>/`.
7. Spawns `git-agent` to create PR.

**Plugin integrations (opt-in):** if `.bsdd-plugins.yml` exists at the project root, the `reviewer` runs declared plugins before producing the review summary. If absent, all known plugins run in `auto` mode. See [Optional integrations — Plugins](#plugins-experimental) below.

---

## Complementary Commands

### /bsdd:optimize \<title\>

Plan-driven performance optimization. Behavior determined by the **Performance criteria** field in the plan.

- **With measurable criteria** (e.g. `p95 < 200ms`): optimizer runs autonomously — baseline → analysis → change → re-measurement → loop. Checkpoint every 3 attempts.
- **Without criteria**: optimizer collects baseline and produces findings without applying changes.

In both cases, the report is saved locally in `.plans/YYYY-MM-DD-<title>-optimization.md`.

### /bsdd:prd

Creates a PRD via conversational grill-me. Use for larger-scope features before `/bsdd:plan`. One question at a time: name, problem, measurable objective, requirements, out of scope, acceptance criteria, blockers. For features estimated to exceed 500 lines, a slice decomposition loop is triggered before saving: each slice receives a kebab-case title, description, estimated line count, and dependencies. The saved PRD includes a `## Slices` table. If decomposition is declined, a note is added to the PRD instead.

### /bsdd:init

Bootstraps the workflow in a project. Run once, at the start — or again if a sub-agent reports a missing project skill. Infers the stack before asking anything, so most questions are one-keystroke confirmations. Never overwrites files you already have.

### /bsdd:sync-patterns

Scans the source tree and rewrites `.skills/patterns.md` with updated canonical snippets. Run after implementing a new pattern that other agents should follow.

---

## Quick Reference

| Command | When to use |
|---|---|
| `/bsdd:init` | Once per project, before anything else |
| `/bsdd:prd` | Before plan, for larger-scope features |
| `/bsdd:plan` | Always — entry point of the cycle |
| `/bsdd:implement <title>` | After grill-me completes and plan is saved |
| `/bsdd:ship` | After implement completes successfully |
| `/bsdd:optimize <title>` | Performance — standalone or post-implement |
| `/bsdd:static-analysis [path ...]` | Static-analysis plugins over the current diff, outside a full ship |
| `/bsdd:sync-patterns` | After implementing a new relevant pattern |

---

## Agent Structure

| Type | Agent | Model | Responsibility |
|---|---|---|---|
| Orchestrator | `/bsdd:plan`, `/bsdd:implement`, `/bsdd:ship`, `/bsdd:optimize`, `/bsdd:prd` | session model (inline) | Coordinates flow, uses AskUserQuestion, never writes code |
| Domain | `bsdd:feature-implementer` | `sonnet` | Writes production code |
| Domain | `bsdd:test-implementer` | `sonnet` | Writes and runs tests |
| Domain | `bsdd:reviewer` | `opus` | Audits diff vs plan |
| Optimizer | `bsdd:optimizer` | `opus` | Measurement + optimization loop, evidence-based |
| Integration | `bsdd:git-agent` | `haiku` | Branch, commit, PR |

**Isolation principle:** domain agents never call git directly — they delegate to `git-agent` via the orchestrator.

---

## Local Artifacts

| Path | Content |
|---|---|
| `.plans/YYYY-MM-DD-<title>.md` | Refined plan with frontmatter (`date`, `title`) |
| `.prds/YYYY-MM-DD-<title>.md` | PRD with frontmatter |
| `.plans/YYYY-MM-DD-<title>-optimization.md` | Optimization report |
| `.ship/YYYY-MM-DD-<title>/` | Review summary, ADRs, handoff doc |
| `.skills/patterns.md` | Canonical codebase snippets (updated via `/bsdd:sync-patterns`) |
| `docs/workflow.md` | This document (English) |
| `docs/workflow.pt-br.md` | This document (Português BR) |

`.plans/`, `.prds/`, and `.ship/` are gitignored by default. Recommended practice: remove them from `.gitignore` on feature branches and include them in the PR. They serve as live ADRs — the record of why code was written, what was deferred, and what risks were accepted.

---

## Optional integrations

### Plugins *(experimental)*

Plugins augment sub-agents with external tool harness. Configure via `.bsdd-plugins.yml` at your project root:

```yaml
# .bsdd-plugins.yml
plugins:
  reviewer:
    pmd:
      enabled: auto
    spotbugs:
      enabled: auto
    xlint-removal:
      enabled: auto
    trivy:
      enabled: auto
```

`enabled: auto` (default) uses each plugin's built-in detection. `true` forces it on, `false` disables it.

Available plugins for the `reviewer` sub-agent:

| Plugin | Purpose | Auto-detection trigger |
|---|---|---|
| `pmd` | PMD source analysis (host JVM, cached distribution) | Java sources in scope |
| `spotbugs` | SpotBugs bytecode analysis — catches the dataflow bugs PMD structurally cannot | Compiled bytecode already present (never builds the project) |
| `xlint-removal` | Java `@Deprecated(forRemoval=true)` warnings | `build.gradle.kts`, `build.gradle`, or `pom.xml` at root |
| `trivy` | CVE scan on direct and transitive dependencies | Docker available (`docker info` exits 0) |

If `.bsdd-plugins.yml` is absent, all plugins run in `auto` mode — same behavior as before this feature.

Plugin files live in `docs/plugins/` in the behavioral-sdd repository. Each file is self-contained: it describes purpose, auto-detection, procedure, severity mapping, and output format.
