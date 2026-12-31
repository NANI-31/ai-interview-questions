# Data Preprocessing — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What belongs in a preprocessing pipeline?

**Answer**  
Include every deterministic, stateless formatting step (type normalization, schema ordering) alongside every stateful transformation learned from training data—such as imputation, encoding, scaling, and optional clipping or feature selection. Bundling them inside a scikit-learn `Pipeline` / `ColumnTransformer` guarantees identical logic across cross-validation folds, holdout evaluation, and production serving with zero train–serve skew.

## 2. When would you choose mean imputation over median imputation?

**Answer**  
Choose mean imputation when a numeric feature is roughly symmetric, unimodal, and free of severe outliers, because the sample mean has lower variance than the median under normality. Prefer median imputation for skewed distributions (salaries, loan amounts, dwell times) or data-entry extremes, where a single huge value shifts the mean dramatically.

## 3. How would you explain the difference between standardization and min-max scaling?

**Answer**  
Standardization (`z = (x − μ) ÷ σ`) centers features at zero with unit variance and preserves outlier spacing without bounding values. Min-max scaling (`x' = (x − x_min) ÷ (x_max − x_min)`) compresses training values into `[0, 1]` using training extrema, making it sensitive to outliers and allowing unseen values outside training bounds to fall outside `[0, 1]`.

## 4. What distinguishes deletion from imputation?

**Answer**  
Deletion removes rows (listwise) or columns containing missing values, avoiding invented data but shrinking sample size and introducing severe bias when data are not Missing Completely At Random (MCAR). Imputation fills missing entries with estimated values (median, mode, model-based, or constant) to preserve rows and signal—ideally paired with a missingness indicator when absence itself carries meaning.

## 5. When would you choose clipping over log transformation?

**Answer**  
Use clipping (winsorization) when extreme values represent measurement errors, caps, or policy boundaries that should be bounded without reshaping normal observations (e.g., capping age at `[18, 100]`). Use a log transform (`log(1 + x)` for non-negative `x`) when the entire distribution spans orders of magnitude and relative/percentage differences matter more than absolute gaps.

## 6. Which `SimpleImputer` strategy would you choose for a skewed salary column?

**Answer**  
Use `SimpleImputer(strategy="median")` because executive outliers distort the mean upward, whereas the median represents a typical earner reliably. Consider pairing it with `add_indicator=True` if missing salaries correlate with employment type or risk.

```python
from sklearn.impute import SimpleImputer

imputer = SimpleImputer(strategy="median", add_indicator=True)
X_train_num = imputer.fit_transform(X_train[["salary"]])
X_test_num = imputer.transform(X_test[["salary"]])
```

## 7. How would you fill missing city values with `most_frequent`?

**Answer**  
Fit `SimpleImputer(strategy="most_frequent")` exclusively on the training split and apply `.transform()` to validation and test splits. Be cautious: if city absence is informative (e.g., unverified address), a dedicated `"MISSING"` constant strategy prevents conflating missing rows with the largest city.

```python
from sklearn.impute import SimpleImputer

city_imputer = SimpleImputer(strategy="most_frequent")
X_train_city = city_imputer.fit_transform(X_train[["city"]])
X_test_city = city_imputer.transform(X_test[["city"]])
```

## 8. If the training values are 10, 20, 90 and one missing entry, how do the mean and median imputations differ?

**Answer**  
Imputers ignore missing entries when fitting. The mean imputes `(10 + 20 + 90) ÷ 3 = 40`, pulled upward by the extreme value `90`, whereas the median imputes the middle sorted observation `20`. That 2× gap illustrates why skewed numeric features default to median imputation.

## 9. What does `StandardScaler` learn during fitting?

**Answer**  
During `fit()`, `StandardScaler` stores per-feature arrays `mean_` (`μ`, column mean when `with_mean=True`), `scale_` (population standard deviation `σ = √(Σ(xᵢ − μ)² ÷ n)` with `ddof=0`, replaced by `1.0` for constant zero-variance columns to avoid division by zero), and `var_` (`σ²`). Calling `transform()` applies `(x − mean_) ÷ scale_` using those frozen training values.

## 10. If the training minimum is 10 and maximum is 30, how would `MinMaxScaler` transform 40 with its default range?

**Answer**  
With default `feature_range=(0, 1)` and `clip=False`, `MinMaxScaler` computes `(40 − 10) ÷ (30 − 10) = 30 ÷ 20 = 1.5`. Default scaling never clips out-of-range test or production values; pass `clip=True` explicitly if downstream models strictly require inputs within `[0, 1]`.

## 11. How many columns does `OneHotEncoder(drop="if_binary")` produce for features with two and four distinct values respectively?

**Answer**  
`drop="if_binary"` drops the first category only for strictly binary features (2 categories → `1` column) to avoid redundant collinearity, while keeping all columns for features with 3+ categories (4 categories → `4` columns). Total output width is `1 + 4 = 5` columns.

## 12. What would `SimpleImputer(strategy="most_frequent")` learn from ["A", "B", "A", missing] in a city column?

**Answer**  
Excluding the missing entry, `"A"` appears twice and `"B"` appears once, so `statistics_` stores `["A"]`. During `transform()`, the missing entry is replaced with `"A"`. Note that ties in `most_frequent` break lexicographically/deterministically to the smallest category.

## 13. If training values are 2, 4 and 6, what mean does `StandardScaler` store and how would it transform 4?

**Answer**  
It stores `mean_ = (2 + 4 + 6) ÷ 3 = 4.0` (and population standard deviation `scale_ = √(((−2)² + 0² + 2²) ÷ 3) = √(8 ÷ 3) ≈ 1.633`). Transforming `4` yields `(4 − 4) ÷ 1.633 = 0.0`.

## 14. How would you fit `OneHotEncoder(sparse_output=False)` on a DataFrame containing only the city column and inspect the resulting array?

**Answer**  
Pass a 2D DataFrame `df[["city"]]` (not a 1D Series) and set `handle_unknown="ignore"` to prevent crashes on unseen validation/test cities. Use `get_feature_names_out()` to label each encoded column clearly.

```python
from sklearn.preprocessing import OneHotEncoder

enc = OneHotEncoder(sparse_output=False, handle_unknown="ignore")
encoded = enc.fit_transform(X_train[["city"]])
print(enc.get_feature_names_out(["city"]))
print(encoded[:5])
```

## 15. How would you combine `SimpleImputer(strategy="median")` and `MinMaxScaler` so that missing ages are filled before scaling?

**Answer**  
Chain both steps inside a scikit-learn `Pipeline` so `.fit_transform()` imputes missing ages using only training-fold medians before computing training min/max scaling bounds. Applying `MinMaxScaler` directly to raw data with NaNs would pass missing values through or break downstream estimators.

```python
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import MinMaxScaler

age_pipe = Pipeline([
    ("fill", SimpleImputer(strategy="median")),
    ("scale", MinMaxScaler()),
])
X_train_age = age_pipe.fit_transform(X_train[["age"]])
X_test_age = age_pipe.transform(X_test[["age"]])
```

## 16. What changes with `sparse_output=False`?

**Answer**  
`OneHotEncoder` returns a dense NumPy `ndarray` allocating memory for every zero entry instead of a compressed sparse row (CSR) matrix storing only non-zero `1`s. Dense output is convenient for inspecting small tables or estimators that reject sparse matrices, but for high-cardinality columns (e.g., 50,000 categories × 100,000 rows) it can spike RAM from megabytes to gigabytes.

## 17. Where would you use `LabelEncoder` in a classification dataset?

**Answer**  
Use `LabelEncoder` strictly for 1D target labels `y` (e.g., mapping `["paid", "default"]` to `[0, 1]`), never for input feature columns `X`. For categorical input features, use `OneHotEncoder` (nominal) or `OrdinalEncoder` (genuinely ordered categories), because `LabelEncoder` only accepts 1D arrays and imposes arbitrary integer ordering.

## 18. How would you map an encoded prediction back to the original target label?

**Answer**  
Call `encoder.inverse_transform(y_pred)` using the exact `LabelEncoder` instance fitted on `y_train` (and persisted with your model bundle). Never create a new `LabelEncoder` at inference time, since its alphabetical sorting may differ if a class is absent.

```python
orig_labels = label_enc.inverse_transform(y_pred)
```

## 19. Why should a label mapping stay consistent across training and testing?

**Answer**  
If training encodes `"default" → 1` and testing accidentally encodes `"default" → 0` (for example, by refitting `LabelEncoder` on a subset with different classes), every class probability, recall, precision, and confusion matrix cell silently inverts. Persist the fitted mapping alongside the model artifact and assert expected `classes_` ordering.

## 20. How does a missingness indicator change what a model can learn?

**Answer**  
Adding a binary column (`1` if originally missing, `0` otherwise) preserves the information that a value was absent before imputation masked it with the median or mode. This is crucial for Missing Not At Random (MNAR) signals—such as an applicant declining to report income—because the model can assign a separate weight or tree split to missingness itself.

## 21. What happens when a test category was absent during training?

**Answer**  
With the default `handle_unknown="error"`, `OneHotEncoder.transform()` raises a `ValueError` and crashes scoring on the unseen category. Setting `handle_unknown="ignore"` silently encodes it as an all-zero vector across that feature's columns (or use `min_frequency` / `infrequent_if_exist` to pool rare and unseen categories cleanly).

## 22. Why can encoding nominal labels as integers create false structure?

**Answer**  
Assigning arbitrary integers like `{"Red": 1, "Blue": 2, "Green": 3}` implies false ordering (`Green > Blue > Red`) and metric distance (`|Green − Red| = 2 × |Blue − Red|`). Linear models, SVMs, kNN, and neural networks exploit those artificial relationships, hurting accuracy and interpretability; use one-hot encoding (or regularized target encoding inside CV) for nominal features.

## 23. How would you treat a feature that is entirely missing in one fold?

**Answer**  
In scikit-learn ≥1.3, `SimpleImputer(keep_empty_features=True)` retains all-NaN columns filled with `0` (or use `strategy="constant", fill_value=0`) so downstream array shapes never break across folds. Audit why an entire fold is missing—it often signals a temporal schema introduction or upstream outage rather than ordinary sparsity.

## 24. How would you write code to convert mixed currency strings to consistent numeric amounts?

**Answer**  
First extract and normalize currency codes into a separate column (or convert each currency via an explicit FX rate lookup—never strip symbols blindly and add INR to USD). For single-currency strings, strip symbols/commas and coerce invalid entries to `NaN` so malformed strings are tracked explicitly.

```python
import pandas as pd

def parse_single_currency(series: pd.Series) -> pd.Series:
    cleaned = series.astype("string").str.replace(r"[$,₹€£\s]", "", regex=True)
    return pd.to_numeric(cleaned, errors="coerce")
```

## 25. How would you distinguish malformed timestamps from absent timestamps?

**Answer**  
Capture the original null mask before parsing, then run `pd.to_datetime(..., errors="coerce")`. Rows that were originally non-null yet become `NaT` after parsing are genuinely malformed strings—log their raw values and rates separately for data-quality alerting rather than silently mixing them with true missing entries.

```python
import pandas as pd

raw_missing = df["event_time"].isna()
parsed = pd.to_datetime(df["event_time"], errors="coerce", utc=True)
malformed_mask = (~raw_missing) & parsed.isna()
print("Malformed count:", int(malformed_mask.sum()))
```

## 26. What approach would you take to apply different transformations to text and numbers?

**Answer**  
Use `ColumnTransformer` to route numeric, categorical, and text column subsets to dedicated sub-pipelines (e.g., median imputation + scaling for numbers, imputation + `OneHotEncoder` for categories, `TfidfVectorizer` for text) and wrap the `ColumnTransformer` plus estimator in a single `Pipeline`. This prevents leakage and keeps column handling declarative and atomic.

```python
from sklearn.compose import ColumnTransformer
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

preproc = ColumnTransformer([
    ("num", Pipeline([("imp", SimpleImputer(strategy="median")), ("sc", StandardScaler())]), num_cols),
    ("txt", TfidfVectorizer(max_features=5000), "notes"),
])
```

## 27. How would you validate feature types before scoring a request?

**Answer**  
Enforce a strict input schema (e.g., Pydantic or Pandera) at the API boundary before constructing the model DataFrame: check required keys, reject unexpected nulls or wrong primitive types (e.g., string `"N/A"` in a float field), verify plausible numeric bounds and enum values, and return structured `422` validation errors for bad payloads instead of silently coercing garbage.

## 28. How would you write code to preserve training column order in a deployed API?

**Answer**  
Save `training_columns = list(X_train.columns)` alongside the model artifact. At serving time, fail loudly if any required column is missing, warn/drop extras if appropriate, and explicitly reindex with `X.loc[:, training_columns]` so column positions always match what the estimator expects.

```python
missing = set(training_columns) - set(X_req.columns)
if missing:
    raise ValueError(f"Missing required features: {sorted(missing)}")
X_ordered = X_req.loc[:, training_columns]
```

## 29. How would you investigate a sudden rise in imputed inputs?

**Answer**  
Slice missingness rates by feature, upstream source system, geography, product segment, and deployment timestamp to isolate whether the spike is localized or global. Cross-check recent schema migrations, column renames, ETL job failures, and third-party API timeouts—a sudden jump in imputation often degrades model accuracy before label-based metrics catch up.

## 30. Why can converting a sparse matrix to dense cause deployment failures?

**Answer**  
A sparse CSR matrix stores only non-zero entries (`O(nnz)` memory), whereas a dense `float64` array allocates `rows × cols × 8` bytes unconditionally. Expanding a 100,000-feature one-hot or TF-IDF matrix across a moderate batch instantly allocates gigabytes per worker, triggering container out-of-memory (OOM) kills, garbage-collection stalls, and latency timeouts.
