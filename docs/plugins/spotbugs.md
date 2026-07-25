# Plugin: SpotBugs Bytecode Analysis

## Purpose

Run SpotBugs bytecode analysis and return severity-labeled findings in reviewer
format. Complements `bsdd-pmd` rather than overlapping it.

The procedure is fully scripted in `bin/bsdd-spotbugs` — the orchestrator runs the
script and consumes its stdout. This file is the contract, not a procedure to execute
by hand.

Normally you do not invoke this directly: `/bsdd:static-analysis` and `/bsdd:ship`
both go through `bsdd-static-analysis`, which runs this plugin in parallel with the
others.

## Why it exists alongside PMD

PMD matches patterns on the AST — it sees the shape of the code, not its execution.
SpotBugs analyzes **bytecode** and follows dataflow, so it catches the family PMD
structurally cannot: null dereference on a specific path, leaked resources,
inconsistent `equals`/`hashCode`.

On the reference fixture this is not theoretical — SpotBugs reports `NP_ALWAYS_NULL`
on a line PMD passes over entirely.

## It never builds the project

SpotBugs runs only if compiled bytecode is **already** present:

- `build/classes/java/main`, `build/classes/kotlin/main` (Gradle)
- `target/classes` (Maven)
- `out/production/classes` (IntelliJ)

If none contains `.class` files, the plugin skips with a message. Triggering a build
here would reintroduce exactly the cost and the build-system coupling that this
plugin set was designed to remove — and it would make a "fast" plugin the slowest
thing in the run.

The practical consequence: to get SpotBugs coverage, build the project first. In
`/bsdd:ship` this usually happens for free, because the test run already compiled it.

## Auto-detection

- `enabled: auto` → active when a working JDK and compiled bytecode are both present.
- `enabled: true` → always active; still skips (with a message) when bytecode is absent.

The script self-guards and exits 0 when it skips.

## Prerequisites

- A working **JDK** on `PATH` (verified by actually running `java -version`).
- `curl` and `unzip` for the one-time download.
- `jq` **or** Docker.

The distribution is cached in `${XDG_CACHE_HOME:-$HOME/.cache}/bsdd/spotbugs` and
checksum-verified against a pinned SHA-256 before it is unpacked.

**Nothing is written into the analyzed project.**

## Invocation

```bash
bsdd-spotbugs [changed_file ...]
```

- **stdout:** reviewer-format findings.
- **exit 0:** ran (with or without findings) or skipped.
- **exit ≠ 0:** blocked — stdout carries a `[SPOTBUGS BLOCKED] …` reason.

## Severity mapping

Taken from the SARIF `level`. SpotBugs does not populate SARIF `rank`, so bug rank is
not available to map on.

| SARIF level | → Reviewer |
|---|---|
| error | BLOCKER |
| warning | WARNING |
| note | SUGGESTION |

The scan runs with `-low`, so every confidence level is reported and the level decides
the severity.

## Path resolution

SpotBugs emits **package-relative** paths in SARIF (`com/example/Sample.java`), not
repo-relative ones, so they cannot be compared against a diff file list directly. The
script resolves each finding to its repo-relative path by suffix-matching against
`git ls-files`, then applies the diff filter. Unresolvable paths are reported as-is.

## Known limitation

No `-auxclasspath` is passed: deriving the dependency classpath is build-system
specific and would re-couple this plugin to Gradle or Maven. Missing-class warnings go
to stderr and never reach the findings. In practice this costs a small amount of
precision on code that leans heavily on third-party types.

## Output format

```
### SpotBugs Bytecode Analysis

[BLOCKER] src/com/example/Sample.java:20 — Null pointer dereference (NP_ALWAYS_NULL)
[SUGGESTION] src/com/example/Sample.java:13 — Method concatenates strings using + in a loop (SBSC_USE_STRINGBUFFER_CONCATENATION)
```

No issues in scope → `SpotBugs: no issues found in changed files.`
