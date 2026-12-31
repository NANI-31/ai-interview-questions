# Feature Engineering — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What distinguishes a feature from a raw field?

**Answer**  
A raw field is an unprocessed value logged by an upstream system (such as `application_date`, `transaction_amount`, or free-text notes). A feature is a curated, transformed, or derived numeric/categorical representation engineered specifically for a model—such as `debt_to_income_ratio` or `tickets_last_7d`—validated to be leak-free and available at prediction time.

## 2. What changes if you replace feature selection with feature extraction?

**Answer**  
Feature selection keeps a subset of existing columns unchanged (e.g., dropping redundant features via L1 penalty or permutation importance), preserving direct interpretability. Feature extraction builds new lower-dimensional or transformed representations from raw inputs (e.g., PCA components, TF-IDF vectors, embeddings, or domain ratios), often boosting signal while reducing interpretability and requiring extra fitting pipelines.

## 3. When can an interaction help a linear classifier?

**Answer**  
A linear model (`z = w₁x₁ + w₂x₂ + b`) assumes each feature's log-odds contribution is additive and independent of the other. Adding a product interaction term (`w₃ · x₁ × x₂`) lets the slope of one variable depend on the value of another—for example, high `credit_utilization` being far riskier when `account_age_months` is low—capturing XOR-like or threshold synergy.

## 4. Why might a ratio be more informative than its components?

**Answer**  
Ratios normalize for scale and express relative burden or efficiency directly—for instance, `monthly_debt ÷ monthly_income = 0.45` communicates far more risk than knowing debt is \$2,000 without income context. Linear models and axis-aligned trees both struggle to approximate diagonal boundaries (`y ÷ x > c`) cleanly from raw components alone.

## 5. How should a debt-to-income feature handle zero income?

**Answer**  
Never divide blindly and emit `inf` or silently coerce zero-income borrowers to `0.0` (which falsely implies "zero risk"). Treat division by zero as missing (`np.nan`), add a dedicated binary flag (`income_is_zero_or_missing`), and apply your pipeline's agreed imputation strategy—or handle verified zero-income applicants with an explicit policy rule.

```python
import numpy as np

income = df["monthly_income"].replace(0, np.nan)
df["dti"] = df["monthly_debt"] / income
df["income_zero_or_missing"] = df["monthly_income"].isna() | (df["monthly_income"] == 0)
```

## 6. What can a date feature reveal about data collection?

**Answer**  
Inspecting timestamps and derived calendar fields (weekday, hour, day-of-month, month) often uncovers operational artifacts rather than customer behavior—such as nightly batch uploads clustering at `00:00`, weekend reporting gaps, holiday backlogs, or abrupt schema/volume shifts after a system release. Catching those prevents models from learning brittle pipeline quirks instead of real risk.

## 7. How would you write code to build a seven-day ticket count available at submission time?

**Answer**  
Filter strictly to prior events within the half-open window `[t − 7 days, t)` using `< t` so the current ticket (and any future tickets) are excluded—preventing self-leakage and look-ahead bias. Sort by customer and timestamp first; for large datasets, use `groupby().rolling("7D", closed="left")`.

```python
import pandas as pd

def count_prior_7d(df: pd.DataFrame) -> pd.Series:
    ordered = df.sort_values(["customer_id", "submitted_at"]).copy()
    counts = (
        ordered.set_index("submitted_at")
        .groupby("customer_id", sort=False)["ticket_id"]
        .rolling("7D", closed="left")
        .count()
        .fillna(0)
        .astype(int)
        .to_numpy()
    )
    return pd.Series(counts, index=ordered.index).reindex(df.index)
```

## 8. How could you extract useful text features without retaining identifiers?

**Answer**  
Run PII/identifier scrubbing first (regex masking for emails, phone numbers, account IDs, names, addresses) before any vectorization, then extract structured non-identifying signals: character/word counts, punctuation/uppercase ratios, sentiment or urgency keyword flags, or pruned TF-IDF n-grams fit strictly on training folds with `min_df` filtering out unique tokens.

## 9. What approach would you take to measure whether a new feature adds value beyond existing fields?

**Answer**  
Perform a controlled ablation on identical cross-validation folds: keep the model family, hyperparameters, preprocessing, and splits completely fixed, then compare fold-by-fold metric differences (`score_with − score_without`). Confirm the gain exceeds fold-to-fold noise, check permutation importance, verify out-of-time stability, and confirm the feature is cheap and leak-free to serve in production.

## 10. How would you identify redundant features among correlated predictors?

**Answer**  
Check pairwise correlation matrices (Pearson for linear, Spearman for monotonic), Variance Inflation Factor (VIF) for linear models, and hierarchical clustering of correlation distances. Pair statistical checks with domain definitions—two fields may measure the same concept in different units—and confirm via ablation on CV that dropping one leaves validation performance intact while reducing variance or maintenance cost.

## 11. Why might a seemingly useful feature become unavailable in production?

**Answer**  
Common causes include look-ahead availability (the field is finalized hours or days after the decision), missing online joins (present in the nightly data warehouse but absent in real-time APIs), third-party API latency/cost limits, deprecated upstream schemas, or regulatory/privacy restrictions prohibiting its use for automated decisions.

## 12. Which features would you derive from order date, quantity and unit price for a sales prediction task?

**Answer**  
From `order_date`, extract calendar seasonality (`day_of_week`, `month`, `is_weekend`, holiday flags) and lag/rolling sales computed strictly before the forecast horizon. Include scheduled `unit_price` or planned discounts only if known ahead of time; exclude actual order `quantity` and realized `line_value = quantity × unit_price` unless forecasting a separate post-quantity target, because they leak the outcome.

## 13. How would you derive loan duration from two date columns?

**Answer**  
Parse both columns explicitly as timezone-consistent datetimes, subtract `start_date` from `end_date`, and extract integer days via `.dt.days`. Validate edge cases immediately—check for negative durations (swapped dates or data errors) and missing/open-ended `end_date` values before feeding the feature to a model.

```python
import pandas as pd

start = pd.to_datetime(df["start_date"], errors="coerce", utc=True)
end = pd.to_datetime(df["end_date"], errors="coerce", utc=True)
df["loan_duration_days"] = (end - start).dt.days
assert (df["loan_duration_days"].dropna() >= 0).all(), "Found negative loan durations"
```

## 14. How would you turn a text category with three values into separate binary columns?

**Answer**  
Use `OneHotEncoder(handle_unknown="ignore", sparse_output=False)` fit strictly on the training column so all three categories map deterministically to binary indicator columns and unseen production categories safely produce zeros. Add `drop="first"` only for unregularized linear models that require avoiding dummy-variable multicollinearity.

```python
from sklearn.preprocessing import OneHotEncoder

ohe = OneHotEncoder(handle_unknown="ignore", sparse_output=False)
X_train_cat = ohe.fit_transform(X_train[["segment"]])
X_test_cat = ohe.transform(X_test[["segment"]])
print(ohe.get_feature_names_out(["segment"]))
```

## 15. How would you find a feature that repeats the target under a different name?

**Answer**  
Run univariate screening on the training split: compute Pearson/Spearman correlation, mutual information, or single-feature ROC-AUC (`≈ 1.0` is an immediate red flag), inspect `pd.crosstab` for categorical fields, and check column lineage/creation timestamps. A deterministic mapping or near-perfect single-feature score almost always indicates a renamed target proxy or post-outcome field.

## 16. How could a missing income flag complement median imputation?

**Answer**  
Median imputation fills missing income with a typical earner's value so models can run, but erases the distinction between "actually earns the median" and "failed to disclose income." Adding `income_missing` (`0/1` via `SimpleImputer(add_indicator=True)`) lets the model learn whether non-disclosure itself predicts higher default risk or distinct applicant segments.

## 17. What would you check before combining two highly correlated columns?

**Answer**  
Verify four things: compatible units and scales (e.g., INR vs. USD, monthly vs. annual), matching availability timestamps at scoring time, consistent missingness patterns (missing one vs. both may carry signal), and domain definitions—ensuring subtle differences (such as gross vs. net income, or credit limit vs. utilized balance) are not accidentally erased.

## 18. How would you compare validation scores before and after adding an income ratio?

**Answer**  
Compute the ratio strictly from point-in-time inputs inside the feature step, materialize identical `StratifiedKFold` splits, and compare paired fold-by-fold differences (`Δᵢ = score_with[i] − score_without[i]`). Inspect mean `Δ`, standard deviation of `Δ`, and how many folds improved (e.g., 5/5 vs. 3/5) rather than relying solely on average score overlap.

```python
import numpy as np
from sklearn.model_selection import StratifiedKFold, cross_val_score

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
splits = list(cv.split(X_base, y_train))
s_base = cross_val_score(pipe, X_base, y_train, cv=splits, scoring="roc_auc")
s_plus = cross_val_score(pipe, X_with_ratio, y_train, cv=splits, scoring="roc_auc")
diffs = s_plus - s_base
print(f"Δ folds={np.round(diffs, 4)} | mean Δ={diffs.mean():+.4f} | improved={(diffs > 0).sum()}/5")
```
