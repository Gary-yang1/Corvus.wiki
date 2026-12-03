> 🌐 语言 / Language: **中文** | [English](Quick-Start-en)

# 快速入门与典型审计工作流

本文档介绍 Corvus 的安装准备、工作区目录布局以及 4 种最常见的 Java 安全审计场景。

---

## 1. 环境要求与安装

- **Python**：`3.11+`
- **Git**：用于仓库快照归档（`git archive`）
- **本地 LLM CLI（实际审计时至少安装其一）**：
  - 主审计 Agent：[Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code)（`claude` 在 `PATH` 中并完成登录）
  - 异构盲审对抗（可选）：[Codex CLI](https://github.com/openai/codex)（`codex` 在 `PATH` 中并完成登录）
- **反编译工具与 JDK / Maven（审计 `.jar`/`.war` 或闭源依赖 JAR 时需要）**：
  - JDK（推荐 JDK 17+ 运行反编译器，支持多 JDK Profile 切换）
  - [Vineflower](https://github.com/Vineflower/vineflower) 或 [CFR](https://www.benf.org/other/cfr/) 反编译器 JAR
  - 本地 Maven（`mvn`，用于 `maven.mode=download` 时安全隔离下载缺失业务依赖 JAR）

```bash
git clone https://github.com/Gary-yang1/Corvus.git
cd Corvus
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# 检查本机工具链就绪状态（git / claude / codex / jdk / maven / decompiler）
corvus tools doctor
```

---

## 2. 工作区目录结构

所有运行状态均自包含在 `--workspace`（简写 `-w`，默认 `./.corvus`）中，不污染全局环境：

```text
<workspace>/
├── current                     # 当前激活的运行目录名（如 run_001）
└── run_001/
    ├── corvus.yaml             # 本次运行的完整配置快照
    ├── run.db                  # 追加写 SQLite WAL 黑板数据库
    ├── discovery_rules.json    # Recon 发现并经护栏校验的项目级规则
    ├── materialized_deps.json  # Recon 自动物化的闭源业务依赖 JAR 清单
    ├── src/                    # 只读源码快照（或归档模式解包反编译源码）
    ├── artifacts/              # 只读内容寻址二进制制品（JAR/WAR）
    ├── decompiled/             # 只读反编译产物（按引擎与 SHA-256 隔离）
    ├── skills/                 # 本次运行冻结的 SKILL.md 快照
    ├── toolcalls/              # 大体积 MCP 工具输出落盘目录
    └── reports/                # 导出的 report-rNNNN.md / .json 与 graph-rNNNN.html
```

> 若需彻底清空重置某次工作区，直接删除工作区目录（`rm -rf <workspace>`）即可。

---

## 3. 典型工作流

### 场景 A：零成本快速体验（内置样例 + Mock 模式）

```bash
# 1. 初始化内置样例仓库
corvus init examples/sample -w .corvus-demo

# 2. 查看预筛单元分布与 Token 预算评估（p50 / p90）
corvus plan -w .corvus-demo

# 3. 确认 tenant-idor 技能所需的项目约定，解锁运行闸门
corvus conventions \
  --set tenant.identity_source=MemberContext#tenantId \
  --set tenant.column=tenant_id \
  --confirm-all -w .corvus-demo

# 4. 使用内置 Mock 适配器跑通完整调度流水线
corvus run --adapter mock -w .corvus-demo

# 5. 启动 4 视图本地交互工作台（http://127.0.0.1:8765）
corvus serve --port 8765 -w .corvus-demo
```

---

### 场景 B：标准 Java 源码仓库审计（含 3 阶段 Recon）

```bash
# 1. 初始化目标仓库（--skills 支持指定单个、多个、逗号分隔或 all）
corvus init /path/to/java-repo \
  --skills sql-injection,cmd-injection,auth-bypass-bfla \
  -w .corvus-audit

# 2. 运行 3 阶段 Recon（框架识别与规则发现 -> 校验与重索引 -> 覆盖率盲区对账）
corvus recon --adapter claude -w .corvus-audit

# 3. 检查发现的目标与预筛成本
corvus targets list -w .corvus-audit
corvus plan -w .corvus-audit

# 4. 如有自研危险封装未自动覆盖，可手工追加目标
corvus targets add com.acme.DbUtil#rawQuery \
  --kind sink --skill sql-injection \
  --reason "自研 JDBC 封装" -w .corvus-audit

# 5. 确认 Recon 提议的项目约定
corvus conventions --confirm-all -w .corvus-audit

# 6. 启动多 Agent 审计
#    方案 1：单模型快速审计（跳过盲审）
corvus run --adapter claude --no-challenge -w .corvus-audit

#    方案 2：主审计 + 异构盲审对抗（推荐高准确度场景）
corvus run \
  --adapter claude --model sonnet \
  --challenge-adapter codex --challenge-model gpt-5.4 \
  -w .corvus-audit

#    注：如果中途中断，可带 --resume 恢复过期租约继续执行；
#        如果预估超出预算但确认继续，可附加 --accept-plan。
```

---

### 场景 C：薄壳示例仓库 / 闭源 Starter 依赖（Maven & Gradle 自动物化）

当审计对象是“示例壳 / 启动壳”仓库（仓库本身只有极少 Java 文件，真实业务 Controller/Service/SQL 执行逻辑封在闭源 Maven/Gradle 依赖 JAR 中，例如 `jimureport-example` 依赖 `jimuchatbi-spring-boot4-starter`，或聚合 Starter 再传递依赖 `*-core`）时：

1. 准备一份公共配置模板 `corvus.yaml`（设置 JDK、Maven 与反编译器）：

```yaml
jdk:
  home: /path/to/jdk17
maven:
  bin: /path/to/mvn          # 可省略，默认使用 PATH 中的 mvn
  settings: ~/.m2/settings.xml
  mode: download             # download（默认）| local_only | disabled
  max_auto_jars: 5
tools:
  decompiler:
    engines: [vineflower, cfr]
    vineflower_jar: /path/to/vineflower.jar
```

2. 以源码模式初始化并执行 Recon：

```bash
corvus init /path/to/thin-wrapper-repo \
  -c corvus.yaml \
  --skills sql-injection,cmd-injection \
  -w .corvus-thin

corvus recon --adapter claude -w .corvus-thin
```

**Corvus 在 Recon 阶段会自动完成：**
- **Phase 1**：Recon Agent 检查目录树与 `pom.xml` / `build.gradle(.kts)` / `gradle.properties` / `libs.versions.toml`，识别缺失的闭源业务 Starter 坐标并输出 `missing_dependency_jars`。
- **Phase 2**：静态护栏拦截通用框架与非法坐标后，按 **Tier 1 (`~/.m2/repository`) → Tier 2 (`~/.gradle/caches/modules-2/files-2.1`) → Tier 3 (空临时目录隔离 `mvn dependency:get -Dtransitive=false`)** 获取 JAR，反编译写入只读 `<run_dir>/decompiled/`，并对 `src/ + decompiled/` 执行统一联合索引与增量预筛。
- **Phase 3**：若已物化的 Starter 为空壳（外部类 ≤ 3）或声明了未物化的二级自研传递子模块（如 `biz-starter` → `biz-core`），覆盖率异常报告会自动列出二级业务子模块并由 `recon_audit` 触发第二跳拉取与索引；任何无法拉取或加密失败的类都会显式记录 `missing_artifact` Gap，绝不静默遗漏。

> 如果你手头已经有现成的依赖 JAR，也可在 `init` 时直接附带：`corvus init /path/to/repo --artifact /path/to/biz-starter.jar --decompiler /path/to/vineflower.jar -w .corvus-thin`。

---

### 场景 D：无源码独立 JAR / WAR 归档直接审计

Corvus 原生识别 **Plain JAR**、**Spring Boot Fat JAR**（`BOOT-INF/classes` + `BOOT-INF/lib`）与 **Java EE WAR**（`WEB-INF/classes` + `WEB-INF/web.xml` + `WEB-INF/lib`）：

```bash
# 直接审计 Spring Boot Fat JAR 或普通 JAR
corvus init /path/to/app.jar \
  --decompiler /path/to/vineflower.jar \
  --jdk /path/to/jdk-17 \
  --skills all \
  -w .corvus-jar

# Shaded / Uber JAR：仅反编译业务包前缀，避免索引无关三方库
corvus init /path/to/shaded.jar \
  --decompiler /path/to/vineflower.jar \
  -p com.acme -p com.partner \
  -w .corvus-shaded

# 多模块 Fat JAR / WAR：同时反编译 BOOT-INF/lib 或 WEB-INF/lib 中匹配通配符的内部业务子模块
corvus init /path/to/portal.war \
  --decompiler /path/to/vineflower.jar \
  --include-lib 'acme-*.jar' \
  -w .corvus-portal
```

---

### 场景 E：事后盲审、人工复核、缺口处置与增量复测

```bash
# 1. 对尚未盲审的假设单独运行异构盲审（支持自动驳回被反证假设、自动确认高分无缺口假设）
corvus challenge \
  --adapter codex --model gpt-5.4 \
  --auto-dismiss --auto-confirm --min-score 0.75 \
  -w .corvus-audit

# 2. 查看总体覆盖率、待复核假设与合并后漏洞
corvus status -w .corvus-audit

# 3. 查看单条假设完整证据链，或进入终端交互式复核
corvus show H-001 -w .corvus-audit
corvus review --interactive -w .corvus-audit

# 4. 检查并按需签字豁免/关闭未决缺口（Gap）
corvus gaps -w .corvus-audit
corvus gaps --resolve-all --reason "确认生产环境前置网关已拦截" -w .corvus-audit

# 5. 导出离线单文件 4 视图工作台与 Markdown / JSON 报告
corvus graph -w .corvus-audit
corvus report -w .corvus-audit
corvus report --format json -w .corvus-audit

# 6. 代码迭代后做增量复测（复用未变更文件的摘要、证据与人工裁决；要求基线运行已导出报告）
corvus init /path/to/java-repo --skills sql-injection --base latest -w .corvus-audit
```
