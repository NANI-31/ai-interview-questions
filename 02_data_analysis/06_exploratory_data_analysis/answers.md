# Exploratory Data Analysis — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What decision should an initial data profile support?

**Answer**  
An initial data profile should answer a go/no-go question: is the dataset complete, accurate, and aligned with the business question, time period, and target population to support reliable analysis? It surfaces gaps like truncated date ranges, missing keys, or biased cohorts before modeling wastes effort. For example, profiling might reveal that “active users” omits mobile signups from the past quarter.

## 2. How do you identify the unit of observation?

**Answer**  
State precisely what a single row represents (e.g., one order, one order line item, or one user-day) and identify the primary or composite key expected to be unique. Verify that grain empirically with `df.duplicated(subset=key).sum() == 0`. A common pitfall is aggregating order-level totals from line-item tables, which double-counts shipping fees or discounts.

## 3. What makes a column a potential identifier?

**Answer**  
A column is likely an identifier when it holds high-cardinality, nearly unique, stable values—such as `order_id`, UUIDs, or invoice numbers—and carries no ordinal or numeric meaning for arithmetic. Always confirm against source documentation and lineage rather than relying on uniqueness alone, because a continuous measurement like transaction amount or timestamp can also appear nearly unique.

## 4. How do you distinguish structural missingness from data loss?

**Answer**  
Cross-check missing values against domain rules and related status columns rather than treating every `NaN` identically. Structural missingness is expected by design—for example, a blank `ship_date` on a canceled or unshipped order—whereas a blank `ship_date` on a delivered order signals pipeline loss or failed logging. Flag the two separately before deciding whether to filter or impute.

## 5. Why compare mean and median for refund amounts?

**Answer**  
Comparing the mean and median immediately diagnoses skewness and outlier leverage. A handful of high-value bulk refunds can pull the mean far above the median, which reflects the typical transaction at the 50th percentile. When mean ≫ median, reporting only the mean misleads stakeholders about ordinary refund size, so show both alongside percentiles (e.g., P90, P95).

## 6. How would you check missing percentages and distinct values before reporting sales figures?

**Answer**  
Compute missingness rates and cardinality together, then inspect unexpected category labels (like trailing spaces, casing mismatches, or sentinel strings) before aggregating revenue. Including `dropna=False` catches missing categories that `nunique()` hides by default.

```python
summary = pd.DataFrame({
    "missing_pct": df.isna().mean() * 100,
    "n_unique": df.nunique(dropna=True),
    "dtype": df.dtypes,
})
unexpected_regions = df["region"].value_counts(dropna=False)
```

## 7. How would you calculate the proportion of orders with a refund using Pandas?

**Answer**  
Assuming one row per unique order and a non-null boolean `refunded` column, the mean evaluates `True` as `1` and `False` as `0`, directly yielding the refund rate. If nulls or duplicate order rows exist, deduplicate on `order_id` and explicitly handle missing flags so the denominator stays accurate.

```python
orders = df.drop_duplicates(subset="order_id")
refund_rate = orders["refunded"].dropna().astype(bool).mean()
# Verify missing flag count separately
missing_flags = orders["refunded"].isna().sum()
```

## 8. What does a positive value from `.skew()` suggest about the distribution of order amounts?

**Answer**  
Positive skewness indicates a right-skewed distribution with a longer, heavier upper tail than lower tail—typically driven by a small fraction of unusually large orders. Usually the mean exceeds the median in this regime. Keep in mind that `.skew()` is sensitive to single extreme points, so pair it with a histogram or boxplot rather than interpreting the number alone.

## 9. How would you compare a skewed distribution before and after investigating unusually large orders?

**Answer**  
Compare full distribution summaries side by side—histograms (optionally log-scaled), median, IQR, upper percentiles (P95/P99), and grand totals—before and after fixing verified errors like duplicate entries or unit mistakes. Preserve genuine high-value orders instead of blindly trimming them; if they dominate KPIs, report both overall figures and trimmed or segmented views for transparency.

## 10. How would you use `.corr()` to examine the relationship between discount and sales?

**Answer**  
Use Pandas' `.corr()` to compute the linear Pearson correlation between numeric columns, then immediately visualize the pair on a scatterplot to catch nonlinearity or extreme outliers. Coerce non-numeric strings and note that `.corr()` excludes pairwise missing rows automatically.

```python
corr = df["discount"].corr(df["sales"], method="pearson")
# Also check rank-based monotonicity when skewed or nonlinear
spearman = df["discount"].corr(df["sales"], method="spearman")
```

## 11. When does a scatterplot reveal a pattern that correlation misses?

**Answer**  
Pearson correlation measures only linear association, so it can hover near zero even when variables are strongly related. A scatterplot exposes U-shaped curves, thresholds, distinct clusters, heteroscedasticity (changing spread across x), and isolated outliers that distort the slope. For example, a symmetric parabola around zero produces `r ≈ 0` despite an exact deterministic relationship.

## 12. Why might a correlation between ad spend and revenue fail to establish cause and effect?

**Answer**  
Observational correlation cannot rule out confounders, reverse causality, or selection bias. Seasonality (e.g., holiday demand), product launches, or targeting warmer audiences can drive both higher ad spend and higher revenue simultaneously. Establishing causal impact requires a controlled experiment (like a geo-holdout or A/B test) or a carefully justified quasi-experimental design.

## 13. How do you compare regional performance when the regions have different customer counts?

**Answer**  
Normalize totals by region size—reporting sales per customer (or conversion rate and average order value) alongside total revenue and customer count. Raw totals conflate market size with commercial efficiency: a large region can lead in total revenue while trailing in per-customer spend. Always display the denominator so small-sample volatility stays visible.

## 14. What order should monthly revenue rows be in before calling `.shift(1)`?

**Answer**  
Sort chronologically within each reporting group (e.g., by `region`, then `month`) before calling `groupby(...).shift(1)`. Sorting globally without grouping leaks the last month of one region into the first month of the next. Also check for missing calendar months; if a month is absent from the table, `.shift(1)` compares non-consecutive periods rather than the true prior month.

## 15. How would you calculate month-over-month growth when the prior month's sales can be zero?

**Answer**  
Compute `((current − prior) ÷ prior) × 100` strictly where prior sales are nonzero (or positive), setting zero-base rows to `NaN` rather than letting Pandas produce `inf`. Report newly active periods separately (e.g., a boolean flag or absolute delta) so dashboards never misrepresent infinite growth.

```python
df = df.sort_values(["region", "month"]).copy()
df["prior_sales"] = df.groupby("region")["sales"].shift(1)
df["mom_pct"] = ((df["sales"] - df["prior_sales"]) / df["prior_sales"].where(df["prior_sales"] != 0)) * 100
df["new_activity"] = (df["prior_sales"] == 0) & (df["sales"] > 0)
```

## 16. How would you use `.pivot()` to display month by region with sales as values?

**Answer**  
When each `(month, region)` pair is strictly unique, `df.pivot()` reshapes long data directly into a wide matrix without aggregation. Duplicate index-column combinations raise a `ValueError`, so verify uniqueness or use `pivot_table()` instead.

```python
wide = df.pivot(index="month", columns="region", values="sales")
```

## 17. What would you do if several rows share the same month and region before a pivot?

**Answer**  
Aggregate to one row per `(month, region)` grain first using the metric-appropriate function—`sum` for additive quantities like revenue, or weighted `mean` for rates—or use `pivot_table()` directly. Never drop duplicates blindly unless they are verified ETL duplicates.

```python
monthly = df.groupby(["month", "region"], as_index=False)["sales"].sum()
wide = monthly.pivot(index="month", columns="region", values="sales")
# Equivalent shortcut:
wide = df.pivot_table(index="month", columns="region", values="sales", aggfunc="sum", fill_value=0)
```

## 18. What does a conversion funnel measure?

**Answer**  
A conversion funnel tracks the count and share of eligible users progressing through sequential steps toward a goal—such as visit → add to cart → checkout → purchase. It pinpoints where the largest drop-off occurs so teams can prioritize fixes. Define the entry cohort, event ordering, and attribution window clearly so every stage uses consistent logic.

## 19. If 1,000 people visit, 200 add to cart and 80 purchase, what are the step conversion rates and overall conversion rate?

**Answer**  
Calculate each step conversion as `stage ÷ previous stage` and overall conversion as `final stage ÷ entry stage`:
- Visit → add to cart: `200 ÷ 1,000 = 20%`
- Add to cart → purchase: `80 ÷ 200 = 40%`
- Overall (visit → purchase): `80 ÷ 1,000 = 8%` (check: `0.20 × 0.40 = 0.08`)

This assumes the 80 purchasers are a strict subset of the 200 cart users, and those 200 are a strict subset of the 1,000 visitors.

## 20. Which denominator would you use to measure drop-off between cart and payment?

**Answer**  
Use the count of distinct users (or sessions, if tracking session funnels) who reached the cart stage as the denominator, and count how many of those same users did not complete payment: `(cart_users − paid_users) ÷ cart_users`. Ensure strict cohort membership so repeat payers or direct-checkout users who skipped the cart do not distort or turn the drop-off negative.

## 21. How can multiple visits by one customer distort a user conversion funnel?

**Answer**  
Mixing grains—counting sessions at the top of the funnel and unique users at purchase, or counting raw events—inflates denominators and makes conversion look artificially low (or exceeds 100% if a user buys multiple times). Deduplicate consistently at the user ID level within a defined time window and enforce step ordering so a user is counted at most once per stage.

## 22. What defines a customer cohort in a retention analysis?

**Answer**  
A customer cohort is a fixed group of users who share a common starting event within the same time period—most commonly their signup month or first-purchase month. Cohorts isolate lifecycle behavior from overall growth: otherwise, a surge of brand-new customers masks deteriorating retention among older users. Keep cohort membership static once assigned.

## 23. How would you calculate second-month retention if 45 of 120 original signups returned?

**Answer**  
Divide the returning users from that exact cohort in month 2 by the original cohort size: `45 ÷ 120 = 0.375 = 37.5%`. Always keep the original baseline (`120`) in the denominator rather than month-1 survivors, and verify that all 45 returners actually belong to the initial 120-person cohort and had a full month-2 observation window.

## 24. How would you construct a cohort retention table using signup month and months since signup?

**Answer**  
Count unique active users for each `(signup_month, months_since_signup)` pair, divide every cell by its cohort's period-0 size, and pivot `months_since_signup` into columns. Left-join or filter future unobserved cells so they remain `NaN` rather than `0`.

```python
cohort_counts = (
    df.groupby(["signup_month", "months_since_signup"])["user_id"]
    .nunique()
    .unstack("months_since_signup")
)
cohort_sizes = cohort_counts[0]
retention = cohort_counts.div(cohort_sizes, axis=0)
```

## 25. Why should an unobserved future month be treated differently from a measured month with no returning users?

**Answer**  
An unobserved future month (right-censoring) has no data yet, whereas a measured `0` means the entire cohort had a chance to return and nobody did. Filling future months with zeros drags down average retention curves across cohorts and makes recent cohorts look broken. Leave unobserved cells as `NaN` and exclude them from cross-cohort averages.

## 26. How can an aggregate trend reverse within subgroups?

**Answer**  
This is Simpson's paradox: when subgroup sizes or weights differ sharply across groups, an overall average can point in the opposite direction of every individual subgroup. For example, Region A might outperform Region B in both small and large deals, yet trail overall if Region B handles mostly easier small deals. Always stratify by plausible confounders before drawing conclusions.

## 27. How would you detect duplicate entities with different IDs?

**Answer**  
Standardize key text fields first (lowercase, trim whitespace, strip punctuation, normalize phone/postal formats), then match on stable combinations such as normalized name + email, address, or tax ID—using fuzzy similarity for minor typos. Manually review borderline candidate pairs and check collision rates before merging, since aggressive matching can wrongly collapse distinct people or businesses sharing an address.

## 28. How could you check whether zero is a placeholder for missing income?

**Answer**  
Inspect documentation and raw source records, then plot the income distribution to look for an unnatural spike at exactly `0`. Cross-tabulate zeros by collection channel, form version, and customer status (e.g., employed applicants reporting `0` income strongly suggests default imputation). Compare downstream behavior of zero-income rows against true low-income rows versus `NaN` rows before treating zeros as missing.

## 29. What approach would you take to investigate suspicious spikes at round amounts?

**Answer**  
Check whether spikes align with legitimate business rules—such as fixed pricing tiers, subscription plans, gift cards, or credit caps—before assuming data corruption. If they do not, inspect raw records by channel, agent, or entry method for manual rounding, UI default values, or synthetic test data. Segmenting by timestamp and source usually isolates whether a spike comes from a system artifact or real customer behavior.

## 30. How would you turn an exploratory finding into a testable hypothesis?

**Answer**  
Translate the observation into a falsifiable statement specifying the target population, exact metric, expected direction and minimum meaningful effect size, and an independent test dataset or experiment. Crucially, do not test the hypothesis on the same data that inspired it—that inflates false positives via data snooping. For example: “Among returning mobile users, simplifying checkout raises 7-day purchase conversion by at least 1.5 percentage points in a two-week A/B test.”
