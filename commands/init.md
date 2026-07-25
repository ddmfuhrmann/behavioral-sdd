---
description: "Bootstrap behavioral-SDD in this project — write CLAUDE.md, the adaptable project skills, and the .gitignore entries."
---

# /bsdd:init

Sets up a project to use the behavioral-SDD workflow. Run once, at the start.

## When to use

- First time using `/bsdd:*` in a project.
- A sub-agent reported that `.skills/code-style.md`, `.skills/error-handling.md`, or `.skills/testing-strategy.md` is missing.

## Procedure

1. **Infer the stack from the codebase before asking anything.** Read build files, lockfiles, and config to determine language, framework, database, test framework, and build command. Look for `package.json`, `pom.xml`, `build.gradle*`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Gemfile`, `composer.json`, `docker-compose.yml`, and any migration directory.
2. **Ask only what you could not infer**, via `AskUserQuestion`, one question at a time. Put your inferred value first as the recommended option so confirming is one keystroke. Never ask about something you already read from a file.
3. Run `bsdd-scaffold` (a bare command — it is on `PATH` while this plugin is enabled). It copies `CLAUDE.md` and the three adaptable skills into the project and appends the artifact directories to `.gitignore`. It never overwrites an existing file; a `skipped` line means the file already existed.
   - If `CLAUDE.md` was skipped, do **not** replace it. Merge instead: add only the missing sections (Workflow, Global Skills, Project Skills) to what is already there.
4. **Fill in the placeholders** in `CLAUDE.md` using what you inferred in step 1 and confirmed in step 2. Every `<placeholder>` must be replaced or the section removed — do not leave literal angle brackets in the file.
5. **Adapt the three project skills** to the real stack. They ship as generic examples and are useless until adapted:
   - `.skills/code-style.md` — the project's actual naming conventions and formatting rules. Derive them from existing code, not from the template.
   - `.skills/error-handling.md` — the project's actual exception types and error-mapping conventions.
   - `.skills/testing-strategy.md` — the project's actual test commands and infrastructure tooling.
   Remove the "Adapt to your stack" banner from each file once adapted.
6. **Ask about the reviewer plugins** via `AskUserQuestion`: whether to write a `.bsdd-plugins.yml`. Recommended answer is no — the default (`auto` for all three) already does the right thing, and the file is only needed to force a plugin on or off.
7. Report what was created, what was skipped, and what still needs the user's attention.

## Rules

- **Do not write source code.** This command only sets up configuration.
- **Do not invent domain constraints.** The "Critical Domain Constraints" section is the user's to fill. If you cannot infer real invariants from the codebase, ask — or leave a comment telling the user to fill it in.
- **Do not run `/bsdd:plan` afterwards automatically.** Setup and planning are separate decisions.

## Output

Confirm with a short summary and the suggested next step:

```
Initialized. Created: [files]. Skipped: [files]. Needs your input: [sections].
Next: /bsdd:prd for a larger feature, or /bsdd:plan to go straight to a plan.
```
