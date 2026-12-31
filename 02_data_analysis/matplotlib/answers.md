# Matplotlib — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How do a Figure, Axes and Axis relate?

**Answer**  
A `Figure` is the entire canvas/window that holds one or more plots; each `Axes` is an individual plotting area (containing the data, title, legend, and labels); and each `Axis` (`xaxis`, `yaxis`) controls one coordinate scale, tick locations, and tick formatters. Prefer the object-oriented API (`fig, ax = plt.subplots()`) over `plt.*` state globals for multi-panel or production code.

## 2. How do bar charts and histograms differ?

**Answer**  
Bar charts display values for **discrete categories** with separated bars (where order may be categorical or sorted by value), whereas histograms summarize the **distribution of a continuous numeric variable** grouped into contiguous numeric bins whose bar heights represent frequencies or densities. Adding gaps or reordering bins in a histogram misrepresents the underlying continuous scale.

## 3. What distinguishes scatter plots from line charts?

**Answer**  
Scatter plots display individual `(x, y)` observations as unlinked markers to examine correlation, clusters, or outliers without assuming sequence. Line charts connect consecutive points to emphasize **continuity and trend** over an ordered variable such as time. Using a line chart for unordered categorical or cross-sectional points implies a false sequential transition.

## 4. When would you choose a boxplot instead of a histogram?

**Answer**  
Choose a boxplot when comparing medians, interquartile ranges (IQR), skewness, and potential outliers across **many groups side by side** in compact space. Choose a histogram when inspecting the detailed shape of a single distribution—such as bimodality, gaps, or exact bin counts—because boxplots compress multimodal distributions into identical summary boxes.

## 5. How would you import `matplotlib.pyplot` and draw a line chart from a list of months and revenue figures?

**Answer**  
Import `matplotlib.pyplot as plt`, create an explicit `(fig, ax)` pair with `plt.subplots()`, guard against mismatched input lengths, label axes and title, and render with `plt.show()`.

```python
import matplotlib.pyplot as plt

if len(months) != len(revenue):
    raise ValueError("months and revenue must have equal length")

fig, ax = plt.subplots(figsize=(8, 4))
ax.plot(months, revenue, marker="o")
ax.set(title="Monthly Revenue", xlabel="Month", ylabel="Revenue ($)")
fig.tight_layout()
plt.show()
```

## 6. Why should date values be ordered before connecting points on a line chart?

**Answer**  
Matplotlib draws line segments strictly in the order points appear in the input arrays—it does not sort `x` automatically. Unsorted dates produce zigzagging lines that loop backward across time, hiding true trends and visually fabricating reversals. Always sort by parsed `datetime` (not alphabetical month strings like `"Apr"`, `"Aug"`, `"Dec"`) before calling `plot()`.

## 7. How do `plt.title`, `plt.xlabel` and `plt.ylabel` help a reader interpret a chart?

**Answer**  
They make a chart self-contained: `title` states the key question or takeaway, while `xlabel` and `ylabel` identify the variables *and their units* (e.g., `"Revenue (USD thousands)"`, `"Latency (ms)"`). Without units and labels, readers cannot verify scale, spot truncated axes, or compare charts across reports. On OO axes, use `ax.set_title()`, `ax.set_xlabel()`, and `ax.set_ylabel()`.

## 8. How would you compare monthly sales for two products and identify each line with a legend?

**Answer**  
Plot both series on the same `Axes` with explicit `label=` arguments, distinct colors/linestyles (for colorblind accessibility), and call `ax.legend()`.

```python
fig, ax = plt.subplots(figsize=(8, 4))
ax.plot(months, sales_a, label="Product A", marker="o")
ax.plot(months, sales_b, label="Product B", marker="s", linestyle="--")
ax.set(title="Monthly Sales Comparison", xlabel="Month", ylabel="Sales ($)")
ax.legend()
fig.tight_layout()
```

## 9. How would you add a grid without making the data hard to read?

**Answer**  
Use subtle, low-alpha gridlines placed *behind* the data (`ax.set_axisbelow(True)`) and restrict them to the primary numeric axis (`axis="y"` for bar charts) so they aid value estimation without adding visual clutter.

```python
ax.set_axisbelow(True)
ax.grid(axis="y", linestyle="--", linewidth=0.6, alpha=0.3)
```

## 10. How do you calculate sales per region before calling `plt.bar`?

**Answer**  
Aggregate with `groupby(..., dropna=False)` if missing regions should be visible, sort values for easier comparison, and pass the resulting index and values to `ax.bar()`.

```python
s = df.groupby("region", dropna=False)["sales"].sum().sort_values(ascending=False)
fig, ax = plt.subplots(figsize=(7, 4))
ax.bar(s.index.astype(str), s.values)
ax.set(title="Sales by Region", xlabel="Region", ylabel="Total Sales ($)")
fig.tight_layout()
```

## 11. How would you produce a bar chart directly from a grouped Pandas Series with `.plot(kind="bar")`?

**Answer**  
Call `.plot(kind="bar", ax=ax)` on the aggregated Series so you retain full Matplotlib `Axes` control for labels, rotation, and saving.

```python
fig, ax = plt.subplots(figsize=(7, 4))
(
    df.groupby("region")["sales"]
    .sum()
    .sort_values(ascending=False)
    .plot(kind="bar", ax=ax, rot=30)
)
ax.set(title="Sales by Region", xlabel="Region", ylabel="Total Sales ($)")
fig.tight_layout()
```

## 12. How would you keep long category names readable with `plt.xticks`?

**Answer**  
Rotate labels to 45° with right horizontal alignment (`ha="right"`) so the end of each label anchors cleanly under its tick mark, then adjust margins with `tight_layout()`. (For very long labels, horizontal bar charts with `barh()` are often even easier to read.)

```python
plt.xticks(rotation=45, ha="right")
plt.tight_layout()
```

## 13. How do bin boundaries influence a histogram?

**Answer**  
Bin width and starting offset dramatically change perceived shape: overly wide bins smooth away multimodality and skew, while overly narrow bins amplify random sampling noise into spiky artifacts. Shifting bin edges can even split a single peak in two. Test a few choices (e.g., `"fd"` Freedman–Diaconis, `"sturges"`, or domain-meaningful widths) or complement with a KDE/ECDF.

## 14. How would you plot order amounts with `plt.hist` and mark the mean and median using `axvline`?

**Answer**  
Drop `NaN` values before computing summary lines and plotting, pass explicit labels to each `axvline()`, and call `legend()` so the skew between mean and median is immediately visible.

```python
import numpy as np

clean = np.asarray(amounts, dtype=float)
clean = clean[~np.isnan(clean)]

fig, ax = plt.subplots(figsize=(8, 4))
ax.hist(clean, bins="auto", alpha=0.75, edgecolor="white")
ax.axvline(clean.mean(), color="crimson", linestyle="--", linewidth=1.8, label=f"Mean: {clean.mean():.2f}")
ax.axvline(np.median(clean), color="navy", linestyle="-", linewidth=1.8, label=f"Median: {np.median(clean):.2f}")
ax.set(title="Order Amounts", xlabel="Amount ($)", ylabel="Count")
ax.legend()
fig.tight_layout()
```

## 15. What does the middle line of a boxplot represent?

**Answer**  
The line inside the box marks the **median (50th percentile)**—not the mean. The box spans the interquartile range (IQR) from the 25th (`Q1`) to 75th (`Q3`) percentile, whiskers typically extend to the most extreme points within `1.5 × IQR` of the box edges, and points beyond appear as outlier markers. If the median sits off-center, the distribution is skewed.

## 16. How would you compare price distributions for two categories using `boxplot`?

**Answer**  
Strip `NaN` entries from each group (Matplotlib's `boxplot` does not automatically ignore `NaN` in plain arrays), pass them together with `tick_labels`, and keep both on the same y-scale for fair visual comparison.

```python
clean_a = [p for p in prices_a if p is not None and p == p]  # drops None/NaN
clean_b = [p for p in prices_b if p is not None and p == p]

fig, ax = plt.subplots(figsize=(6, 4))
ax.boxplot([clean_a, clean_b], tick_labels=["Category A", "Category B"])
ax.set(title="Price Distribution by Category", ylabel="Price ($)")
fig.tight_layout()
```

## 17. How would you use `plt.scatter` to explore study hours and exam results?

**Answer**  
Plot `hours` on the x-axis (predictor) and `scores` on the y-axis (outcome) using moderate transparency (`alpha`) so overlapping points remain visible.

```python
fig, ax = plt.subplots(figsize=(7, 4))
ax.scatter(hours, scores, alpha=0.65, edgecolors="none")
ax.set(title="Study Hours vs. Exam Score", xlabel="Study Hours", ylabel="Score (%)")
ax.grid(alpha=0.25)
fig.tight_layout()
```

## 18. How would you add a horizontal target line with `axhline`?

**Answer**  
Use `ax.axhline()` at `y=target` with a dashed style and `label=` so it renders across the full current x-span without hardcoding x-coordinates.

```python
ax.axhline(y=target, color="crimson", linestyle="--", linewidth=1.5, label=f"Target ({target})")
ax.legend()
```

## 19. When should a scatter plot have a `colorbar` and what values should it describe?

**Answer**  
Add a colorbar whenever marker color (`c=`) encodes a **continuous numeric variable** (e.g., age, temperature, probability)—not categorical classes, which belong in a legend. Pass the mappable returned by `ax.scatter()` to `fig.colorbar(sc, ax=ax, label="...")` and clearly specify the variable name, units, and whether a diverging or sequential colormap is used.

## 20. What does `plt.subplots(1, 2)` return?

**Answer**  
It returns a 2-tuple `(fig, axes)`: the `Figure` container and a 1D NumPy `ndarray` of length `2` containing the left and right `Axes` objects (`axes[0]` and `axes[1]`). Note that for a 2D grid like `plt.subplots(2, 2)`, `axes` is a 2D array indexed as `axes[row, col]`, whereas `plt.subplots(1, 1)` returns a single `Axes` directly (unless `squeeze=False`).

## 21. How would you put a histogram and a boxplot for the same values side by side?

**Answer**  
Create a 1×2 figure with `plt.subplots(1, 2, figsize=(10, 4))`, plot into `axes[0]` and `axes[1]` independently after removing `NaN` values, and finish with `tight_layout()`.

```python
import numpy as np

clean = np.asarray(x, dtype=float)
clean = clean[~np.isnan(clean)]

fig, axes = plt.subplots(1, 2, figsize=(10, 4))
axes[0].hist(clean, bins="auto", edgecolor="white")
axes[0].set(title="Histogram", xlabel="Value", ylabel="Count")

axes[1].boxplot(clean, vert=True)
axes[1].set(title="Boxplot", ylabel="Value")

fig.tight_layout()
```

## 22. How does `tight_layout()` help with overlapping labels?

**Answer**  
`fig.tight_layout()` automatically inspects visible titles, tick labels, and axis labels across subplots, then recomputes subplot paddings and outer margins so neighboring text stops colliding or getting clipped at figure edges. Note that it can still miss external legends or `suptitle()`—for those, pass `rect=[0, 0, 1, 0.95]`, use `constrained_layout=True`, or save with `bbox_inches="tight"`.

## 23. When is sharing axes across subplots misleading?

**Answer**  
Sharing axes (`sharex=True` or `sharey=True`) is misleading when subplots measure **different units** (e.g., revenue in dollars vs. conversion rate in percent) or **vastly different scales** (e.g., 10 vs. 10⁶), flattening the smaller series into a visually unreadable line and implying direct magnitude equivalence. Share axes specifically when comparing identical metrics across groups or aligned time periods.

## 24. What makes a truncated axis misleading for a bar chart?

**Answer**  
Bar charts encode magnitude strictly through **bar length from a zero baseline**. Starting the y-axis above zero (say at `95` for values `96` and `98`) makes a 2% difference look like a 300% jump, distorting perception. Always start bar-chart value axes at `0`; when zooming into small absolute changes matters, switch to a line or dot plot and label the axis limits clearly.

## 25. How would you save a chart with `savefig` before displaying or closing it?

**Answer**  
Call `fig.savefig()` *before* `plt.show()` (which can clear the active figure in some backends) using `dpi=150`–`300` and `bbox_inches="tight"` to prevent clipped labels, then close `fig` to free memory in loops.

```python
fig.tight_layout()
fig.savefig("sales.png", dpi=150, bbox_inches="tight")
plt.show()
plt.close(fig)
```

## 26. What would you check if a saved figure were blank?

**Answer**  
First check call order—calling `plt.show()` before `plt.savefig()` resets the active canvas in interactive backends, so call `fig.savefig()` directly on the saved `Figure` reference before `show()`/`close()`. Next confirm you plotted onto that exact `fig`/`ax`, verify arrays are nonempty and not all `NaN`, check axis limits (`xlim`/`ylim`) didn't hide the data, and ensure alpha isn't `0` or color identical to the background.
