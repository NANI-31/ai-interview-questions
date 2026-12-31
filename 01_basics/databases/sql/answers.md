# SQL — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is the difference between a relation and a row?

**Answer**  
A relation is the table schema and its full set of tuples (defined by column names, data types, and constraints), whereas a row (tuple) is a single record representing one instance of the table's grain. For example, `customers` is the relation; the record `(42, 'Ada', 'London')` is one row.

## 2. What is the logical processing order of a SELECT statement?

**Answer**  
SQL evaluates clauses conceptually in this order: `FROM` / `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `WINDOW` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT`/`OFFSET`. That explains why column aliases defined in `SELECT` cannot be referenced inside `WHERE` (which runs earlier) but work in `ORDER BY`.

## 3. How would you select only the name and city columns from `customers(id,name,city)`?

**Answer**  
List the required columns explicitly rather than using `SELECT *`, which reduces network payload and insulates queries from future schema additions.

```sql
SELECT name, city
FROM customers;
```

## 4. How would you list distinct cities from `customers(id,city)` in alphabetical order?

**Answer**  
Combine `SELECT DISTINCT` with `ORDER BY city ASC`, excluding `NULL` rows if missing cities should not appear as a blank entry.

```sql
SELECT DISTINCT city
FROM customers
WHERE city IS NOT NULL
ORDER BY city ASC;
```

## 5. How would you return the five largest paid orders from `orders(id,status,amount)` with ties broken by ID?

**Answer**  
Filter to paid, non-null amounts first, sort descending by `amount` with `id ASC` (or `DESC`, consistently) as a deterministic tie-breaker, and limit to five rows.

```sql
SELECT id, status, amount
FROM orders
WHERE status = 'paid' AND amount IS NOT NULL
ORDER BY amount DESC, id ASC
LIMIT 5;
```

## 6. Why does `amount = NULL` fail to find missing values?

**Answer**  
SQL uses three-valued logic (`TRUE`, `FALSE`, `UNKNOWN`), where `NULL` represents an unknown value rather than an ordinary number or string. Any equality comparison against `NULL`—even `NULL = NULL`—evaluates to `UNKNOWN`, which `WHERE` filters out; always use `amount IS NULL` or `amount IS NOT NULL`.

## 7. Why can LIMIT return different records without a deterministic ordering?

**Answer**  
Relational tables have no guaranteed physical row order, so query engines may scan pages differently after updates, vacuuming, parallel execution, or plan changes. Without an `ORDER BY` ending in a unique tie-breaker (such as `id`), `LIMIT` and `OFFSET` can silently drop or duplicate rows across consecutive queries.

## 8. When would you choose COUNT(*) over COUNT(column)?

**Answer**  
Use `COUNT(*)` when you want the total number of rows regardless of missing values, and `COUNT(column)` when you want only rows where that specific column is non-null. For instance, if 100 orders exist and 15 lack a `coupon_code`, `COUNT(*)` returns `100` while `COUNT(coupon_code)` returns `85`.

## 9. How do `SUM`, `AVG` and `COUNT` treat NULL amounts?

**Answer**  
`SUM(amount)`, `AVG(amount)`, and `COUNT(amount)` all ignore `NULL` values completely—crucially, `AVG(amount)` divides by the count of non-null rows, not total rows. If a column holds `[10, 20, NULL]`, `SUM` is `30`, `COUNT(amount)` is `2`, `AVG` is `15`, and `COUNT(*)` is `3` (all-`NULL` returns `NULL` for `SUM`/`AVG`).

## 10. What distinguishes DISTINCT from GROUP BY?

**Answer**  
`DISTINCT` simply removes duplicate output rows after `SELECT` expressions are evaluated. `GROUP BY` collapses rows into groups *before* `SELECT`, enabling aggregate calculations (`SUM`, `COUNT`, `MAX`) and group-level filtering with `HAVING`; use `GROUP BY` when aggregating and `DISTINCT` when purely deduplicating.

## 11. How do WHERE and HAVING differ?

**Answer**  
`WHERE` filters individual input rows *before* grouping and cannot reference aggregate functions like `SUM(amount)`. `HAVING` filters entire groups *after* `GROUP BY` and aggregation finish—for example, `WHERE status = 'paid'` excludes unpaid orders before summing, whereas `HAVING SUM(amount) > 50000` drops low-revenue stores afterward.

## 12. How would you calculate sales by store using `sales(store,amount)` and keep stores whose totals exceed 50,000?

**Answer**  
Group rows by `store`, sum `amount`, and apply the threshold inside `HAVING` (not `WHERE`). Wrap `SUM` or filter out nulls as needed to keep comparisons crisp.

```sql
SELECT store, SUM(amount) AS total_sales
FROM sales
WHERE amount IS NOT NULL
GROUP BY store
HAVING SUM(amount) > 50000
ORDER BY total_sales DESC, store ASC;
```

## 13. How would you count unique customers per city using `COUNT(DISTINCT ...)` on `orders(city,customer_id)`?

**Answer**  
Group by `city` and apply `COUNT(DISTINCT customer_id)`, which counts each non-null customer ID once per city regardless of how many orders they placed.

```sql
SELECT city, COUNT(DISTINCT customer_id) AS unique_customers
FROM orders
GROUP BY city
ORDER BY unique_customers DESC, city ASC;
```

## 14. How would you explain the difference between INNER JOIN and LEFT JOIN?

**Answer**  
`INNER JOIN` returns only rows that have matching keys in both tables, discarding unmatched records on either side. `LEFT JOIN` returns every row from the left table along with matching right-table rows, filling right-table columns with `NULL` when no match exists (essential for preserving customers with zero orders).

## 15. What happens to a left join when a right-side condition moves from ON to WHERE?

**Answer**  
Moving a right-table filter like `o.status = 'paid'` from `ON` to `WHERE` discards unmatched left rows whose padded `o.status` is `NULL`, silently turning the `LEFT JOIN` into an `INNER JOIN`. Keep right-table filters in the `ON` clause when unmatched left rows must remain in the result.

## 16. How would you list users from `users(id)` with no records in `orders(id,user_id)`?

**Answer**  
Use a `LEFT JOIN ... WHERE o.user_id IS NULL` anti-join (or `NOT EXISTS`), both of which stay safe even if `orders.user_id` contains `NULL` values—unlike `NOT IN`, which returns zero rows whenever any `NULL` exists in the subquery.

```sql
SELECT u.id
FROM users AS u
LEFT JOIN orders AS o
  ON o.user_id = u.id
WHERE o.user_id IS NULL
ORDER BY u.id;
```

## 17. How would you count paid orders for every customer using `customers(id)` and `orders(id,customer_id,status)` including customers with zero paid orders?

**Answer**  
Put `o.status = 'paid'` inside the `LEFT JOIN`'s `ON` clause so customers without paid orders are retained, and use `COUNT(o.id)` (not `COUNT(*)`, which would return `1` for unmatched customers).

```sql
SELECT c.id AS customer_id, COUNT(o.id) AS paid_orders
FROM customers AS c
LEFT JOIN orders AS o
  ON o.customer_id = c.id
 AND o.status = 'paid'
GROUP BY c.id
ORDER BY c.id;
```

## 18. How can joining two one-to-many tables inflate totals?

**Answer**  
Joining two independent child tables directly to the same parent creates a Cartesian product per parent: an order with 3 payments and 2 refunds produces 3 × 2 = 6 rows, tripling refund sums and doubling payment sums. Pre-aggregate each child table per `order_id` before joining back to `orders`.

## 19. What would an inner join and a left join return for left keys [1,2,3] and right keys [1,1,3]?

**Answer**  
Both joins match every equal key pair, multiplying rows when duplicates exist on either side: `INNER JOIN` returns 3 rows with keys `[(1,1), (1,1), (3,3)]`. `LEFT JOIN` also retains unmatched left key `2`, returning 4 rows: `[(1,1), (1,1), (2,NULL), (3,3)]`.

## 20. How would you use a subquery to find orders above the average amount in `orders(id,amount)`?

**Answer**  
Compute the overall average inside a scalar subquery (filtering out `NULL` amounts implicitly via `AVG`) and compare each order's `amount` against it; orders with `NULL` amount are excluded safely by `>`.

```sql
SELECT id, amount
FROM orders
WHERE amount > (SELECT AVG(amount) FROM orders)
ORDER BY amount DESC, id ASC;
```

## 21. How would you return the second highest distinct salary from `employees(id,salary)`?

**Answer**  
Use `DISTINCT` with `ORDER BY salary DESC LIMIT 1 OFFSET 1` (filtering `salary IS NOT NULL`), or wrap `DENSE_RANK()` in a CTE if you prefer ANSI SQL that also handles ties cleanly. Note that this returns zero rows if fewer than two distinct salaries exist.

```sql
WITH ranked AS (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
    WHERE salary IS NOT NULL
)
SELECT DISTINCT salary AS second_highest_salary
FROM ranked
WHERE rnk = 2;
```

## 22. How would you find employees earning more than their department average in `employees(id,department,salary)`?

**Answer**  
Compute each department's average using a window function (`AVG(salary) OVER (PARTITION BY department)`) so every employee row keeps its detail without collapsing, then filter in an outer query. This avoids correlated subquery overhead on large tables.

```sql
WITH with_dept_avg AS (
    SELECT
        id,
        department,
        salary,
        AVG(salary) OVER (PARTITION BY department) AS dept_avg
    FROM employees
    WHERE salary IS NOT NULL
)
SELECT id, department, salary, dept_avg
FROM with_dept_avg
WHERE salary > dept_avg
ORDER BY department, salary DESC, id ASC;
```

## 23. How would you explain the role of `WITH ... AS` in a common table expression?

**Answer**  
A common table expression (CTE) defines a named temporary result set scoped to a single SQL statement, letting you break complex transformations into readable top-down steps instead of deeply nested subqueries. CTEs also allow reusing the same intermediate result multiple times and expressing recursive queries (like org charts) cleanly.

## 24. How would you write a CTE to find customers whose total spend exceeds the average customer total in `orders(customer_id,amount)`?

**Answer**  
First aggregate `amount` per customer inside a CTE (defaulting null sums safely via `COALESCE`), then compare each customer's total against the average of that CTE.

```sql
WITH customer_totals AS (
    SELECT customer_id, COALESCE(SUM(amount), 0) AS total_spend
    FROM orders
    GROUP BY customer_id
)
SELECT customer_id, total_spend
FROM customer_totals
WHERE total_spend > (SELECT AVG(total_spend) FROM customer_totals)
ORDER BY total_spend DESC, customer_id ASC;
```

## 25. How would you explain the difference between window functions and grouped aggregates?

**Answer**  
Grouped aggregates (`GROUP BY`) collapse multiple input rows into one summary row per group, losing row-level detail like individual order IDs or timestamps. Window functions (`OVER (...)`) calculate aggregates or rankings across a related partition while preserving every original input row intact.

## 26. How do ROW_NUMBER and RANK differ?

**Answer**  
`ROW_NUMBER()` assigns a strictly unique sequential integer (1, 2, 3, 4) to every row—even when values tie, making a secondary tie-breaker column essential for determinism. `RANK()` assigns the same rank to tied values and skips subsequent numbers (1, 2, 2, 4).

## 27. What distinguishes RANK from DENSE_RANK?

**Answer**  
Both assign equal rank numbers to tied rows, but `RANK()` leaves gaps matching the number of tied rows afterward (1, 2, 2, 4), while `DENSE_RANK()` never leaves gaps (1, 2, 2, 3). Use `DENSE_RANK()` when asking for the "top N distinct values including all ties."

## 28. For scores 95, 90, 90 and 70, what values do `RANK()` and `DENSE_RANK()` assign in descending order?

**Answer**  
In descending order `[95, 90, 90, 70]`, `RANK()` assigns `[1, 2, 2, 4]` because two rows share rank `2` and rank `3` is skipped. `DENSE_RANK()` assigns `[1, 2, 2, 3]` with no gap before `70`.

## 29. How does `PARTITION BY` change the result of `ROW_NUMBER()` for orders from multiple customers?

**Answer**  
Without `PARTITION BY`, `ROW_NUMBER()` numbers every order across the entire table in one continuous sequence. Adding `PARTITION BY customer_id` resets the numbering back to `1` independently for each customer, enabling per-customer rankings like "latest order per customer."

## 30. How would you use `SUM(amount) OVER (...)` to show each order beside its customer's total in `orders(id,customer_id,amount)`?

**Answer**  
Partition the window by `customer_id` with no `ORDER BY` so the frame spans all of that customer's orders instead of computing a running total.

```sql
SELECT
    id,
    customer_id,
    amount,
    SUM(COALESCE(amount, 0)) OVER (PARTITION BY customer_id) AS customer_total
FROM orders
ORDER BY customer_id, id;
```

## 31. How would you return the three highest distinct salaries and all tied employees per team from `staff(id,team,salary)`?

**Answer**  
Use `DENSE_RANK()` partitioned by `team` and ordered by `salary DESC` (excluding `NULL` salaries), then keep rows with `rnk <= 3` so ties never drop employees or skip distinct tiers.

```sql
WITH ranked AS (
    SELECT
        id,
        team,
        salary,
        DENSE_RANK() OVER (
            PARTITION BY team
            ORDER BY salary DESC
        ) AS rnk
    FROM staff
    WHERE salary IS NOT NULL
)
SELECT id, team, salary, rnk
FROM ranked
WHERE rnk <= 3
ORDER BY team, rnk, id;
```

## 32. How would you return the latest ticket per user from `tickets(id,user_id,created_at)` breaking ties by greatest ID?

**Answer**  
Partition by `user_id`, order by `created_at DESC, id DESC` with `ROW_NUMBER()`, and filter `rn = 1` in the outer query to guarantee exactly one deterministic row per user.

```sql
WITH ranked AS (
    SELECT
        id,
        user_id,
        created_at,
        ROW_NUMBER() OVER (
            PARTITION BY user_id
            ORDER BY created_at DESC, id DESC
        ) AS rn
    FROM tickets
)
SELECT id, user_id, created_at
FROM ranked
WHERE rn = 1
ORDER BY user_id;
```

## 33. How would you compute a running account balance from `entries(id,account_id,posted_at,delta)` ordered by timestamp then ID?

**Answer**  
Use `SUM(COALESCE(delta, 0)) OVER (...)` partitioned by `account_id`, ordered by `posted_at ASC, id ASC`, and specify `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` so ties never accumulate together.

```sql
SELECT
    id,
    account_id,
    posted_at,
    delta,
    SUM(COALESCE(delta, 0)) OVER (
        PARTITION BY account_id
        ORDER BY posted_at ASC, id ASC
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_balance
FROM entries
ORDER BY account_id, posted_at, id;
```

## 34. How would you return products purchased by at least five different customers from `purchases(customer_id,product_id)`?

**Answer**  
Group by `product_id` and filter using `HAVING COUNT(DISTINCT customer_id) >= 5`, which ignores duplicate purchases by the same customer and ignores `NULL` customer IDs.

```sql
SELECT product_id, COUNT(DISTINCT customer_id) AS unique_buyers
FROM purchases
WHERE customer_id IS NOT NULL
GROUP BY product_id
HAVING COUNT(DISTINCT customer_id) >= 5
ORDER BY unique_buyers DESC, product_id ASC;
```

## 35. How would you find missing calendar dates using `calendar(day)` and `visits(visit_date)`?

**Answer**  
Left-join the complete `calendar` spine to distinct dates (or directly to `visits`) and keep rows where `v.visit_date IS NULL`, returning every day with zero recorded visits.

```sql
SELECT c.day AS missing_date
FROM calendar AS c
LEFT JOIN visits AS v
  ON v.visit_date = c.day
WHERE v.visit_date IS NULL
ORDER BY c.day;
```

## 36. How would you return each order's total payments and refunds from `orders(id)`, `payments(order_id,amount)` and `refunds(order_id,amount)` without double counting?

**Answer**  
Pre-aggregate `payments` and `refunds` separately by `order_id` in CTEs before left-joining both to `orders`, and wrap sums in `COALESCE(..., 0)` so orders with zero payments or refunds report `0` instead of `NULL`.

```sql
WITH payment_totals AS (
    SELECT order_id, SUM(amount) AS total_paid
    FROM payments
    GROUP BY order_id
),
refund_totals AS (
    SELECT order_id, SUM(amount) AS total_refunded
    FROM refunds
    GROUP BY order_id
)
SELECT
    o.id AS order_id,
    COALESCE(p.total_paid, 0) AS total_paid,
    COALESCE(r.total_refunded, 0) AS total_refunded
FROM orders AS o
LEFT JOIN payment_totals AS p ON p.order_id = o.id
LEFT JOIN refund_totals AS r ON r.order_id = o.id
ORDER BY o.id;
```

## 37. How would you verify a SQL aggregation against a Pandas groupby on the same rows?

**Answer**  
Load the exact raw filtered input slice into Pandas, replicate `NULL` grouping semantics (`dropna=False` in Pandas matches SQL's `GROUP BY` including `NULL` group), cast keys and types identically, sort both outputs deterministically, and assert equality with a floating-point tolerance (`np.isclose` / `assert_frame_equal`).

```python
import pandas as pd

# SQL result loaded into sql_df(store, total_sales), raw rows in raw_df(store, amount)
pd_df = (
    raw_df.groupby("store", dropna=False, as_index=False)["amount"]
    .sum(min_count=1)
    .rename(columns={"amount": "total_sales"})
    .sort_values("store", na_position="last")
    .reset_index(drop=True)
)
sql_sorted = sql_df.sort_values("store", na_position="last").reset_index(drop=True)
pd.testing.assert_frame_equal(sql_sorted, pd_df, check_dtype=False, rtol=1e-9)
```
