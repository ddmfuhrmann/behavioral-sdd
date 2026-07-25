# behavioral-sdd — CLAUDE.md

This repo **is** the `bsdd` Claude Code plugin. It ships a spec-driven development workflow — plan → implement → ship → optimize — as commands, sub-agents, skills, and executables. There is no application code here: every file is either a plugin component, a template written into a user's project, or documentation.

The template that users get in *their* project is [`templates/CLAUDE.md`](templates/CLAUDE.md). Do not confuse the two.

---

## Layout

Every component directory must stay at the repo root — that is where Claude Code discovers them. Only `plugin.json` and `marketplace.json` live under `.claude-plugin/`.

| Path | Contents |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.claude-plugin/marketplace.json` | Marketplace entry pointing at this repo |
| `commands/` | The `/bsdd:*` commands (orchestrators) |
| `agents/` | The five sub-agents |
| `skills/<name>/SKILL.md` | Framework skills, shipped with the plugin |
| `templates/` | Files copied into the user's project by `/bsdd:init` |
| `bin/` | Executables on `PATH` while the plugin is enabled |
| `docs/` | Human documentation, not loaded by Claude |

Components are namespaced by the plugin name: `/bsdd:plan`, `bsdd:reviewer`, `bsdd:caveman`. Filenames therefore carry **no** `bsdd-` prefix — `commands/plan.md`, not `commands/bsdd-plan.md`.

---

## Rules for changing this plugin

1. **Skills belong in one of two places, never both.** A skill that describes the framework's own behavior ships in `skills/`. A skill the user must adapt to their stack ships in `templates/skills/` and is written into their project. Today: `code-style`, `error-handling`, `testing-strategy` are project templates; everything else is a framework skill.
2. **Never reference a plugin file by relative path from a command or agent body.** The plugin is installed outside the user's project, so `.skills/foo.md` resolves against *their* cwd. Framework skills reach agents through the `skills:` frontmatter field, which injects the full content at startup. Files that a command needs at runtime are reached through a `bin/` executable that resolves its own directory.
3. **Only paths that intentionally point at the user's project may be relative.** `.plans/`, `.ship/`, `.prds/`, `.skills/code-style.md` — these are correct as relative paths, because they are the user's files.
4. **Agents pin models by alias** (`opus`, `sonnet`, `haiku`), never by dated model ID.
5. **Keep the `docs/*.pt-br.md` pairs in sync** with their English counterparts.
6. `docs/design/*.md` and `docs/brainstorm.md` are historical records. Do not retrofit new naming into them.
7. **Every user-visible change bumps `version` in `.claude-plugin/plugin.json` and lands a `CHANGELOG.md` entry — in the same PR.** Semver: breaking change to a command, agent, or artifact path → major; new command, agent, or skill → minor; fix or wiring correction → patch. Open a new `## [x.y.z] - YYYY-MM-DD` section, move the relevant `## [Unreleased]` content into it, and add the compare link at the bottom of the file. A change that touches only `docs/` or this file needs neither.

---

## Verifying a change

There is no test suite. The gates are:

```bash
claude plugin validate . --strict
```

Then install from this checkout and confirm the components load:

```bash
claude plugin marketplace add . && claude plugin install bsdd@behavioral-sdd
```

`/bsdd:*` should list eight commands, and `bsdd:*` five agents. For workflow changes, dogfood the full chain — `/bsdd:plan` → `/bsdd:implement` → `/bsdd:ship` — on a scratch project.

---

## Workflow for work *on* this repo

The plugin applies to itself:

```
/bsdd:plan → /bsdd:implement → /bsdd:ship
```

- No code before a saved plan exists (`.plans/`).
- No scope expansion without an explicit note in the plan.

See [`docs/workflow.md`](docs/workflow.md) for the full guide and [`docs/subagents-architecture.md`](docs/subagents-architecture.md) for the design rationale.
