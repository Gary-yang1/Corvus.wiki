> 🌐 Language / 语言: [中文](Skills-and-Workbench-zh) | **English**

# Built-in Audit Skills, Workbench Guide & FAQ

---

## 1. Built-in Audit Skills (15) & Grouping System

Run `corvus skills list` to inspect all available skills along with their `tier` and `tags` (or `corvus skills list --group fast` to preview any selector expression), and `corvus skills show <skill_id>` to view required steps, verdict criteria, and references.

| Skill ID | Tier | Tags | Version | `unit_mode` | Default Severity | Steps | Required Conventions | Reference Docs (`references/`) | Coverage |
|---|---|---|---|---|---|---:|---|---|---|
| `cmd-injection` | `critical` | `rce, injection, fast` | 1.0.0 | `sink` | `critical` | 4 | None | — | OS command execution / RCE (`Runtime.exec`, `ProcessBuilder`, Commons Exec) |
| `sql-injection` | `critical` | `injection, fast` | 1.0.0 | `sink` | `critical` | 4 | None | `mybatis-sqli.md` | MyBatis `${}`, JDBC `Statement` / dynamic `prepareStatement`, `JdbcTemplate`, JPA/Hibernate, MyBatis-Plus `apply`/`last`/`inSql` |
| `expression-injection` | `critical` | `rce, injection, fast` | 1.0.0 | `sink` | `critical` | 4 | None | — | SpEL, OGNL, MVEL, Groovy, `ScriptEngine`, Velocity, FreeMarker, Bean Validation EL, JEXL, Commons Text |
| `jndi-jdbc-injection` | `critical` | `rce, injection, fast` | 1.0.0 | `sink` | `critical` | 4 | None | `jdbc-rce-drivers.md` | `InitialContext`/`JndiTemplate` JNDI lookup, dynamic JDBC URLs (MySQL, H2, PostgreSQL, Derby, DB2) |
| `deserialization` | `critical` | `rce` | 1.2.0 | `sink` | `critical` | 4 | None | `fastjson-autotype.md`, `jdk-readobject.md` | `ObjectInputStream`, `XMLDecoder`, Fastjson / Fastjson2, Jackson polymorphic typing, SnakeYAML, Hessian, XStream, Kryo |
| `auth-bypass-bfla` | `high` | `auth` | 1.0.0 | `entry` | `high` | 4 | None | `spring-shiro-jwt-bypass.md` | Auth bypass, BFLA, Spring Security / Shiro / Filter path mismatch, JWT signature verification flaws |
| `path-traversal-file` | `high` | `fast` | 1.0.0 | `sink` | `high` | 4 | None | — | Arbitrary file read/write/delete, path traversal, `MultipartFile#transferTo` upload, ZipSlip |
| `ssrf` | `high` | `fast` | 1.0.0 | `sink` | `high` | 4 | None | — | `URL`, `HttpClient`, `OkHttp`, `RestTemplate`, `WebClient`, `Jsoup`, Hutool `HttpUtil` (private IP/metadata & redirect bypass) |
| `xxe` | `high` | `injection, fast` | 1.0.0 | `sink` | `high` | 4 | None | `java-xml-parsers.md` | DOM, SAX, StAX, `Transformer`, `Validator`, dom4j, JDOM, JAXB `Unmarshaller`, `XMLReader` |
| `ldap-xpath-nosql-injection` | `high` | `injection` | 1.0.0 | `sink` | `high` | 4 | None | — | LDAP `DirContext`/`LdapTemplate`, XPath, MongoDB `Document.parse`/`BasicQuery`, Redis Lua injection |
| `spring-config-exposure` | `high` | `config, fast` | 1.0.0 | `config` | `high` | 3 | None | — | Actuator (`heapdump`/`env`/`jolokia`/`gateway`), H2 Console, Druid, Swagger, wildcard CORS+credentials, `web.xml` |
| `tenant-idor` | `medium` | `auth` | 1.2.0 | `entry` | `high` | 4 | `tenant.identity_source`, `tenant.column` | `mybatis-plus-tenant.md` | Multi-tenant horizontal privilege escalation and missing `tenant_id` isolation |
| `dependency-cve-reachability` | `medium` | `config, fast` | 1.0.0 | `config` | `high` | 3 | None | `high-risk-java-cves.md` | High-risk dependency CVE version verification correlated with actual source/config reachability (Maven, Gradle, JAR/WAR) |
| `xss-open-redirect` | `medium` | — | 1.0.0 | `sink` | `medium` | 4 | None | — | Reflected XSS (`getWriter`), open redirect (`sendRedirect`/`RedirectView`), CRLF response header injection |
| `crypto-secrets` | `low` | `config` | 1.0.0 | `sink` | `high` | 3 | None | — | Hardcoded secrets in `application*.yml`/`.properties`, weak ciphers/hashes (`AES/ECB`, `DES`, `MD5`), weak JWT keys, insecure TLS |

### 1.1 Four Tiers, Preset Tags & Exclusion Syntax

The same `--skills` selector grammar works uniformly across `corvus init`, `corvus plan`, `corvus run`, and `corvus skills list --group` (including backward compatibility with legacy frozen workspaces):

- **4 Severity Tiers (`tier`, disjoint partition)**:
  - `critical` (5): high-impact RCE and core database injection classes
  - `high` (6): auth bypass/BFLA, file traversal, SSRF, XXE, LDAP/NoSQL injection, Spring exposure
  - `medium` (3): multi-tenant IDOR, dependency CVE reachability, XSS/open redirect
  - `low` (1): hardcoded secrets and weak cryptography
- **5 Scenario Preset Tags (`tags`, composable)**:
  - `fast` (9): high-signal fast sweep (excludes heavy entry-enumerating `auth-bypass-bfla` / `tenant-idor` and high-volume `deserialization`)
  - `rce` (4): command injection, expression injection, JNDI/JDBC injection, deserialization
  - `injection` (6): SQL, command, expression, JNDI/JDBC, XXE, LDAP/XPath/NoSQL
  - `auth` (2): `auth-bypass-bfla`, `tenant-idor`
  - `config` (3): Spring config exposure, dependency CVE reachability, crypto/secrets
- **Composition & `-` Exclusions**:
  - Comma lists or repeated flags: `--skills critical,high` or `--skills rce --skills ssrf`
  - Subtract tokens with `-`: `--skills critical,-deserialization`, `--skills all,-auth,-low`
  - Pure exclusion (implicitly starts from `all`; use `=` so the shell/CLI does not parse `-auth` as a short flag): `--skills=-auth,-low`
  - Recommended for large repositories: run `init` + `recon` once, then batch `corvus run --skills <batch> --no-summaries --resume -j 4` so findings accumulate into the same `run.db`.

---

## 2. Authoring Custom Skills (`SKILL.md`)

You can add new vulnerability classes without touching the Corvus engine by creating `<custom_dir>/<your-skill-id>/SKILL.md` (with optional `references/*.md`):

1. **YAML Frontmatter Contract**:
   - `id`, `version`, `title`, `severity_default`, `tier` (optional: `critical`/`high`/`medium`/`low`), `tags` (optional list, e.g., `[rce, fast]`)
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
- **Closed-source starter dependencies**: No manual decompiler setup is needed—simply run `corvus init /path/to/repo -w <ws>` followed by `corvus recon --adapter claude -w <ws>`. When Recon detects missing business starters, it first looks for matching `-sources.jar` packages and, when bytecode decompilation is needed, automatically downloads and SHA-256-verifies a JDK-compatible Vineflower 1.10.1 (JDK 17+) or CFR 0.152 (JDK 8+) into `~/.corvus/tools/`, then re-indexes `src/ + decompiled/` (including 2nd-hop `*-core` sub-modules).
- **Custom routing annotations or internal wrappers**: Run `corvus recon` to emit `discovery_rules.json` for full-repo re-indexing, or pin the wrapper explicitly via `corvus targets add <FQCN>#<method> --kind sink --skill <skill_id>`.

### Q2: `corvus run` stops with a GateBlockedError or marks units `skipped_budget` at 80% wind-down. What should I do?
- **Unconfirmed required conventions** (e.g., `tenant-idor`): confirm them with `corvus conventions --set tenant.identity_source=... --set tenant.column=... --confirm-all`, or exclude auth skills for the current batch with `--skills all,-auth`.
- **Over-budget plan / very large repository**: without re-running `init` or `recon`, narrow the batch with `corvus plan --skills critical,-deserialization --no-summaries -w <ws>` and execute incrementally via `corvus run --skills critical,-deserialization --no-summaries -j 4 --adapter claude --no-challenge -w <ws>` (pass `--max-tokens 0` for unlimited runtime tokens; prompt-cache reads are weighted at `0.1x`).
- **Recovering `skipped_budget` units** (visible under the `skipped` column in `corvus status`): run `corvus run --skills <batch> --no-summaries --retry-skipped --max-tokens 0 --adapter claude --no-challenge -w <ws>` to revive and finish only the skipped units for that batch.

### Q3: Why does `corvus review --confirm` refuse to confirm a hypothesis with open Gaps?
Corvus enforces strict evidence completeness: any required step linked to an unresolved `Gap` (such as an unmaterialized dependency or unverified external gateway control) blocks direct confirmation.
- Inspect open gaps with `corvus gaps -w <ws>`;
- After manually verifying the missing condition, sign off with `corvus gaps --resolve <GAP_ID> --reason "<evidence>"` (or `--resolve-all`), then confirm the hypothesis.

### Q4: How do I resume after a crash, Ctrl-C, or API rate limit?
Re-run `corvus run --adapter claude --resume -w <ws>` (optionally scoped with `--skills <batch>` and `--no-summaries`). Corvus recovers expired leases and skips all already-completed units without wasting tokens.

### Q5: How can I verify whether closed-source dependencies were fetched and decompiled cleanly?
- Inspect `<run_dir>/materialized_deps.json` for exact resolution source (`m2_sources` / `gradle_sources` / `http_sources` / `m2_cache` / `gradle_cache` / `mvn_download` / `manual_artifact`), extracted/decompiled class counts, `failed_classes`, and transitive POM dependencies.
- Run `corvus gaps -w <ws>` — any missing/unreachable private artifact, missing decompiler, or disabled fetch is recorded explicitly as a `missing_artifact` Gap so blind spots are never hidden.
