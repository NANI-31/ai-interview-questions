# Spreadsheets — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How do relative, absolute and mixed references behave when copied?

**Answer**  
**Relative** references (e.g., `A1`) shift both row and column relative to how far you copy the formula. **Absolute** references (e.g., `$A$1`) lock both row and column so the target never moves—ideal for tax rates or lookup tables. **Mixed** references lock only one axis: `$A1` locks column A while rows shift, and `A$1` locks row 1 while columns shift.

## 2. What would `=B2*$F$1` become if copied one row down and one column to the right?

**Answer**  
`=C3*$F$1`. The relative reference `B2` shifts down one row (`2 → 3`) and right one column (`B → C`), becoming `C3`, while the absolute reference `$F$1` stays completely locked. This pattern is standard for applying a single fixed rate or constant in `F1` across a whole table.

## 3. What changes when you copy `$A2`, `A$2` and `$A$2` across a table?

**Answer**  
Assuming you copy one row down and one column right:
- `$A2` → `$A3` (column A is locked; row shifts from 2 to 3)
- `A$2` → `B$2` (row 2 is locked; column shifts from A to B)
- `$A$2` → `$A$2` (both column A and row 2 stay locked)

Mixed references let one single formula fill an entire 2D grid by reading row headers from column A and column headers from row 2.

## 4. How do COUNT and COUNTA differ?

**Answer**  
`COUNT(range)` counts only cells containing **numeric values** (including Excel dates and times, which are stored as serial numbers) and skips text, blanks, and booleans/errors. `COUNTA(range)` counts **all non-empty cells**—numbers, text, errors, and formulas returning `""` (empty string). A common trap is running `COUNT` on text-formatted IDs or `COUNTA` on columns padded with `""` formula results.

## 5. What distinguishes SUMIF from SUMIFS?

**Answer**  
`SUMIF` evaluates **one** condition and places the sum range **last**: `=SUMIF(criteria_range, criteria, [sum_range])` (omitting `sum_range` sums `criteria_range` itself). `SUMIFS` evaluates **one or more** conditions with AND logic and places the sum range **first**: `=SUMIFS(sum_range, criteria_range1, criteria1, ...)`. Prefer `SUMIFS` even for a single condition so adding a second criterion later never rearranges arguments.

## 6. How would you use `SUMIF` to total column C for rows whose region in column A is East?

**Answer**  
`=SUMIF(A:A,"East",C:C)`. Here `A:A` is the criteria range, `"East"` is the case-insensitive match condition, and `C:C` is the sum range. In production sheets, prefer bounded ranges (e.g., `A2:A5000` and `C2:C5000`) for performance and to avoid accidentally including summary or header rows, and ensure `"East"` has no trailing spaces.

## 7. How would you sum column C where column B is Paid and column A falls in March 2025?

**Answer**  
`=SUMIFS(C:C,B:B,"Paid",A:A,">="&DATE(2025,3,1),A:A,"<"&DATE(2025,4,1))`. Using `DATE(2025,3,1)` and strict `< DATE(2025,4,1)` avoids locale-dependent text date bugs and cleanly captures timestamps occurring anytime on March 31 (whereas `"<=2025-03-31"` misses `2025-03-31 14:30`). Confirm column A stores real numeric dates, not text strings.

## 8. Why does `SUMIFS` require the criteria ranges to line up with the sum range?

**Answer**  
`SUMIFS` checks conditions position-by-position across aligned arrays—testing row `k` of each criteria range to decide whether to include row `k` of the sum range. If ranges have different lengths (e.g., `C2:C100` vs. `A1:A100`), Excel either returns `#VALUE!` or (if offsets differ with equal lengths) silently sums the **wrong rows**. Always anchor every range to identical start and end rows.

## 9. How would you use `COUNTIF` to count scores of at least 60 in B2 through B100?

**Answer**  
`=COUNTIF(B2:B100,">=60")`. Comparison operators in `COUNTIF` must be wrapped in double quotes (e.g., `">=60"`, or `">="&E1` when referencing a threshold cell `E1`). Text strings, errors, and blank cells in `B2:B100` are not counted as `≥ 60`, though text-stored numbers like `"75"` may be ignored unexpectedly depending on format.

## 10. How would you use `COUNTIFS` to count orders from Pune in column A with status Paid in column B and value above 500 in column C?

**Answer**  
`=COUNTIFS(A:A,"Pune",B:B,"Paid",C:C,">500")`. All three criteria combine with **AND** logic, counting only rows matching every condition simultaneously. Notice `">500"` is strictly greater than `500` (use `">=500"` to include `500`). For large workbooks, swap full-column references for aligned bounded ranges (e.g., `$A$2:$A$5000`) to keep recalculation fast.

## 11. How would you use `AVERAGEIF` to calculate average pay in column C for Sales staff listed in column B?

**Answer**  
`=AVERAGEIF(B:B,"Sales",C:C)`. Excel matches `"Sales"` case-insensitively in column B, then averages the corresponding numeric cells in column C. If no rows match `"Sales"` (or all matching cells in C are blank/text), `AVERAGEIF` returns `#DIV/0!`, so wrap it in `IFERROR(...,"")` or `IFERROR(...,0)` only when a fallback makes analytical sense.

## 12. What happens to a conditional average when matching cells contain blanks or zeros?

**Answer**  
**Blank cells** (and text cells) inside the average range are completely ignored—excluded from both numerator and denominator. **Numeric zeros** (`0`) are valid numbers, so they add `0` to the numerator while **increasing the denominator by 1**, lowering the average. Distinguish true zero outcomes (e.g., `$0` commission) from missing entries (blank), because confusing them severely biases results.

## 13. Which formula would you enter in cell B2 to flag values that appear more than once in column A?

**Answer**  
`=COUNTIF($A:$A,A2)>1` (or `=COUNTIF($A$2:$A$1000,A2)>1` for bounded tables), returning `TRUE` on every duplicated row and `FALSE` on unique rows. To flag only the *second and subsequent* occurrences while keeping the first instance clean, use an expanding range: `=COUNTIF($A$2:A2,A2)>1`. Be aware that `COUNTIF` treats very long numeric IDs (>15 digits) with float precision limits.

## 14. What do the lookup value, table range, column number and final argument mean in `VLOOKUP`?

**Answer**  
In `=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])`:
1. `lookup_value`: the key you want to find (e.g., product code in `E2`).
2. `table_array`: the lookup table whose **first (leftmost) column** must contain the key.
3. `col_index_num`: the 1-based column position within `table_array` to return (`1` = key column, `2` = second column, etc.).
4. `range_lookup`: `FALSE` (`0`) for exact match; `TRUE` (`1`, default if omitted) for approximate match requiring an ascending-sorted key column.

## 15. How would you find the price of the product in E2 using exact matches on a product table in A2 through C100 with prices in column C?

**Answer**  
`=VLOOKUP(E2,$A$2:$C$100,3,FALSE)`. Locking `$A$2:$C$100` prevents the lookup table from drifting as you copy the formula down, `3` selects column C (the third column in `A:C`), and `FALSE` forces an exact match (returning `#N/A` if the product is absent rather than a wrong neighbor). Keep `E2` relative so each row looks up its own product.

## 16. Why might a lookup give a plausible but incorrect result when the exact-match setting is omitted?

**Answer**  
When the fourth argument in `VLOOKUP` (or third in `MATCH`) is omitted, Excel defaults to **approximate match** (`TRUE`), assuming the lookup column is sorted strictly ascending. On unsorted tables, binary search walks arbitrarily and returns the value from a completely unrelated row without raising an error—looking totally plausible on a casual glance. Always pass `FALSE` (or `0`) for exact ID/name lookups.

## 17. How would you return a name from column A using an ID in column B with `XLOOKUP`?

**Answer**  
`=XLOOKUP(E2,B:B,A:A)` (assuming the search ID sits in `E2`). Unlike `VLOOKUP`, `XLOOKUP` supports **left lookups** seamlessly (column A is left of column B), defaults to **exact match**, and uses separate lookup and return arrays so inserting unrelated columns between them never breaks the formula. Bound the ranges (e.g., `$B$2:$B$100`, `$A$2:$A$100`) to keep arrays aligned and fast.

## 18. How would you provide a fallback for an ID missing from a lookup table?

**Answer**  
Pass the optional fourth `[if_not_found]` argument in `XLOOKUP`: `=XLOOKUP(E2,$B$2:$B$100,$A$2:$A$100,"Missing")`. For older Excel versions using `VLOOKUP` or `INDEX/MATCH`, wrap the formula in `=IFNA(VLOOKUP(...),"Missing")` rather than `IFERROR(...)` so genuine bugs like `#REF!` or `#VALUE!` are not silently hidden behind `"Missing"`.

## 19. What happens when a lookup key appears twice?

**Answer**  
Standard top-to-bottom exact lookups (`VLOOKUP`, `INDEX/MATCH`, and default `XLOOKUP`) silently return the **first matching row** and ignore subsequent duplicates. That can hide conflicting records or outdated prices. To detect duplicates, check `COUNTIF(key_range, key) > 1`; in `XLOOKUP`, you can also pass `search_mode = -1` to grab the latest (bottom-most) entry if the table is sorted chronologically.

## 20. What does `MATCH` return that `INDEX` can use?

**Answer**  
`MATCH(lookup_value, lookup_array, 0)` returns the **1-based relative integer position** of the first exact match inside `lookup_array` (e.g., `4` if found in the fourth cell of `A2:A100`). `INDEX(return_array, row_num)` accepts that position integer and returns the value sitting at that exact offset in `return_array`. Remember both arrays must share the same starting row and length.

## 21. How would you combine `INDEX` and `MATCH` to look up an employee's department using an exact ID?

**Answer**  
Assuming employee IDs are in `A2:A100`, departments are in `C2:C100`, and the target ID is in `E2`: `=INDEX($C$2:$C$100,MATCH(E2,$A$2:$A$100,0))`. The `0` enforces an exact match, and locking both table ranges makes the formula safe to drag down. Unlike `VLOOKUP`, `INDEX/MATCH` works in any column direction and survives inserting new columns between A and C.

## 22. How can inserting a column affect an existing `VLOOKUP` formula?

**Answer**  
Because `VLOOKUP`'s column index is a **hard-coded integer** (e.g., `3`), inserting a new column inside the table range shifts the original target column to position `4` while the formula keeps returning column `3`—silently pulling the wrong field with no error message. Switching to `XLOOKUP` or `INDEX/MATCH` prevents this because Excel automatically adjusts referenced return column letters when columns are inserted.

## 23. Why might two IDs look identical but fail to match?

**Answer**  
Common hidden mismatches include **text vs. numeric storage** (`"00123"` vs. `123`), dropped or added **leading zeros**, trailing/leading **spaces** or non-breaking spaces (`CHAR(160)`), and invisible control characters from CSV exports. Normalize both sides using `TRIM(CLEAN(...))` (and `SUBSTITUTE(...,CHAR(160)," ")`) and convert types consistently via `TEXT()` or `VALUE()` before matching.

## 24. How would you explain the difference between filters and pivot tables?

**Answer**  
**Filters** simply hide rows that do not meet your criteria—preserving row-level granularity without reshaping or aggregating the dataset. **Pivot tables** actively group, reshape, and aggregate records (sum, count, average, % of total) into a multi-dimensional summary table without altering the raw source data. Use filters to inspect specific records; use pivot tables to summarize patterns across dimensions.

## 25. How would you build a monthly sales pivot by region?

**Answer**  
Select the raw transaction table (ideally formatted as an Excel Table with `Ctrl+T` so it auto-expands), insert a Pivot Table, drag **Order Date** into **Rows** (right-click → Group → Months & Years so multiple years do not merge together), drag **Region** into **Columns**, and drag **Sales** into **Values** set to **Sum**. Format the values consistently and verify no text dates break grouping.

## 26. Which fields would you place in rows, columns, values and filters for a Pivot Table comparing product revenue across regions?

**Answer**  
Place **Product** in **Rows** (easier to read long lists vertically), **Region** in **Columns** (typically fewer categories for side-by-side comparison), **Revenue** in **Values** aggregated as **Sum**, and **Reporting Period** (or Order Status/Channel) in **Filters** (or Slicers for interactive toggling). Avoid putting high-cardinality fields in Columns, which forces excessive horizontal scrolling.

## 27. Why might a Pivot Table count amounts instead of summing them?

**Answer**  
Excel defaults to **Count** whenever a field contains **even one blank cell or text value** (including `"N/A"`, `"-"`, or numbers formatted/imported as text) anywhere in the source column. Clean the source column so every row holds a true numeric value (or blank only if switching manually), then right-click the field in **Values** → **Value Field Settings** → **Sum** (and format currency).

## 28. How would you verify that newly added rows are included in a refreshed Pivot Table?

**Answer**  
Open **PivotTable Analyze → Change Data Source** and confirm the highlighted range extends down to the final new row (converting raw data to an Excel Table prevents stale ranges automatically). After clicking **Refresh**, reconcile the Pivot Table's grand total and record count against `SUM()` / `COUNTA()` on the source table so silently excluded bottom rows are caught immediately.

## 29. How would you reconcile a Pivot Table total with a `SUMIFS` result for one region?

**Answer**  
Align every constraint first: confirm identical date boundaries, region spelling, status filters, and source table range (checking for hidden rows or excluded blanks). Compare `Pivot Total − SUMIFS Total`; if nonzero, inspect the exact variance by filtering the raw data for duplicate keys, trailing spaces in region names, text-formatted numbers, or unrefreshed pivot cache data.

## 30. How do dates differ from text that looks like a date?

**Answer**  
Real Excel dates are stored internally as **numeric serial numbers** (days since 1900-01-01, with fractional decimals representing time of day), so they sort chronologically, group into months/years in Pivot Tables, and support arithmetic (`End − Start`). Text dates (e.g., `"03/05/2025"` imported with wrong locale) sort alphabetically (`"10/..."` before `"2/..."`), break date filters in `SUMIFS`, and return errors in date math.

## 31. Why can rounding displayed values change a manual reconciliation?

**Answer**  
Cell number formatting changes only **how a number looks on screen**, not the full-precision decimal stored underneath. For instance, three cells storing `10.4` display as `10` each—summing visibly to `30`—while Excel's underlying sum equals `31.2` and displays as `31`. Keep unrounded values for calculations and apply `ROUND()` explicitly only where business/accounting policy mandates rounded line totals.

## 32. How would you copy a `COUNTIFS` formula across a region-by-month summary while keeping the source ranges fixed and changing the criteria cells?

**Answer**  
Assume regions are listed down column `D` (starting in `D2`), month headers run across row `1` (starting in `E1`), and raw data lives in `A2:B500`:

`=COUNTIFS($A$2:$A$500,$D2,$B$2:$B$500,E$1)`

Both source ranges use full absolute references (`$A$2:$A$500`, `$B$2:$B$500`), `$D2` locks column D while shifting down rows, and `E$1` locks row 1 while shifting across columns. One formula then fills the entire grid cleanly.
