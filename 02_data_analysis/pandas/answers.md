# Pandas — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How do Series and DataFrames represent labeled data?

**Answer**  
A `Series` is a 1D homogeneously typed array paired with an explicit row `Index` (e.g., one column or time series). A `DataFrame` is a 2D labeled table aligning multiple `Series` (potentially different dtypes) along a shared row `Index` and named column `Index`. Label alignment prevents silent row mismatches during arithmetic, joins, and reindexing.

## 2. How would you create a DataFrame from a dictionary containing product names and prices?

**Answer**  
Pass a dict mapping column names to equal-length sequences to `pd.DataFrame()`; Pandas automatically builds a default `RangeIndex(0, n)` and infers dtypes per column.

```python
import pandas as pd

df = pd.DataFrame({
    "product": ["Pen", "Book"],
    "price": [10.0, 50.0],
})
```

## 3. What happens if the lists used to build a DataFrame have unequal lengths?

**Answer**  
`pd.DataFrame({"a": [1, 2], "b": [1]})` immediately raises `ValueError: All arrays must be of the same length`, because every column in a tabular frame must share one row count. Note that a *scalar* is broadcast (`{"a": [1, 2], "b": 0}` works), and unequal `pd.Series` align on index labels, filling missing slots with `NaN`.

## 4. How would you load `sales.csv` with `pd.read_csv` and check whether the header loaded correctly?

**Answer**  
Load with explicit `encoding`, then inspect column names (checking for unexpected whitespace or `Unnamed: 0`), `shape`, `head()`, and `tail()` to catch misplaced headers or stray footer lines.

```python
import pandas as pd

df = pd.read_csv("sales.csv", encoding="utf-8")
print(df.shape)
print(df.columns.tolist())
print(df.head(3))
```

## 5. What do `head()` and `tail()` help you inspect?

**Answer**  
`df.head(n=5)` and `df.tail(n=5)` preview the first and last rows without printing massive tables. Checking both ends catches common ingestion issues: preamble metadata or shifted headers at the top, and summary `"Total"` rows, trailing blank lines, or truncated exports at the bottom. Pair with `df.sample(5)` to spot issues in the middle.

## 6. How would you obtain the row count, column count and column names?

**Answer**  
Unpack `df.shape` for `(n_rows, n_cols)` and convert `df.columns` with `.tolist()` (or `list(df.columns)`) for a plain Python list of column names.

```python
n_rows, n_cols = df.shape
cols = df.columns.tolist()
```

## 7. How do `df.info()`, `df.dtypes` and `df.describe()` complement one another?

**Answer**  
`df.info()` summarizes schema, non-null counts per column, index range, and RAM usage; `df.dtypes` gives a compact, programmatic `Series` of column types (useful for assertions); and `df.describe(include="all")` reports distributions (count, mean, std, quartiles, min/max for numeric; unique/top/freq for object/categorical). Together they expose missingness, wrong types, and impossible outliers before modeling.

## 8. Why might an amount column appear as text after importing a CSV?

**Answer**  
Pandas falls back to `object` (or `string`) dtype whenever even **one** entry cannot parse cleanly as a number—common culprits include currency symbols (`"$1,200"`), thousands commas, trailing spaces, `"N/A"`/`"-"` strings not listed in `na_values`, or stray footer text. Clean with `.str.replace(...)` followed by `pd.to_numeric(..., errors="coerce")` and inspect coerced `NaN` rows.

## 9. How do you preserve leading zeros in account IDs?

**Answer**  
Specify `dtype={"account_id": "string"}` (or `str`) directly inside `pd.read_csv()` so Pandas never parses `"00123"` as integer `123`. Casting *after* reading cannot recover stripped leading zeros.

```python
df = pd.read_csv("accounts.csv", dtype={"account_id": "string"})
```

## 10. How do `df["city"]` and `df[["city"]]` differ?

**Answer**  
`df["city"]` returns a 1D `Series` (assuming `"city"` is a unique column label), exposing `.str` / `.value_counts()` conveniences directly. `df[["city"]]` passes a list of names and always returns a 2D `DataFrame`—essential when passing inputs to scikit-learn estimators or functions that require tabular 2D shape.

## 11. What does `df.isnull().sum()` measure?

**Answer**  
`df.isnull()` (alias `df.isna()`) builds a boolean mask marking `NaN`, `None`, `NaT`, and `pd.NA` entries as `True`; calling `.sum()` counts those missing entries **per column** (`axis=0`). Remember it misses silent placeholders like `""`, `"N/A"`, `"null"`, or `-999`, which must be standardized first.

## 12. How do `unique()`, `nunique()` and `value_counts()` answer different questions?

**Answer**  
`s.unique()` returns a 1D array of distinct values *including* `NaN`; `s.nunique()` returns the integer count of distinct values (*excluding* `NaN` by default unless `dropna=False`); and `s.value_counts()` returns a frequency `Series` sorted descending (*excluding* `NaN` by default). Use `value_counts(normalize=True, dropna=False)` to audit category proportions plus missingness.

## 13. Why might the total from `value_counts()` be lower than the number of rows?

**Answer**  
`Series.value_counts()` drops missing markers (`NaN`, `None`, `pd.NA`, `NaT`) by default (`dropna=True`), so the sum of its counts equals non-null entries rather than `len(df)`. Pass `dropna=False` to surface missingness explicitly when reconciling row counts—a common debugging step before joins or groupby reports.

## 14. How do `.loc` and `.iloc` interpret an integer when the row labels are [10, 20, 30]?

**Answer**  
`.loc` is strictly **label-based**, so `df.loc[10]` selects the row labeled `10` (and `df.loc[0]` raises `KeyError`). `.iloc` is strictly **0-based positional**, so `df.iloc[0]` selects the first row (labeled `10`) and `df.iloc[10]` raises `IndexError`. Relying on `df.loc[0]` after filtering or dropping rows is a classic Pandas bug.

## 15. Which rows are selected by `df.loc[1:3]` and `df.iloc[1:3]` on a default integer index?

**Answer**  
`df.loc[1:3]` is **inclusive** on both ends and selects rows `1`, `2`, and `3` (3 rows). `df.iloc[1:3]` follows standard Python half-open slicing and selects positions `1` and `2` (2 rows, excluding `3`). Remembering "labels include stop, positions exclude stop" prevents off-by-one bugs.

## 16. How would you select just name and amount for paid orders with amount above 500?

**Answer**  
Use `.loc[mask, cols]` with parenthesized conditions and `&` in one step to avoid `SettingWithCopyWarning` chained indexing, adding `.copy()` if you plan to modify the filtered subset.

```python
mask = (df["status"] == "paid") & (df["amount"] > 500)
result = df.loc[mask, ["name", "amount"]].copy()
```

## 17. How do `&`, `|` and `~` combine or reverse boolean masks in Pandas?

**Answer**  
Pandas Series override bitwise operators for elementwise boolean logic: `&` is elementwise AND, `|` is elementwise OR, and `~` is elementwise NOT. Python's keywords `and`, `or`, and `not` cannot be overloaded and immediately raise `ValueError: The truth value of a Series is ambiguous`. Also watch nullable `boolean` dtypes where `pd.NA & True` stays `pd.NA`.

## 18. Why do separate comparisons need parentheses when constructing a compound filter?

**Answer**  
In Python's operator precedence table, `&`, `|`, and `~` bind **tighter** than comparison operators (`==`, `<`, `>`). Writing `df.status == "paid" & df.amount > 500` parses as `df.status == ("paid" & df.amount) > 500`, raising `TypeError`. Parentheses force each comparison to evaluate into a boolean `Series` before combining them.

## 19. How would you use `.isin()` to exclude three cities from a sales report?

**Answer**  
Negate `.isin()` with `~` and guard against `NaN` if missing cities should be preserved (since `pd.Series([np.nan]).isin([...])` is `False`, `~` *keeps* `NaN`).

```python
excluded = {"Pune", "Delhi", "Mumbai"}
filtered = df.loc[~df["city"].isin(excluded)].copy()
```

## 20. How would you use `sort_values` to sort by region ascending and revenue descending?

**Answer**  
Pass matching lists to `by=` and `ascending=`, specifying `na_position="last"` (the default) and `ignore_index=True` if you want a clean sequential index afterward.

```python
sorted_df = df.sort_values(
    by=["region", "revenue"],
    ascending=[True, False],
    na_position="last",
    ignore_index=True,
)
```

## 21. What does `isna()` identify that a comparison with zero does not?

**Answer**  
`isna()` detects *absence of data* (`np.nan`, `None`, `pd.NaT`, `pd.NA`)—remember `np.nan == np.nan` is `False`, so standard equality checks fail on missing floats. Zero (`0` or `0.0`) is a valid observed measurement, so confusing missing values with zeros distorts counts, medians, and averages.

## 22. How would you use `dropna` to remove only rows with a missing customer ID?

**Answer**  
Restrict deletion to `subset=["customer_id"]` so rows with harmless missing optional fields (like `notes` or `coupon_code`) stay intact.

```python
clean_df = df.dropna(subset=["customer_id"]).copy()
```

## 23. How would you fill missing amounts with the median of the available values using `fillna`?

**Answer**  
Compute the median first (ignoring `NaN` by default), check it isn't `NaN` (in case the entire column is empty), and assign the filled result explicitly rather than using `inplace=True`. In ML workflows, always fit the median on the *training split only* to avoid data leakage.

```python
median_amt = df["amount"].median()
df = df.copy()
if pd.notna(median_amt):
    df["amount"] = df["amount"].fillna(median_amt)
```

## 24. When could filling missing values with zero misrepresent a dataset?

**Answer**  
Replacing `NaN` with `0` is only valid when missing genuinely means "none occurred" (e.g., zero refunds for a completed order). For measurements like income, blood pressure, or customer rating, zero is an extreme/impossible fake reading that biases means downward, shrinks/inflates variance, and hides true missingness—prefer domain imputation (median/group median) plus an optional `is_missing` indicator flag.

## 25. How do `duplicated()` and `drop_duplicates()` differ?

**Answer**  
`df.duplicated()` returns a **boolean `Series`** marking repeated rows (`True` for duplicates under `keep="first"`/`"last"`/`False`) without removing anything—great for auditing how many duplicates exist and inspecting them (`df[df.duplicated(keep=False)]`). `df.drop_duplicates()` returns a new filtered `DataFrame` with the flagged duplicates actually removed.

## 26. How could you keep the latest row per account using timestamp and event ID?

**Answer**  
Sort ascending by `["timestamp", "event_id"]` (using `event_id` as a deterministic tie-breaker when timestamps collide), then call `drop_duplicates(subset=["account"], keep="last")`.

```python
latest = (
    df.sort_values(["timestamp", "event_id"], ascending=[True, True], kind="mergesort")
      .drop_duplicates(subset=["account"], keep="last")
      .reset_index(drop=True)
)
```

## 27. How would you calculate total revenue per region using `groupby`?

**Answer**  
Group by `"region"`, pass `dropna=False` if missing regions should appear instead of vanishing silently, and sum `"revenue"` (using `.reset_index()` for a flat table).

```python
revenue_by_region = (
    df.groupby("region", dropna=False)["revenue"]
      .sum()
      .reset_index(name="total_revenue")
)
```

## 28. How would you use `groupby().agg()` to compute minimum, maximum, mean and total spend for each customer?

**Answer**  
Use named aggregation or a list of function names on the `"spend"` column so column headers stay clean and flat.

```python
summary = (
    df.groupby("customer", dropna=False)["spend"]
      .agg(min_spend="min", max_spend="max", mean_spend="mean", total_spend="sum")
      .reset_index()
)
```

## 29. What is the difference between `size()` and `count()` on grouped data?

**Answer**  
`groupby().size()` returns a `Series` counting **all rows** in each group, *including* rows containing `NaN`. `groupby().count()` returns a count of **non-missing values** separately for each column. When a column has nulls, `count()` is strictly smaller than `size()`—confusing the two silently misreports group denominators or conversion rates.

## 30. Why might you call `reset_index()` after aggregation?

**Answer**  
By default `groupby()` moves grouping keys into the row `Index` (often a `MultiIndex`), which complicates downstream merges, plotting, CSV exports, and column-based filtering. Calling `.reset_index()` (or passing `as_index=False` in `groupby`) promotes those keys back into ordinary flat columns with a clean `RangeIndex`.

## 31. What does `idxmax()` return if several rows share the highest score?

**Answer**  
`idxmax()` returns the **index label of the first occurrence** of the maximum value (ignoring `NaN` by default; raising `ValueError` on all-`NaN` or empty Series in modern Pandas). If ties matter—for instance returning *all* co-leaders—filter explicitly with `df[df["score"] == df["score"].max()]` instead.

## 32. How would you use `idxmax()` and `.loc` to return the original highest-value order in each city?

**Answer**  
Drop rows with missing `"amount"` first (so all-`NaN` cities don't raise `ValueError`), verify the index is unique (`.loc` with duplicate labels would return extra rows), and index directly with `idxmax()`.

```python
valid = df.dropna(subset=["amount"]).reset_index(drop=True)
top_orders = valid.loc[valid.groupby("city", dropna=False)["amount"].idxmax()].copy()
```

## 33. How would you count distinct buyers in each product category?

**Answer**  
Call `.nunique()` on `"buyer_id"` per category (remembering `dropna=True` ignores null buyer IDs by default—verify whether guest checkouts should be counted separately).

```python
distinct_buyers = (
    df.groupby("category", dropna=False)["buyer_id"]
      .nunique(dropna=True)
      .reset_index(name="distinct_buyers")
)
```

## 34. How do merge and concat differ?

**Answer**  
`pd.merge()` performs relational SQL-style joins (`inner`, `left`, `right`, `outer`) matching rows on shared **key column(s)** (or indices). `pd.concat()` simply glues DataFrames together structurally—stacking rows vertically (`axis=0`, e.g., combining monthly files) or aligning columns side by side (`axis=1`) based solely on index/column labels, without relational key matching.

## 35. How does `pd.merge` handle unmatched keys in a left join?

**Answer**  
`pd.merge(left, right, on="id", how="left")` retains **every** row from `left` in original order and fills columns from `right` with missing values (`NaN`, `NaT`, or `pd.NA`) wherever no matching key exists in `right`. Note that a left join can still *increase* row count if `right` contains duplicate keys matching a left row.

## 36. How would you use `pd.merge` on two DataFrames whose customer ID columns have different names?

**Answer**  
Pass `left_on=` and `right_on=` explicitly, adding `validate=` to enforce expected cardinality and prevent accidental many-to-many explosions.

```python
merged = pd.merge(
    orders,
    customers,
    left_on="customer_id",
    right_on="id",
    how="left",
    validate="many_to_one",
)
```

## 37. How does an index-based `.join()` differ from merging on a named column?

**Answer**  
`df.join(other)` aligns `df`'s **index** against `other`'s **index** by default and performs a `left` join—concise for pre-indexed lookups or time series. `pd.merge()` defaults to an `inner` join and matches explicitly named columns cleanly (`on=`, `left_on=`, `right_on=`), offering clearer semantics and fewer index-reset surprises in typical ETL pipelines.

## 38. What would happen if a key appears twice in both tables of an inner merge?

**Answer**  
SQL/Pandas inner merges compute the **Cartesian product** for each matching key: `2` occurrences on the left × `2` occurrences on the right produce **`4` output rows** for that single key. In large datasets, accidental duplicates on both sides trigger catastrophic row explosions (`m × n`), double-counting revenue totals or exhausting RAM.

## 39. How could you find customers present only in the first of two datasets?

**Answer**  
Use negated `.isin()` on non-null IDs (or an outer merge with `indicator=True` filtered to `_merge == "left_only"` for auditing both keys and extra columns).

```python
only_in_first = first.loc[~first["id"].isin(second["id"].dropna())].copy()
```

## 40. How would you diagnose an unexpected row explosion after a merge?

**Answer**  
Check key uniqueness and top duplicate counts on both tables (`key.value_counts().head()`), check for high-frequency `NaN` keys (Pandas matches `NaN == NaN` inside merges!), inspect duplicate/unmatched flags with `indicator=True`, and re-run with `validate="many_to_one"` or `"one_to_one"` so Pandas fails fast with `MergeError`.

```python
print("Left dup keys:", left["customer_id"].duplicated().sum())
print("Right dup keys:", right["id"].duplicated().sum())
print("Left null keys:", left["customer_id"].isna().sum(), "Right null keys:", right["id"].isna().sum())
```

## 41. How would you use `pd.concat` to combine January and February sales and assign a fresh row index?

**Answer**  
Pass the list of DataFrames to `pd.concat(..., axis=0, ignore_index=True)` so duplicate `0, 1, 2...` row labels are replaced by a clean contiguous `RangeIndex` (and verify columns match first so mismatched names don't silently introduce `NaN` columns).

```python
combined = pd.concat([jan, feb], axis=0, ignore_index=True)
```

## 42. How does concatenating columns align rows when the indices differ?

**Answer**  
With `axis=1`, `pd.concat([a, b], axis=1)` aligns rows by matching **index labels** (default `join="outer"` takes the union of both indices), inserting `NaN` wherever a label exists in only one frame. If two frames share the same row order but carry different indices (e.g., after filtering), ignoring that mismatch silently shifts rows apart—call `.reset_index(drop=True)` on both only when positional alignment is truly intended.

## 43. How would you check that a join preserved the expected total order value?

**Answer**  
Run pre- vs. post-merge reconciliation assertions covering row count, distinct `order_id` count, summed `amount` (with float tolerance), and `_merge` match rates—immediately exposing dropped or duplicated orders.

```python
merged = pd.merge(orders, customers, on="customer_id", how="left", indicator=True, validate="many_to_one")

assert len(merged) == len(orders), "Row count changed!"
assert merged["order_id"].nunique() == orders["order_id"].nunique(), "Distinct orders changed!"
assert abs(merged["amount"].sum() - orders["amount"].sum()) < 1e-6, "Order value drifted!"
print(merged["_merge"].value_counts())
```
