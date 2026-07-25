# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

---

## [0.2.1] - 2026-07-25

### Fixed

- **Two skill references pointed at files that are never created.** `diff-review` sent the reviewer to `.skills/project-architecture.md` — no command writes it; it now points at `CLAUDE.md`, `.skills/code-style.md`, `.skills/error-handling.md` and `.skills/patterns.md`. The `testing-strategy` template pointed at `.skills/edge-case-generation.md`, but `edge-case-generation` is a framework skill injected into `bsdd:test-implementer` via frontmatter and never lands in the user's `.skills/`; the bullet now names the edge-case categories directly.
- **`bsdd-conventions` and `grill-me` were orphaned** — neither was wired to anything, so they only loaded if the model happened to match their `description`. `bsdd-conventions` is now injected into `bsdd:feature-implementer`, `bsdd:test-implementer`, `bsdd:reviewer` and `bsdd:optimizer` via `skills:`, and loaded explicitly by `/bsdd:plan`, `/bsdd:implement`, `/bsdd:ship` and `/bsdd:optimize`. `grill-me` is now loaded explicitly by `/bsdd:plan` and `/bsdd:prd`, which previously only mentioned it in prose.

---

## [0.2.0] - 2026-07-25

The static-analysis engine changed: **SonarQube is out, PMD + SpotBugs are in**, behind a new parallel launcher.

### ⚠ Breaking

- **The `sonar` plugin is gone**, along with the `bsdd-sonar` command and `docs/plugins/sonar.md`. A leftover `sonar:` entry in your `.bsdd-plugins.yml` does not break anything — the launcher warns on stderr and ignores it — but it no longer does anything. Replace it with `pmd:` and `spotbugs:`.
- **`sonar-project.properties` and `.bsdd-sonar-token` are no longer used.** `.bsdd-sonar-token` was removed from the template `.gitignore`; delete the file from your project if it is still there.
- **Coverage loss to be aware of:** PMD is essentially a Java analyzer. If you were relying on SonarQube Community to also scan TypeScript, Python or another language in the same pass, that coverage is gone — this is not a like-for-like replacement on polyglot projects.

### Added

- **`/bsdd:static-analysis [path ...]`** — run the analysis plugins on demand over the current diff, without a full `/bsdd:ship`.
- **`bin/bsdd-static-analysis`** — the launcher. Reads `.bsdd-plugins.yml`, runs the enabled plugins as parallel shell jobs, and returns a per-plugin summary followed by each plugin's findings verbatim. Plugins that invoke the project's build system share a serialization group, since Gradle serializes or fails on concurrent invocations against the same project. Per-plugin watchdog via `BSDD_PLUGIN_TIMEOUT` (default 600s).
- **`bin/bsdd-pmd`** — PMD 7.26.0 source analysis. Severity is mapped on two axes (priority *and* rule category), because 76 of the 97 Error Prone rules sit at priority 3 and a priority-only table would file nearly everything as WARNING. Project override via `.bsdd-pmd.xml`.
- **`bin/bsdd-spotbugs`** — SpotBugs 4.10.3 bytecode analysis, covering the dataflow family (null dereference on a path, leaked resources) that AST pattern matching structurally cannot see. **It never builds the project** — it analyzes bytecode that is already present and skips otherwise.
- `docs/plugins/pmd.md`, `docs/plugins/spotbugs.md`, `docs/plugins/static-analysis.md`.

### Changed

- **`/bsdd:ship` no longer manages plugins itself.** It calls `bsdd-static-analysis` directly, in parallel with the reviewer sub-agent. The dedicated Haiku plugin-runner sub-agent is gone: running a fixed command and relaying its stdout carries no judgment, and a script is the stronger context firewall — an agent *reads* the build noise before discarding it, a script never lets it be tokenized at all.
- **The LLM no longer infers a compile command.** The whole `--prepare` inference step disappeared with SonarQube; nothing in the review path guesses at your build system anymore.
- Both analyzers run on the **host JVM** from pinned, checksum-verified distributions cached in `${XDG_CACHE_HOME:-$HOME/.cache}/bsdd/`, not from containers. PMD's official image is amd64-only and runs about three times slower under emulation on Apple Silicon. Docker is now required only by `trivy`.
- **Nothing is written into the analyzed project** — no token file, no generated config, and no edits to the project's `.gitignore`.

### Removed

- `bin/bsdd-sonar`, `docs/plugins/sonar.md`, and the `.bsdd-sonar-token` entry in `.gitignore`.
- The SonarQube server container, the docker network, the port binding, the health/Compute-Engine polling loops, the `admin:admin` token bootstrap, and the ~4.2GB of images they required.

---

## [0.1.0] - 2026-07-25

behavioral-sdd is now a **Claude Code plugin** instead of a directory tree you copy into your project.

### ⚠ Breaking

- **Commands are namespaced.** `/bsdd-plan` → `/bsdd:plan`, and likewise for `prd`, `implement`, `ship`, `optimize`, `sync-patterns`. The `bsdd` prefix now comes from the plugin name, so command filenames dropped it (`commands/plan.md`).
- **Sub-agents are namespaced:** `feature-implementer` → `bsdd:feature-implementer`, and likewise for the other four.
- **`cp -r .claude .skills your-project/` is no longer supported.** Install the plugin and run `/bsdd:init`:
  ```
  /plugin marketplace add ddmfuhrmann/behavioral-sdd
  /plugin install bsdd@behavioral-sdd
  /bsdd:init
  ```
  Existing copy-based projects keep working as-is — they just stop receiving updates. To migrate: install the plugin, delete your copied `.claude/` and the framework skills from `.skills/`, keep `code-style.md`, `error-handling.md`, `testing-strategy.md`, `patterns.md`, and update the command names in your `CLAUDE.md`.
- **Skills split into two homes.** The ten framework skills ship inside the plugin and update with it. The three you adapt (`code-style`, `error-handling`, `testing-strategy`) are written into your project by `/bsdd:init` and stay yours.

### Added
- `/bsdd:init` — bootstraps a project: infers the stack from build files, writes a tailored `CLAUDE.md`, copies the adaptable skills into `.skills/`, and appends the artifact directories to `.gitignore`. Never overwrites an existing file.
- `bsdd:bsdd-conventions` skill — the workflow contract (gates, artifacts, sub-agent responsibilities). Replaces the framework half of the old template `CLAUDE.md`, which a plugin cannot load as project context.
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`
- `bin/bsdd-scaffold` — resolves the plugin root from its own location to copy templates into the current project
- `LICENSE` (MIT)

### Changed
- Framework skills are **preloaded** into the sub-agents that need them, via the `skills:` frontmatter field, which injects full skill content at startup. This replaces the old `.skills/*.md` relative-path references, which resolved against the user's project and therefore broke once the files shipped inside a plugin.
- Reviewer plugin scripts moved to `bin/` and are invoked as bare commands — `bsdd-sonar`, `bsdd-xlint`, `bsdd-trivy` — since `bin/` is added to the Bash tool's `PATH` while the plugin is enabled. Their thin contract docs moved to `docs/plugins/`.
- Agents pin models by alias (`opus`, `sonnet`, `haiku`) instead of dated model IDs, so they don't go stale.
- Every command now declares `description` and, where it takes a plan title, `argument-hint`.
- Root `CLAUDE.md` now documents *this repo* as a plugin repo; the project template moved to `templates/CLAUDE.md`.

### Removed
- `.claude/` and `.skills/` as distributed directories — components now live at the repo root (`commands/`, `agents/`, `skills/`), where Claude Code discovers them.

---

## [0.0.5] - 2026-06-22

### Added
- `.skills/plugins/sonar.sh`, `.skills/plugins/xlint-removal.sh`, `.skills/plugins/trivy.sh` — each plugin's full procedure as a self-contained script that emits reviewer-format findings on stdout (noise to stderr, non-zero exit = blocked)
- `sonar.sh` prepare hook: an optional, build-system-agnostic prepare command (compile + dependency-classpath staging) resolved as `--prepare "<cmd>"` (orchestrator-inferred when undeclared) → a `# bsdd.sonar.prepare=` line in `sonar-project.properties` → none

### Changed
- `bsdd-ship`: plugins now run via a single **Haiku** plugin-runner sub-agent — a context firewall that executes the `.sh` scripts and returns their stdout verbatim — spawned in parallel with the **Opus** reviewer; cross-source merge/dedupe stays in the orchestrator. Replaces the previous LLM-driven, step-by-step plugin execution
- `reviewer`: no longer runs plugins (removed the plugin loop and the conditional plugin skill loads); focuses on plan audit + guidelines
- `.skills/plugins/{sonar,xlint-removal,trivy}.md`: reduced from executable procedures to thin script contracts (purpose, auto-detection, prerequisites, invocation, output format)

---

## [0.0.4] - 2026-06-17

### Changed
- `bsdd-plan`: plan approval now uses native plan mode — the command runs inside `EnterPlanMode` and presents the plan through `ExitPlanMode`, giving the native approval UI (including auto-accept) instead of going straight from text to a saved file; the `.plans/` copy is written only after approval
- `bsdd-plan`: after approval, the command auto-chains into `/bsdd-implement <title>` (via the Skill tool) so an approved-with-auto-accept plan flows straight into implementation in the same run

---

## [0.0.3] - 2026-06-05

### Added
- `bsdd-prd`: slice decomposition step for features estimated at > 500 lines — collects kebab-case title, description, estimated size, and dependencies per slice; saved PRD includes a `## Slices` table; if decomposition is declined, a note is added to the PRD instead
- `bsdd-ship`: PR size warning — warns at 600–900 changed lines (vs `main`), stronger warning above 900 suggesting a return to `/bsdd-prd`; flow is never blocked

---

## [0.0.2] - 2026-06-05

### Added
- Plugin system: `.bsdd-plugins.yml` at the target project root declares external tool plugins per sub-agent
- `.skills/plugins/sonar.md` — SonarQube static analysis plugin (extracted from `sonar-analysis.md`)
- `.skills/plugins/xlint-removal.md` — Java `@Deprecated(forRemoval=true)` compiler warnings via `-Xlint:removal`; supports Gradle (init script) and Maven
- `.skills/plugins/trivy.md` — CVE scan on direct and transitive dependencies via Docker
- `enabled` values per plugin: `auto` (opt-in by detection), `true` (always run), `false` (never run)
- Backward compatible: absent `.bsdd-plugins.yml` defaults all plugins to `auto`

### Changed
- `reviewer.md` step 7: replaced hardcoded SonarQube check with dynamic plugin loop
- Documentation updated in `CLAUDE.md`, `README.md`, `docs/workflow.md`, `docs/workflow.pt-br.md`: "Optional integrations (experimental)" → "Plugins (experimental)"

### Removed
- `.skills/sonar-analysis.md` — content split into individual plugin files under `.skills/plugins/`

---

## [0.0.1] - 2026-06-04

### Added
- Experimental SonarQube static analysis integration in the `reviewer` agent
- Opt-in via `sonar-project.properties` at the project root (sentinel file pattern)
- Auto-generated token stored in `.bsdd-sonar-token` (gitignored)
- Docker-only setup: `bsdd-sonarqube` server container + ephemeral `sonarsource/sonar-scanner-cli` scanner
- Severity mapping: BLOCKER/CRITICAL → `BLOCKER`, MAJOR BUG/VULNERABILITY → `BLOCKER`, MAJOR CODE_SMELL → `WARNING`, MINOR/INFO → `SUGGESTION`
- `bsdd-ship` command updated to reference SonarQube opt-in

---

## [0.0.0] - 2026-06-03

### Added
- Initial behavioral-sdd workflow template
- Core commands: `bsdd-prd`, `bsdd-plan`, `bsdd-implement`, `bsdd-ship`, `bsdd-optimize`, `bsdd-sync-patterns`
- Sub-agents: `feature-implementer`, `test-implementer`, `reviewer`, `optimizer`, `git-agent`
- Skills: `caveman`, `karpathy-guidelines`, `code-style`, `diff-review`, `grill-me`, `plan-first-development`, `edge-case-generation`, `error-handling`, `testing-strategy`, `benchmark-execution`, `database-seeding`, `postgres-explain-analyze`, `optimization-reporting`
- Workflow documentation in English (`docs/workflow.md`) and Portuguese BR (`docs/workflow.pt-br.md`)

[Unreleased]: https://github.com/ddmfuhrmann/behavioral-sdd/compare/v0.2.1...HEAD
[0.2.1]: https://github.com/ddmfuhrmann/behavioral-sdd/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/ddmfuhrmann/behavioral-sdd/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ddmfuhrmann/behavioral-sdd/compare/v0.0.5...v0.1.0
[0.0.5]: https://github.com/ddmfuhrmann/behavioral-sdd/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/ddmfuhrmann/behavioral-sdd/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/ddmfuhrmann/behavioral-sdd/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/ddmfuhrmann/behavioral-sdd/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/ddmfuhrmann/behavioral-sdd/compare/v0.0.0...v0.0.1
[0.0.0]: https://github.com/ddmfuhrmann/behavioral-sdd/releases/tag/v0.0.0
