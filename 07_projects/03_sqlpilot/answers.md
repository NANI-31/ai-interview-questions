# SQLPilot — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Who would use SQLPilot and what kind of question is it designed to answer?

**Answer**  
SQLPilot is built for business analysts, operations managers, and non-technical stakeholders who want read-only answers from a relational database using plain English—such as revenue breakdowns, trends, comparisons, and anomalies—without writing SQL by hand or waiting on ad-hoc engineering queries.

## 2. How would you walk through a request from the React dashboard to the final result?

**Answer**  
A user types a natural-language question in the React + Tailwind BI dashboard, which calls FastAPI. FastAPI triggers my cyclic LangGraph workflow: metadata-filtered FAISS `similarity_search` retrieves relevant tables from the 20 SQLite schemas, the LLM generates structured SQL via OpenRouter parsed with Pydantic, guardrails validate read-only safety, SQLite executes the query (with error-driven retries), Pandas flags IQR outliers, and React displays the SQL, data table, outliers, and chart.

## 3. Why did you use several agents for a read-only SQL assistant?

**Answer**  
Splitting the workflow into specialized LangGraph nodes—schema retrieval, SQL generation, safety validation, execution/repair, and insight/outlier analysis—keeps prompts focused, lets deterministic Python enforce security outside the LLM, and allows targeted retries when SQLite returns an error instead of regenerating everything blindly in one monolithic prompt.

## 4. What does each agent receive and return?

**Answer**  
Each node reads and updates a shared LangGraph state: the **schema retriever** takes the question and returns filtered table/column metadata; the **SQL generator** takes the question, schema context, and any prior error to return a Pydantic-validated SQL payload; the **guardrail/executor** validates and runs SQLite returning rows or an error string; and the **analytics node** runs Pandas IQR outlier detection and returns chart-ready JSON. [Personalize: insert your exact node and state-field names.]

## 5. Which steps use OpenRouter and which run as Python code?

**Answer**  
Only natural-language reasoning steps hit OpenRouter—primarily generating/repairing SQL from schema context (and optional narrative summaries or chart hints). Everything security-critical or exact runs deterministically in Python: FAISS retrieval, Pydantic validation, injection guardrails, read-only SQLite execution, retry counting, and Pandas IQR outlier detection. [Personalize: note the exact OpenRouter model name(s) used.]

## 6. How did you turn the 20 SQLite tables into searchable descriptions?

**Answer**  
I introspected each of the 20 SQLite tables programmatically (`PRAGMA table_info`, foreign keys, table names) and formatted concise schema documents describing each table's purpose, columns, types, and relationships, then embedded them with `OpenAIEmbeddings` into a FAISS vector store. [Personalize: share the exact schema domain and document template.]

## 7. How did you decide which table and column metadata to embed?

**Answer**  
I embedded high-signal structural metadata—table names, column names, SQL data types, primary/foreign key links, and short semantic descriptions—because those map user intent ("monthly orders by region") directly to valid joins and aggregations without bloating embeddings with noisy boilerplate or raw records.

## 8. What did you exclude to keep personally identifying sample values out of the index?

**Answer**  
In SQLPilot, I explicitly **excluded PII sample values**—such as customer names, emails, phone numbers, addresses, and sensitive account identifiers—from the FAISS index. Only safe schema metadata (and optionally non-sensitive structural context) is embedded, so no private row data can ever leak into vector storage or third-party LLM prompts. [Personalize: list the exact PII column patterns filtered out.]

## 9. How did you handle unfamiliar business terms without exposing sample rows?

**Answer**  
Without embedding raw sample rows, the cleanest solution is enriching schema metadata with a curated business glossary, column descriptions, and enum/status meanings—plus asking the user a clarifying question when a term maps ambiguously across tables. That handles domain jargon while keeping zero PII in the index. [Personalize: state whether your repo includes a glossary mapping dict.]

## 10. Why use FAISS instead of sending all 20 table definitions in every request?

**Answer**  
Sending every schema definition on every turn wastes prompt tokens, adds latency, and distracts the LLM with irrelevant tables that share similar column names (causing wrong joins). Using metadata-filtered FAISS `similarity_search` narrows context to the smallest relevant subset today—and establishes an architecture that scales cleanly when schemas grow far beyond 20 tables.

## 11. How do metadata filters affect the result of your similarity search?

**Answer**  
Metadata filters restrict the FAISS candidate pool to tables matching structured attributes (such as domain/module, sensitivity tier, or table type) before returning the top-k semantic matches. That improves precision when tables overlap semantically and ensures excluded or sensitive metadata never enters the SQL prompt. [Personalize: list the exact metadata filter keys stored per FAISS doc.]

## 12. How does the system retrieve an intermediate join table when its name is absent from a question?

**Answer**  
Pure semantic search can miss bridge tables like `order_items` when a user asks "sales by product category." To handle that, I include foreign-key references inside table descriptions and can expand retrieved tables by one hop along the foreign-key graph so required join paths are present before SQL generation. [Personalize: confirm whether FK expansion is automatic in your retriever.]

## 13. What happens if two tables have a column named revenue with different meanings?

**Answer**  
I qualify every column with its `table.column` name and include a distinct semantic description per table inside the schema context. If the user's question does not clarify which `revenue` definition they want (for example, gross vs. net), the copilot should surface its assumption explicitly or ask for clarification rather than silently picking one.

## 14. How do you preserve foreign key relationships when building context?

**Answer**  
I extract explicit `FOREIGN KEY` constraints via SQLite introspection (`PRAGMA foreign_key_list`) and serialize them as readable join hints (e.g., `orders.customer_id → customers.id`) right inside the prompt context block. That stops the LLM from guessing nonexistent join columns or joining on mismatched IDs.

## 15. What does your Pydantic output model require from the SQL generator?

**Answer**  
My Pydantic model requires a strict structured response separating the executable SQL query from supporting fields—such as a brief rationale/assumptions summary, referenced tables, and safety/clarification indicators—so downstream Python can inspect, validate, and execute the SQL cleanly without brittle regex extraction from Markdown fences. [Personalize: insert your exact Pydantic class fields.]

## 16. How do you distinguish invalid structured output from a valid object containing incorrect SQL?

**Answer**  
Pydantic catches **schema/format failures** immediately during parsing (missing fields, wrong types, malformed JSON), triggering a formatting repair retry before execution. A **valid Pydantic object containing bad SQL**—such as a typoed column or invalid syntax—passes parsing and is caught later by the SQL guardrails or SQLite execution error handler.

## 17. Which restrictions are enforced before the SQLite connection receives a query?

**Answer**  
Before execution, deterministic Python guardrails verify the query is a single read-only `SELECT` (or `WITH ... SELECT`) statement—blocking DML/DDL keywords (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `ATTACH`, `PRAGMA`), stripping or rejecting multi-statement semicolons and suspicious comment patterns, and rejecting prompt-injection attempts.

```python
BLOCKED = re.compile(r"\b(INSERT|UPDATE|DELETE|DROP|ALTER|CREATE|ATTACH|DETACH|PRAGMA)\b", re.I)
assert stripped.upper().startswith(("SELECT", "WITH")) and not BLOCKED.search(stripped)
```

## 18. How do you verify the database itself is opened with read-only access?

**Answer**  
Prompt rules and regex filters are never enough on their own, so I enforce defense in depth at the database engine layer by opening SQLite in **read-only URI mode** (`?mode=ro`)—and verifying with a test that an attempted `CREATE TABLE` or `DELETE` fails with an `OperationalError: attempt to write a readonly database`.

```python
conn = sqlite3.connect(f"file:{db_path}?mode=ro", uri=True)
```

## 19. How do you prevent unauthorized columns from appearing in a read-only result?

**Answer**  
Read-only mode blocks writes, not reads—so restricting sensitive columns requires explicit allowlists: exclude restricted tables/columns from FAISS context, validate parsed SQL AST/column references against an authorized read allowlist (or expose safe SQLite `VIEW`s containing only approved columns) before executing.

## 20. What limits protect the dashboard from an unexpectedly expensive query?

**Answer**  
To prevent Cartesian joins or huge scans from stalling FastAPI or crashing the React browser tab, production safeguards include enforcing a query `LIMIT` cap, setting an execution timeout via SQLite's `progress_handler`, checking query plans (`EXPLAIN QUERY PLAN`) on heavy tables, and limiting concurrent requests. [Personalize: insert exact row limit / timeout values configured.]

## 21. What information is sent back to the generator when SQLite reports an error?

**Answer**  
When execution or validation fails, the cyclic LangGraph edge routes the **exact previous SQL**, the **SQLite error message** (or guardrail rejection reason), and the retrieved **schema context** back to the generator node. Giving targeted diagnostic feedback lets the LLM fix missing aliases, misspelled columns, or syntax errors on the next turn.

## 22. How does the graph decide when to stop trying to repair a query?

**Answer**  
The LangGraph state tracks an explicit `retry_count` counter incremented on each repair attempt. A conditional edge loops back to the SQL generator only while `retry_count < max_retries` and the error looks recoverable; once exhausted (or on a hard security violation), it routes straight to a graceful user-facing error response. [Personalize: state your exact `max_retries` limit.]

## 23. How would you diagnose a query that runs successfully but duplicates order totals?

**Answer**  
Silent fan-out duplication usually comes from joining a one-to-many table (like `order_items` or `payments`) before calling `SUM(orders.total)`. I would inspect the join cardinality with `COUNT(*)` vs. `COUNT(DISTINCT order_id)`, verify with a known sample order, and fix it by aggregating child tables inside a CTE before joining to the parent table.

## 24. What would you show if a valid query returns no rows?

**Answer**  
If SQLite executes cleanly and returns 0 rows, I treat it as a **valid empty result** rather than triggering a retry error—displaying a clear empty-state message in React alongside the executed SQL and active filters so the user can double-check date ranges, spelling, or filter values.

## 25. How do you decide which result columns are suitable for IQR outlier detection?

**Answer**  
Using Pandas, I select numeric metric columns (`pd.api.types.is_numeric_dtype`) representing continuous or count measurements with enough distinct non-null rows for meaningful quartiles (`Q1`, `Q3`, `IQR = Q3 − Q1`), flagging values outside `[Q1 − 1.5×IQR, Q3 + 1.5×IQR]`. Text, date, boolean, and sparse tiny result sets are skipped.

```python
q1, q3 = s.quantile([0.25, 0.75])
iqr = q3 - q1
is_outlier = (s < q1 - 1.5 * iqr) | (s > q3 + 1.5 * iqr) if iqr > 0 else pd.Series(False, index=s.index)
```

## 26. How do you prevent numeric identifiers from being treated as measurements?

**Answer**  
Numeric IDs (`order_id`, `customer_id`), zip codes, years, and sequential keys look like integers to Pandas but produce meaningless outlier flags. I filter them out using column-name heuristics (suffixes like `_id`, `id`, `code`, `zip`, `year`, `phone`), schema metadata tags (primary/foreign keys), and uniqueness ratios before running IQR.

## 27. What happens when all values in a selected column are the same?

**Answer**  
When every value is identical, `Q1 == Q3`, making `IQR = 0`. Without a guard, any tiny float noise could trigger bogus flags—so I explicitly check `if iqr == 0` and report zero outliers for that constant column instead of emitting false alerts.

## 28. How do you preserve the original data when flagging an unusual result?

**Answer**  
I never delete, clamp, or overwrite outliers in the SQL result table. Instead, the Pandas step returns separate outlier metadata/annotations (row index, column, value, bounds, direction) so the dashboard highlights unusual records visually while keeping the exact raw database totals intact.

## 29. How does the dashboard decide whether to show a table, a trend or a comparison?

**Answer**  
The BI visualization selector inspects result column types and cardinality: a **date/time column + numeric metric** maps to a line/area trend chart; a **categorical column + numeric metric** maps to a bar comparison chart; and wide, multi-column, or single-row detail sets fall back cleanly to an interactive table. [Personalize: name the exact charting library and threshold rules used.]

## 30. How do you keep a chart synchronized with the query that produced it?

**Answer**  
Each FastAPI response bundles the **executed SQL**, **columns/rows**, **outlier flags**, and **chart specification** in one immutable response payload tied to that query ID. React renders both the table and chart strictly from that single response object so stale charts from a previous question never linger beside new data.

## 31. How would you test whether a generated query answers the intended business question?

**Answer**  
Syntax validity is not semantic correctness. I build a golden evaluation set pairing plain-English business questions with verified reference SQL queries, then compare **execution accuracy** (matching returned result sets/aggregates ignoring irrelevant column ordering) plus edge-case checks for filters, date boundaries, and join fan-out.

## 32. How would you compare schema retrieval failures with SQL generation failures?

**Answer**  
I split evaluation into two stages: **retrieval recall** (were all gold-required tables/FKs present in FAISS top-k?) versus **generation execution accuracy** (given the *gold* tables oracle, did the LLM emit the right SQL?). Comparing oracle-schema runs against end-to-end runs immediately shows whether errors come from FAISS or from the SQL prompt.

## 33. What must be rebuilt when a SQLite table is renamed?

**Answer**  
Renaming a table invalidates the corresponding embedded schema document, foreign-key references pointing to it, and any cached descriptions or saved queries. You must re-introspect the SQLite schema, regenerate and re-embed the updated descriptions (excluding PII samples), rebuild/swap the FAISS index atomically, and clear stale prompt caches.

## 34. How do you deploy the FAISS index and SQLite database as a compatible pair?

**Answer**  
I bundle and version the FAISS index files and SQLite database together with a shared schema hash/manifest checked at FastAPI startup. Building them from one CI/script step and loading them as a versioned pair prevents runtime drift where FAISS suggests a table or column that no longer exists in SQLite.

## 35. What would you change if the schema grew from 20 to 2,000 tables?

**Answer**  
At 2,000 tables, I would introduce **hierarchical retrieval** (first match business domain/subject area, then tables, then columns), add hybrid **BM25 + dense vector search** for exact table/column names, maintain an explicit foreign-key graph for multi-hop joins, enforce tenant/role table ACLs, and cache validated SQL templates for common KPIs.

## 36. How would you explain to a business user why SQLPilot asked for clarification?

**Answer**  
I frame it positively in plain language—for example: *"I want to make sure you get the right number—did you mean gross order revenue or net revenue after refunds, and for which date range?"* That builds trust because users prefer a quick clarifying question over a confident chart built on the wrong assumption.
