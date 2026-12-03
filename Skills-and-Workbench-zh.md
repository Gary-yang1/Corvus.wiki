> 🌐 语言 / Language: **中文** | [English](Skills-and-Workbench-en)

# 审计技能、工作台指南与常见问题（FAQ）

---

## 1. 15 个内置审计技能一览

使用 `corvus skills list` 查看所有可用技能，使用 `corvus skills show <skill_id>` 查看每个技能的详细必答步骤与裁决标准。

| Skill ID | 版本 | 单元模式 (`unit_mode`) | 默认级别 | 必答步骤数 | 必需约定 | 细分参考文档 (`references/`) | 覆盖漏洞范围 |
|---|---|---|---|---:|---|---|---|
| `cmd-injection` | 1.0.0 | `sink` | `critical` | 4 | 无 | — | `Runtime.exec`、`ProcessBuilder`、Commons Exec 等 OS 命令注入 / RCE |
| `sql-injection` | 1.0.0 | `sink` | `critical` | 4 | 无 | `mybatis-sqli.md` | MyBatis `${}`、JDBC `Statement`/动态 `prepareStatement`、`JdbcTemplate`、JPA/Hibernate、MyBatis-Plus `apply`/`last`/`inSql` |
| `deserialization` | 1.2.0 | `sink` | `critical` | 4 | 无 | `fastjson-autotype.md`, `jdk-readobject.md` | `ObjectInputStream`、`XMLDecoder`、Fastjson/Fastjson2、Jackson 多态反序列化、SnakeYAML、Hessian、XStream、Kryo |
| `expression-injection` | 1.0.0 | `sink` | `critical` | 4 | 无 | — | SpEL、OGNL、MVEL、Groovy、`ScriptEngine`、Velocity、FreeMarker、Bean Validation EL、JEXL、Commons Text |
| `jndi-jdbc-injection` | 1.0.0 | `sink` | `critical` | 4 | 无 | `jdbc-rce-drivers.md` | `InitialContext`/`JndiTemplate` JNDI 注入，MySQL/H2/PostgreSQL/Derby/DB2 恶意 JDBC URL 注入 |
| `xxe` | 1.0.0 | `sink` | `high` | 4 | 无 | `java-xml-parsers.md` | DOM、SAX、StAX、`Transformer`、`Validator`、dom4j、JDOM、JAXB `Unmarshaller`、`XMLReader` |
| `ssrf` | 1.0.0 | `sink` | `high` | 4 | 无 | — | `URL`、`HttpClient`、`OkHttp`、`RestTemplate`、`WebClient`、`Jsoup`、Hutool `HttpUtil`（含内网/元数据与重定向绕过） |
| `path-traversal-file` | 1.0.0 | `sink` | `high` | 4 | 无 | — | 任意文件读写/删除、路径穿越、`MultipartFile#transferTo` 文件上传、ZipSlip 解压穿越 |
| `ldap-xpath-nosql-injection` | 1.0.0 | `sink` | `high` | 4 | 无 | — | LDAP `DirContext`/`LdapTemplate`、XPath、MongoDB `Document.parse`/`BasicQuery`、Redis Lua 注入 |
| `auth-bypass-bfla` | 1.0.0 | `entry` | `high` | 4 | 无 | `spring-shiro-jwt-bypass.md` | 认证绕过、垂直越权（BFLA）、Spring Security / Shiro / Filter 路径匹配绕过、JWT 验签缺陷 |
| `tenant-idor` | 1.2.0 | `entry` | `high` | 4 | `tenant.identity_source`, `tenant.column` | `mybatis-plus-tenant.md` | 多租户水平越权读取、缺失 `tenant_id` 隔离条件 |
| `crypto-secrets` | 1.0.0 | `sink` | `high` | 3 | 无 | — | `application*.yml`/`.properties` 硬编码密钥、弱加密/弱哈希（`AES/ECB`/`DES`/`MD5`）、JWT 弱密钥、不安全 TLS 校验 |
| `xss-open-redirect` | 1.0.0 | `sink` | `medium` | 4 | 无 | — | 反射型 XSS（`getWriter`）、开放重定向（`sendRedirect`/`RedirectView`）、CRLF 响应头注入 |
| `spring-config-exposure` | 1.0.0 | `config` | `high` | 3 | 无 | — | Actuator（`heapdump`/`env`/`jolokia`/`gateway`）、H2 Console、Druid、Swagger、通配符 CORS+Credentials、`web.xml` |
| `dependency-cve-reachability` | 1.0.0 | `config` | `high` | 3 | 无 | `high-risk-java-cves.md` | 高危依赖组件 CVE 版本与源码/配置可达性联动核查（兼容 Maven/Gradle/JAR/WAR） |

---

## 2. 编写自定义审计技能（Skill-as-Markdown）

新增一类漏洞审计无需改动核心引擎，只需创建目录 `<custom_dir>/<your-skill-id>/SKILL.md`（可附带 `references/*.md`）：

1. **YAML Frontmatter 契约**：
   - `id`、`version`、`title`、`severity_default`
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
- **薄壳仓库（真实业务在闭源 Starter JAR 中）**：先配置好 `corvus.yaml` 中的 `jdk`、`maven`（默认 `mode: download`）和 `tools.decompiler`，然后执行 `corvus recon --adapter claude`；Recon 会自动拉取并反编译闭源业务 Starter 及二级传递子模块，重新生成完整调用链与审计单元。
- **自研路由注解 / 小众封装框架**：同样通过 `corvus recon` 让 Phase 1 产出 `discovery_rules.json` 全库重索引，或用 `corvus targets add <FQCN>#<method> --kind sink --skill <skill_id>` 手工补充。

### Q2：`corvus run` 提示被 Gate 阻断（未确认约定 / 超出预算）怎么办？
- 未确认必需约定（如启用了 `tenant-idor`）：先执行 `corvus conventions --set tenant.identity_source=... --set tenant.column=... --confirm-all`。
- 预估 Token 超出默认 20M 预算：可缩减 `--skills` 范围、调整 `corvus.yaml` 中的 `budget.max_tokens`，或明确加 `--accept-plan` 放行。

### Q3：`corvus review --confirm` 提示存在未决 `Gap` 无法确认怎么办？
这是 Corvus 的反幻觉护栏——只要必答步骤关联了未关闭的 `Gap`（例如某外部依赖未物化或运行时网关配置未核查），系统就会阻止直接确认漏洞。
- 请先用 `corvus gaps -w <ws>` 查看缺口详情；
- 人工核实后，使用 `corvus gaps --resolve <GAP_ID> --reason "<核查依据>"`（或 `--resolve-all`）带审计理由签字关闭缺口，再重新执行确认。

### Q4：运行中断或模型限流后如何断点续跑？
直接加上 `--resume` 重新执行 `corvus run --adapter claude --resume -w <ws>`，调度器会自动回收超期租约任务并跳过已成功提交的审计单元，不会重复消耗已完成单元的 Token。

### Q5：如何确认某个闭源依赖有没有成功拉取和反编译？
- 查看 `<run_dir>/materialized_deps.json`：记录每个已物化 JAR 的来源（`m2_cache` / `gradle_cache` / `mvn_download` / `manual_artifact`）、成功反编译类数、失败类列表（`failed_classes`）与传递依赖列表；
- 运行 `corvus gaps -w <ws>`：任何无法定位、私服鉴权失败、缺反编译器或禁用拉取的业务依赖，都会以 `type=missing_artifact` 显式列出，绝不会静默跳过。
