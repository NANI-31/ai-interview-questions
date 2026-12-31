# Text to SQL — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What steps turn a business question into an executable query?

**Answer**  
Follow a strict pipeline: **clarify intent** if ambiguous, **retrieve relevant schema** and glossary definitions, **generate dialect-specific SQL**, **validate** structure/tables/columns/read-only safety, **execute** on a restricted read-only connection with timeouts and row limits, and **verify the result** (empty vs error, sanity checks) before formatting the answer or chart.

## 2. What information about a database belongs in model context?

**Answer**  
Include only approved schema metadata: table and column names, data types, plain-English definitions, grain (what one row represents), primary/foreign key relationships, enum values where helpful, and the exact **SQL dialect** (e.g., SQLite vs Postgres). Never put raw customer rows, credentials, or unauthorized tables into the prompt.

## 3. How do you map a business term to a column with a different name?

**Answer**  
Maintain a curated **semantic glossary** linking business terms to exact columns or formulas—for example, mapping *"revenue"* → `SUM(orders.net_amount)` excluding refunded rows, or *"churned customer"* → `status = 'inactive'`. Retrieve relevant glossary entries alongside schema descriptions so the model does not guess synonyms or pick a gross-amount column by mistake.

## 4. When should the assistant ask for clarification before generating SQL?

**Answer**  
Ask before querying whenever ambiguity would materially change the numbers: unspecified **time window** (*"last quarter"* vs all time), **metric definition** (gross vs net revenue), **unit/currency**, **entity grain** (unique customers vs orders), or **multiple matching tables**. Guessing silently produces plausible-looking SQL that answers the wrong business question.

## 5. How would you describe `orders(id, customer_id, amount)` and `customers(id, city)` in a prompt without including actual customer data?

**Answer**  
Describe schema structure, row grain, data types, units, and join cardinality explicitly—with zero real customer records.

```sql
-- Table: orders (grain: 1 row per order)
--   id: INTEGER PRIMARY KEY
--   customer_id: INTEGER REFERENCES customers(id) -- many orders per customer
--   amount: REAL -- order total in USD
--
-- Table: customers (grain: 1 row per customer)
--   id: INTEGER PRIMARY KEY
--   city: TEXT -- customer home city
```

## 6. How would you select relevant table descriptions with FAISS for a question about revenue by city?

**Answer**  
Embed each table description document (including columns, grain, and foreign keys), index them in FAISS, and retrieve top-*k* tables for the question—making sure to follow foreign-key metadata so joining tables (`orders` + `customers`) are never dropped.

```python
from langchain_community.vectorstores import FAISS

docs = [
    "Table orders(id, customer_id, amount): order revenue; joins customers on customer_id = customers.id",
    "Table customers(id, city): customer city location; referenced by orders.customer_id",
]
store = FAISS.from_texts(docs, embedding=embeddings)
relevant_docs = store.similarity_search("total revenue by city", k=2)
```

## 7. How would you use a prompt template to request a single read-only query for a SQLite database?

**Answer**  
Pin the dialect, inject only allowed schema metadata, and explicitly instruct one SQLite `SELECT` (or `WITH ... SELECT`) statement—while still validating independently in code afterward because prompts alone never guarantee read-only safety.

```python
from langchain_core.prompts import ChatPromptTemplate

sql_prompt = ChatPromptTemplate.from_messages([
    ("system", (
        "Generate exactly ONE read-only SQLite SELECT query using only the schema below. "
        "No INSERT, UPDATE, DELETE, DROP, PRAGMA, or multiple statements.\nSchema:\n{schema}"
    )),
    ("human", "{question}"),
])
```

## 8. How would you represent the proposed SQL and an explanation using a Pydantic model?

**Answer**  
Use a `BaseModel` with non-empty validators so structured output returns clean, typed `sql` and `explanation` fields ready for downstream validation without fragile regex scraping of markdown fences.

```python
from pydantic import BaseModel, field_validator

class SQLProposal(BaseModel):
    sql: str
    explanation: str

    @field_validator("sql", "explanation")
    @classmethod
    def must_not_be_blank(cls, v: str) -> str:
        cleaned = v.strip()
        if not cleaned:
            raise ValueError("Field must not be empty")
        return cleaned
```

## 9. Why might a plausible join multiply totals?

**Answer**  
Joining a parent table (`orders`) to a one-to-many child table (`order_items`) repeats every parent row—including `orders.amount`—once per matching child row, inflating `SUM(orders.amount)` (**fan-out bug**). Always verify table grain before joining, and pre-aggregate the child table in a CTE or compute totals from the line-item grain instead.

## 10. How would you verify that every referenced table and column exists?

**Answer**  
Parse the SQL into an AST (using a parser like `sqlglot`, not brittle regexes), resolve table aliases, collect all referenced tables and columns (ignoring CTE names as physical tables), and compare against an allowlist built from trusted schema metadata.

```python
import sqlglot
from sqlglot import exp

def unknown_tables(sql: str, allowed_tables: set[str], dialect: str = "sqlite") -> set[str]:
    tree = sqlglot.parse_one(sql, read=dialect)
    cte_names = {cte.alias_or_name.lower() for cte in tree.find_all(exp.CTE)}
    refs = {t.name.lower() for t in tree.find_all(exp.Table) if t.name} - cte_names
    return refs - {t.lower() for t in allowed_tables}
```

## 11. What checks should occur before executing generated SQL?

**Answer**  
Run layered deterministic checks before hitting the database: confirm a **single statement** (`SELECT`/`WITH` only, no DDL/DML/PRAGMA), verify all **tables and columns** exist on the user's authorized allowlist, apply **row limits and query timeouts**, and execute over a **read-only database connection** (e.g., SQLite `mode=ro`).

```python
import sqlite3
import sqlglot
from sqlglot import exp

def is_safe_readonly_select(sql: str) -> bool:
    statements = sqlglot.parse(sql, read="sqlite")
    if len(statements) != 1 or statements[0] is None:
        return False
    return isinstance(statements[0], (exp.Select, exp.Union)) and not any(
        statements[0].find_all((exp.Insert, exp.Update, exp.Delete, exp.Drop, exp.Alter, exp.Command))
    )

# Open SQLite strictly read-only:
# conn = sqlite3.connect("file:analytics.db?mode=ro", uri=True)
```

## 12. How would you check a generated query against a small example with known totals?

**Answer**  
Execute the query against a tiny, hand-verified fixture database containing **repeated join keys** (to catch fan-out), **NULL values**, **empty groups** (`LEFT JOIN` behavior), and **boundary dates**, then assert exact row values and independently summed totals match your expected numbers.

## 13. How would you read a validated SELECT result into Pandas using `pd.read_sql_query`?

**Answer**  
Pass the validated SQL string, the restricted read-only connection, and parameterized values (`params=...`)—never string-interpolate user values directly into SQL.

```python
import pandas as pd

def run_validated_query(validated_sql: str, conn, params: dict | None = None) -> pd.DataFrame:
    return pd.read_sql_query(validated_sql, conn, params=params)
```

## 14. How would you route an invalid column reference to one correction attempt and stop after a second failure?

**Answer**  
Store `attempts` and the sanitized validation `error` in state. If validation fails and `attempts < 2`, route back to the SQL-correction node with the error and allowed schema; on a second failure, stop at a terminal fallback node.

```python
def route_after_validate(state: dict) -> str:
    if state.get("sql_valid") is True:
        return "execute"
    if state.get("attempts", 0) < 2:
        return "fix_sql"
    return "fallback"

builder.add_conditional_edges(
    "validate_sql",
    route_after_validate,
    {"execute": "execute_sql", "fix_sql": "generate_sql", "fallback": "give_up"},
)
```

## 15. How would you distinguish an empty result from a failed query?

**Answer**  
Treat them as two distinct statuses in state: a **valid empty query** executes cleanly without exceptions and returns a DataFrame with `df.empty == True` (0 rows, meaning *"no matching records"*), whereas a **failed query** raises a validation or execution error and sets `status="error"` with a sanitized message. Never silently turn an exception into an empty table.

## 16. Why can matching an expected SQL string be an unreliable evaluation method?

**Answer**  
Exact string matching rejects valid queries that express the exact same computation using different aliases, join order, CTEs vs subqueries, formatting, or `COALESCE`/`WHERE` equivalents. Prefer **execution-based evaluation** comparing normalized result sets against gold queries across edge-case fixtures, supplemented by structural checks where needed (e.g., disallowing `SELECT *` or missing `LIMIT`).

## 17. How would you test two different queries that return identical rows on a small dataset?

**Answer**  
Write targeted adversarial fixtures where the two queries *could* diverge: add **NULLs** in join/group/filter columns, **duplicate foreign-key matches** (1-to-many fan-out), **unmatched parent rows** (`INNER` vs `LEFT JOIN`), ties in `ORDER BY`/`LIMIT`, and boundary dates. Comparing outputs on those edge cases quickly exposes subtle semantic differences.

## 18. How would you verify a generated chart reflects the grouping and units of the result?

**Answer**  
Verify chart metadata directly against the returned DataFrame: check that the **x-axis/categories** match the SQL `GROUP BY` columns, **plotted values** match the aggregated column without unintended re-summing or truncation, and **axis labels, titles, and units** (e.g., USD, %) match the schema glossary and independently summed totals.
