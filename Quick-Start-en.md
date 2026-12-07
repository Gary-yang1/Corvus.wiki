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
  - JDK (JDK 17+ recommended for Vineflower; JDK 8 automatically falls back to CFR; multi-JDK profile switching supported)
  - **Zero manual decompiler setup required**: when auditing archives or closed-source dependency JARs, Corvus first checks for `-sources.jar` and, when bytecode decompilation is needed, automatically provisions and SHA-256-verifies [Vineflower](https://github.com/Vineflower/vineflower) `1.10.1` (JDK 17+) or [CFR](https://www.benf.org/other/cfr/) `0.152` (JDK 8+) into `~/.corvus/tools/` (offline environments can still pin `--decompiler` or `corvus.yaml`)
  - Local Maven (`mvn`, used when `maven.mode=download` to safely fetch missing business dependency JARs in an empty temp dir)

```bash
git clone https://github.com/Gary-yang1/Corvus.git
cd Corvus
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# Verify toolchain readiness (git / claude / codex / jdk / maven / decompiler / yasa-mcp)
corvus tools doctor

# Optional: install YASA-MCP (antgroup/YASA-Engine) into project-local hidden .yasamcp/
corvus tools yasa install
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
    ├── .yasa/                  # Optional isolated YASA workspace (hard-linked src + decompiled, cache & isolated $HOME)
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

### Workflow B: Standard Java Source Repository Audit (with 3-Stage Recon & Batched Runs)

```bash
# 1. Initialize the target repository (--skills supports tiers critical/high/medium/low, tags fast/rce/injection/auth/config, exclusions, and IDs)
corvus init /path/to/java-repo \
  --skills all \
  -w .corvus-audit

# 2. Run 3-stage Recon (stack & rules -> validation & re-index -> coverage anomaly audit)
corvus recon --adapter claude -w .corvus-audit

# 3. Review discovered targets and per-batch token plan
corvus targets list -w .corvus-audit
corvus plan --skills fast --no-summaries -w .corvus-audit

# 4. Optionally pin any custom internal wrapper as an explicit target
corvus targets add com.acme.DbUtil#rawQuery \
  --kind sink --skill sql-injection \
  --reason "Custom JDBC execution helper" -w .corvus-audit

# 5. Confirm Recon-proposed conventions (required when auth/tenant-idor skills are selected)
corvus conventions --confirm-all -w .corvus-audit

# 6. Execute the multi-agent audit scheduler
#    Option 1: Recommended for large repos — batched fast sweep (skip hot-method summaries, 4 parallel workers)
corvus run \
  --skills critical,-deserialization \
  --no-summaries -j 4 \
  --adapter claude --no-challenge \
  -w .corvus-audit

#    Follow up with additional batches into the exact same run.db (no need to re-run recon)
corvus run --skills high,-auth --no-summaries --resume -j 4 --adapter claude --no-challenge -w .corvus-audit
corvus run --skills deserialization --no-summaries --resume -j 4 --adapter claude --no-challenge -w .corvus-audit

#    Option 2: Primary analysis + heterogeneous Codex blind Challenge
corvus run \
  --skills fast \
  --adapter claude --model sonnet \
  --challenge-adapter codex --challenge-model gpt-5.4 \
  -w .corvus-audit

#    Tip: Use --resume to recover interrupted runs; pass --accept-plan to override budget warnings.
```

---

### Workflow C: Thin Wrapper Repos & Closed-Source Starters (Maven & Gradle Auto-Materialization)

When a repository is a thin example/launcher wrapper whose real Controllers, Services, and SQL/RCE sinks live inside closed-source Maven or Gradle dependency JARs (including umbrella starters that transitively pull in `*-core` sub-modules):

No manual decompiler setup is needed — initialize and run Recon directly:

```bash
corvus init /path/to/thin-wrapper-repo \
  --skills critical,high \
  -w .corvus-thin

corvus recon --adapter claude -w .corvus-thin
```

> For private corporate Maven repositories, pass `--maven-settings ~/.m2/settings.xml` or `-c corvus.yaml` (offline environments can also pass `--decompiler /path/to/vineflower.jar` explicitly).

**What Corvus automatically does during Recon:**
- **Phase 1**: Inspects the repo tree and statically parses `pom.xml`, `build.gradle(.kts)`, `gradle.properties`, and `gradle/libs.versions.toml` to identify missing closed-source business starters (`missing_dependency_jars`).
- **Phase 2**: Guardrails block generic infrastructure frameworks and invalid coordinates, then resolves JARs via **Tier 1 (`~/.m2/repository`) → Tier 2 (`~/.gradle/caches/modules-2/files-2.1`) → Tier 3 (isolated `mvn dependency:get -Dtransitive=false` in an empty temporary directory with zero target `pom.xml` execution)**. Corvus prefers matching `-sources.jar` packages when available, and for bytecode-only JARs automatically provisions & SHA-256-verifies a JDK-compatible Vineflower 1.10.1 or CFR 0.152 into `~/.corvus/tools/`, writes read-only output to `<run_dir>/decompiled/`, and unified-indexes `src/ + decompiled/`.
- **Phase 3**: If a materialized starter is an empty/umbrella shell (`<= 3` outer classes) or declares non-generic transitive business sub-modules (e.g., `biz-starter` → `biz-core`), the coverage anomaly report highlights them so `recon_audit` triggers a 2nd-hop materialization and unified re-index. Any unreachable JAR or undecompilable/encrypted class is recorded explicitly (`missing_artifact` Gap or `failed_classes`), never silently ignored.

> You can also attach local JARs manually during `init`: `corvus init /path/to/repo --artifact /path/to/biz-starter.jar -w .corvus-thin`.

---

### Workflow D: Direct Standalone `.jar` / `.war` Auditing

Corvus natively supports **plain JARs**, **Spring Boot fat JARs** (`BOOT-INF/classes` + `BOOT-INF/lib`), and **Java EE WARs** (`WEB-INF/classes` + `WEB-INF/web.xml` + `WEB-INF/lib`). When `--decompiler` is omitted, Corvus auto-provisions a JDK-compatible decompiler on demand:

```bash
# Audit a Spring Boot fat JAR or plain JAR directly (auto-provisions decompiler)
corvus init /path/to/app.jar \
  --skills fast \
  -w .corvus-jar

# Shaded / uber JAR: restrict decompilation to specific Java package prefixes
corvus init /path/to/shaded.jar \
  -p com.acme -p com.partner \
  -w .corvus-shaded

# Multi-module fat JAR / WAR: also decompile internal modules inside BOOT-INF/lib or WEB-INF/lib
corvus init /path/to/portal.war \
  --include-lib 'acme-*.jar' \
  --decompiler /path/to/vineflower.jar \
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

---

### Workflow F: YASA-MCP Semantic Call Graph & Retrofitting Existing Workspaces

[YASA-Engine (`yasamcp`)](https://github.com/antgroup/YASA-Engine) adds zero-compilation UAST + CodeGraph semantic navigation (polymorphic call-site resolution, reverse callers, multi-hop call graphs, API lookup) without touching read-only `<run_dir>/src/`:

```bash
# 1. Install yasamcp + native engines (yasa, codegraph, ripgrep, scc) into project-local .yasamcp/
corvus tools yasa install
corvus tools doctor

# 2. New audits automatically prepare <run_dir>/.yasa/ when installed (mode=auto), or force explicitly:
corvus init /path/to/java-repo --yasa --skills critical,high -w .corvus-audit
#    Pass --no-yasa to disable for a single run, or --yasa-install to install on demand

# 3. Retrofit an existing workspace (e.g., after Recon materialized closed-source starters into decompiled/)
corvus tools yasa prepare -w .corvus-audit

# 4. Query YASA interactively through the audited ToolBroker
corvus tool yasa.search_symbol keyword=OrderController -w .corvus-audit
corvus tool yasa.call_graph target=OrderController.query depth=3 -w .corvus-audit
```

> **Security & isolation guarantees**: All 9 `yasa.*` tools are proxied exclusively through `corvus-mcp` with `project_path` pinned server-side, host paths stripped back to snapshot-relative paths, subprocess `$HOME` isolated under `<run_dir>/.yasa/home/`, and outputs excluded from `NEGATIVE_PROOF_OPS` (`ADR-002`). During `corvus recon`, newly materialized dependency JARs automatically refresh `<run_dir>/.yasa/`.
