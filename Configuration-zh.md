> 🌐 语言 / Language: **中文** | [English](Configuration-en)

# 配置文件（`corvus.yaml`）、环境变量与 MCP 工具参考

每次执行 `corvus init` 都会在 `<workspace>/run_NNNN/corvus.yaml` 生成该次运行的完整配置快照；你也可以维护一份公共模板文件，并在初始化时通过 `-c /path/to/corvus.yaml` 继承其中的 `jdk`、`maven`、`yasa`、`tools.decompiler` 与 `targets.include`。

---

## 1. `corvus.yaml` 完整示例与字段详解

```yaml
source:
  repo: /path/to/java-repo
  commit: ""                     # Git commit / tag（为空则快照当前工作区）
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

base_run: null                   # 增量审计基线运行目录（由 --base 写入）

jdk:
  home: null                     # 直接指定 JDK 根目录（支持 macOS .jdk bundle）
  version: null                  # 版本标签
  active: "17"                   # 激活的命名 profile
  profiles:
    "8": /Library/Java/JavaVirtualMachines/temurin-8.jdk
    "17": /Library/Java/JavaVirtualMachines/temurin-17.jdk

maven:
  bin: null                      # mvn 可执行文件路径（为空时按优先级自动解析）
  home: null                     # MAVEN_HOME 目录
  settings: ~/.m2/settings.xml   # 私服镜像 / 认证 settings.xml
  local_repo: ~/.m2/repository   # 本地 Maven 仓库（Tier 1）
  gradle_cache: ~/.gradle/caches/modules-2/files-2.1   # 本地 Gradle 缓存（Tier 2）
  active: null                   # 激活的命名 Maven profile
  profiles:
    corp: /opt/apache-maven-3.9.6/bin/mvn
  mode: download                 # download（默认）| local_only | disabled
  max_auto_jars: 5               # 单次 Recon（Phase 2 + Phase 3 合计）最多自动物化 JAR 数

yasa:
  mode: auto                     # auto（检测到已安装即启用）| on | off
  bin: null                      # 显式 yasamcp 可执行文件路径（为空时自动探测）
  home: null                     # 安装根目录（默认 <project_root>/.yasamcp/）
  tools_dir: null                # 原生引擎目录（默认 <home>/tools）
  auto_install: false            # mode=on 且缺失时是否允许自动安装到 .yasamcp/
  include_decompiled: true       # 是否将 in_scope 的 decompiled/*.java 一并纳入 YASA 索引
  init_timeout_s: 600            # yasamcp init 超时时间（秒）
  call_timeout_s: 30             # 单次 MCP 查询超时时间（秒）

artifacts:                       # 附加二进制制品（由 --artifact 写入）
  - path: /path/to/extra-dep.jar
    role: dependency             # app | dependency
    in_scope: true

skills:
  enabled:
    - sql-injection@1.0.0
    - cmd-injection@1.0.0
  custom_dir: null               # 自定义 SKILL.md 根目录

targets:
  auto: true
  sources: [index]
  include:                       # 手工追加的必审目标（也可通过 corvus targets add 写入）
    - symbol: com.acme.DbUtil#rawQuery
      kind: sink                 # sink | entry | config
      skill: sql-injection
      reason: "自研 JDBC SQL 执行封装"

conventions: {}                  # 项目约定键值

prefilter:
  enabled: true
  closure_depth: 12              # 静态调用图闭包展开深度
  ranker:
    enabled: false
    model: claude-haiku-5-5

summaries:
  enabled: true                  # 是否启用热点方法摘要自底向上复用
  hot_threshold: 3               # 被 >= N 个单元共享的方法纳入热点摘要
  challenge_threshold: 10        # 高复用摘要强制盲审阈值
  invalidation_confirm_over: 20  # 作废摘要影响单元超过该数时要求确认（--force 可跳过）

incremental:
  max_age_days: 90               # 增量基线最大有效天数
  max_chain: 5                   # 连续增量链最大长度

tools:
  per_attempt:
    max_calls: 60                # 单次 Agent Attempt 最多调用 MCP 工具次数
    max_tool_seconds: 300        # 单次 Attempt 累计工具耗时上限（秒）
  decompiler:
    engines: [vineflower, cfr]
    vineflower_jar: /path/to/vineflower.jar   # 可省略：按需自动拉取官方 1.10.1（SHA-256 校验）至 ~/.corvus/tools/
    cfr_jar: /path/to/cfr.jar                 # 可省略：JDK 8 环境按需自动拉取官方 0.152 至 ~/.corvus/tools/
    jdk: "17"                    # 可单独为反编译器指定 JDK（例如目标用 JDK 8，反编译用 JDK 17）

agents:
  recon:     { adapter: claude, model: "", timeout_s: 600 }
  ranker:    { adapter: claude, model: "", timeout_s: 600 }
  summarize: { adapter: claude, model: "", timeout_s: 600 }
  analyze:   { adapter: claude, model: "", timeout_s: 600 }
  followup:  { adapter: claude, model: "", timeout_s: 600 }
  challenge: { adapter: codex,  model: "", timeout_s: 600 }
  verify:    { adapter: mock,   model: "", timeout_s: 600 }

pricing: {}                      # 可选自定义模型单价（用于 corvus plan 费用估算）

budget:
  max_tokens: 20000000           # Token 总预算（达 80% 触发 wind-down 停止新领任务，100% 强制终止）
  max_hours: 6                   # 最大运行时长（小时）

concurrency:
  agents: 2                      # 并发 Agent 工作线程数
  tool_prepare: 1                # 工具准备并发数
```

---

## 2. 配置优先级规则

### JDK 解析优先级（由高到低）
1. CLI 显式 `--jdk`
2. `tools.<tool>.jdk` / `tools.<tool>.java_home`（如仅对反编译器指定 JDK 17）
3. `jdk.home`
4. `jdk.profiles[jdk.active]` 或 `jdk.profiles[jdk.version]`
5. 环境变量 `CORVUS_JAVA_HOME` → `JAVA_HOME`
6. 系统 `PATH` 中的 `java` / `javap` / `javac`

### Maven 解析优先级（由高到低）
1. CLI 显式 `--mvn`
2. `maven.bin` / `maven.home`
3. `maven.profiles[maven.active]`
4. 环境变量 `CORVUS_MVN` → `MAVEN_HOME` → `M2_HOME`
5. 系统 `PATH` 中的 `mvn`

### YASA-MCP 解析优先级（由高到低）
1. CLI 显式参数（`--yasa`/`--no-yasa`、`--yasa-home`、`--yasa-install`）
2. `corvus.yaml` 中的 `yasa.*`（同时向下兼容 `tools.yasa.*`）
3. 环境变量（`CORVUS_YASA_BIN`、`CORVUS_YASA_HOME`、`YASA_MCP_HOME`、`YASA_MCP_BIN_DIR`）
4. 项目代码路径隐藏目录 `<project_root>/.yasamcp/yasamcp-cli/yasamcp` → `<cwd>/.yasamcp/...` → `~/.yasamcp/...` → 系统 `PATH` 中的 `yasamcp`

> 依赖物化三级查找顺序固定为：**Tier 1 (`local_repo`) → Tier 2 (`gradle_cache`) → Tier 3 (隔离 `mvn dependency:get`)**。当 `maven.mode` 为 `local_only` 时不执行 Tier 3；为 `disabled` 时完全跳过自动物化并记录 `missing_artifact` Gap。

---

## 3. 安全凭据引用护栏

Corvus 在加载与保存 `corvus.yaml` 时强制执行 `check_credentials()` 校验：**任何 `credential_ref`、`key_ref` 或 `*.login.ref` 字段严禁写入明文密码/Token**，只允许以下三种安全引用前缀：

- `keychain:<entry>`
- `env:<ENV_VAR_NAME>`
- `file:<path>`

若检测到明文值，`load_config` / `save_config` 将立即拒绝并报错退出。

---

## 4. 环境变量一览

| 环境变量 | 作用域 | 说明 |
|---|---|---|
| `CORVUS_TOOLS_DIR` | 反编译器缓存 | 自动按需拉取反编译器 JAR 的本地缓存目录（默认 `~/.corvus/tools`） |
| `CORVUS_VINEFLOWER_JAR` | 反编译器 | Vineflower 反编译器 `.jar` 路径（未传 `--decompiler` 时自动发现） |
| `CORVUS_CFR_JAR` | 反编译器 | CFR 反编译器 `.jar` 路径 |
| `CORVUS_JAVA_HOME` | JDK | 优先于 `JAVA_HOME` 的默认 JDK 根目录 |
| `JAVA_HOME` | JDK | 兜底 JDK 根目录 |
| `CORVUS_MVN` | Maven | 优先于 `MAVEN_HOME`/`PATH` 的 `mvn` 可执行路径或目录 |
| `MAVEN_HOME` / `M2_HOME` | Maven | 兜底 Maven 安装目录 |
| `CORVUS_MVN_SETTINGS` | Maven | 默认 Maven `settings.xml` 路径 |
| `CORVUS_M2_REPO` | 本地缓存 | 覆盖默认 `~/.m2/repository` |
| `CORVUS_GRADLE_CACHE` | 本地缓存 | 覆盖默认 `~/.gradle/caches/modules-2/files-2.1` |
| `GRADLE_USER_HOME` | 本地缓存 | 未设 `CORVUS_GRADLE_CACHE` 时用于拼接 `<GRADLE_USER_HOME>/caches/modules-2/files-2.1` |
| `CORVUS_YASA_HOME` | YASA-MCP | 覆盖默认 `<project_root>/.yasamcp` 安装目录 |
| `YASA_MCP_HOME` | YASA-MCP | 兜底 YASA-MCP 安装根目录 |
| `CORVUS_YASA_BIN` | YASA-MCP | 显式指定 `yasamcp` 可执行文件路径 |
| `YASA_MCP_BIN_DIR` | YASA-MCP | 显式指定原生引擎目录（`yasa` / `codegraph` / `ripgrep` / `scc`） |
| `CORVUS_RUN_DIR` | 内部（MCP） | 调度器注入给 `corvus-mcp` 子进程的运行目录（无需手工设置） |
| `CORVUS_ATTEMPT_TOKEN` | 内部（MCP） | 调度器签发的单次 Attempt 租约令牌（无需手工设置） |

---

## 5. `corvus-mcp` 受控工具集

调度器在拉起 `claude` / `codex` CLI 时会禁用其原生 Shell 与任意文件读取工具，强制所有代码阅读与索引检索经过 `corvus-mcp`（每笔调用均记录 `tool_call_id`、参数规范化串、耗时与 SHA-256 摘要，并自动受路径/作用域隔离保护）：

| 工具名 | 类别 | 说明 |
|---|---|---|
| `fs.read_lines` | 文件读取 | 按 1-based 闭区间读取 `src/` 或已注册 `decompiled/` 中的源码行 |
| `fs.grep` | 文本检索 | 在 `src/` 与已注册 `decompiled/` 中进行精确字面检索（支持 `path` 与 `glob` 过滤） |
| `q.symbol` | 符号查询 | 按符号 ID 查询类/方法/字段定义、位置与签名 |
| `q.callers` | 调用图 | 查询上游调用者（支持指定 `depth`） |
| `q.callees` | 调用图 | 查询下游被调用方法（支持指定 `depth`） |
| `q.impls` | 类型层次 | 查询接口或抽象类的实现类与重写方法 |
| `q.entries` | 入口点 | 列出已索引的所有 Web/RPC/MQ/Filter/Servlet/WebSocket/GraphQL 等入口 |
| `q.sinks` | 危险点 | 列出已索引的所有 Sink 调用点及调用者 |
| `q.mapper` | MyBatis | 查询 MyBatis XML SQL 映射及 `${}` / `#{}` 参数用法 |
| `q.filters` | 安全控制 | 列出安全过滤器、拦截器与鉴权配置类 |
| `q.deps` | 依赖清单 | 查询 `pom.xml` / Gradle / 物化 POM 中的构建依赖坐标与版本 |
| `q.config` | 应用配置 | 查询 `application*.yml`/`.properties`/`web.xml` 配置键值 |
| `decompile.class` | 二进制按需反编译 | 仅在存在已注册二进制制品时暴露：按需反编译单个 `.class` 并返回只读行号内容 |
| `decompile.find` | 二进制类搜索 | 在已注册制品（含嵌套 JAR）及反编译产物中按类名子串/通配符搜索 |
| `decompile.bytecode` | 字节码反汇编 | 使用绑定 JDK 的 `javap -c -p` 反汇编指定类或方法 |
| `yasa.search_symbol` | YASA-MCP（可选） | 跨类/方法/接口/文件的 UAST 统一语义符号搜索 |
| `yasa.class_info` | YASA-MCP（可选） | 查询类定义、继承层次与方法签名 |
| `yasa.function` | YASA-MCP（可选） | 按方法名/文件定位方法定义与完整源码 |
| `yasa.file_search` | YASA-MCP（可选） | 基于 ripgrep 在 `src/` + `decompiled/` 中进行关键词/正则检索 |
| `yasa.api` | YASA-MCP（可选） | 按路由或名称定位 API 入口处理器 |
| `yasa.callees` | YASA-MCP（可选） | 解析具体调用点指向的被调方法（`get_function_by_call`） |
| `yasa.callers` | YASA-MCP（可选） | 反向查找某方法的所有调用点与引用（`get_reference_by_function`） |
| `yasa.call_graph` | YASA-MCP（可选） | 多跳调用图查询（支持 `depth` 与 `maxcallees`） |
| `yasa.imports` | YASA-MCP（可选） | 查询指定文件的导入与依赖声明（`get_import_by_file`） |

> 上述 9 个 `yasa.*` 工具仅在 `yasa.mode != off` 且当前批次 `<run_dir>/.yasa/` 缓存就绪（`ready`）时自动注册。服务端硬绑定 `project_path`（禁止 LLM 传入）、结果自动脱敏为快照相对路径、按索引代际缓存，且 `yasa.*` 严禁进入 `NEGATIVE_PROOF_OPS`（遵守 `ADR-002`）。
