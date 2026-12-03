> 🌐 Language / 语言: [中文](Skills-and-Workbench-zh) | **English**

# Built-in Audit Skills, Workbench Guide & FAQ

---

## 1. Built-in Audit Skills (15)

Run `corvus skills list` to inspect all available skills and `corvus skills show <skill_id>` to view required steps, verdict criteria, and references.

| Skill ID | Version | `unit_mode` | Default Severity | Steps | Required Conventions | Reference Docs (`references/`) | Coverage |
|---|---|---|---|---:|---|---|---|
| `cmd-injection` | 1.0.0 | `sink` | `critical` | 4 | None | — | OS command execution / RCE (`Runtime.exec`, `ProcessBuilder`, Commons Exec) |
| `sql-injection` | 1.0.0 | `sink` | `critical` | 4 | None | `mybatis-sqli.md` | MyBatis `${}`, JDBC `Statement` / dynamic `prepareStatement`, `JdbcTemplate`, JPA/Hibernate, MyBatis-Plus `apply`/`last`/`inSql` |
| `deserialization` | 1.2.0 | `sink` | `critical` | 4 | None | `fastjson-autotype.md`, `jdk-readobject.md` | `ObjectInputStream`, `XMLDecoder`, Fastjson / Fastjson2, Jackson polymorphic typing, SnakeYAML, Hessian, XStream, Kryo |
| `expression-injection` | 1.0.0 | `sink` | `critical` | 4 | None | — | SpEL, OGNL, MVEL, Groovy, `ScriptEngine`, Velocity, FreeMarker, Bean Validation EL, JEXL, Commons Text |
| `jndi-jdbc-injection` | 1.0.0 | `sink` | `critical` | 4 | None | `jdbc-rce-drivers.md` | `InitialContext`/`JndiTemplate` JNDI lookup, dynamic JDBC URLs (MySQL, H2, PostgreSQL, Derby, DB2) |
| `xxe` | 1.0.0 | `sink` | `high` | 4 | None | `java-xml-parsers.md` | DOM, SAX, StAX, `Transformer`, `Validator`, dom4j, JDOM, JAXB `Unmarshaller`, `XMLReader` |
| `ssrf` | 1.0.0 | `sink` | `high` | 4 | None | — | `URL`, `HttpClient`, `OkHttp`, `RestTemplate`, `WebClient`, `Jsoup`, Hutool `HttpUtil` (private IP/metadata & redirect bypass) |
| `path-traversal-file` | 1.0.0 | `sink` | `high` | 4 | None | — | Arbitrary file read/write/delete, path traversal, `MultipartFile#transferTo` upload, ZipSlip |
| `ldap-xpath-nosql-injection` | 1.0.0 | `sink` | `high` | 4 | None | — | LDAP `DirContext`/`LdapTemplate`, XPath, MongoDB `Document.parse`/`BasicQuery`, Redis Lua injection |
| `auth-bypass-bfla` | 1.0.0 | `entry` | `high` | 4 | None | `spring-shiro-jwt-bypass.md` | Auth bypass, BFLA, Spring Security / Shiro / Filter path mismatch, JWT signature verification flaws |
| `tenant-idor` | 1.2.0 | `entry` | `high` | 4 | `tenant.identity_source`, `tenant.column` | `mybatis-plus-tenant.md` | Multi-tenant horizontal privilege escalation and missing `tenant_id` isolation |
| `crypto-secrets` | 1.0.0 | `sink` | `high` | 3 | None | — | Hardcoded secrets in `application*.yml`/`.properties`, weak ciphers/hashes (`AES/ECB`, `DES`, `MD5`), weak JWT keys, insecure TLS |
| `xss-open-redirect` | 1.0.0 | `sink` | `medium` | 4 | None | — | Reflected XSS (`getWriter`), open redirect (`sendRedirect`/`RedirectView`), CRLF response header injection |
| `spring-config-exposure` | 1.0.0 | `config` | `high` | 3 | None | — | Actuator (`heapdump`/`env`/`jolokia`/`gateway`), H2 Console, Druid, Swagger, wildcard CORS+credentials, `web.xml` |
| `dependency-cve-reachability` | 1.0.0 | `config` | `high` | 3 | None | `high-risk-java-cves.md` | High-risk dependency CVE version verification correlated with actual source/config reachability (Maven, Gradle, JAR/WAR) |

---

## 2. Authoring Custom Skills (`SKILL.md`)

You can add new vulnerability classes without touching the Corvus engine by creating `<custom_dir>/<your-skill-id>/SKILL.md` (with optional `references/*.md`):

1. **YAML Frontmatter Contract**:
   - `id`, `version`, `title`, `severity_default`
   - `unit_mode`: `sink` (backward slice from sink), `entry` (forward analysis from entry), or `config` (configuration/dependency inspection)
   - `requires_conventions` / `optional_conventions` (optional)
   - `prefilter`: sink categories, weak-match settings, fallback keyword regexes
   - `required_steps`: ordered list of evidence-backed steps (`id`, `title`, `ask`, `accepts`)
   - `confirm_when` / `dismiss_when`: explicit confirmation & dismissal criteria
   - `graph_columns`: 4-column mapping for the Workbench path graph
2. **Role-Scoped Markdown Sections**: author `## Recon`, `## Summarize`, `## Analyze`, `## Challenge`, and `## Verify`. Each agent role only receives its own section.
3. **Load & Run**:
   ```bash
   corvus skills list --custom-dir ./my-skills
   corvus init /path/to/repo --custom-dir ./my-skills --skills my-custom-skill -w .corvus-custom
   ```

---

## 3. 4-View Dual-Graph Workbench (`corvus serve` & `corvus graph`)

Run `corvus serve --port 8765 -w <workspace>` and open `http://127.0.0.1:8765` (or export an offline single-file HTML bundle with `corvus graph`):

1. **01 Setup & Gate**: Inspect frozen skills, edit/confirm project conventions, and review token budgets.
2. **02 Agent Monitor**: Live Neo4j-style Exploration & Attempt Graph visualizing retries, method summary cache hits, pruning, Gap blocks, and Challenge rays.
3. **03 Path Graph & Review**: 4-column interactive code path graph with SHA-256 verified evidence capsules, live confirm/dismiss actions, summary cascade invalidation, and automatic 5-second sync with CLI changes in `run.db`.
4. **04 Report**: Live root-cause merged findings (`root_key`) with Markdown / JSON report export.

---

## 4. Troubleshooting & FAQ

### Q1: Why were zero units generated for a controller or SQLi in a thin repository?
- **Closed-source starter dependencies**: Configure `jdk`, `maven` (default `mode: download`), and `tools.decompiler` in `corvus.yaml`, then run `corvus recon --adapter claude`. Recon automatically materializes the closed-source business starter (and any 2nd-hop transitive `*-core` sub-module) into `decompiled/` and re-indexes the full call graph.
- **Custom routing annotations or internal wrappers**: Run `corvus recon` to emit `discovery_rules.json` for full-repo re-indexing, or pin the wrapper explicitly via `corvus targets add <FQCN>#<method> --kind sink --skill <skill_id>`.

### Q2: `corvus run` stops with a GateBlockedError. What should I do?
- **Unconfirmed required conventions** (e.g., `tenant-idor`): confirm them with `corvus conventions --set tenant.identity_source=... --set tenant.column=... --confirm-all`.
- **Over-budget plan**: narrow `--skills`, raise `budget.max_tokens` in `corvus.yaml`, or explicitly pass `--accept-plan`.

### Q3: Why does `corvus review --confirm` refuse to confirm a hypothesis with open Gaps?
Corvus enforces strict evidence completeness: any required step linked to an unresolved `Gap` (such as an unmaterialized dependency or unverified external gateway control) blocks direct confirmation.
- Inspect open gaps with `corvus gaps -w <ws>`;
- After manually verifying the missing condition, sign off with `corvus gaps --resolve <GAP_ID> --reason "<evidence>"` (or `--resolve-all`), then confirm the hypothesis.

### Q4: How do I resume after a crash, Ctrl-C, or API rate limit?
Re-run `corvus run --adapter claude --resume -w <ws>`. Corvus recovers expired leases and skips all already-completed units without wasting tokens.

### Q5: How can I verify whether closed-source dependencies were fetched and decompiled cleanly?
- Inspect `<run_dir>/materialized_deps.json` for exact resolution source (`m2_cache` / `gradle_cache` / `mvn_download` / `manual_artifact`), decompiled class counts, `failed_classes`, and transitive POM dependencies.
- Run `corvus gaps -w <ws>` — any missing/unreachable private artifact, missing decompiler, or disabled fetch is recorded explicitly as a `missing_artifact` Gap so blind spots are never hidden.
