> 🌐 Language / 语言: [中文](CLI-Reference-zh) | **English**

# CLI Commands & Parameters Reference

Every workspace-scoped command accepts `-w` / `--workspace`, which may point either to a specific run directory (`run_001`) or to a workspace root containing a `current` file (defaults to the current directory, then `./.corvus/current`).

---

## Table of Contents

- [1. Initialization & Planning: `init` / `plan` / `units`](#1-initialization--planning-init--plan--units)
- [2. Recon, Targets & Conventions: `recon` / `targets` / `conventions`](#2-recon-targets--conventions-recon--targets--conventions)
- [3. Execution, Challenge & Summaries: `run` / `challenge` / `summaries`](#3-execution-challenge--summaries-run--challenge--summaries)
- [4. Status, Review & Gaps: `status` / `show` / `review` / `gaps`](#4-status-review--gaps-status--show--review--gaps)
- [5. Workbench & Reports: `serve` / `graph` / `report`](#5-workbench--reports-serve--graph--report)
- [6. Direct Queries, Broker Tools & Eval: `q` / `tool` / `eval`](#6-direct-queries-broker-tools--eval-q--tool--eval)
- [7. Skills & Toolchain Management: `skills` / `tools`](#7-skills--toolchain-management-skills--tools)

---

## 1. Initialization & Planning: `init` / `plan` / `units`

### `corvus init`

Freezes a read-only snapshot (from a source repository or standalone `.jar`/`.war`), freezes selected skills, builds the static index, runs deterministic prefiltering, and writes `corvus.yaml`. **Zero LLM calls are made during `init`.**

```bash
corvus init <REPO_OR_ARCHIVE> [OPTIONS]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `REPO` (positional, required) | `PATH` | — | Target Java source repository directory or standalone `.jar` / `.war` archive |
| `--commit` | `TEXT` | `None` | Git work trees only: Git ref / commit to archive (e.g., `HEAD~1`, `v1.2.0`) |
| `--skills` | `TEXT` (repeatable) | `all` | Skill selector supporting 4 tiers (`critical`/`high`/`medium`/`low`), preset tags (`fast`/`rce`/`injection`/`auth`/`config`), exact IDs (`id` or `id@version`), `all`, comma lists/repeated flags, and `-` exclusions (e.g., `critical,-deserialization`, `all,-auth`, `--skills=-auth`) |
| `-a`, `--artifact` | `PATH` (repeatable) | `None` | Extra `.jar`/`.war` binary artifact(s) to freeze. In repo mode: first is `app`, rest are `dependency` (auto-decompiled and unified-indexed when needed). In archive mode: all are `dependency` |
| `--decompiler` | `PATH` | `None` | Optional explicit path to Vineflower or CFR `.jar` (when omitted, Corvus auto-provisions & SHA-256-verifies a JDK-compatible decompiler into `~/.corvus/tools/` on demand; also honors `CORVUS_VINEFLOWER_JAR` / `CORVUS_CFR_JAR`) |
| `--decompiler-engine` | `TEXT` | `None` | Explicit decompiler engine: `vineflower` or `cfr` (auto-detected from `--decompiler` filename when omitted) |
| `-p`, `--package` | `TEXT` (repeatable) | `None` | Archive mode only: restrict decompilation to specified Java package prefix(es), e.g., `-p com.acme` |
| `--include-lib` | `TEXT` (repeatable) | `None` | Archive mode only: also decompile nested `BOOT-INF/lib` or `WEB-INF/lib` JARs matching glob (e.g., `--include-lib 'acme-*.jar'`) |
| `--jdk` | `TEXT` | `None` | Target JDK home path, macOS `.jdk` bundle, named profile, or version tag (e.g., `8`, `17`, `/path/to/jdk`) |
| `--mvn` | `TEXT` | `None` | Local Maven executable path, `MAVEN_HOME` directory, or named profile |
| `--maven-settings` | `PATH` | `None` | Optional Maven `settings.xml` path (for private repositories / mirrors) |
| `--maven-mode` | `TEXT` | `download` | Closed-source dependency JAR materialization mode: `download` \| `local_only` \| `disabled` |
| `--yasa` / `--no-yasa` | `FLAG` | `None` (`auto`) | Force-enable (`mode=on`, installs/prepares YASA cache) or disable (`mode=off`) YASA-MCP codegraph indexing |
| `--yasa-install` | `FLAG` | `False` | Auto-install YASA-MCP into project-local `.yasamcp/` if missing (cannot be combined with `--no-yasa`) |
| `--yasa-home` | `PATH` | `None` | Custom YASA-MCP installation directory (default `<project_root>/.yasamcp/`) |
| `--base` | `TEXT` | `None` | Baseline run directory (or `latest`) for incremental audit inheritance |
| `-w`, `--workspace` | `PATH` | `./.corvus` | Workspace root directory |
| `--custom-dir` | `PATH` | `None` | Extra custom `SKILL.md` directory |
| `-c`, `--config` | `PATH` | `None` | Optional `corvus.yaml` template (inherits `targets.include`, `jdk`, `maven`, `yasa`, and `tools.decompiler`) |

---

### `corvus plan`

Displays per-skill prefiltered unit counts, hot-method summary candidates, and per-role p50/p90 token and cost estimates. Supports per-batch estimation via `--skills` and `--no-summaries`.

```bash
corvus plan [--skills SELECTOR] [--no-summaries] [--max-tokens N] [-w WORKSPACE]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--skills` | `TEXT` (repeatable) | all enabled skills | Filter the plan by tiers (`critical`/`high`/`medium`/`low`), preset tags (`fast`/`rce`/`injection`/`auth`/`config`), exact skill IDs, or `-` exclusions (e.g., `critical,-deserialization`) |
| `--no-summaries` | `FLAG` | `False` | Estimate plan and token budget with hot-method summaries disabled (`summarize=0`) |
| `--max-tokens` | `INT` (≥ 0) | `corvus.yaml` default (`20000000`) | Override `budget.max_tokens` for this estimate (`0` = unlimited) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace holding `current` |

---

### `corvus units`

Lists audit units and their prefilter verdicts, or re-admits a previously excluded unit into the queue.

```bash
corvus units [--skill SKILL_ID] [--status STATUS] [--include-excluded UNIT_ID] [-w WORKSPACE]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--skill` | `TEXT` | `None` | Filter units by `skill_id` |
| `--status` | `TEXT` | `None` | Filter by unit status (`queued`, `complete`, `partial`, `not_applicable`, `skipped_budget`, `failed`) |
| `--include-excluded` | `UNIT_ID` | `None` | Force-admit a prefilter-excluded unit back into the audit queue |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

## 2. Recon, Targets & Conventions: `recon` / `targets` / `conventions`

### `corvus recon`

Executes the 3-stage closed-loop Recon workflow:
1. **Phase 1**: Detects tech stack, project convention candidates, relevant skill `references/`, project `discovery_rules`, and missing closed-source business starters (`missing_dependency_jars`);
2. **Phase 2**: Materializes missing dependency JARs safely, validates rules through deterministic guardrails, runs unified `src/ + decompiled/` re-indexing, and incrementally prefilters units;
3. **Phase 3**: Generates a deterministic coverage anomaly report and runs `recon_audit` (including 2nd-hop transitive sub-module materialization for shell starters).

In TTY terminals, displays a single-line rolling progress indicator with live phase, tool call count, and streamed agent status.

```bash
corvus recon [OPTIONS]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--adapter` | `TEXT` | `mock` | Agent adapter: `mock` \| `claude` \| `codex` |
| `--model` | `TEXT` | `None` | Model override for `--adapter` (empty = CLI default) |
| `--no-audit` | `FLAG` | `False` | Skip Phase 3 coverage anomaly audit |
| `--maven-mode` | `TEXT` | `None` | Temporarily override `maven.mode` for this recon run: `download` \| `local_only` \| `disabled` |
| `--no-fetch-deps` | `FLAG` | `False` | Disable automatic dependency JAR resolution/download during recon (equivalent to `--maven-mode disabled`) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

### `corvus targets list` / `corvus targets add`

#### `corvus targets list`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--kind` | `TEXT` | `None` | Filter by kind: `entry` \| `sink` \| `config` |
| `--source` | `TEXT` | `None` | Filter by source: `index` \| `recon_rule` \| `recon_audit` \| `recon` \| `fallback` \| `user` \| `prefilter` |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

#### `corvus targets add`

Manually registers an indexed symbol as an entry/sink/config target, persists it to `corvus.yaml` (`targets.include`), and incrementally updates prefiltered units.

```bash
corvus targets add <SYMBOL> [--kind sink|entry|config] [--skill SKILL_ID] [--reason TEXT] [-w WORKSPACE]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `SYMBOL` (positional, required) | `TEXT` | — | Indexed Java symbol (e.g., `com.acme.Foo#bar` or `java:com.acme.Foo#bar`) |
| `--kind` | `TEXT` | `sink` | Target kind: `sink` \| `entry` \| `config` |
| `--skill` | `TEXT` | `None` | Bind the target to a specific enabled `skill_id` |
| `--reason` | `TEXT` | `""` | Audit note for manual inclusion |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

### `corvus conventions`

Sets, reviews, and confirms project conventions and active skill references (`references/*.md`); transitions the run to `ready` once all required conventions are confirmed.

```bash
corvus conventions [OPTIONS]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--set` | `KEY=VALUE` (repeatable) | `None` | Record and immediately confirm a user convention (e.g., `--set tenant.column=tenant_id`) |
| `--confirm-all` | `FLAG` | `False` | Confirm every `proposed` convention candidate |
| `--accept-inherited` | `FLAG` | `False` | Confirm unchanged inherited conventions during incremental runs |
| `--ref` | `SKILL:REF_PATH` (repeatable) | `None` | Mount a skill reference doc (e.g., `--ref sql-injection:references/mybatis-sqli.md`) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

## 3. Execution, Challenge & Summaries: `run` / `challenge` / `summaries`

### `corvus run`

Executes the multi-agent blackboard scheduler (bottom-up `Summarize`, `Analyze`, cross-file `Followup`, optional blind `Challenge`, lease heartbeats, validation retries, and 80%/100% budget wind-down).

```bash
corvus run [OPTIONS]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--adapter` | `TEXT` | `mock` | Primary adapter (`analyze` / `summarize` / `followup` / `recon`): `mock` \| `claude` \| `codex` |
| `--challenge-adapter` | `TEXT` | `mock` | Blind challenge adapter: `mock` \| `codex` \| `claude` |
| `--model` | `TEXT` | `None` | Model override for `--adapter` (empty = CLI default) |
| `--challenge-model` | `TEXT` | `None` | Model override for `--challenge-adapter` |
| `--skills` | `TEXT` (repeatable) | all enabled skills | Batch execution selector (tiers / preset tags / skill IDs / `-` exclusions); claims only matching skills' tasks, scopes the progress bar and budget wind-down to the active batch, and accumulates results into the same `run.db` |
| `--no-summaries` | `FLAG` | `False` | Skip hot-method `summarize` tasks and proceed directly to `analyze` (also bypasses leftover pending `summarize` blockers from prior runs) |
| `-j`, `--concurrency` | `INT` (≥ 1) | `corvus.yaml` default (`2`) | Override parallel agent worker thread count for this run |
| `--max-tokens` | `INT` (≥ 0) | `corvus.yaml` default (`20000000`) | Override runtime `budget.max_tokens` for this run (`0` = unlimited; prompt-cache reads are weighted at `0.1x` cost-equivalent) |
| `--retry-skipped` | `FLAG` | `False` | Re-queue `skipped_budget` units and their `cancelled` tasks for the selected skills (does not revive cancelled `summarize` tasks when `--no-summaries` is set) |
| `--accept-plan` | `FLAG` | `False` | Override an over-budget plan gate |
| `--resume` | `FLAG` | `False` | Recover stale attempts from an interrupted run and resume |
| `--no-challenge` | `FLAG` | `False` | Skip inline blind Challenge during scheduling (can still run `corvus challenge` afterward) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

### `corvus challenge`

Runs standalone, context-isolated blind Challenge on existing hypotheses (the challenger only receives the hypothesis claim and verified evidence quotes and independently searches for counter-evidence via `corvus-mcp`), with optional automated review triage.

```bash
corvus challenge [OPTIONS]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--adapter` | `TEXT` | `codex` | Blind challenge engine: `codex` \| `claude` \| `mock` |
| `--model` | `TEXT` | `None` | Custom model for `--adapter` (empty = CLI default) |
| `--binary` | `PATH` | `None` | Custom CLI executable path for `--adapter` |
| `--hyp` | `HYP_ID` (repeatable) | `None` | Challenge only specific hypothesis ID(s) |
| `--rerun` | `FLAG` | `False` | Re-challenge hypotheses that already have a challenge record |
| `--auto-dismiss` | `FLAG` | `False` | Automatically dismiss hypotheses refuted with verified counter-evidence (`verdict=refuted`) |
| `--auto-confirm` | `FLAG` | `False` | Automatically confirm unrefuted (`verdict=not_found`), gap-free hypotheses scoring ≥ `--min-score` |
| `--min-score` | `FLOAT` | `0.7` | Minimum score threshold for `--auto-confirm` |
| `--actor` | `TEXT` | `None` | Reviewer identity recorded on auto-reviews |
| `-j`, `--concurrency` | `INT` | `None` | Parallel challenge worker count (defaults to `concurrency.agents`) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

### `corvus summaries`

Inspects cached method summaries, reuse counts, hot-method candidates, or triggers cascading invalidation of a flawed summary.

```bash
corvus summaries [OPTIONS]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--hot` | `FLAG` | `False` | List hot-method candidates in inverse topological order |
| `--superseded` | `FLAG` | `False` | Include superseded / disputed summaries |
| `--invalidate` | `SUMMARY_ID` | `None` | Invalidate one summary and cascade re-analysis of dependent units |
| `--reason` | `TEXT` | `manual invalidation` | Reason recorded for invalidation |
| `--actor` | `TEXT` | `cli` | Actor identity |
| `--force` | `FLAG` | `False` | Bypass the large-impact confirmation prompt (`summaries.invalidation_confirm_over`) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

## 4. Status, Review & Gaps: `status` / `show` / `review` / `gaps`

### `corvus status`

Prints run coverage, unit status breakdown, hypothesis review queue, and root-cause merged findings.

```bash
corvus status [-w WORKSPACE]
```

---

### `corvus show`

Displays the full call path, multi-agent audit trail, verbatim verified evidence, and verdict history for one hypothesis.

```bash
corvus show <HYP_ID> [-w WORKSPACE]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `HYP_ID` (positional, required) | `TEXT` | — | Hypothesis ID (e.g., `H-001`) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

### `corvus review`

Records a human verdict on a single hypothesis or launches the keyboard-driven interactive terminal review loop.

```bash
corvus review [HYP_ID] [OPTIONS]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `HYP_ID` (positional, optional) | `TEXT` | `None` | Hypothesis ID to judge; omit (without `-i`) to list the review queue |
| `--confirm` | `FLAG` | `False` | Confirm the hypothesis as a finding (blocked if open Gaps exist) |
| `--dismiss` | `FLAG` | `False` | Dismiss the hypothesis as a false positive |
| `--inconclusive` | `FLAG` | `False` | Mark as inconclusive / needs more evidence |
| `--reason` | `TEXT` | `None` | Audit justification for the verdict |
| `--need` | `TEXT` | `None` | Missing evidence description (used with `--inconclusive`) |
| `--severity` | `TEXT` | `None` | Override finding severity (`critical` / `high` / `medium` / `low` / `info`) |
| `--actor` | `TEXT` | `cli` | Reviewer identity |
| `-i`, `--interactive` | `FLAG` | `False` | Launch interactive keyboard review TUI |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

### `corvus gaps`

Lists unresolved evidence Gaps (including `missing_artifact` gaps), or explicitly waives/resolves them with a signed audit reason (unlocking `partial` units and score caps).

```bash
corvus gaps [OPTIONS]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--resolve` | `GAP_ID` (repeatable) | `None` | Resolve/waive specific gap ID(s) |
| `--resolve-all` | `FLAG` | `False` | Resolve all open gaps (or all matching `--unit` / `--hyp`) |
| `--unit` | `UNIT_ID` | `None` | Filter or resolve gaps belonging to one unit |
| `--hyp` | `HYP_ID` | `None` | Filter or resolve gaps blocking one hypothesis |
| `--reason` | `TEXT` | `None` | Mandatory audit reason when resolving gaps |
| `--actor` | `TEXT` | `cli` | Reviewer identity written to `gap_resolutions` |
| `--all` | `FLAG` | `False` | Include already-resolved gaps when listing |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

## 5. Workbench & Reports: `serve` / `graph` / `report`

### `corvus serve`

Starts the local live 4-view dual-graph web workbench bound to `127.0.0.1` (auto-syncs CLI database updates every 5 seconds).

```bash
corvus serve [--port 8765] [-w WORKSPACE]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--port` | `INT` | `8765` | Local HTTP port (`127.0.0.1`) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

### `corvus graph`

Exports the self-contained offline 4-view HTML workbench (`<run_dir>/reports/graph-rNNNN.html`).

```bash
corvus graph [-w WORKSPACE]
```

---

### `corvus report`

Exports the audit report for the current review revision (`<run_dir>/reports/report-rNNNN.md` or `.json`).

```bash
corvus report [--format md|json] [-w WORKSPACE]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `--format` | `TEXT` | `md` | Output format: `md` (Markdown) or `json` |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

## 6. Direct Queries, Broker Tools & Eval: `q` / `tool` / `eval`

### `corvus q`

Queries the built-in static index directly as JSON (not logged into `tool_calls`).

```bash
corvus q <OP> [ARGS...] [-w WORKSPACE]
```

| `OP` | Positional `ARGS` | Description |
|---|---|---|
| `symbol` | `<symbol>` | Look up a symbol definition (class/method/field, path & line range) |
| `callers` | `<symbol> [depth]` | Traverse incoming callers |
| `callees` | `<symbol> [depth]` | Traverse outgoing callees |
| `impls` | `<symbol>` | List implementations / overrides of an interface or base class |
| `entries` | `[kind]` | List indexed entry points |
| `sinks` | `[category]` | List indexed sink call sites |
| `mapper` | `<symbol>` | Inspect indexed MyBatis XML SQL statements (`${}` / `#{}`) |
| `filters` | `[category]` | List indexed security filters / interceptors / controls |
| `deps` | `[pattern]` | List build dependencies from `pom.xml`, Gradle, and materialized POMs |
| `config` | `[key]` | Query indexed `application*.yml`/`.properties`/`web.xml` settings |

---

### `corvus tool`

Invokes any `corvus-mcp` tool through the exact same `ToolBroker` policy engine used by agents (recorded with `attempt_ref=human`).

```bash
corvus tool <NAME.OP> [key=value ...] [-w WORKSPACE]

# Examples
corvus tool fs.grep pattern=executeQuery -w .corvus-audit
corvus tool fs.read_lines path=src/main/java/demo/Foo.java start_line=1 end_line=40 -w .corvus-audit
corvus tool decompile.find pattern=Chat2biTableController -w .corvus-audit
corvus tool yasa.call_graph target=OrderController.query depth=3 -w .corvus-audit
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `NAME.OP` (positional, required) | `TEXT` | — | Tool operation name (e.g., `fs.grep`, `fs.read_lines`, `q.symbol`, `decompile.class`, `yasa.call_graph`) |
| `ARGS` (positional, optional) | `KEY=VALUE` (multiple) | `None` | Key-value tool arguments (values parsed as JSON when valid, otherwise strings) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

### `corvus eval`

Runs automated skill benchmarks against the 4 bundled labelled fixture applications (`fixtures/`).

```bash
corvus eval [SKILL] [OPTIONS]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `SKILL` (positional, optional) | `TEXT` | `all` | Skill ID, comma-separated list, or `all` |
| `--adapter` | `TEXT` | `mock` | Adapter: `mock` \| `claude` \| `codex` |
| `--no-summaries` | `FLAG` | `False` | Disable hot-method summary reuse |
| `--compare` | `FLAG` | `False` | Also run a no-summary baseline and report token savings |
| `--fixtures` | `PATH` | `<repo>/fixtures` | Fixtures root directory |
| `--skills-dir` | `PATH` | `<repo>/skills` | Skills root directory |
| `--json` | `PATH` | `None` | Write JSON benchmark report to this path |

---

## 7. Skills & Toolchain Management: `skills` / `tools`

### `corvus skills list` / `corvus skills show`

| Command | Parameters | Description |
|---|---|---|
| `corvus skills list` | `--custom-dir PATH`, `-g`/`--group`/`--skills SELECTOR` (repeatable) | List all built-in and custom skills with `tier`, `tags`, version, unit mode, default severity, steps, and references; pass `--group` to preview any tier/tag/exclusion selector |
| `corvus skills show <SKILL_ID>` | `SKILL_ID` (required), `--custom-dir PATH` | Print one skill's `tier`, `tags`, required steps, confirmation/dismissal criteria, and reference docs |

---

### `corvus tools jdk`

Inspects, registers, or switches local JDK profiles (automatically unwraps macOS `.jdk/Contents/Home` bundles).

```bash
corvus tools jdk [TARGET] [--add-profile NAME=PATH ...] [-w WORKSPACE]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `TARGET` (positional, optional) | `TEXT` | `None` | JDK home path, registered profile name, or version tag to activate |
| `--add-profile` | `NAME=PATH` (repeatable) | `None` | Register a named JDK profile into `corvus.yaml` (`jdk.profiles`) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

### `corvus tools mvn`

Inspects, registers, or switches local Maven binaries, `settings.xml`, local M2/Gradle cache paths, and dependency auto-materialization settings.

```bash
corvus tools mvn [TARGET] [OPTIONS]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `TARGET` (positional, optional) | `TEXT` | `None` | Maven executable path, `MAVEN_HOME` directory, or registered profile name to activate |
| `--add-profile` | `NAME=PATH` (repeatable) | `None` | Register a named Maven profile into `corvus.yaml` (`maven.profiles`) |
| `--settings` | `PATH` | `None` | Set `maven.settings` (`settings.xml` path) |
| `--local-repo` | `PATH` | `None` | Set `maven.local_repo` (default `~/.m2/repository`) |
| `--gradle-cache` | `PATH` | `None` | Set `maven.gradle_cache` (default `~/.gradle/caches/modules-2/files-2.1`) |
| `--mode` | `TEXT` | `None` | Set `maven.mode`: `download` \| `local_only` \| `disabled` |
| `--max-auto-jars` | `INT` (≥ 0) | `None` | Set `maven.max_auto_jars` cap (default `5`) |
| `-w`, `--workspace` | `PATH` | auto | Run directory or workspace |

---

### `corvus tools yasa`

Installs, inspects, configures, and prepares [YASA-Engine (`yasamcp`)](https://github.com/antgroup/YASA-Engine) in the project-local hidden `.yasamcp/` directory and `<run_dir>/.yasa/` per-run isolated workspace. Running `corvus tools yasa` with no subcommand defaults to `status`.

```bash
corvus tools yasa [status|install|prepare|config|uninstall] [OPTIONS]
```

| Subcommand | Parameters | Description |
|---|---|---|
| `status` (default) | `-w`/`--workspace PATH` | Display resolved YASA mode, installation dir, binary/version, 4 native engines (`yasa`/`codegraph`/`ripgrep`/`scc`), discovered local binaries, and current run `.yasa/` cache status |
| `install` | `--home PATH`, `--force`, `--script-url TEXT`, `--local-script PATH` | Install `yasamcp` and native engines into `<project_root>/.yasamcp/` (passes `--skip-path`, normalizes `config.json`, and verifies all 4 engines) |
| `prepare` | `-w`/`--workspace PATH`, `--force`, `--auto-install` | Build or rebuild `<run_dir>/.yasa/` isolated cache (`src/` + `decompiled/`) for an existing workspace without re-running `init` |
| `config` | `--mode auto\|on\|off`, `--bin PATH`, `--home PATH`, `--auto-install`/`--no-auto-install`, `-w`/`--workspace PATH` | Persist `yasa` settings into `corvus.yaml` |
| `uninstall` | `--home PATH`, `-y`/`--yes` | Safely remove the `.yasamcp/` installation directory (refuses non-YASA directories) |

---

### `corvus tools doctor`

Checks health and versions of all external tools: `corvus`, built-in index, JDK, Maven, decompilers (Vineflower / CFR / `javap`), `yasa-mcp` (including 4 native engines), `git`, `claude`, and `codex`.

```bash
corvus tools doctor [-w WORKSPACE]
```
