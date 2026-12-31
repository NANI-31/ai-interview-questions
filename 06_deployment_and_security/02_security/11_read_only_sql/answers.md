# Read-Only SQL — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What guarantees should a read-only reporting service provide?

**Answer**  
A read-only reporting service guarantees zero mutation of data or schema, strict tenant and row/column access isolation, bounded resource consumption (CPU, memory, duration, row count), and defense against injection or exfiltration of unauthorized tables. Enforce these guarantees across multiple independent layers—DB credentials, connection mode, SQL parser validation, and resource limits—not just prompt instructions.

## 2. How does a read-only connection differ from asking a model to generate only SELECT queries?

**Answer**  
Asking an LLM to "only write `SELECT`" is probabilistic guidance easily bypassed by prompt injection, CTEs (`WITH d AS (DELETE ...)`) or vendor side-effect functions. A database-enforced read-only connection and privilege-restricted role are **deterministic hard boundaries**—even a completely hijacked query generator cannot `INSERT`, `UPDATE`, `DELETE`, `DROP`, or alter tables.

## 3. What permissions should a reporting account have?

**Answer**  
Grant strictly `SELECT` on an explicit allow-list of curated reporting views or tables—never `ALL`, `SUPERUSER`, `INSERT`/`UPDATE`/`DELETE`, `CREATE`, `COPY ... PROGRAM`, `ATTACH DATABASE`, or access to sensitive credential/auth tables (`users.password_hash`, `api_keys`). Revoke default `PUBLIC` access so newly created internal tables are not silently exposed to reporting queries.

```sql
CREATE ROLE reporting_ro NOINHERIT LOGIN;
REVOKE ALL ON SCHEMA public FROM reporting_ro;
GRANT USAGE ON SCHEMA reporting TO reporting_ro;
GRANT SELECT ON reporting.v_sales_summary, reporting.v_orders TO reporting_ro;
ALTER ROLE reporting_ro SET default_transaction_read_only = on;
ALTER ROLE reporting_ro SET statement_timeout = '5s';
```

## 4. Why is a text prefix check insufficient for SQL validation?

**Answer**  
Checking `sql.strip().upper().startswith("SELECT")` fails against trivial bypasses: stacked queries (`SELECT 1; DROP TABLE users`), leading comments (`/*x*/ DELETE ...`), data-modifying CTEs (`WITH x AS (DELETE FROM t RETURNING *) SELECT * FROM x`), `SELECT ... INTO` table creation, or expensive side-effect functions (`pg_sleep(999)`). Always parse SQL into an AST (e.g., `sqlglot`) instead of checking prefixes.

## 5. How would you verify that every referenced object belongs to an approved schema?

**Answer**  
Parse the SQL into an AST with a dialect-aware parser (`sqlglot`) and walk *every* table expression—including subqueries, joins, unions, and CTE sources (excluding locally defined CTE aliases)—asserting that each table's schema/name belongs to an explicit allow-list. Reject unqualified tables or unexpected schemas (`pg_catalog`, `information_schema`) unless explicitly permitted.

```python
import sqlglot
from sqlglot import exp

APPROVED_TABLES = {("reporting", "v_orders"), ("reporting", "v_sales_summary")}

def validate_readonly_sql(sql: str, dialect: str = "postgres") -> str:
    statements = sqlglot.parse(sql, read=dialect)
    if len(statements) != 1 or not isinstance(statements[0], (exp.Select, exp.Union)):
        raise ValueError("Only a single SELECT statement is allowed")
    tree = statements[0]
    if list(tree.find_all(exp.Insert, exp.Update, exp.Delete, exp.Create, exp.Drop, exp.Alter, exp.Command)):
        raise ValueError("Mutating or command expressions are forbidden")
    cte_names = {cte.alias.lower() for cte in tree.find_all(exp.CTE) if cte.alias}
    for table in tree.find_all(exp.Table):
        if not table.db and table.name.lower() in cte_names:
            continue
        if (table.db.lower(), table.name.lower()) not in APPROVED_TABLES:
            raise ValueError(f"Table not approved: {table.db}.{table.name}")
    return tree.sql(dialect=dialect)
```

## 6. How should a reporting service handle multiple statements in one request?

**Answer**  
Reject any input containing more than one SQL statement unconditionally—even if both look like `SELECT`s—both in the AST validator (`len(statements) == 1`) and by using driver APIs that disallow multi-statement execution (such as Python `sqlite3.Connection.execute` rather than `executescript`, and prepared statements in Postgres). That closes stacked-query injection vectors completely.

## 7. Why must row and column permissions still apply to read-only queries?

**Answer**  
Read-only prevents *modification*, not *disclosure*. Without row-level filtering (Row-Level Security or mandatory tenant-scoped views) and column-level exclusion (omitting SSNs, salary, password hashes, internal notes), a valid `SELECT` query can still exfiltrate another tenant's records or sensitive PII fields the caller is unauthorized to view.

## 8. How would you bind user-supplied filter values safely?

**Answer**  
Use parameterized queries (bound placeholders like `$1` in Postgres or `?` in SQLite) for every user-supplied value—never string interpolation or f-strings—so input stays strictly in the data plane and cannot alter SQL syntax. For dynamic structural identifiers (sort column, direction), map user input through a strict server-side allow-list dictionary.

## 9. What limits would you put on query duration and returned rows?

**Answer**  
Apply strict defense-in-depth limits: a server-side `statement_timeout` (e.g., 3–10 seconds), capped result rows (e.g., wrapping/limiting to `MAX_ROWS = 1000` with explicit truncation indicator), response byte caps, per-tenant concurrency limits, and memory/work_mem caps. Enforce timeouts at the database engine itself so dropped HTTP clients cannot leave runaway queries burning CPU.

## 10. Why might a small result set still require expensive processing?

**Answer**  
A query returning a single scalar (`SELECT COUNT(*)`) can still scan billions of rows, trigger unindexed full-table scans, execute accidental Cartesian cross-joins across huge tables, or compute heavy window/regex aggregations. Always pair row limits with database `statement_timeout`, `EXPLAIN` cost guards, proper indexes, and pre-aggregated reporting views.

## 11. How would you configure a local SQLite reporting connection to avoid changing the source file?

**Answer**  
Open the database using URI read-only mode (`mode=ro`) plus `PRAGMA query_only = ON`, and block `ATTACH DATABASE` via `set_authorizer`. Opening with `mode=ro` instructs SQLite's VFS to refuse writes at the OS file level and avoid silently creating an empty file if the path is mistyped.

```python
import sqlite3
from urllib.parse import quote

def open_readonly_sqlite(db_path: str) -> sqlite3.Connection:
    uri = f"file:{quote(db_path)}?mode=ro"
    conn = sqlite3.connect(uri, uri=True, timeout=5.0)
    conn.execute("PRAGMA query_only = ON;")
    conn.set_authorizer(
        lambda action, arg1, arg2, db, trigger: (
            sqlite3.SQLITE_DENY
            if action in (sqlite3.SQLITE_ATTACH, sqlite3.SQLITE_DETACH, sqlite3.SQLITE_PRAGMA)
            else sqlite3.SQLITE_OK
        )
    )
    return conn
```

## 12. What should happen if a query cannot be validated confidently?

**Answer**  
Fail closed: reject the query with a clear `400 Bad Request` (or safe error guiding rephrasing), execute nothing against the database, and log the validation failure reason and query fingerprint for observability. Never fall back to running unparsed SQL directly on the database "because it looks harmless" or retry with looser rules.

## 13. How would you test the absence of database changes on a disposable fixture?

**Answer**  
Create a disposable copy of the database fixture, record its SHA-256 hash and row snapshots before execution, and run an attack suite containing `INSERT`, `UPDATE`, `DELETE`, `DROP`, `PRAGMA`, `ATTACH`, and stacked `SELECT; DELETE` payloads. Assert every mutating payload fails with an error and the post-test database content/snapshot matches bit-for-bit.

## 14. What query information would you log without recording sensitive values?

**Answer**  
Log the normalized/parameterized SQL template (with literals replaced by `?`), a SHA-256 query fingerprint, referenced view/table names, `actor_id`, `tenant_id`, validation outcome, execution duration, and row count returned. Never log raw bound filter values (which often hold emails, names, or account numbers) or returned result rows inside observability logs.
