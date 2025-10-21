# Strategy for Identifying Impacted Models During Vendor Data Incidents

## Objective
When a vendor reports an issue with specific Snowflake data sources (for example, `database.schema.table` and certain columns), we need a system that can immediately identify which of our ~175 Python-based models are impacted and where these dependencies exist in code.
---

## Option 1 — GitHub-Driven Static Analysis

### Concept
Perform static analysis of model repositories to extract dependencies from SQL and Python code. Store this metadata centrally for quick impact lookups.

### Approach
1. **Repository Scanning**
   - Clone each model repo using a GitHub service account.
   - Read a lightweight metadata file (`model.meta.yaml`) to understand where SQL and configuration files are located.
   - Parse SQL files and embedded SQL in Python scripts to extract `database.schema.table` and `column` references.
   - Resolve variable placeholders using `config.yaml` values before parsing.

2. **Parsing Logic**
   - Use a SQL parser such as `sqlglot` or `sqlfluff` to extract table and column usage.
   - For models using `SELECT *`, analyze downstream Python code to detect which columns are actually accessed (e.g., `df["col"]`, `.merge()`, `.rename()`).

3. **Metadata File: `model.meta.yaml`**
   Each model repo includes this file at the root to standardize:
   - Model name, team, and ownership (Slack, email, Jira key)
   - File paths for SQL, Python, and config files
   - Optional Snowflake defaults (database, schema, query_tag)
   - Example:

     ```yaml
     model:
       id: customer-credit-risk
       owner:
         team: data-science-fraud
         slack: "#fraud-alerts"
         email: "fraud-ds@company.com"
       jira_key: FDS

     discovery:
       config_path: "config.yaml"
       sql_paths:
         - "sql/**/*.sql"
         - "features/**/*.sql"
       python_paths:
         - "src/**/*.py"
     ```

4. **Storage**
   - Store all parsed results in Postgres:
     - models
     - files
     - statements
     - table_refs
     - column_refs

5. **Impact API**
   - Provide an endpoint such as `/impact?table=db.schema.table&column=col`
   - Return impacted models with file path, line range, and referenced columns.

### Advantages
- Can start immediately without Snowflake access.
- Deterministic and fully auditable (shows exact file and line number).
- Captures all potential dependencies, even in unexecuted code.

### Limitations
- Cannot perfectly resolve `SELECT *` without runtime data.
- Includes dead code that may not run in production.
- Requires parser maintenance over time.

### Effort
Initial proof of concept can be completed in 2–3 weeks across 10 repositories.

---

## Option 2 — Snowflake-Driven Dynamic Lineage

### Concept
Use Snowflake’s internal system views to detect actual runtime usage of tables and columns by models.

### Available Sources
| Source | Description |
|---------|--------------|
| `ACCOUNT_USAGE.QUERY_HISTORY` | Contains executed SQL text, user, and timestamp |
| `ACCOUNT_USAGE.ACCESS_HISTORY` | Provides table and column-level access information per query |
| `INFORMATION_SCHEMA.TABLES` / `COLUMNS` | Basic metadata reference, no lineage |

### Implementation
1. **Query Tagging**
   - Each model sets a Snowflake `QUERY_TAG` such as `model=fraud-risk;repo=org/fraud-model;version=sha123`.
   - This allows clear mapping from executed queries back to specific model repositories.

2. **Data Extraction**
   - Periodically extract query data using:
     ```sql
     SELECT query_id, query_tag, query_text, start_time
     FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
     WHERE start_time >= dateadd(day, -90, current_timestamp());
     ```
   - When available, join with `ACCESS_HISTORY` to get actual columns accessed.

3. **Storage**
   - Load results into Postgres (or Snowflake itself) and join to GitHub model metadata by `QUERY_TAG`.

4. **Impact Detection**
   - When a vendor reports an issue, lookup `db.schema.table.column` in the runtime lineage to identify which models accessed it recently.

### Advantages
- Provides evidence of **actual usage**.
- Resolves `SELECT *` automatically through column-level access history.
- Very low maintenance after setup.

### Limitations
- Requires Snowflake access privileges and possibly Enterprise Edition.
- Dependent on consistent use of `QUERY_TAG`.
- Retention limited (typically 365 days).

### Effort
Approximately 3–4 weeks for permissions, query-tag rollout, and initial ETL.

---

## Option 3 — Hybrid (Recommended)

### Concept
Combine the strengths of both GitHub static analysis and Snowflake runtime lineage to achieve the most reliable and immediate impact identification.

### Workflow
1. **Static Analysis Phase**
   - Build an initial dependency graph from GitHub parsing.
   - Immediate visibility into potential impacts.

2. **Dynamic Lineage Phase**
   - Ingest runtime query and access history from Snowflake.
   - Map runtime usage back to model IDs through query tags.

3. **Merge and Rank**
   - Join static and runtime signals.
   - Rank results by confidence:
     - Executed column-level hit
     - Executed table-level hit
     - Static column reference
     - Static table reference

4. **Expose via API or Dashboard**
   - A simple UI or API that shows impacted models, evidence (file or query), and owner contacts.

### Benefits
- Rapid startup with GitHub scanning.
- High precision and confidence after Snowflake lineage is added.
- Fully auditable, combining code-level and runtime evidence.

---

## Postgres Schema (Common Core)

```text
models(model_id, repo_url, owner_team, slack, email)
files(file_id, model_id, path, kind, commit_sha, scanned_at)
statements(stmt_id, file_id, start_line, end_line, sql_text, sql_hash)
table_refs(ref_id, stmt_id, database, schema, table, is_unqualified)
column_refs(col_ref_id, ref_id, column_name, source_kind)
sf_queries(query_id, query_tag, user_name, start_time, sql_text)
sf_objects_accessed(query_id, database, schema, table, column)
```
---
## Decision Matrix

| Criterion               | GitHub Static   | Snowflake Dynamic | Hybrid               |
| ----------------------- | --------------- | ----------------- | -------------------- |
| Startup Time            | Immediate       | Requires setup    | Immediate → complete |
| Runtime Accuracy        | No              | Yes               | Yes                  |
| Column-Level Resolution | Partial         | Full              | Full                 |
| Maintenance             | Moderate        | Low               | Moderate             |
| Security Dependencies   | None            | Snowflake role    | Moderate             |
| Auditability            | Code-level      | Query-level       | Combined             |
| Best Use Case           | Quick discovery | Accurate lineage  | Long-term solution   |

