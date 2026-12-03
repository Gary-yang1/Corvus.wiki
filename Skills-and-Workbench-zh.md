> 🌐 语言 / Language: **中文** | [English](Skills-and-Workbench-en)

# 审计技能、工作台指南与常见问题（FAQ）

---

## 1. 15 个内置审计技能一览与分组体系

使用 `corvus skills list` 查看所有可用技能及其分级与标签（可用 `corvus skills list --group fast` 预览任意选择器命中结果），使用 `corvus skills show <skill_id>` 查看每个技能的详细必答步骤与裁决标准。

| Skill ID | 档位 (`tier`) | 场景标签 (`tags`) | 版本 | 单元模式 (`unit_mode`) | 默认级别 | 必答步骤数 | 必需约定 | 细分参考文档 (`references/`) | 覆盖漏洞范围 |
|---|---|---|---|---|---|---:|---|---|---|
| `cmd-injection` | `critical` | `rce, injection, fast` | 1.0.0 | `sink` | `critical` | 4 | 无 | — | `Runtime.exec`、`ProcessBuilder`、Commons Exec 等 OS 命令注入 / RCE |
| `sql-injection` | `critical` | `injection, fast` | 1.0.0 | `sink` | `critical` | 4 | 无 | `mybatis-sqli.md` | MyBatis `${}`、JDBC `Statement`/动态 `prepareStatement`、`JdbcTemplate`、JPA/Hibernate、MyBatis-Plus `apply`/`last`/`inSql` |
| `expression-injection` | `critical` | `rce, injection, fast` | 1.0.0 | `sink` | `critical` | 4 | 无 | — | SpEL、OGNL、MVEL、Groovy、`ScriptEngine`、Velocity、FreeMarker、Bean Validation EL、JEXL、Commons Text |
| `jndi-jdbc-injection` | `critical` | `rce, injection, fast` | 1.0.0 | `sink` | `critical` | 4 | 无 | `jdbc-rce-drivers.md` | `InitialContext`/`JndiTemplate` JNDI 注入，MySQL/H2/PostgreSQL/Derby/DB2 恶意 JDBC URL 注入 |
| `deserialization` | `critical` | `rce` | 1.2.0 | `sink` | `critical` | 4 | 无 | `fastjson-autotype.md`, `jdk-readobject.md` | `ObjectInputStream`、`XMLDecoder`、Fastjson/Fastjson2、Jackson 多态反序列化、SnakeYAML、Hessian、XStream、Kryo |
| `auth-bypass-bfla` | `high` | `auth` | 1.0.0 | `entry` | `high` | 4 | 无 | `spring-shiro-jwt-bypass.md` | 认证绕过、垂直越权（BFLA）、Spring Security / Shiro / Filter 路径匹配绕过、JWT 验签缺陷 |
| `path-traversal-file` | `high` | `fast` | 1.0.0 | `sink` | `high` | 4 | 无 | — | 任意文件读写/删除、路径穿越、`MultipartFile#transferTo` 文件上传、ZipSlip 解压穿越 |
| `ssrf` | `high` | `fast` | 1.0.0 | `sink` | `high` | 4 | 无 | — | `URL`、`HttpClient`、`OkHttp`、`RestTemplate`、`WebClient`、`Jsoup`、Hutool `HttpUtil`（含内网/元数据与重定向绕过） |
| `xxe` | `high` | `injection, fast` | 1.0.0 | `sink` | `high` | 4 | 无 | `java-xml-parsers.md` | DOM、SAX、StAX、`Transformer`、`Validator`、dom4j、JDOM、JAXB `Unmarshaller`、`XMLReader` |
| `ldap-xpath-nosql-injection` | `high` | `injection` | 1.0.0 | `sink` | `high` | 4 | 无 | — | LDAP `DirContext`/`LdapTemplate`、XPath、MongoDB `Document.parse`/`BasicQuery`、Redis Lua 注入 |
| `spring-config-exposure` | `high` | `config, fast` | 1.0.0 | `config` | `high` | 3 | 无 | — | Actuator（`heapdump`/`env`/`jolokia`/`gateway`）、H2 Console、Druid、Swagger、通配符 CORS+Credentials、`web.xml` |
| `tenant-idor` | `medium` | `auth` | 1.2.0 | `entry` | `high` | 4 | `tenant.identity_source`, `tenant.column` | `mybatis-plus-tenant.md` | 多租户水平越权读取、缺失 `tenant_id` 隔离条件 |
| `dependency-cve-reachability` | `medium` | `config, fast` | 1.0.0 | `config` | `high` | 3 | 无 | `high-risk-java-cves.md` | 高危依赖组件 CVE 版本与源码/配置可达性联动核查（兼容 Maven/Gradle/JAR/WAR） |
| `xss-open-redirect` | `medium` | — | 1.0.0 | `sink` | `medium` | 4 | 无 | — | 反射型 XSS（`getWriter`）、开放重定向（`sendRedirect`/`RedirectView`）、CRLF 响应头注入 |
| `crypto-secrets` | `low` | `config` | 1.0.0 | `sink` | `high` | 3 | 无 | — | `application*.yml`/`.properties` 硬编码密钥、弱加密/弱哈希（`AES/ECB`/`DES`/`MD5`）、JWT 弱密钥、不安全 TLS 校验 |

### 1.1 四档分组、场景预设与 `-` 排除语法

`--skills` 在 `corvus init`、`corvus plan`、`corvus run` 与 `corvus skills list --group` 中共享同一套选择器解析引擎（并兼容历史冻结工作区）：

- **四档严重度分级（`tier`，互斥全覆盖）**：
  - `critical`（5 个）：高杀伤力 RCE 与核心数据库注入
  - `high`（6 个）：高危认证绕过、文件穿越、SSRF、XXE、LDAP/NoSQL 注入、Spring 危险配置暴露
  - `medium`（3 个）：租户越权（IDOR）、高危依赖 CVE 可达性、XSS/开放重定向
  - `low`（1 个）：硬编码密钥与弱密码学
- **5 组场景预设（`tags`，按需叠加）**：
  - `fast`（9 个）：高信噪比快扫包（自动跳过大规模入口枚举类 `auth-bypass-bfla` / `tenant-idor` 与易爆量 `deserialization`）
  - `rce`（4 个）：命令注入、表达式注入、JNDI/JDBC 注入、反序列化
  - `injection`（6 个）：全套注入类（SQL / 命令 / 表达式 / JNDI-JDBC / XXE / LDAP-XPath-NoSQL）
  - `auth`（2 个）：认证绕过 / BFLA 与多租户 IDOR
  - `config`（3 个）：Spring 暴露面、高危依赖 CVE、硬编码密钥与弱加密
- **混用与 `-` 排除语法**：
  - 逗号分隔或重复传参：`--skills critical,high` 或 `--skills rce --skills ssrf`
  - 减号排除：`--skills critical,-deserialization`、`--skills all,-auth,-low`
  - 纯排除（隐式从 `all` 起步，推荐用 `=` 避免被 shell 当成短选项）：`--skills=-auth,-low`
  - 大项目分批跑推荐：一次 `init` + `recon` 后，通过 `corvus run --skills <批次> --no-summaries --resume -j 4` 分批执行，结果自动累加至同一个 `run.db`。

---

## 2. 编写自定义审计技能（Skill-as-Markdown）

新增一类漏洞审计无需改动核心引擎，只需创建目录 `<custom_dir>/<your-skill-id>/SKILL.md`（可附带 `references/*.md`）：

1. **YAML Frontmatter 契约**：
   - `id`、`version`、`title`、`severity_default`、`tier`（可选：`critical`/`high`/`medium`/`low`）、`tags`（可选列表，如 `[rce, fast]`）
   - `unit_mode`：`sink`（从危险调用点向上切片）| `entry`（从业务入口点向下分析）| `config`（配置与组件级核查）
   - `requires_conventions` / `optional_conventions`（可选）
   - `prefilter`：声明内置预筛策略、Sink 分类、关键词兜底正则等
   - `required_steps`：定义每条审计单元必须逐项回答并举证的步骤列表（`id`、`title`、`ask`、`accepts`）
   - `confirm_when` / `dismiss_when`：明确确认与排除裁决标准
   - `graph_columns`：配置工作台 4 列路径图的展示列映射
2. **Markdown 分角色正文**：编写 `## Recon`、`## Summarize`、`## Analyze`、`## Challenge`、`## Verify` 五个小节，每个 Agent 角色只看到自己对应的章节，避免上下文污染。
3. **挂载使用**：
   ```bash
   corvus skills list --custom-dir ./my-skills
   corvus init /path/to/repo --custom-dir ./my-skills --skills my-custom-skill -w .corvus-custom
   ```

---

## 3. 4 视图双图交互工作台（`corvus serve` / `corvus graph`）

运行 `corvus serve --port 8765 -w <workspace>` 后访问 `http://127.0.0.1:8765`（或使用 `corvus graph` 导出离线单文件 HTML）：

1. **01 Setup & Gate（配置与闸门）**：查看冻结技能、确认/编辑项目约定、调整 Token 预算与前置配置状态。
2. **02 Agent Monitor（多 Agent 探索与尝试图）**：类 Neo4j 动态拓扑展示每个单元的尝试、校验拒收重试、热点方法摘要复用命中、剪枝、缺口阻断与盲审射线。
3. **03 Path Graph & Review（4 列路径图与在线复核）**：自底向上或自顶向下呈现完整调用链、每条经过 SHA-256 校验的源码证据胶囊，支持在网页端直接确认/驳回并触发摘要级联作废；同时每 5 秒与 CLI 侧 `run.db` 自动同步。
4. **04 Report（合并报告视图）**：实时按根因（`root_key`）合并后的漏洞清单，支持导出 Markdown / JSON 报告。

---

## 4. 常见问题与排查（FAQ）

### Q1：为什么源码仓库很大或很薄，某些业务 Controller 或 SQL 注入一个单元都没生成？
- **薄壳仓库（真实业务在闭源 Starter JAR 中）**：无需手动下载反编译器——直接执行 `corvus init /path/to/repo -w <ws>` 与 `corvus recon --adapter claude -w <ws>` 即可。Recon 发现缺失闭源业务依赖后，会优先尝试匹配 `-sources.jar`，需要反编译字节码时自动按本机 JDK 版本向 `~/.corvus/tools/` 按需拉取并 SHA-256 校验 Vineflower 1.10.1（JDK 17+）或 CFR 0.152（JDK 8+），完成反编译与二级传递子模块联合索引。
- **自研路由注解 / 小众封装框架**：同样通过 `corvus recon` 让 Phase 1 产出 `discovery_rules.json` 全库重索引，或用 `corvus targets add <FQCN>#<method> --kind sink --skill <skill_id>` 手工补充。

### Q2：`corvus run` 提示被 Gate 阻断（未确认约定 / 超出预算）或中途触发 80% 预算刹车导致单元被 `skipped_budget` 怎么办？
- 未确认必需约定（如启用了 `tenant-idor`）：先执行 `corvus conventions --set tenant.identity_source=... --set tenant.column=... --confirm-all`；如果当前批次不需要租户审计，可直接用 `--skills all,-auth` 跳过。
- 预估 Token 超出默认 20M 预算或单元过多：无需重新 `init`/`recon`，直接用 `corvus plan --skills critical,-deserialization --no-summaries -w <ws>` 单独评估高危批次，再执行 `corvus run --skills critical,-deserialization --no-summaries -j 4 --adapter claude --no-challenge -w <ws>` 分批审计（`--max-tokens 0` 可解除运行时预算上限，Prompt Cache 读已按 `0.1x` 成本权重折算）。
- 若上一轮已经因预算刹车产生 `skipped_budget` 单元（`corvus status` 会显示 `skipped` 列）：执行 `corvus run --skills <批次> --no-summaries --retry-skipped --max-tokens 0 --adapter claude --no-challenge -w <ws>` 即可仅复活该批次被跳过的单元并继续跑完。

### Q3：`corvus review --confirm` 提示存在未决 `Gap` 无法确认怎么办？
这是 Corvus 的反幻觉护栏——只要必答步骤关联了未关闭的 `Gap`（例如某外部依赖未物化或运行时网关配置未核查），系统就会阻止直接确认漏洞。
- 请先用 `corvus gaps -w <ws>` 查看缺口详情；
- 人工核实后，使用 `corvus gaps --resolve <GAP_ID> --reason "<核查依据>"`（或 `--resolve-all`）带审计理由签字关闭缺口，再重新执行确认。

### Q4：运行中断或模型限流后如何断点续跑？
直接加上 `--resume` 重新执行 `corvus run --adapter claude --resume -w <ws>`（可同时配合 `--skills <批次>` 与 `--no-summaries` 仅续跑指定批次），调度器会自动回收超期租约任务并跳过已成功提交的审计单元，不会重复消耗已完成单元的 Token。

### Q5：如何确认某个闭源依赖有没有成功拉取和反编译？
- 查看 `<run_dir>/materialized_deps.json`：记录每个已物化 JAR 的来源（`m2_sources` / `gradle_sources` / `http_sources` / `m2_cache` / `gradle_cache` / `mvn_download` / `manual_artifact`）、源码/反编译类数、失败类列表（`failed_classes`）与传递依赖列表；
- 运行 `corvus gaps -w <ws>`：任何无法定位、私服鉴权失败、缺反编译器或禁用拉取的业务依赖，都会以 `type=missing_artifact` 显式列出，绝不会静默跳过。
