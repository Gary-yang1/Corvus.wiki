# Corvus User Manual / 使用手册

> **Corvus** 是一个基于只读源码快照、追加写 SQLite WAL 黑板（`run.db`）、可热插拔 Markdown 审计技能（`SKILL.md`）、租约受控 MCP 工具代理（`corvus-mcp`）与异构盲审对抗（Blind Challenge）的 Java 代码安全审计框架。
>
> **Corvus** is an evidence-checked, multi-agent Java security auditing framework built around immutable source snapshots, an append-only SQLite WAL blackboard (`run.db`), Markdown Audit Skills (`SKILL.md`), lease-bound MCP tool brokering (`corvus-mcp`), heterogeneous blind challenge review, and a 4-view dual-graph workbench.

---

## 🌐 选择语言 / Choose Language

| 中文使用手册 | English User Guide | 内容说明 / Topics |
|---|---|---|
| [🚀 快速入门与工作流](Quick-Start-zh) | [🚀 Quick Start & Workflows](Quick-Start-en) | 安装配置、YASA-MCP 语义调用图集成、源码仓库审计、薄壳仓库 / Maven & Gradle 闭源依赖自动物化、独立 JAR/WAR 审计、增量审计 |
| [📖 CLI 命令与参数详解](CLI-Reference-zh) | [📖 CLI Commands & Parameters](CLI-Reference-en) | 全部 `corvus` 命令与子命令（含 `corvus tools yasa`）的参数类型、默认值、语义及实战示例 |
| [⚙️ 配置文件与环境变量](Configuration-zh) | [⚙️ Configuration & Env Vars](Configuration-en) | `corvus.yaml` 完整字段说明、多 JDK / Maven / YASA-MCP 配置、凭据引用护栏、环境变量及 `corvus-mcp` 工具清单（含 9 个 `yasa.*` 工具） |
| [🧩 审计技能、工作台与 FAQ](Skills-and-Workbench-zh) | [🧩 Skills, Workbench & FAQ](Skills-and-Workbench-en) | 15 个内置审计技能（4 档分级、5 组场景预设与排除语法）、自定义 `SKILL.md`、4 视图工作台与 FAQ |

---

## 核心设计原则 / Core Design Principles

1. **证据先于结论（Evidence-Checked Verdicts）**：大模型不能直接“盖章”下结论；确定性校验引擎会逐字校验每条源码/配置摘录（含 SHA-256 校验）、`tool_call_id` 溯源与必答步骤完整度，任何未关闭的 `Gap` 都会阻断确认。
2. **零目标构建执行（Zero Target Code Execution）**：索引与依赖解析绝不执行目标仓库的 `mvn compile`、`build.gradle` 或目标字节码；闭源业务依赖 JAR 仅通过静态坐标提取 + 本地缓存优先 + 空临时目录隔离 `mvn dependency:get -Dtransitive=false` 安全物化。
3. **跨快照与反编译统一索引 + YASA-MCP 语义调用图（Unified `src/` + `decompiled/` Indexing & YASA-MCP）**：支持源码仓库、闭源 Starter 依赖 JAR/传递子模块，以及独立 Plain JAR / Spring Boot Fat JAR / Java EE WAR 直接审计；可选整合 Ant Group [YASA-Engine (`yasamcp`)](https://github.com/antgroup/YASA-Engine) 经 `corvus-mcp` 代理提供 9 个只读 UAST/CodeGraph 查询工具与纯增量未闭合边回灌（严格遵守 `ADR-002` 与 `ADR-007`）。
4. **自包含与隔离存储（Self-Contained & Isolated Workspace）**：所有快照、索引、工具调用审计日志、反编译产物、运行态 YASA 缓存（`<run_dir>/.yasa/`）与报告均保存在工作区目录（默认 `./.corvus/run_NNNN/`）中；YASA 本体默认安装在项目代码路径下的隐藏目录 `.yasamcp/`（自动 `.gitignore`）。
