> 🌐 语言 / Language: **中文** | [English](CLI-Reference-en)

# CLI 命令与参数详解

所有命令均通过 `-w` / `--workspace` 指定工作区目录（可以是具体某次运行目录 `run_001`，也可以是包含 `current` 指针的工作区根目录；省略时依次查找当前目录及 `./.corvus/current`）。

---

## 目录

- [1. 初始化与规划：`init` / `plan` / `units`](#1-初始化与规划init--plan--units)
- [2. 侦察、目标与约定：`recon` / `targets` / `conventions`](#2-侦察目标与约定recon--targets--conventions)
- [3. 调度执行与对抗盲审：`run` / `challenge` / `summaries`](#3-调度执行与对抗盲审run--challenge--summaries)
- [4. 状态查看、复核与缺口：`status` / `show` / `review` / `gaps`](#4-状态查看复核与缺口status--show--review--gaps)
- [5. 工作台与报告导出：`serve` / `graph` / `report`](#5-工作台与报告导出serve--graph--report)
- [6. 索引直查、工具代理与评测：`q` / `tool` / `eval`](#6-索引直查工具代理与评测q--tool--eval)
- [7. 技能与工具链管理：`skills` / `tools`](#7-技能与工具链管理skills--tools)

---

## 1. 初始化与规划：`init` / `plan` / `units`

### `corvus init`

冻结只读快照（源码仓库或独立 `.jar`/`.war`）、加载审计技能、构建静态索引、执行确定性预筛并写出 `corvus.yaml`。本步骤**完全不调用 LLM**。

```bash
corvus init <REPO_OR_ARCHIVE> [OPTIONS]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `REPO`（位置参数，必填） | `PATH` | — | 目标 Java 源码仓库目录，或独立 `.jar` / `.war` 归档文件 |
| `--commit` | `TEXT` | `None` | 仅 Git 仓库模式可用：指定要归档的 Git ref / commit（如 `HEAD~1`、`v1.2.0`） |
| `--skills` | `TEXT`（可重复） | `all` | 技能选择器：支持四档 `critical`/`high`/`medium`/`low`、场景预设 `fast`/`rce`/`injection`/`auth`/`config`、具体技能 ID（含 `id@version`）、`all`、逗号分隔/重复传入以及 `-` 排除语法（如 `critical,-deserialization`、`all,-auth`、`--skills=-auth`） |
| `-a`, `--artifact` | `PATH`（可重复） | `None` | 冻结附加的 `.jar`/`.war` 二进制制品。源码模式下第 1 个为 `app`、其余为 `dependency`（需要时自动反编译联合索引）；归档模式下全部为 `dependency` |
| `--decompiler` | `PATH` | `None` | 可选：显式指定 Vineflower 或 CFR 反编译器 `.jar` 路径（省略时自动按本机 JDK 版本向 `~/.corvus/tools/` 按需拉取并 SHA-256 校验，亦支持 `CORVUS_VINEFLOWER_JAR` / `CORVUS_CFR_JAR`） |
| `--decompiler-engine` | `TEXT` | `None` | 显式指定反编译引擎：`vineflower` 或 `cfr`（省略时根据 `--decompiler` 文件名自动识别） |
| `-p`, `--package` | `TEXT`（可重复） | `None` | 仅归档模式可用：限制只反编译指定 Java 包前缀（如 `-p com.acme`），适合 Shaded/Uber JAR |
| `--include-lib` | `TEXT`（可重复） | `None` | 仅归档模式可用：同时反编译 `BOOT-INF/lib` 或 `WEB-INF/lib` 中匹配通配符的嵌套业务 JAR（如 `--include-lib 'acme-*.jar'`） |
| `--jdk` | `TEXT` | `None` | 目标 JDK 根目录、macOS `.jdk` bundle、命名 profile 或版本号（如 `8`、`17`、`/path/to/jdk`） |
| `--mvn` | `TEXT` | `None` | 本地 Maven 可执行文件路径、`MAVEN_HOME` 目录或命名 profile |
| `--maven-settings` | `PATH` | `None` | 可选 Maven `settings.xml` 路径（用于私服镜像与认证配置） |
| `--maven-mode` | `TEXT` | `download` | 闭源业务依赖 JAR 物化策略：`download`（本地缓存优先+隔离下载）/ `local_only`（仅本地 `~/.m2` 与 `~/.gradle`）/ `disabled`（禁用） |
| `--yasa` / `--no-yasa` | `FLAG` | `None`（`auto`） | 显式开启（`mode=on`，缺失时可自动安装并构建缓存）或关闭（`mode=off`）YASA-MCP 语义图索引 |
| `--yasa-install` | `FLAG` | `False` | 未安装时自动安装 YASA-MCP 至项目隐藏目录 `.yasamcp/`（不可与 `--no-yasa` 同用） |
| `--yasa-home` | `PATH` | `None` | 自定义 YASA-MCP 安装目录（默认 `<project_root>/.yasamcp/`） |
| `--base` | `TEXT` | `None` | 增量审计基线运行目录，或传 `latest` 自动继承当前工作区上一次已出报告的运行 |
| `-w`, `--workspace` | `PATH` | `./.corvus` | 工作区根目录 |
| `--custom-dir` | `PATH` | `None` | 额外自定义 `SKILL.md` 技能目录 |
| `-c`, `--config` | `PATH` | `None` | 可选 `corvus.yaml` 模板路径（自动继承其中的 `targets.include`、`jdk`、`maven`、`yasa` 与 `tools.decompiler` 配置） |

---

### `corvus plan`

输出各技能的预筛单元统计、热点方法候选以及按 Agent 角色拆分的 Token 消耗（p50 / p90）与费用估算。支持通过 `--skills` 与 `--no-summaries` 按批次单独评估预算。

```bash
corvus plan [--skills SELECTOR] [--no-summaries] [--max-tokens N] [-w WORKSPACE]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--skills` | `TEXT`（可重复） | 全部已启用技能 | 按档位（`critical`/`high`/`medium`/`low`）、场景标签（`fast`/`rce`/`injection`/`auth`/`config`）、技能 ID 或 `-` 排除语法过滤评估范围（如 `critical,-deserialization`） |
| `--no-summaries` | `FLAG` | `False` | 按跳过热点方法摘要的方式估算计划与 Token（`summarize=0`） |
| `--max-tokens` | `INT`（≥ 0） | `corvus.yaml` 默认值（`20000000`） | 本次评估覆盖 `budget.max_tokens`（`0` 表示不限制） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或包含 `current` 的工作区 |

---

### `corvus units`

列出审计单元及其预筛裁决，或将某条被预筛排除的单元手工重新纳入审计队列。

```bash
corvus units [--skill SKILL_ID] [--status STATUS] [--include-excluded UNIT_ID] [-w WORKSPACE]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--skill` | `TEXT` | `None` | 按 `skill_id` 过滤单元 |
| `--status` | `TEXT` | `None` | 按状态过滤（如 `queued`、`complete`、`partial`、`not_applicable`、`skipped_budget`、`failed`） |
| `--include-excluded` | `UNIT_ID` | `None` | 强制把指定被预筛排除的单元重新置为 `applicable=True` 并重新入队 |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

## 2. 侦察、目标与约定：`recon` / `targets` / `conventions`

### `corvus recon`

执行 3 阶段闭环侦察：
1. **Phase 1**：识别技术栈、项目约定候选、按需挂载技能 `references/`、提炼 `discovery_rules` 并检测缺失的闭源业务依赖 `missing_dependency_jars`；
2. **Phase 2**：按三级策略安全物化业务依赖 JAR、护栏校验规则、`src/ + decompiled/` 联合重索引与增量预筛；
3. **Phase 3**：生成确定性覆盖率异常报告并执行 `recon_audit` 补漏（含空壳 Starter 的二级传递子模块拉取）。

终端交互模式下以单行滚动条实时展示阶段、工具调用计数与流式进度。

```bash
corvus recon [OPTIONS]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--adapter` | `TEXT` | `mock` | Agent 适配器：`mock` \| `claude` \| `codex` |
| `--model` | `TEXT` | `None` | 覆盖 `--adapter` 的模型名（留空使用对应 CLI 默认模型） |
| `--no-audit` | `FLAG` | `False` | 跳过 Phase 3 覆盖率异常对账与补漏 |
| `--maven-mode` | `TEXT` | `None` | 本次 Recon 临时覆盖 `maven.mode`：`download` \| `local_only` \| `disabled` |
| `--no-fetch-deps` | `FLAG` | `False` | 禁用本次 Recon 的依赖 JAR 自动拉取/物化（等价于 `--maven-mode disabled`） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

### `corvus targets list` / `corvus targets add`

管理索引与侦察发现的审计目标（入口 `entry`、危险点 `sink`、配置项 `config`）。

#### `corvus targets list`

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--kind` | `TEXT` | `None` | 按目标类型过滤：`entry` \| `sink` \| `config` |
| `--source` | `TEXT` | `None` | 按发现来源过滤：`index` \| `recon_rule` \| `recon_audit` \| `recon` \| `fallback` \| `user` \| `prefilter` |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

#### `corvus targets add`

手工追加指定符号为审计目标，自动持久化到 `corvus.yaml` 的 `targets.include` 并增量生成预筛单元。

```bash
corvus targets add <SYMBOL> [--kind sink|entry|config] [--skill SKILL_ID] [--reason TEXT] [-w WORKSPACE]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `SYMBOL`（位置参数，必填） | `TEXT` | — | 已索引的 Java 符号（如 `com.acme.Foo#bar` 或 `java:com.acme.Foo#bar`） |
| `--kind` | `TEXT` | `sink` | 目标类型：`sink` \| `entry` \| `config` |
| `--skill` | `TEXT` | `None` | 将该目标绑定到指定已启用 `skill_id` |
| `--reason` | `TEXT` | `""` | 手工纳入的备注说明 |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

### `corvus conventions`

审阅、设置或确认项目约定与激活的技能参考文档（`references/*.md`）；当所有必需约定确认后，运行状态推进至 `ready`，解锁 `corvus run`。

```bash
corvus conventions [OPTIONS]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--set` | `KEY=VALUE`（可重复） | `None` | 手工设置并立即确认一条用户级项目约定（如 `--set tenant.column=tenant_id`） |
| `--confirm-all` | `FLAG` | `False` | 批量确认所有 `proposed` 状态的约定候选 |
| `--accept-inherited` | `FLAG` | `False` | 批量确认增量审计中未变更的继承约定 |
| `--ref` | `SKILL:REF_PATH`（可重复） | `None` | 手工挂载某技能的参考文档（如 `--ref sql-injection:references/mybatis-sqli.md`） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

## 3. 调度执行与对抗盲审：`run` / `challenge` / `summaries`

### `corvus run`

运行多 Agent 黑板调度器（支持热点方法摘要复用 `Summarize`、单元深度审计 `Analyze`、跨文件补证 `Followup`、异构盲审 `Challenge`、租约续期、校验失败重试及 80%/100% 预算刹车）。

```bash
corvus run [OPTIONS]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--adapter` | `TEXT` | `mock` | 主分析适配器（用于 `analyze` / `summarize` / `followup` / `recon`）：`mock` \| `claude` \| `codex` |
| `--challenge-adapter` | `TEXT` | `mock` | 盲审对抗适配器：`mock` \| `codex` \| `claude` |
| `--model` | `TEXT` | `None` | 覆盖 `--adapter` 的模型名（省略使用 CLI 默认模型） |
| `--challenge-model` | `TEXT` | `None` | 覆盖 `--challenge-adapter` 的模型名 |
| `--skills` | `TEXT`（可重复） | 全部已启用技能 | 分批执行过滤器（支持档位/场景标签/技能 ID/`-` 排除语法）；仅领取所选技能的任务，进度条与预算刹车同步收敛到当前批次，结果合并写入同一 `run.db` |
| `--no-summaries` | `FLAG` | `False` | 跳过热点方法 `summarize` 阶段直接进入 `analyze`（自动绕过历史遗留的 `summarize` 依赖阻塞，适合大项目快扫） |
| `-j`, `--concurrency` | `INT`（≥ 1） | `corvus.yaml` 配置（默认 `2`） | 覆盖本次运行的并发 Agent 工作线程数 |
| `--max-tokens` | `INT`（≥ 0） | `corvus.yaml` 配置（默认 `20000000`） | 覆盖本次运行的运行时 Token 预算上限（`0` 表示不限制；Prompt Cache 读已按 `0.1x` 成本权重折算） |
| `--retry-skipped` | `FLAG` | `False` | 将当前所选技能中被预算刹车标为 `skipped_budget` 的单元及其 `cancelled` 任务恢复为 `pending` 重新入队（配合 `--no-summaries` 时不会复活已取消的 `summarize` 任务） |
| `--accept-plan` | `FLAG` | `False` | 当 `corvus plan` 预估 Token 超出 `budget.max_tokens` 时强制放行 |
| `--resume` | `FLAG` | `False` | 崩溃/中断恢复：回收过期租约任务并从断点继续执行 |
| `--no-challenge` | `FLAG` | `False` | 跳过调度器内置的盲审阶段（后续仍可用 `corvus challenge` 事后补跑） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

### `corvus challenge`

对已有假设单独执行上下文隔离的盲审对抗（Challenge Agent 仅见假设陈述与已校验证据摘录，主动通过 `corvus-mcp` 检索拦截器、白名单等反证），并支持按盲审结果自动化初筛复核。

```bash
corvus challenge [OPTIONS]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--adapter` | `TEXT` | `codex` | 盲审引擎：`codex` \| `claude` \| `mock` |
| `--model` | `TEXT` | `None` | 指定盲审模型名（留空使用 CLI 默认模型） |
| `--binary` | `PATH` | `None` | 自定义盲审 CLI 二进制路径 |
| `--hyp` | `HYP_ID`（可重复） | `None` | 仅对指定假设 ID 运行盲审（省略则覆盖全部未盲审假设） |
| `--rerun` | `FLAG` | `False` | 对已有盲审记录的假设强制重跑盲审 |
| `--auto-dismiss` | `FLAG` | `False` | 自动驳回被有效源码/配置反证推翻（`verdict=refuted`）的假设 |
| `--auto-confirm` | `FLAG` | `False` | 自动确认经独立检索未发现反证（`verdict=not_found`）、无未决 `Gap` 且得分 ≥ `--min-score` 的假设 |
| `--min-score` | `FLOAT` | `0.7` | 配合 `--auto-confirm` 使用的最低假设得分阈值 |
| `--actor` | `TEXT` | `None` | 自动复核记录写入审计日志的评审者标识 |
| `-j`, `--concurrency` | `INT` | `None` | 并发盲审工作线程数（默认取 `corvus.yaml` 的 `concurrency.agents`） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

### `corvus summaries`

查看热点方法摘要、复用次数，或对有问题的摘要发起级联作废（自动触发依赖该摘要的下游单元重审）。

```bash
corvus summaries [OPTIONS]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--hot` | `FLAG` | `False` | 按逆拓扑序展示被多条路径共享的热点方法候选 |
| `--superseded` | `FLAG` | `False` | 列表中包含已作废 / 存在争议的历史摘要 |
| `--invalidate` | `SUMMARY_ID` | `None` | 作废指定方法摘要并级联重排受影响下游单元 |
| `--reason` | `TEXT` | `manual invalidation` | 作废原因说明 |
| `--actor` | `TEXT` | `cli` | 操作者标识 |
| `--force` | `FLAG` | `False` | 受影响单元数超过 `summaries.invalidation_confirm_over`（默认 20）时跳过确认提示 |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

## 4. 状态查看、复核与缺口：`status` / `show` / `review` / `gaps`

### `corvus status`

汇总展示当前运行的单元覆盖率、状态分布、待复核假设队列及按根因合并后的漏洞 Findings。

```bash
corvus status [-w WORKSPACE]
```

---

### `corvus show`

打印单条假设的完整调用路径、多 Agent 探索轨迹、所有已校验证据原文及历史裁决记录。

```bash
corvus show <HYP_ID> [-w WORKSPACE]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `HYP_ID`（位置参数，必填） | `TEXT` | — | 假设 ID（如 `H-001`） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

### `corvus review`

单条命令行裁决假设，或进入键盘驱动的终端交互式复核循环（TUI）。

```bash
corvus review [HYP_ID] [OPTIONS]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `HYP_ID`（位置参数，可选） | `TEXT` | `None` | 要裁决的假设 ID；省略且不带 `-i` 时列出待复核队列 |
| `--confirm` | `FLAG` | `False` | 确认漏洞成立（若存在未关闭 `Gap` 会被闸门阻断） |
| `--dismiss` | `FLAG` | `False` | 驳回误报假设 |
| `--inconclusive` | `FLAG` | `False` | 标记为证据不足/待定（可配合 `--need` 补充缺口） |
| `--reason` | `TEXT` | `None` | 裁决理由（记入不可变审计流） |
| `--need` | `TEXT` | `None` | 配合 `--inconclusive` 记录缺失的证据描述 |
| `--severity` | `TEXT` | `None` | 覆盖确认漏洞的严重级别（`critical` / `high` / `medium` / `low` / `info`） |
| `--actor` | `TEXT` | `cli` | 复核人标识 |
| `-i`, `--interactive` | `FLAG` | `False` | 启动终端键盘交互式复核界面 |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

### `corvus gaps`

列出未关闭的证据缺口（`Gap`，含缺失依赖制品 `missing_artifact`、运行时配置未知等），或通过带签名理由显式关闭/豁免缺口（解锁 `partial` 单元与评分封顶）。

```bash
corvus gaps [OPTIONS]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--resolve` | `GAP_ID`（可重复） | `None` | 关闭/豁免指定缺口 ID |
| `--resolve-all` | `FLAG` | `False` | 关闭全部未决缺口（或关闭 `--unit` / `--hyp` 过滤范围内的全部缺口） |
| `--unit` | `UNIT_ID` | `None` | 按审计单元过滤或批量处置缺口 |
| `--hyp` | `HYP_ID` | `None` | 按假设 ID 过滤或批量处置缺口 |
| `--reason` | `TEXT` | `None` | 处置缺口时**必填**的审计理由 |
| `--actor` | `TEXT` | `cli` | 记入 `gap_resolutions` 表的审批人标识 |
| `--all` | `FLAG` | `False` | 列表视图同时展示已关闭的历史缺口 |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

## 5. 工作台与报告导出：`serve` / `graph` / `report`

### `corvus serve`

启动本地实时 4 视图双图交互工作台（绑定 `127.0.0.1`，支持实时查看探索图、路径图、在线复核并每 5 秒自动同步 CLI 状态变更）。

```bash
corvus serve [--port 8765] [-w WORKSPACE]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--port` | `INT` | `8765` | 本地 HTTP 监听端口（绑定 `127.0.0.1`） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

### `corvus graph`

导出离线单文件 HTML 4 视图工作台（`<run_dir>/reports/graph-rNNNN.html`），无需后端服务即可直接发给团队成员用浏览器打开。

```bash
corvus graph [-w WORKSPACE]
```

---

### `corvus report`

按当前复核修订版导出结构化安全审计报告（`<run_dir>/reports/report-rNNNN.md` 或 `.json`）。

```bash
corvus report [--format md|json] [-w WORKSPACE]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--format` | `TEXT` | `md` | 输出格式：`md`（Markdown）或 `json`（结构化 JSON） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

## 6. 索引直查、工具代理与评测：`q` / `tool` / `eval`

### `corvus q`

直接查询内置静态索引（不写入 `tool_calls` 审计日志，输出格式化 JSON，适合人工快速排查）。

```bash
corvus q <OP> [ARGS...] [-w WORKSPACE]
```

| `OP` | 位置参数 `ARGS` | 说明 |
|---|---|---|
| `symbol` | `<symbol>` | 查询符号定义（类/方法/字段/路径与行号） |
| `callers` | `<symbol> [depth]` | 向上追踪调用者（默认深度见索引配置） |
| `callees` | `<symbol> [depth]` | 向下追踪被调用方法 |
| `impls` | `<symbol>` | 查询接口/抽象类的实现类与重写方法 |
| `entries` | `[kind]` | 列出所有识别到的入口点（可选按类型过滤） |
| `sinks` | `[category]` | 列出所有识别到的危险 Sink 调用点 |
| `mapper` | `<symbol>` | 查询 MyBatis Mapper SQL 语句（含 `${}`/`#{}`） |
| `filters` | `[category]` | 列出安全过滤器/拦截器/控制类 |
| `deps` | `[pattern]` | 列出 `pom.xml` / Gradle / 物化 POM 中的构建依赖 |
| `config` | `[key]` | 查询 `application*.yml`/`.properties`/`web.xml` 配置项 |

---

### `corvus tool`

通过与 Agent 完全相同的 `ToolBroker` 策略通道手工调用任意 `corvus-mcp` 工具（记为 `attempt_ref=human` 并做路径/作用域策略校验）。

```bash
corvus tool <NAME.OP> [key=value ...] [-w WORKSPACE]

# 示例
corvus tool fs.grep pattern=executeQuery -w .corvus-audit
corvus tool fs.read_lines path=src/main/java/demo/Foo.java start_line=1 end_line=40 -w .corvus-audit
corvus tool decompile.find pattern=Chat2biTableController -w .corvus-audit
corvus tool yasa.call_graph target=OrderController.query depth=3 -w .corvus-audit
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `NAME.OP`（位置参数，必填） | `TEXT` | — | 工具操作名（如 `fs.grep`、`fs.read_lines`、`q.symbol`、`decompile.class`、`yasa.call_graph`） |
| `ARGS`（位置参数，可选） | `KEY=VALUE`（多个） | `None` | 传给工具的键值参数（值按 JSON 解析，解析失败时按字符串处理） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

### `corvus eval`

在内置 4 套标注基准夹具（`fixtures/`）上运行技能评测基准，检验召回率、精确率与方法摘要 Token 节省效果。

```bash
corvus eval [SKILL] [OPTIONS]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `SKILL`（位置参数，可选） | `TEXT` | `all` | 技能 ID、逗号分隔列表或 `all` |
| `--adapter` | `TEXT` | `mock` | 评测适配器：`mock` \| `claude` \| `codex` |
| `--no-summaries` | `FLAG` | `False` | 关闭热点方法摘要复用 |
| `--compare` | `FLAG` | `False` | 同时跑一遍无摘要基线并对比 Token 节省比例 |
| `--fixtures` | `PATH` | `<repo>/fixtures` | 夹具根目录 |
| `--skills-dir` | `PATH` | `<repo>/skills` | 技能根目录 |
| `--json` | `PATH` | `None` | 将评测报告 JSON 写入指定文件 |

---

## 7. 技能与工具链管理：`skills` / `tools`

### `corvus skills list` / `corvus skills show`

| 命令 | 参数 | 说明 |
|---|---|---|
| `corvus skills list` | `--custom-dir PATH`，`-g`/`--group`/`--skills SELECTOR`（可重复） | 列出所有内置及自定义审计技能的 ID、档位（`tier`）、场景标签（`tags`）、版本、模式、默认级别、步骤数与参考文档；支持用 `--group` 预览任意分组/排除选择器命中结果 |
| `corvus skills show <SKILL_ID>` | `SKILL_ID`（必填），`--custom-dir PATH` | 展示单个技能的档位、标签、必答步骤、确认/排除裁决标准与参考文档清单 |

---

### `corvus tools jdk`

查看、注册或切换本机多 JDK Profile（自动识别 macOS `.jdk` 目录下的 `Contents/Home`）。

```bash
corvus tools jdk [TARGET] [--add-profile NAME=PATH ...] [-w WORKSPACE]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `TARGET`（位置参数，可选） | `TEXT` | `None` | 要激活的 JDK 目录、已注册 profile 名或版本号 |
| `--add-profile` | `NAME=PATH`（可重复） | `None` | 向 `corvus.yaml` 的 `jdk.profiles` 注册命名 JDK（如 `--add-profile 8=/path/to/jdk8`） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区（省略时尝试读取当前目录 `corvus.yaml`） |

---

### `corvus tools mvn`

查看、注册或切换本地 Maven 可执行文件、`settings.xml`、本地仓库/Gradle 缓存及闭源依赖自动物化策略。

```bash
corvus tools mvn [TARGET] [OPTIONS]
```

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `TARGET`（位置参数，可选） | `TEXT` | `None` | 要激活的 `mvn` 路径、`MAVEN_HOME` 目录或已注册 profile 名 |
| `--add-profile` | `NAME=PATH`（可重复） | `None` | 向 `corvus.yaml` 的 `maven.profiles` 注册命名 Maven（如 `--add-profile m39=/opt/maven-3.9.6`） |
| `--settings` | `PATH` | `None` | 写入 `maven.settings`（自定义 `settings.xml`） |
| `--local-repo` | `PATH` | `None` | 写入 `maven.local_repo`（默认 `~/.m2/repository`） |
| `--gradle-cache` | `PATH` | `None` | 写入 `maven.gradle_cache`（默认 `~/.gradle/caches/modules-2/files-2.1`） |
| `--mode` | `TEXT` | `None` | 设置依赖物化模式：`download` \| `local_only` \| `disabled` |
| `--max-auto-jars` | `INT`（≥ 0） | `None` | 设置单次 Recon 自动物化依赖 JAR 数量上限（默认 `5`） |
| `-w`, `--workspace` | `PATH` | 自动发现 | 运行目录或工作区 |

---

### `corvus tools yasa`

管理 [YASA-Engine (`yasamcp`)](https://github.com/antgroup/YASA-Engine) 在项目隐藏目录 `.yasamcp/` 下的安装与单批次隔离缓存 `<run_dir>/.yasa/`。无子命令直接执行 `corvus tools yasa` 等同于 `status`。

```bash
corvus tools yasa [status|install|prepare|config|uninstall] [OPTIONS]
```

| 子命令 | 参数 | 说明 |
|---|---|---|
| `status`（默认） | `-w`/`--workspace PATH` | 查看当前 YASA 模式、安装目录、版本号、4 个原生引擎（`yasa`/`codegraph`/`ripgrep`/`scc`）状态、本地探测结果及当前 run 的 `.yasa/` 缓存状态 |
| `install` | `--home PATH`, `--force`, `--script-url TEXT`, `--local-script PATH` | 一键将 `yasamcp` 及 4 个原生引擎安装到 `<project_root>/.yasamcp/`（默认 `--skip-path` 不改 shell 配置，自动规范化 `config.json` 并校验 4 引擎） |
| `prepare` | `-w`/`--workspace PATH`, `--force`, `--auto-install` | 为已有工作区构建/重建 `<run_dir>/.yasa/` 隔离缓存（同步索引 `src/` + `decompiled/`），无需重跑 `corvus init` |
| `config` | `--mode auto\|on\|off`, `--bin PATH`, `--home PATH`, `--auto-install`/`--no-auto-install`, `-w`/`--workspace PATH` | 修改并保存 `corvus.yaml` 中的 `yasa` 配置 |
| `uninstall` | `--home PATH`, `-y`/`--yes` | 安全删除 `.yasamcp/` 安装目录（带目录标记护栏，拒绝删除非 YASA 目录） |

---

### `corvus tools doctor`

一站式体检外部工具链状态：`corvus` 版本、内置索引、JDK、Maven、反编译器（Vineflower / CFR / `javap`）、`yasa-mcp`（含 4 原生引擎）、`git`、`claude`、`codex`。

```bash
corvus tools doctor [-w WORKSPACE]
```
