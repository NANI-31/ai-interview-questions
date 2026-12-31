# Plotly Express — Interview answers

[Practice the questions](./interview_questions.md)

## 1. When would an interactive bar chart be more informative than a static one?

**Answer**  
Use an interactive bar chart when readers need to explore exact values on hover, zoom into dense categories, or toggle individual series via legend clicks—for example, comparing revenue across 25 products and 6 regions in an HTML dashboard. Static charts remain better for fixed print reports, PDFs, or slides where every takeaway should be legible immediately without interaction.

## 2. How would you import Plotly Express as `px` and create a `px.bar` chart from a region and revenue DataFrame?

**Answer**  
Import `plotly.express` with the standard `px` alias, then pass the DataFrame plus column names for `x` and `y`. If the DataFrame contains repeated rows per region, aggregate first so Plotly renders one clean bar per region rather than stacked segments.

```python
import plotly.express as px

fig = px.bar(df, x="region", y="revenue", title="Revenue by Region")
fig.show()
```

## 3. What do the `x`, `y` and `color` arguments represent in a sales chart?

**Answer**  
In a vertical sales bar chart, `x` maps categories (such as month, product, or region) along the horizontal axis, `y` sets bar height (the numeric metric such as revenue or units), and `color` splits each category by a second variable—producing stacked or grouped colored segments with an automatic legend. Passing a numeric column to `color` instead renders a continuous color scale.

## 4. How would you aggregate repeated region rows before plotting one bar per region?

**Answer**  
Group by `region` with `as_index=False` so `region` stays a regular column that Plotly Express can reference directly by name, then sum `revenue`. Aggregating explicitly avoids silent overplotting or stacked sub-bars from transaction-level rows.

```python
totals = df.groupby("region", as_index=False)["revenue"].sum()
fig = px.bar(totals, x="region", y="revenue")
```

## 5. How would you display revenue by product and distinguish regions by color?

**Answer**  
Aggregate to one row per `(product, region)` pair, then pass `color="region"` and set `barmode="group"` for side-by-side bars (Plotly defaults to `"relative"` stacking). Explicitly setting `barmode="group"` makes direct cross-region comparisons easier on a shared baseline.

```python
by_prod_reg = df.groupby(["product", "region"], as_index=False)["revenue"].sum()
fig = px.bar(
    by_prod_reg,
    x="product",
    y="revenue",
    color="region",
    barmode="group",
)
```

## 6. When is a grouped bar chart easier to interpret than a stacked one?

**Answer**  
A grouped bar chart is easier whenever you want to compare individual subgroups across categories because every bar starts from the same zero baseline. In a stacked bar chart, only the bottom series shares that baseline; middle and top segments float, making accurate height comparisons hard. Choose stacked bars mainly when part-to-whole totals matter more than comparing individual series values.

## 7. How would you sort product totals before drawing the chart?

**Answer**  
Sort the aggregated DataFrame descending by `revenue` and lock that exact order via `category_orders` (or `xaxis={"categoryorder": "total descending"}`). Without explicit ordering, Plotly can reorder categories unexpectedly when multiple traces or missing combinations exist.

```python
totals = (
    df.groupby("product", as_index=False)["revenue"]
    .sum()
    .sort_values("revenue", ascending=False)
)
fig = px.bar(
    totals,
    x="product",
    y="revenue",
    category_orders={"product": totals["product"].tolist()},
)
```

## 8. What extra information would you include in hover text for a monthly sales chart?

**Answer**  
Add business context that explains why a total moved—such as order count, units sold, average order value, or month-over-month change—using `hover_data` while formatting numbers cleanly. Keep tooltips concise so readers spot anomalies (like flat revenue driven by fewer orders at higher prices) immediately.

```python
fig = px.bar(
    monthly,
    x="month",
    y="revenue",
    hover_data={"orders": True, "units": True, "revenue": ":,.0f"},
)
```

## 9. How would you use `fig.update_layout` to improve the chart title and axis labels?

**Answer**  
Call `fig.update_layout()` to replace raw column names with reader-friendly titles including units and currency, and optionally clean up legend or number formatting. Clear axis titles prevent stakeholders from guessing whether revenue is in USD, INR, or thousands.

```python
fig.update_layout(
    title="Monthly Sales Revenue",
    xaxis_title="Month",
    yaxis_title="Revenue (INR)",
    yaxis_tickformat=",",
    legend_title_text="Region",
)
```

## 10. What is the role of `fig.show()` in a notebook?

**Answer**  
`fig.show()` serializes the Plotly figure object to JSON/HTML and renders it interactively inside the notebook cell using the active renderer (e.g., `"notebook"`, `"plotly_mimetype"`, or `"browser"`). Creating `fig = px.bar(...)` alone builds the object in memory without guaranteeing display if it is not the cell's last expression. You can pass `renderer="browser"` or `fig.write_html("chart.html")` when a notebook environment strips embedded JS.

## 11. Why might a Plotly bar chart seem to show more sales than the source table?

**Answer**  
Two common causes inflate visual totals: plotting unaggregated transaction rows (which stacks dozens of faint individual rectangles per bar with hover artifacts), or upstream many-to-many merges duplicating sales rows before plotting. Double-check the DataFrame's grain, compare `df["revenue"].sum()` against the expected source total, and verify no duplicate category labels or stacked traces double-count rows.

## 12. How would you check whether a Pandas bar chart and a Plotly Express chart summarize the same records?

**Answer**  
Build both plots from the exact same aggregated DataFrame rather than passing raw data to Plotly and grouped data to Pandas. Then verify reconciliation programmatically: check identical row/category counts, matching sorted category labels, equal grand totals (`np.isclose`), and consistent missing-value or filter handling (since Pandas `.groupby()` drops `NaN` keys by default unless `dropna=False`).
