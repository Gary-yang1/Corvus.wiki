> 🌐 Language / 语言: [中文](Configuration-zh) | **English**

# Configuration (`corvus.yaml`), Environment Variables & MCP Tools

Every `corvus init` generates a self-contained configuration snapshot at `<workspace>/run_NNNN/corvus.yaml`. You can also maintain a shared template file and inherit its `jdk`, `maven`, `yasa`, `tools.decompiler`, and `targets.include` settings via `corvus init <target> -c /path/to/corvus.yaml`.

---

## 1. Full Annotated `corvus.yaml` Schema

```yaml
source:
  repo: /path/to/java-repo
  commit: ""                     # Git commit / ref (empty = snapshot working tree)
  scope:
    include:
      - "**/src/main/**"
      - "**/pom.xml"
      - "**/build.gradle"
      - "**/build.gradle.kts"
      - "**/settings.gradle"
      - "**/settings.gradle.kts"
      - "**/gradle.properties"
      - "**/libs.versions.toml"
      - "**/application*.yml"
      - "**/application*.yaml"
      - "**/application*.properties"
      - "**/bootstrap*.yml"
      - "**/bootstrap*.yaml"
      - "**/bootstrap*.properties"
    exclude:
      - "**/src/test/**"
      - "**/generated/**"

base_run: null                   # Baseline run dir for incremental audits (populated by --base)

jdk:
  home: null                     # Direct JDK home directory (auto-unwraps macOS .jdk bundles)
  version: null                  # Optional version tag
  active: "17"                   # Active named profile key
  profiles:
    "8": /Library/Java/JavaVirtualMachines/temurin-8.jdk
    "17": /Library/Java/JavaVirtualMachines/temurin-17.jdk

maven:
  bin: null                      # Explicit mvn executable path (resolved automatically if null)
  home: null                     # Explicit MAVEN_HOME directory
  settings: ~/.m2/settings.xml   # Custom settings.xml for private repos / mirrors
  local_repo: ~/.m2/repository   # Local Maven cache (Tier 1)
  gradle_cache: ~/.gradle/caches/modules-2/files-2.1   # Local Gradle cache (Tier 2)
  active: null                   # Active named Maven profile key
  profiles:
    corp: /opt/apache-maven-3.9.6/bin/mvn
  mode: download                 # download (default) | local_only | disabled
  max_auto_jars: 5               # Cumulative cap of auto-materialized JARs across Recon Phase 2 + 3

yasa:
  mode: auto                     # auto (enable when installed) | on | off
  bin: null                      # Explicit yasamcp executable path (auto-discovered if null)
  home: null                     # Installation dir (default <project_root>/.yasamcp/)
  tools_dir: null                # Native engines dir (default <home>/tools)
  auto_install: false            # Auto-install into .yasamcp/ if missing when mode=on
  include_decompiled: true       # Also stage in-scope decompiled/*.java files into <run_dir>/.yasa/workspace/
  init_timeout_s: 600            # Timeout (seconds) for `yasamcp init`
  call_timeout_s: 30             # Per-query MCP timeout (seconds)

artifacts:                       # Extra binary JAR/WAR artifacts (populated by --artifact)
  - path: /path/to/extra-dep.jar
    role: dependency             # app | dependency
    in_scope: true

skills:
  enabled:
    - sql-injection@1.0.0
    - cmd-injection@1.0.0
  custom_dir: null               # Optional custom SKILL.md directory

targets:
  auto: true
  sources: [index]
  include:                       # Manually pinned targets (also updated by `corvus targets add`)
    - symbol: com.acme.DbUtil#rawQuery
      kind: sink                 # sink | entry | config
      skill: sql-injection
      reason: "Custom JDBC SQL execution helper"

conventions: {}                  # Project convention key/value entries

prefilter:
  enabled: true
  closure_depth: 12              # Static call-graph closure expansion depth
  ranker:
    enabled: false
    model: claude-haiku-5-5

summaries:
  enabled: true                  # Enable bottom-up hot-method summary reuse
  hot_threshold: 3               # Methods shared by >= N units qualify as hot methods
  challenge_threshold: 10        # Reuse count triggering mandatory blind Challenge on a summary
  invalidation_confirm_over: 20  # Require confirmation when summary invalidation impacts > N units

incremental:
  max_age_days: 90               # Max age of an incremental baseline run
  max_chain: 5                   # Max chained incremental hops

tools:
  per_attempt:
    max_calls: 60                # Max corvus-mcp tool calls per agent attempt
    max_tool_seconds: 300        # Max cumulative tool wall-clock time per attempt (seconds)
  decompiler:
    engines: [vineflower, cfr]
    vineflower_jar: /path/to/vineflower.jar   # Optional: auto-provisions pinned 1.10.1 (SHA-256 verified) into ~/.corvus/tools/
    cfr_jar: /path/to/cfr.jar                 # Optional: auto-provisions pinned 0.152 on JDK 8 into ~/.corvus/tools/
    jdk: "17"                    # Optional per-tool JDK override (e.g., app JDK 8, decompiler JDK 17)

agents:
  recon:     { adapter: claude, model: "", timeout_s: 600 }
  ranker:    { adapter: claude, model: "", timeout_s: 600 }
  summarize: { adapter: claude, model: "", timeout_s: 600 }
  analyze:   { adapter: claude, model: "", timeout_s: 600 }
  followup:  { adapter: claude, model: "", timeout_s: 600 }
  challenge: { adapter: codex,  model: "", timeout_s: 600 }
  verify:    { adapter: mock,   model: "", timeout_s: 600 }

pricing: {}                      # Optional custom per-model pricing for `corvus plan`

budget:
  max_tokens: 20000000           # Total token budget (80% triggers wind-down; 100% hard stop)
  max_hours: 6                   # Maximum scheduler wall-clock runtime (hours)

concurrency:
  agents: 2                      # Concurrent agent worker threads
  tool_prepare: 1                # Concurrent tool preparation workers
```

---

## 2. Resolution Precedence

### JDK Precedence (Highest to Lowest)
1. Explicit CLI `--jdk`
2. `tools.<tool>.jdk` / `tools.<tool>.java_home` (e.g., pinning `decompiler` to JDK 17)
3. `jdk.home`
4. `jdk.profiles[jdk.active]` or `jdk.profiles[jdk.version]`
5. `CORVUS_JAVA_HOME` → `JAVA_HOME`
6. `java` / `javap` / `javac` on `PATH`

### Maven Precedence (Highest to Lowest)
1. Explicit CLI `--mvn`
2. `maven.bin` / `maven.home`
3. `maven.profiles[maven.active]`
4. `CORVUS_MVN` → `MAVEN_HOME` → `M2_HOME`
5. `mvn` on `PATH`

### YASA-MCP Precedence (Highest to Lowest)
1. Explicit CLI (`--yasa`/`--no-yasa`, `--yasa-home`, `--yasa-install`)
2. `yasa.*` (or legacy `tools.yasa.*`) in `corvus.yaml`
3. Environment variables (`CORVUS_YASA_BIN`, `CORVUS_YASA_HOME`, `YASA_MCP_HOME`, `YASA_MCP_BIN_DIR`)
4. Project-local hidden directory `<project_root>/.yasamcp/yasamcp-cli/yasamcp` → `<cwd>/.yasamcp/...` → `~/.yasamcp/...` → `yasamcp` on `PATH`

> Dependency JAR resolution always follows **Tier 1 (`local_repo`) → Tier 2 (`gradle_cache`) → Tier 3 (isolated empty-dir `mvn dependency:get`)**. `maven.mode: local_only` stops after Tier 2; `maven.mode: disabled` skips resolution altogether and records an explicit `missing_artifact` Gap whenever Recon requests a missing business dependency.

---

## 3. Credential Reference Guardrail

`load_config()` and `save_config()` enforce `check_credentials()`: **plaintext secrets are forbidden** in any `credential_ref`, `key_ref`, or `*.login.ref` field. Only safe indirection prefixes are accepted:

- `keychain:<entry>`
- `env:<ENV_VAR_NAME>`
- `file:<path>`

Any plaintext value fails immediately with a `ValueError`.

---

## 4. Environment Variables

| Variable | Scope | Description |
|---|---|---|
| `CORVUS_TOOLS_DIR` | Tool Cache | Local cache directory for auto-provisioned decompiler JARs (default `~/.corvus/tools`) |
| `CORVUS_VINEFLOWER_JAR` | Decompiler | Path to Vineflower `.jar` (auto-discovered when `--decompiler` is omitted) |
| `CORVUS_CFR_JAR` | Decompiler | Path to CFR `.jar` |
| `CORVUS_JAVA_HOME` | JDK | Default JDK home taking precedence over `JAVA_HOME` |
| `JAVA_HOME` | JDK | Fallback JDK home |
| `CORVUS_MVN` | Maven | `mvn` binary or directory taking precedence over `MAVEN_HOME`/`PATH` |
| `MAVEN_HOME` / `M2_HOME` | Maven | Fallback Maven installation directory |
| `CORVUS_MVN_SETTINGS` | Maven | Default Maven `settings.xml` path |
| `CORVUS_M2_REPO` | Local Cache | Override default `~/.m2/repository` |
| `CORVUS_GRADLE_CACHE` | Local Cache | Override default `~/.gradle/caches/modules-2/files-2.1` |
| `GRADLE_USER_HOME` | Local Cache | Used to derive `<GRADLE_USER_HOME>/caches/modules-2/files-2.1` when `CORVUS_GRADLE_CACHE` is unset |
| `CORVUS_YASA_HOME` | YASA-MCP | Override default `<project_root>/.yasamcp` installation home |
| `YASA_MCP_HOME` | YASA-MCP | Fallback YASA-MCP home directory |
| `CORVUS_YASA_BIN` | YASA-MCP | Explicit path to the `yasamcp` executable |
| `YASA_MCP_BIN_DIR` | YASA-MCP | Explicit path to native engine binaries (`yasa`, `codegraph`, `ripgrep`, `scc`) |
| `CORVUS_RUN_DIR` | Internal (MCP) | Injected by scheduler for `corvus-mcp` subprocesses (do not set manually) |
| `CORVUS_ATTEMPT_TOKEN` | Internal (MCP) | Per-attempt lease token injected by scheduler (do not set manually) |

---

## 5. `corvus-mcp` Controlled Tool Surface

When invoking `claude` or `codex` CLIs, Corvus disables native shell/file tools and routes all code reading and index queries through `corvus-mcp` with strict path/scope enforcement, SHA-256 digests, and full `tool_call_id` audit trails:

| Operation | Category | Description |
|---|---|---|
| `fs.read_lines` | File Read | Read a 1-based inclusive line range from `src/` or registered in-scope `decompiled/` files |
| `fs.grep` | Text Search | Literal text search across `src/` and registered in-scope `decompiled/` files (supports `path` & `glob`) |
| `q.symbol` | Symbol Query | Look up a symbol definition, file path, line range, and signature |
| `q.callers` | Call Graph | Traverse incoming call edges (with optional `depth`) |
| `q.callees` | Call Graph | Traverse outgoing call edges (with optional `depth`) |
| `q.impls` | Type Hierarchy | List implementations / overrides of an interface or base class |
| `q.entries` | Entry Points | List indexed HTTP/Servlet/Filter/WebSocket/Netty/GraphQL/Struts2/MQ/RPC entries |
| `q.sinks` | Sink Sites | List indexed dangerous sink call sites and callers |
| `q.mapper` | MyBatis | Inspect indexed MyBatis XML SQL statements (`${}` vs `#{}`) |
| `q.filters` | Controls | List indexed security filters, interceptors, and auth guards |
| `q.deps` | Dependencies | Query build dependencies from `pom.xml`, Gradle, and materialized POMs |
| `q.config` | Configuration | Query `application*.yml`/`.properties`/`web.xml` entries |
| `decompile.class` | On-Demand Decompile | Exposed only when binary artifacts are registered: decompile one class and read line ranges |
| `decompile.find` | Binary Search | Search class names across all registered artifacts (including nested JARs) and decompiled sources |
| `decompile.bytecode` | Disassembly | Disassemble a class or single method with `javap -c -p` using the active JDK |
| `yasa.search_symbol` | YASA-MCP (Optional) | Unified UAST symbol search across classes, methods, interfaces, and files |
| `yasa.class_info` | YASA-MCP (Optional) | Inspect class definitions, hierarchy, and method signatures |
| `yasa.function` | YASA-MCP (Optional) | Locate function/method definitions and source bodies |
| `yasa.file_search` | YASA-MCP (Optional) | Ripgrep-backed keyword/regex search across staged `src/` + `decompiled/` |
| `yasa.api` | YASA-MCP (Optional) | Find endpoint/API handler implementations by route or name |
| `yasa.callees` | YASA-MCP (Optional) | Resolve callee target(s) at a call site (`get_function_by_call`) |
| `yasa.callers` | YASA-MCP (Optional) | Find callers / references pointing to a function (`get_reference_by_function`) |
| `yasa.call_graph` | YASA-MCP (Optional) | Traverse multi-hop call graphs with `depth` and `maxcallees` |
| `yasa.imports` | YASA-MCP (Optional) | Inspect file import statements (`get_import_by_file`) |

> All 9 `yasa.*` operations are registered automatically only when `yasa.mode != off` and `<run_dir>/.yasa/` is prepared (`ready`). `project_path` is strictly bound server-side (forbidden from agent inputs), host paths are stripped back to snapshot-relative paths, results are cached per index generation, and `yasa.*` operations are excluded from `NEGATIVE_PROOF_OPS` (`ADR-002`).
