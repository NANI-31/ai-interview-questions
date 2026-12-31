# IQR Outlier Detection — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does the interquartile range measure?

**Answer**  
The interquartile range is `IQR = Q3 − Q1`, which measures the spread of the middle 50% of ordered observations (between the 25th and 75th percentiles). Because it ignores the top and bottom 25%, it resists extreme values far better than range or standard deviation. A common caveat is that it ignores tail shape completely, so two very skewed distributions can share the same IQR.

## 2. How are quartiles estimated for a small even sample?

**Answer**  
Sort the sample ascending and state your interpolation convention explicitly, because libraries disagree on small samples. One common textbook method splits the even sample in half and takes each half's median, whereas NumPy and Pandas default to linear interpolation (`method="linear"`), computing position `p × (n − 1)`. On small datasets (e.g., `n = 6`), these methods can yield noticeably different fences.

## 3. Why use a median-based summary for skewed observations?

**Answer**  
The median depends on rank order rather than exact magnitudes, so adding or inflating a few extreme observations barely shifts it. In right-skewed data such as salaries or order values, the mean chases the tail and overstates the “typical” record, while the median and IQR remain stable anchors. Still, keep mean and totals visible when total volume or tail cost drives business decisions.

## 4. How do IQR fences compare with z-score cutoffs?

**Answer**  
IQR fences rely on quartiles (`Q1 − 1.5 × IQR` and `Q3 + 1.5 × IQR`), making them non-parametric and resistant to masking by extreme outliers. Z-score cutoffs (e.g., `|z| > 3`) rely on the mean and standard deviation, which assume approximate symmetry and get pulled toward the very outliers you want to detect—potentially hiding genuine extremes in small or heavily skewed samples.

## 5. Given Q1 of 20 and Q3 of 40, which of -15, 5, 70 and 80 fall outside the 1.5 IQR fences?

**Answer**  
Compute `IQR = Q3 − Q1 = 40 − 20 = 20`, giving the fence margin `1.5 × 20 = 30`.
- Lower fence: `20 − 30 = −10`
- Upper fence: `40 + 30 = 70`

Checking each value under strict inequality (`< −10` or `> 70`): **`−15`** and **`80`** fall outside and are flagged; `5` is inside, and `70` sits exactly on the upper boundary so it stays unflagged.

## 6. How should a value exactly on a fence be classified?

**Answer**  
Under the standard Tukey strict-inequality convention (`x < lower` or `x > upper`), a value lying exactly on either fence stays unflagged. Because floating-point rounding or quartile interpolation conventions can nudge borderline values by tiny amounts (like `1e−12`), document whether you use strict (`<`, `>`) or inclusive comparisons and inspect boundary points manually when stakes are high.

## 7. When does a zero IQR make the rule unhelpful?

**Answer**  
When more than 50% of values are identical—common in zero-inflated metrics, binary flags, or sparse count columns—`Q1 = Q3`, so `IQR = 0`. Both fences collapse onto that single constant, causing every distinct value to be flagged as an outlier. Switch to domain thresholds, non-zero subsets, or higher percentiles (e.g., P99) when IQR collapses.

## 8. How would you calculate Q1 and Q3 for `df["amount"]` with `.quantile(0.25)` and `.quantile(0.75)`?

**Answer**  
Call `.quantile()` on the numeric Series; Pandas skips `NaN` values automatically and uses linear interpolation by default. If the Series is empty or all missing, both return `NaN`, so verify non-null count before computing fences.

```python
s = df["amount"]
q1 = s.quantile(0.25)
q3 = s.quantile(0.75)
```

## 9. How would you use the IQR to calculate the lower and upper fences in Pandas?

**Answer**  
Subtract `q1` from `q3` to obtain the IQR, then extend `1.5 × iqr` below `q1` and above `q3` (or `3.0 × iqr` for “extreme” outer fences). Guard against `iqr == 0` when repeated values dominate the column.

```python
s = df["amount"]
q1, q3 = s.quantile(0.25), s.quantile(0.75)
iqr = q3 - q1
lower, upper = q1 - 1.5 * iqr, q3 + 1.5 * iqr
```

## 10. How would you create a boolean filter that returns rows below the lower fence or above the upper fence?

**Answer**  
Combine strict comparisons with the bitwise OR operator `|`, wrapping each condition in parentheses because `|` binds tighter than `<` and `>`. In Pandas, comparisons against `NaN` evaluate to `False`, so missing rows stay unflagged rather than raising errors.

```python
is_outlier = (s < lower) | (s > upper)
outlier_rows = df.loc[is_outlier]
```

## 11. How would you count and report the percentage of flagged nonmissing rows?

**Answer**  
Sum the boolean mask to count flagged records, and divide by `s.count()` (non-null count) rather than `len(s)` so missing values do not dilute the outlier rate. Guard against division by zero if every value is missing.

```python
n_valid = s.count()
n_flagged = int(is_outlier.sum())
pct_flagged = (100 * n_flagged / n_valid) if n_valid > 0 else 0.0
print(f"{n_flagged} / {n_valid} ({pct_flagged:.2f}%)")
```

## 12. How could a boxplot help confirm which observations need investigation?

**Answer**  
A boxplot visually places whiskers at the most extreme non-outlier observations within the 1.5×IQR fences and plots points beyond them individually, immediately showing whether outliers are isolated glitches or part of a heavy, continuous tail. Always treat flagged dots as investigation candidates—not automatic errors—and verify the underlying source records, units, and timestamps before altering data.

## 13. How would you flag outliers separately for each sales region in Pandas?

**Answer**  
Compute `q1` and `q3` per group using `transform` so every row inherits its own region's bounds without merging manually, then apply the strict fence comparison locally. Grouping prevents high-volume regions from masking small-region anomalies (or vice versa), though you should check small regions where sample size makes quartiles noisy.

```python
grp = df.groupby("region")["amount"]
q1 = grp.transform(lambda x: x.quantile(0.25))
q3 = grp.transform(lambda x: x.quantile(0.75))
iqr = q3 - q1
df["is_outlier"] = (df["amount"] < q1 - 1.5 * iqr) | (df["amount"] > q3 + 1.5 * iqr)
```

## 14. What would you do with missing values before calculating fences?

**Answer**  
Exclude missing values from quartile computation (which `.quantile()` does by default) and report the missing count and percentage separately alongside the outlier summary. Never fill missing values with `0` or the median before computing fences—zeros artificially deflate Q1 and widen tails, while median-filling shrinks IQR and causes legitimate observations to be wrongly flagged.

## 15. How do you evaluate the effect of clipping legitimate extreme transactions?

**Answer**  
Run a side-by-side sensitivity comparison of key metrics—totals, means, variances, segment rankings, and model errors—with and without clipping (winsorization). Legitimate extremes (like enterprise orders or whale customers) often drive real revenue, so clipping them for modeling can silently destroy business totals. Always preserve the raw unclipped column for auditability and document exact cap thresholds.

## 16. How would you explain an unusual SQLPilot result without calling it an error?

**Answer**  
Frame it neutrally as statistically unusual relative to the observed distribution—not as confirmed bad data. Explain that the figure cleared an anomaly threshold, then walk through verification checks: confirm units and currency, check table grain and join cardinality for duplication, inspect the reporting window, and trace representative source rows before deciding whether it reflects a bug or a genuine event.
