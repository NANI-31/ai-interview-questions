# MySQL — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How do MySQL and MySQL Workbench serve different purposes?

**Answer**  
MySQL is the relational database server engine that stores tables, enforces constraints, manages transactions, and executes SQL queries. MySQL Workbench is the graphical client desktop tool developers use to connect to a MySQL server, browse schemas, run queries, inspect execution plans, and design ER diagrams.

## 2. How would you select a schema and inspect the available tables before writing a query?

**Answer**  
Switch the active default schema with `USE`, list its tables, and inspect column names, types, nullability, and keys before composing joins.

```sql
USE analytics_db;
SHOW TABLES;
DESCRIBE customers;
```

## 3. How would you confirm that you are querying the intended database in Workbench?

**Answer**  
Run `SELECT DATABASE(), @@hostname, @@port, CURRENT_USER();` in the active query tab to verify the exact server, port, user, and default schema—never rely solely on the bolded schema name in the Navigator panel, because each tab tracks its own session state.

## 4. Which column would you choose as a key in a customer table and why?

**Answer**  
Pick an immutable surrogate primary key such as `customer_id BIGINT AUTO_INCREMENT` (or UUID) for reliable foreign keys and compact InnoDB clustered indexing. Keep real-world identifiers like `email` as a separate `UNIQUE NOT NULL` constraint, because customers occasionally change their email addresses.

## 5. How would you identify a join column shared by customers and orders?

**Answer**  
Look for foreign-key constraints connecting the two tables in `INFORMATION_SCHEMA.KEY_COLUMN_USAGE`, and confirm matching data types, collations, and sign attributes (e.g., both `BIGINT UNSIGNED`) so MySQL can use indexes cleanly without implicit casting.

```sql
SELECT TABLE_NAME, COLUMN_NAME, REFERENCED_TABLE_NAME, REFERENCED_COLUMN_NAME
FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = DATABASE()
  AND TABLE_NAME = 'orders'
  AND REFERENCED_TABLE_NAME = 'customers';
```

## 6. How would you check a newly imported table for missing values and duplicate customer IDs?

**Answer**  
Run a conditional missingness count across key columns alongside a `GROUP BY ... HAVING COUNT(*) > 1` check to surface duplicates immediately—including `NULL` counts, which `COUNT(col)` alone hides.

```sql
SELECT
    COUNT(*) AS total_rows,
    SUM(customer_id IS NULL) AS null_ids,
    SUM(email IS NULL OR TRIM(email) = '') AS missing_emails
FROM customers_staging;

SELECT customer_id, COUNT(*) AS dup_count
FROM customers_staging
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

## 7. How would you write a query to find missing email addresses in `customers(id,email)`?

**Answer**  
Check both `IS NULL` and blank whitespace strings using `TRIM(email) = ''`, because imported CSV files frequently store empty cells as empty strings rather than SQL `NULL`.

```sql
SELECT id, email
FROM customers
WHERE email IS NULL OR TRIM(email) = '';
```

## 8. How would you return the three best-selling products by quantity from `sales(product_id,quantity)`?

**Answer**  
Aggregate quantity per product with `SUM(quantity)`, filter out null quantities safely with `COALESCE`, sort descending with `product_id` as a deterministic tie-breaker, and apply `LIMIT 3`.

```sql
SELECT product_id, COALESCE(SUM(quantity), 0) AS total_qty
FROM sales
GROUP BY product_id
ORDER BY total_qty DESC, product_id ASC
LIMIT 3;
```

## 9. How would you use `LEFT JOIN` and `IS NULL` to find products in `products(id)` that never appear in `sales(product_id)`?

**Answer**  
Left-join `products` to `sales` and keep rows where the right-side join key is `NULL`—an anti-join pattern that preserves unmatched products without `NOT IN`'s `NULL` trap.

```sql
SELECT p.id
FROM products AS p
LEFT JOIN sales AS s
  ON s.product_id = p.id
WHERE s.product_id IS NULL;
```

## 10. Why can filtering rows before grouping produce a different total from filtering groups after aggregation?

**Answer**  
`WHERE` removes individual rows *before* `SUM` or `COUNT` runs, directly changing each group's aggregate value (for example, excluding refunded rows drops a store's total). `HAVING` runs *after* grouping, so it keeps or removes entire groups based on their already-computed totals without altering values inside surviving groups.

## 11. How would you break a long report into named steps using two CTEs?

**Answer**  
Chain two comma-separated `WITH` clauses (supported in MySQL 8.0+): keep row filtering and cleaning in the first CTE, aggregate in the second, and perform final presentation or thresholds in the outer query.

```sql
WITH valid_orders AS (
    SELECT customer_id, amount
    FROM orders
    WHERE status = 'paid' AND amount IS NOT NULL
),
customer_totals AS (
    SELECT customer_id, SUM(amount) AS total_spend
    FROM valid_orders
    GROUP BY customer_id
)
SELECT customer_id, total_spend
FROM customer_totals
WHERE total_spend > 1000
ORDER BY total_spend DESC, customer_id ASC;
```

## 12. How would you show a running monthly sales total per store in `monthly(store,month,total)`?

**Answer**  
Use `SUM(total) OVER (...)` partitioned by `store` and ordered by `month` with an explicit `ROWS` frame so duplicate months cannot cause peer-group jumps.

```sql
SELECT
    store,
    month,
    total,
    SUM(COALESCE(total, 0)) OVER (
        PARTITION BY store
        ORDER BY month ASC
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM monthly
ORDER BY store, month;
```

## 13. How would you use `ROW_NUMBER()` to keep one latest payment per invoice from `payments(id,invoice_id,paid_at)`?

**Answer**  
Partition by `invoice_id`, order by `paid_at DESC, id DESC` so timestamp ties break deterministically, and keep rows where `rn = 1` in the outer query.

```sql
WITH ranked AS (
    SELECT
        id,
        invoice_id,
        paid_at,
        ROW_NUMBER() OVER (
            PARTITION BY invoice_id
            ORDER BY paid_at DESC, id DESC
        ) AS rn
    FROM payments
)
SELECT id, invoice_id, paid_at
FROM ranked
WHERE rn = 1;
```

## 14. What would you inspect when Workbench reports an unknown column after you add a table alias?

**Answer**  
Once a table is given an alias (e.g., `FROM orders AS o`), references to the original table name (`orders.amount`) become invalid in `SELECT`, `WHERE`, `ON`, and `ORDER BY`. Check for leftover original table prefixes, typos, missing comma separators, and confirm the column exists in that table's `DESCRIBE` output.

## 15. How would you determine whether a displayed row limit is hiding records from your report?

**Answer**  
Workbench defaults to `Limit Rows: 1000` in SQL Editor preferences and silently appends `LIMIT` to queries without one. Compare the grid row count against an explicit `SELECT COUNT(*)` of the same query without limits, and check the toolbar's limit dropdown (`Don't Limit`) or Action Output message.

## 16. How would you confirm that a result grid and an exported spreadsheet contain the same totals?

**Answer**  
Compute row count, numeric column sums, and min/max dates directly in SQL and compare them against the spreadsheet's `COUNT`, `SUM`, and `MIN`/`MAX` formulas. Watch for silent spreadsheet corruption such as dropped rows from Workbench's row limit, CSV locale decimal/separator mismatches, or leading zeros stripped from IDs.
