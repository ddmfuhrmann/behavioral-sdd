# Plugin: PMD Static Analysis

## Purpose

Run PMD source analysis and return severity-labeled findings in reviewer format.
Requires only a JDK — no server, no token, no container, no project configuration.

The procedure is fully scripted in `bin/bsdd-pmd` — the orchestrator runs the script
and consumes its stdout. This file is the contract, not a procedure to execute by hand.

Normally you do not invoke this directly: `/bsdd:static-analysis` and `/bsdd:ship`
both go through `bsdd-static-analysis`, which runs this plugin in parallel with the
others.

## Auto-detection

- `enabled: auto` → active if any Java source is in scope.
- `enabled: true` → always active; still skips (with a message) when nothing applies.

The script self-guards and exits 0 when it skips.

## Prerequisites

- A working **JDK** on `PATH` (verified by actually running `java -version`, not just
  locating the binary — macOS ships a `/usr/bin/java` shim that exists without a JDK).
- `curl` and `unzip` for the one-time download.
- `jq` **or** Docker. jq parses the report; if jq is absent the script runs it in a
  ~10MB container instead.

PMD runs on the **host JVM** from a pinned distribution cached in
`${XDG_CACHE_HOME:-$HOME/.cache}/bsdd/pmd`, not from a container. The official image
is amd64-only, so on Apple Silicon it runs under emulation at roughly a third of
native speed. The distribution is checksum-verified against a pinned SHA-256 before
it is unpacked — this code downloads an archive and then executes it.

**Nothing is written into the analyzed project.**

## Scope

The file list comes from the arguments when the caller passes any, otherwise from
`git ls-files '*.java'`. Going through git keeps generated sources under `build/` and
`target/` out of the scan for free — they are not tracked. Deleted paths in a diff
are dropped.

Unlike a server-based analyzer, restricting the scan to the diff is not just safe here
but correct: PMD is stateless, so a narrower scan has no side effect on any stored
project state.

## Ruleset

Precedence:

1. `.bsdd-pmd.xml` at the project root — also the way to analyze a language other
   than Java.
2. PMD's curated `rulesets/java/quickstart.xml` (300 rules).

No ruleset file is ever created in the project.

## Invocation

```bash
bsdd-pmd [changed_file ...]
```

- **stdout:** reviewer-format findings.
- **exit 0:** ran (with or without findings) or skipped.
- **exit ≠ 0:** blocked — stdout carries a `[PMD BLOCKED] …` reason.

## Severity mapping

Mapped on **two axes**, because priority alone is degenerate: 76 of the 97 Error Prone
rules sit at priority 3, so a priority-only table would file almost everything as
WARNING. Category carries the signal priority does not.

| PMD priority | PMD category | → Reviewer |
|---|---|---|
| 1–2 | anything except Code Style / Documentation | BLOCKER |
| 3 | Error Prone, Multithreading, Security, Performance, Best Practices | WARNING |
| 3 | Code Style, Documentation, Design | SUGGESTION |
| 4–5 | any | SUGGESTION |

Design rules land in SUGGESTION deliberately: they are complexity metrics and the
noisiest thing PMD reports on legacy code.

## Output format

```
### PMD Static Analysis

[WARNING] src/com/example/Sample.java:28 — Avoid empty catch blocks (EmptyCatchBlock)
[WARNING] src/com/example/Sample.java:33 — Use equals() to compare strings instead of '==' or '!=' (UseEqualsToCompareStrings)
```

No issues in scope → `PMD: no issues found in changed files.`

## Relationship to SpotBugs

PMD matches patterns on the AST — it sees the shape of the code, not its execution.
The dataflow family (null dereference on a specific path, leaked resources) is
invisible to it. That is `bsdd-spotbugs`'s job, and the two are meant to run together.
