# Plugin: Dependency Vulnerability Scan (Trivy)

## Purpose

Scans project dependencies for known CVEs — direct and transitive. Neither PMD nor
SpotBugs covers this: they analyze your code, not what it depends on.

The procedure is fully scripted in `bin/bsdd-trivy`. This file is the contract, not a
procedure to execute by hand.

Normally you do not invoke this directly: `/bsdd:static-analysis` and `/bsdd:ship` both
go through `bsdd-static-analysis`, which runs this plugin in parallel with the others.

## Auto-detection

- `enabled: auto` → active if Docker is available (`docker info` exits 0).
- `enabled: true` → always active.

`trivy.sh` self-guards: with Docker unavailable it prints
`Trivy: skipped (Docker unavailable).` and exits 0.

## Prerequisites

- **Docker** running, and **`jq`** on PATH.

## Invocation

```bash
bsdd-trivy
```

**No diff filter** — a CVE in a dependency is not tied to a changed line; the scan is
over the dependency tree, not the diff. The script runs Trivy (`fs`, `--scanners vuln`,
`--severity HIGH,CRITICAL`, JSON), parses with `jq`, dedupes by `VulnerabilityID` +
`PkgName`, and formats.

- **stdout:** reviewer-format findings (see below).
- **exit 0:** ran or skipped.
- **exit ≠ 0:** blocked (e.g. `[TRIVY BLOCKED] jq not found`).

## Severity mapping

| Trivy severity | → Reviewer |
|---|---|
| CRITICAL | BLOCKER |
| HIGH | WARNING |

## Output format

```
### Dependency Vulnerability Scan

[BLOCKER] commons-lang3:3.17.0 — CVE-2025-XXXX Remote code execution via deserialization (CVSS 9.8)
[WARNING] jackson-databind:2.17.0 — CVE-2024-XXXX Deserialization of untrusted data (CVSS 7.5)
```

No vulnerabilities → `Trivy: no HIGH/CRITICAL vulnerabilities found.`
