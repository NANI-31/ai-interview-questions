# SQLite — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does a local SQLite database differ from a MySQL server for practicing SQL?

**Answer**  
SQLite is an embedded, serverless engine that stores the entire database in a single local file (or memory) with zero daemon setup, making it ideal for notebooks and learning. MySQL runs as a separate networked server with user permissions, strict typing, richer concurrency, and multi-client write scaling.

## 2. How would you open an existing database file with `sqlite3.connect`?

**Answer**  
Verify the file path exists first so SQLite does not silently create an empty database file on a typo, then open it with `sqlite3.connect` and enable foreign keys (which SQLite disables by default per connection).

```python
import sqlite3
from pathlib import Path

db_path = Path("practice.db")
if not db_path.is_file():
    raise FileNotFoundError(f"Database not found: {db_path}")

conn = sqlite3.connect(str(db_path))
conn.execute("PRAGMA foreign_keys = ON;")
```

## 3. What does `sqlite3.connect(":memory:")` create and how long does the data remain available?

**Answer**  
`sqlite3.connect(":memory:")` creates a private, RAM-only SQLite database with zero disk files left behind—perfect for fast reproducible demos and unit tests. All tables and rows disappear immediately when that connection closes (or when the Python process exits), and a second `":memory:"` connection starts completely empty.

## 4. Why might connecting to a misspelled file path produce an empty database?

**Answer**  
By default, `sqlite3.connect("typo.db")` silently creates a brand-new empty file on disk instead of throwing a file-not-found error. Your subsequent `SELECT` then fails with `OperationalError: no such table`, often leading developers to suspect their schema script never ran; guard paths explicitly or use URI mode `mode=ro` when only reading.

## 5. How would you use `conn.executescript` to prepare a small practice table with sample rows?

**Answer**  
Pass a multi-statement SQL string (separated by semicolons) to `conn.executescript()`, which executes DDL and seed inserts together and commits implicitly. Avoid feeding untrusted user values into `executescript`; use parameterized `executemany()` for external data.

```python
conn.executescript("""
DROP TABLE IF EXISTS orders;
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    amount REAL
);
INSERT INTO orders (id, customer_id, amount) VALUES
    (1, 10, 45.0),
    (2, 10, 55.0),
    (3, 20, NULL);
""")
```

## 6. What arguments does `pd.read_sql_query` need to return a DataFrame?

**Answer**  
At minimum, `pd.read_sql_query(sql, con)` requires the SQL query string (`sql`) and an active database connection (`con`, such as a `sqlite3.Connection` or SQLAlchemy engine). Optionally pass `params=` as a tuple or dict for safe parameterized filtering (never f-strings with user input) and `parse_dates=` for date columns.

## 7. How would you read the first five rows of a table named orders into Pandas?

**Answer**  
Use `LIMIT 5` with an explicit `ORDER BY` inside the SQL query so only five deterministic rows are transferred into memory rather than loading the whole table and calling `.head(5)`.

```python
import pandas as pd

df = pd.read_sql_query(
    "SELECT * FROM orders ORDER BY id ASC LIMIT 5;",
    conn,
)
```

## 8. How would you write a small `sql(query)` function that reuses an existing connection?

**Answer**  
Wrap `pd.read_sql_query` in a concise helper bound to your open connection and forward optional `params` so queries stay readable and safe from SQL injection.

```python
import pandas as pd

def sql(query: str, params=None) -> pd.DataFrame:
    return pd.read_sql_query(query, conn, params=params)

# Example parameterized call
df = sql("SELECT id, amount FROM orders WHERE customer_id = ?;", params=(10,))
```

## 9. How would you inspect a returned DataFrame before using its numeric columns?

**Answer**  
Check `df.shape`, `df.dtypes`, and `df.isna().sum()` along with `df.describe()` (and a sample via `df.head()`). SQLite's dynamic typing allows mixed strings or `NULL`s inside a numeric column, which silently turns a Pandas column into `object` dtype or `NaN`s and breaks arithmetic until cleaned.

## 10. How would you check whether a query returned zero rows or a row containing a missing value?

**Answer**  
Check `df.empty` (or `len(df) == 0`) to detect zero returned rows, and `df.isna().any(axis=None)` (or `df.isna().sum()`) to detect missing values inside returned rows—crucial because an aggregate like `SELECT SUM(amount)` on zero matching rows returns *one* row containing `NULL`/`NaN`, not zero rows.

## 11. How would you compare SQL `COUNT(*)` with a Pandas count when a column contains missing values?

**Answer**  
SQL `COUNT(*)` matches `len(df)` (total rows including missing values), whereas SQL `COUNT(amount)` matches `df["amount"].count()` (non-null entries only). Confusing the two explains most off-by-N discrepancies when reconciling SQL reports with Pandas summaries.

```python
sql_counts = pd.read_sql_query(
    "SELECT COUNT(*) AS total_rows, COUNT(amount) AS non_null_amt FROM orders;",
    conn,
)
assert sql_counts.loc[0, "total_rows"] == len(df)
assert sql_counts.loc[0, "non_null_amt"] == df["amount"].count()
```

## 12. How would you load total spending per customer from `orders(customer_id,amount)` into a DataFrame sorted by spending?

**Answer**  
Push the `GROUP BY`, `COALESCE`, and deterministic `ORDER BY` into SQLite so Pandas receives compact, already-sorted totals.

```python
query = """
SELECT
    customer_id,
    COALESCE(SUM(amount), 0.0) AS total_spend
FROM orders
GROUP BY customer_id
ORDER BY total_spend DESC, customer_id ASC;
"""
spend_df = pd.read_sql_query(query, conn)
```

## 13. How would you find customers with no orders in two small SQLite tables and check the result manually?

**Answer**  
Run a `LEFT JOIN ... IS NULL` anti-join in SQLite, then cross-check against Python sets of distinct customer IDs from both tables so any missing or `NULL` key mismatch jumps out immediately.

```python
missing_sql = pd.read_sql_query(
    """
    SELECT c.id
    FROM customers AS c
    LEFT JOIN orders AS o ON o.customer_id = c.id
    WHERE o.customer_id IS NULL
    ORDER BY c.id;
    """,
    conn,
)
all_ids = set(pd.read_sql_query("SELECT id FROM customers;", conn)["id"])
ordered_ids = set(pd.read_sql_query("SELECT customer_id FROM orders WHERE customer_id IS NOT NULL;", conn)["customer_id"])
assert set(missing_sql["id"]) == (all_ids - ordered_ids)
```

## 14. What would you check when a query that worked in another notebook reports no such table?

**Answer**  
First inspect the current working directory and database file path (relative paths differ across notebook folders, often opening a blank DB), then check `SELECT name FROM sqlite_master WHERE type='table';` to see what actually exists. Also verify the setup cell ran in this kernel and that you did not open a fresh `:memory:` connection.

## 15. When should you close the SQLite connection in a notebook?

**Answer**  
Close it with `conn.close()` (after `conn.commit()` if you ran writes) in the final cleanup cell—or immediately inside a `with sqlite3.connect(...) as conn:` / `try...finally` block for standalone scripts—once all queries finish. Leaving file-backed connections open keeps WAL locks alive and prevents cleanly deleting or replacing the `.db` file.
