# Launcher: bsdd-static-analysis

## Purpose

Run every enabled reviewer plugin in parallel and concatenate their findings. This is
the **only** entry point callers should use — `/bsdd:static-analysis` and `/bsdd:ship`
both go through it. Individual plugin commands exist but are not meant to be invoked
directly from a command or agent.

## Why a script and not a fan-out of sub-agents

Running a fixed command and relaying its stdout carries no judgment. An LLM agent per
plugin would add latency, tokens, and the risk of it "helpfully" summarizing or
reformatting output that is already in the required format — the reason the previous
design had to instruct its runner in capitals not to.

A script is also the stronger context firewall. An agent *reads* the docker and build
noise before discarding it; a script redirects that stream and it is never tokenized
by anyone.

See [`docs/design/ship-plugin-scriptification.md`](../design/ship-plugin-scriptification.md)
for the original decision to keep the LLM out of this execution loop.

## Registry

| Plugin | Command | Takes file args | Build lock |
|---|---|---|---|
| `pmd` | `bsdd-pmd` | yes | — |
| `spotbugs` | `bsdd-spotbugs` | yes | — |
| `trivy` | `bsdd-trivy` | no | — |
| `xlint-removal` | `bsdd-xlint` | no | `build` |

The launcher iterates over **this list** and only consults `.bsdd-plugins.yml` for
which entries to drop. A plugin name read from the config never becomes a command:
that file belongs to the analyzed project, and a project can come from anywhere. The
file is data; the registry is code.

A name in the config that is not in the registry — for instance a leftover `sonar`
entry from before the engine swap — produces a warning on stderr and is otherwise
ignored.

## Config handling

`.bsdd-plugins.yml` is parsed for exactly one fact: **which plugins are explicitly
disabled**.

| `enabled` | Launcher behavior |
|---|---|
| `false` | not invoked |
| `auto` | invoked — the plugin self-guards on its own prerequisites |
| `true` | invoked — the plugin still skips, with a message, if its prerequisite is absent |
| absent | invoked (the documented default is `auto`) |

`auto` and `true` are the same instruction to a launcher, which reduces the parser to
a denylist extractor rather than a YAML interpreter. That choice sets the failure mode
deliberately: a malformed config **fails open**, at worst running a plugin that would
have skipped itself. The fail-closed direction would be far worse — silently skipping
analysis and reporting a clean bill of health on a PR nobody re-checks.

Both the documented `plugins:` → `reviewer:` nesting and a bare top-level `reviewer:`
are accepted, along with inline comments and quoted values.

## Parallelism and the build lock

Plugins run concurrently as background jobs. Plugins tagged `build` invoke the
project's build system and share a lock — Gradle serializes or fails on concurrent
invocations against the same project — so they run as one sequential chain that still
runs in parallel with everything else.

Only `xlint-removal` is in that group today. The structure is what keeps a second one
from silently becoming a race.

Each plugin runs under a watchdog (`BSDD_PLUGIN_TIMEOUT`, default 600s), implemented
in shell because macOS has no coreutils `timeout`.

## Invocation

```bash
bsdd-static-analysis [changed_file ...]
```

Arguments are forwarded to the plugins that accept them; the others are invoked bare.

- **stdout:** a per-plugin summary, then each plugin's output verbatim in registry order.
- **stderr:** progress and plugin noise — never mixed into findings.
- **exit 0:** the fan-out ran. **A blocked plugin does not fail the run** — its
  `[<PLUGIN> BLOCKED]` section is reported and the other plugins' results still stand.
  Non-zero is reserved for the launcher itself failing.

## Output format

```
### Static Analysis

- **pmd** — 5 finding(s)
- **spotbugs** — 5 finding(s)
- **trivy** — 0 finding(s)
- **xlint-removal** — skipped

### PMD Static Analysis

[WARNING] src/com/example/Sample.java:28 — Avoid empty catch blocks (EmptyCatchBlock)
...
```
