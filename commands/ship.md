---
description: "Review the diff against the plan, run reviewer plugins, check for ADRs, and produce the handoff + PR."
argument-hint: "[plan-title]"
---

# /bsdd:ship

Unifies review, ADR check, and handoff into a single conversational flow. Triggered manually after `/bsdd:implement` completes.

## Procedure

0. Load the `bsdd:bsdd-conventions` skill via the Skill tool. It defines the workflow gates, the artifact paths, and the sub-agent roster this command operates under.
1. Spawn the `bsdd:git-agent` to get the diff (`git diff main`) and `git diff main --stat`.
1b. Count changed lines from the `--stat` output.
   - If 600–900 lines: emit an inline warning — "⚠ This PR touches N lines. Consider splitting into slices before review."
   - If >900 lines: emit a stronger inline warning — "⚠ This PR touches N lines (>900). Large PRs make review harder. Consider returning to `/bsdd:prd` to decompose into slices."
   - In both cases: continue to step 2 normally — do NOT block, do NOT use `AskUserQuestion` for this.
2. Identify the related plan (from conversation context or ask).
3. **Static analysis + reviewer, in parallel** — start both in the same message turn so they run concurrently:
   - Run `bsdd-static-analysis <diff file> ...` via Bash, passing the changed files as arguments. It is on `PATH` while this plugin is enabled — invoke it as a bare command, never by file path. It reads `.bsdd-plugins.yml`, selects the enabled plugins, fans them out in parallel, and returns a per-plugin summary followed by each plugin's findings. Do **not** invoke `bsdd-pmd`, `bsdd-spotbugs`, `bsdd-trivy` or `bsdd-xlint` individually, and do **not** spawn a sub-agent to run them — the launcher already handles selection, parallelism, the build lock, and keeping plugin noise out of this context.
   - Spawn the `bsdd:reviewer` sub-agent on **Opus** with: plan content + diff + implementation summary + test summary. The reviewer returns severity-labeled findings. It does **not** run plugins.
4. **Merge findings (orchestrator)** — collect the reviewer's findings and the launcher's per-plugin sections. Deduplicate across sources: if the same file+line is flagged by multiple sources, keep the highest severity. PMD and SpotBugs legitimately overlap on a few checks. Prefix each finding with its source in brackets: `[REVIEWER]`, `[PMD]`, `[SPOTBUGS]`, `[XLINT]`, `[TRIVY]`.
   A plugin reported as `skipped` is not a failure — it means its prerequisite is absent. In particular, **do not build the project** to make `spotbugs` run; note the skip and move on.
5. For each relevant finding (merged list), use `AskUserQuestion`:
   - Present the finding and ask for action: "Fix now" / "Defer" / "Open issue" (Recommended varies by severity: BLOCKER → fix, WARNING → defer, SUGGESTION → open issue).
   - If "Fix now": spawn the `bsdd:feature-implementer` to apply the fix.
6. ADR check — analyze the diff for architectural decisions that deviate from patterns or are hard to reverse. If candidates are found:
   - Present via `AskUserQuestion`: "Record all" / "Choose which" / "None for now".
   - If recording: save ADR(s) locally in `.ship/YYYY-MM-DD-<title>/adrs/`.
7. Handoff grill-me — use `AskUserQuestion` to collect context:
   - "What is the next step after this delivery?" (options based on context)
   - "Are there pending decisions that should be recorded?"
   - "Are there known risks for production?"
8. Save locally in `.ship/YYYY-MM-DD-<title>/`: review summary + ADRs (if any) + handoff doc. These files are listed in `.gitignore` and must **not** be committed.
9. Spawn the `bsdd:git-agent` to create the PR with the generated summary. Pass only source-code files as the files to stage — never `.plans/`, `.ship/`, or `.prds/` paths.
10. Confirm with the PR URL created.
