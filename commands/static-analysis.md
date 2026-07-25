---
description: "Run every enabled static-analysis plugin over the current diff and report severity-labeled findings."
argument-hint: "[path ...]"
---

# /bsdd:static-analysis

Runs the reviewer plugins on demand, outside a full `/bsdd:ship`. Useful mid-implementation, before opening a PR, or to re-check after applying fixes.

`/bsdd:ship` runs the same command as part of its review step — this command exists so you do not have to ship to get the analysis.

## Procedure

1. **Resolve the scope.**
   - If the user passed paths as arguments, use those.
   - Otherwise, get the changed files from `git diff main --name-only` (fall back to `git diff --name-only` when not on a branch off `main`).
   - If there is no diff and no arguments, run with no arguments — the plugins then analyze the whole project.

2. **Run the launcher once**, passing the scope as arguments:

   ```
   bsdd-static-analysis <file> ...
   ```

   `bsdd-static-analysis` is on `PATH` while this plugin is enabled — invoke it as a bare command, never by file path. It reads `.bsdd-plugins.yml`, fans the enabled plugins out in parallel, and returns each one's findings under its own section header. Do **not** invoke `bsdd-pmd`, `bsdd-spotbugs`, `bsdd-trivy` or `bsdd-xlint` individually — the launcher handles selection, parallelism, and the build-lock serialization.

3. **Report the output as-is.** The launcher already emits a per-plugin summary followed by severity-labeled findings. Do not re-summarize, re-order, or drop findings. Deduplicate only exact file+line+message repeats across plugins, keeping the highest severity — PMD and SpotBugs legitimately overlap on a few checks.

4. **Offer next steps.** Group the findings by severity and ask via `AskUserQuestion` what to do:
   - "Fix the BLOCKERs now" — spawn `bsdd:feature-implementer` for those.
   - "Fix everything now"
   - "Just report" — stop here.

   With no findings, say so in one line and stop. Do not invent work.

## Notes

- A plugin that reports `skipped` is not a failure — it means its prerequisite is absent (no Java sources, no compiled bytecode, no Docker). Report the skip, do not try to satisfy the prerequisite on your own. In particular, **do not build the project** to make `spotbugs` run; if the user wants that coverage, tell them to build first.
- A plugin that reports `[<PLUGIN> BLOCKED]` hit a real error. Relay the message verbatim; the other plugins' results are still valid.
