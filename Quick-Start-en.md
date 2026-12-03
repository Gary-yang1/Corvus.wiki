> 🌐 Language / 语言: [中文](Quick-Start-zh) | **English**

# Quick Start & End-to-End Workflows

This guide covers Corvus installation, workspace layout, and the four primary Java security auditing workflows.

---

## 1. Requirements & Installation

- **Python**: `3.11+`
- **Git**: used for immutable repository snapshot archiving (`git archive`)
- **Local LLM CLI (at least one for real audits)**:
  - Primary audit agent: [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) (`claude` on `PATH`, authenticated)
  - Heterogeneous blind challenge (optional): [Codex CLI](https://github.com/openai/codex) (`codex` on `PATH`, authenticated)
- **Decompiler, JDK & Maven (required for `.jar`/`.war` archives or closed-source business dependency JARs)**:
  - JDK (JDK 17+ recommended for running decompilers; multi-JDK profile switching supported)
  - [Vineflower](https://github.com/Vineflower/vineflower) or [CFR](https://www.benf.org/other/cfr/) decompiler `.jar`
  - Local Maven (`mvn`, used when `maven.mode=download` to safely fetch missing business dependency JARs in an empty temp dir)

```bash
git clone https://github.com/Gary-yang1/Corvus.git
cd Corvus
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# Verify toolchain readiness (git / claude / codex / jdk / maven / decompiler)
corvus tools doctor
```

---

## 2. Workspace Layout

All state lives inside `--workspace` (`-w`, default `./.corvus`) with zero global hidden caches:

```text
<workspace>/
├── current                     # Active run directory name (e.g., run_001)
└── run_001/
    ├── corvus.yaml             # Frozen configuration snapshot for this run
    ├── run.db                  # Append-only SQLite WAL blackboard database
    ├── discovery_rules.json    # Guardrail-validated project rules from Recon
    ├── materialized_deps.json  # Manifest of auto-materialized closed-source dependency JARs
    ├── src/                    # Read-only source snapshot (or extracted archive sources)
    ├── artifacts/              # Read-only content-addressed binary artifacts (JAR/WAR)
    ├── decompiled/             # Read-only decompiled dependency sources (scoped by engine & SHA-256)
    ├── skills/                 # Frozen SKILL.md snapshots for this run
    ├── toolcalls/              # Persisted large MCP tool outputs
    └── reports/                # Exported report-rNNNN.md / .json and graph-rNNNN.html
```

> To perform a clean reset, simply remove the workspace directory (`rm -rf <workspace>`).

---

## 3. Core Workflows

### Workflow A: Zero-Cost Demo (Bundled Sample + Mock Adapter)

```bash
# 1. Initialize on the bundled sample application
corvus init examples/sample -w .corvus-demo

# 2. Inspect prefilter breakdown and p50/p90 token estimates
corvus plan -w .corvus-demo

# 3. Confirm project conventions required by tenant-idor to unlock the run gate
corvus conventions \
  --set tenant.identity_source=MemberContext#tenantId \
  --set tenant.column=tenant_id \
  --confirm-all -w .corvus-demo

# 4. Run the full scheduler with the built-in mock adapter
corvus run --adapter mock -w .corvus-demo

# 5. Launch the 4-view local workbench (http://127.0.0.1:8765)
corvus serve --port 8765 -w .corvus-demo
```

---

### Workflow B: Standard Java Source Repository Audit (with 3-Stage Recon)

```bash
# 1. Initialize the target repository (--skills accepts single, repeatable, comma-separated, or `all`)
corvus init /path/to/java-repo \
  --skills sql-injection,cmd-injection,auth-bypass-bfla \
  -w .corvus-audit

# 2. Run 3-stage Recon (stack & rules -> validation & re-index -> coverage anomaly audit)
corvus recon --adapter claude -w .corvus-audit

# 3. Review discovered targets and token cost plan
corvus targets list -w .corvus-audit
corvus plan -w .corvus-audit

# 4. Optionally pin any custom internal wrapper as an explicit target
corvus targets add com.acme.DbUtil#rawQuery \
  --kind sink --skill sql-injection \
  --reason "Custom JDBC execution helper" -w .corvus-audit

# 5. Confirm Recon-proposed conventions
corvus conventions --confirm-all -w .corvus-audit

# 6. Execute the multi-agent audit scheduler
#    Option 1: Single-model run (skips Challenge)
corvus run --adapter claude --no-challenge -w .corvus-audit

#    Option 2: Primary analysis + heterogeneous Codex blind Challenge
corvus run \
  --adapter claude --model sonnet \
  --challenge-adapter codex --challenge-model gpt-5.4 \
  -w .corvus-audit

#    Tip: Use --resume to recover interrupted runs; pass --accept-plan to override budget warnings.
```

---

### Workflow C: Thin Wrapper Repos & Closed-Source Starters (Maven & Gradle Auto-Materialization)

When a repository is a thin example/launcher wrapper whose real Controllers, Services, and SQL/RCE sinks live inside closed-source Maven or Gradle dependency JARs (including umbrella starters that transitively pull in `*-core` sub-modules):

1. Create a reusable config template `corvus.yaml` with JDK, Maven, and decompiler settings:

```yaml
jdk:
  home: /path/to/jdk17
maven:
  bin: /path/to/mvn          # Optional; defaults to `mvn` on PATH
  settings: ~/.m2/settings.xml
  mode: download             # download (default) | local_only | disabled
  max_auto_jars: 5
tools:
  decompiler:
    engines: [vineflower, cfr]
    vineflower_jar: /path/to/vineflower.jar
```

2. Initialize in source mode and run Recon:

```bash
corvus init /path/to/thin-wrapper-repo \
  -c corvus.yaml \
  --skills sql-injection,cmd-injection \
  -w .corvus-thin

corvus recon --adapter claude -w .corvus-thin
```

**What Corvus automatically does during Recon:**
- **Phase 1**: Inspects the repo tree and statically parses `pom.xml`, `build.gradle(.kts)`, `gradle.properties`, and `gradle/libs.versions.toml` to identify missing closed-source business starters (`missing_dependency_jars`).
- **Phase 2**: Guardrails block generic infrastructure frameworks and invalid coordinates, then resolves JARs via **Tier 1 (`~/.m2/repository`) → Tier 2 (`~/.gradle/caches/modules-2/files-2.1`) → Tier 3 (isolated `mvn dependency:get -Dtransitive=false` in an empty temporary directory with zero target `pom.xml` execution)**. Materialized JARs are decompiled into read-only `<run_dir>/decompiled/` and unified-indexed together with `src/`.
- **Phase 3**: If a materialized starter is an empty/umbrella shell (`<= 3` outer classes) or declares non-generic transitive business sub-modules (e.g., `biz-starter` → `biz-core`), the coverage anomaly report highlights them so `recon_audit` triggers a 2nd-hop materialization and unified re-index. Any unreachable JAR or undecompilable/encrypted class is recorded explicitly (`missing_artifact` Gap or `failed_classes`), never silently ignored.

> You can also attach local JARs manually during `init`: `corvus init /path/to/repo --artifact /path/to/biz-starter.jar --decompiler /path/to/vineflower.jar -w .corvus-thin`.

---

### Workflow D: Direct Standalone `.jar` / `.war` Auditing

Corvus natively supports **plain JARs**, **Spring Boot fat JARs** (`BOOT-INF/classes` + `BOOT-INF/lib`), and **Java EE WARs** (`WEB-INF/classes` + `WEB-INF/web.xml` + `WEB-INF/lib`):

```bash
# Audit a Spring Boot fat JAR or plain JAR directly
corvus init /path/to/app.jar \
  --decompiler /path/to/vineflower.jar \
  --jdk /path/to/jdk-17 \
  --skills all \
  -w .corvus-jar

# Shaded / uber JAR: restrict decompilation to specific Java package prefixes
corvus init /path/to/shaded.jar \
  --decompiler /path/to/vineflower.jar \
  -p com.acme -p com.partner \
  -w .corvus-shaded

# Multi-module fat JAR / WAR: also decompile internal modules inside BOOT-INF/lib or WEB-INF/lib
corvus init /path/to/portal.war \
  --decompiler /path/to/vineflower.jar \
  --include-lib 'acme-*.jar' \
  -w .corvus-portal
```

---

### Workflow E: Standalone Blind Challenge, Review, Gaps & Incremental Re-Audits

```bash
# 1. Run standalone heterogeneous blind Challenge (with optional automated review triage)
corvus challenge \
  --adapter codex --model gpt-5.4 \
  --auto-dismiss --auto-confirm --min-score 0.75 \
  -w .corvus-audit

# 2. Check coverage, pending hypotheses, and root-cause merged findings
corvus status -w .corvus-audit

# 3. Inspect a single hypothesis or open the interactive terminal review TUI
corvus show H-001 -w .corvus-audit
corvus review --interactive -w .corvus-audit

# 4. Inspect or explicitly waive/resolve open Gaps with a signed audit trail
corvus gaps -w .corvus-audit
corvus gaps --resolve-all --reason "Verified upstream API gateway blocks external access" -w .corvus-audit

# 5. Export standalone offline HTML graph and Markdown / JSON reports
corvus graph -w .corvus-audit
corvus report -w .corvus-audit
corvus report --format json -w .corvus-audit

# 6. Run an incremental re-audit on a newer commit (requires the baseline run to have an exported report)
corvus init /path/to/java-repo --skills sql-injection --base latest -w .corvus-audit
```
