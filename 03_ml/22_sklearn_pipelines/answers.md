# scikit-learn Pipelines — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What problem does `Pipeline(steps=[...])` solve?

**Answer**  
`Pipeline` chains preprocessing transformers and a final estimator into a single object with one `fit`/`predict` API. It eliminates train-test data leakage during cross-validation, prevents forgotten scaling or encoding steps in production, and enables unified hyperparameter tuning and model serialization via a single `joblib.dump`.

## 2. How does a sequential pipeline differ from `ColumnTransformer`?

**Answer**  
`Pipeline` applies steps **in series** to the same dataset (e.g., impute → scale → model). `ColumnTransformer` applies different transformers **in parallel** to disjoint subsets of columns (e.g., scale numerics, one-hot encode categoricals) and horizontally concatenates their outputs into one matrix. Real workflows nest `Pipeline` branches inside `ColumnTransformer`, then inside an outer `Pipeline`.

## 3. What must each intermediate step provide?

**Answer**  
Every step except the last must be a transformer implementing `.fit()` and `.transform()` (or `.fit_transform()`), emitting output shaped appropriately for the next step. Only the final step may be a pure estimator (predictor or transformer), and calling `.predict()` on the pipeline delegates to that final step after transforming inputs through all preceding steps.

## 4. What determines which columns reach each transformer?

**Answer**  
The third element (column selector) of each `(name, transformer, columns)` tuple controls routing. Selectors can be a list of column names, integer indices, a boolean mask, a `slice`, or a callable like `make_column_selector(dtype_include="number")`—making name-based selection safest when column positions might shift.

## 5. What happens to unlisted features under `remainder="passthrough"`?

**Answer**  
Columns not selected by any transformer are appended unchanged after all explicitly transformed columns in the output matrix. By default (`remainder="drop"`), unlisted columns are discarded—safer against accidental leakage, though `passthrough` is handy for already-clean numeric flags.

## 6. When could passing through unused columns expose a target or identifier?

**Answer**  
If `X` accidentally still contains the target column, a post-outcome timestamp, or a raw ID (like `customer_id`), `remainder="passthrough"` feeds it straight into the model—causing severe target leakage or spurious memorization. Always explicitly drop IDs/targets *before* modeling and prefer `remainder="drop"` with explicit feature allow-lists.

## 7. How would you combine median imputation and scaling for numeric inputs?

**Answer**  
Wrap `SimpleImputer(strategy="median")` before `StandardScaler()` inside a numeric `Pipeline` so missing values are filled with training medians before means and standard deviations are calculated (reversing the order still leaves NaNs in `StandardScaler`).

```python
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

num_pipe = Pipeline([
    ("impute", SimpleImputer(strategy="median")),
    ("scale", StandardScaler()),
])
```

## 8. How would you combine most-frequent imputation and one-hot encoding for categorical inputs?

**Answer**  
Fill missing categories with the training mode first (or a constant `"missing"` string to preserve missingness signal), then pass into `OneHotEncoder(handle_unknown="ignore")` so unseen categories at inference produce all-zero rows instead of crashing.

```python
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder

cat_pipe = Pipeline([
    ("fill", SimpleImputer(strategy="most_frequent")),
    ("encode", OneHotEncoder(handle_unknown="ignore")),
])
```

## 9. How would you route income and age to one branch and city to another?

**Answer**  
Pass both branches into a `ColumnTransformer` with explicit column name lists so numeric and categorical preprocessing run independently and concatenate cleanly.

```python
from sklearn.compose import ColumnTransformer

prep = ColumnTransformer([
    ("num", num_pipe, ["income", "age"]),
    ("cat", cat_pipe, ["city"]),
])
```

## 10. How do you connect preprocessing to a logistic classifier?

**Answer**  
Place the fitted-capable `ColumnTransformer` (`prep`) as the first step and `LogisticRegression` as the final step of an outer `Pipeline` so `.fit(X_train, y_train)` trains preprocessing and classifier atomically.

```python
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline

clf_pipe = Pipeline([
    ("prep", prep),
    ("model", LogisticRegression(max_iter=1000)),
])
```

## 11. How would you inspect an intermediate fitted step using `named_steps`?

**Answer**  
After calling `.fit()`, access any step by the string name given in the `steps` list via `pipe.named_steps["step_name"]` (or dict-like shorthand `pipe["step_name"]`) to read learned attributes like `coef_`, `n_iter_`, or transformer metadata.

```python
fitted_prep = clf_pipe.named_steps["prep"]
fitted_model = clf_pipe.named_steps["model"]
```

## 12. How would you get the feature names from a fitted preprocessor with `get_feature_names_out()`?

**Answer**  
Call `get_feature_names_out()` on the fitted `ColumnTransformer` step. It returns prefixed column labels (like `num__income`, `cat__city_Mumbai`) matching the exact order of columns fed into the final estimator.

```python
feature_names = clf_pipe.named_steps["prep"].get_feature_names_out()
```

## 13. How would you verify transformed column order against model coefficients?

**Answer**  
Check that `len(feature_names) == len(coefs)` (using `coef_[0]` for binary classification), inspect `model.classes_` to confirm which class positive weights favor, and build a Pandas Series/DataFrame keyed by `feature_names` so position alignment cannot silently drift.

```python
import pandas as pd

names = clf_pipe.named_steps["prep"].get_feature_names_out()
coefs = clf_pipe.named_steps["model"].coef_[0]
assert len(names) == len(coefs)
weights = pd.Series(coefs, index=names).sort_values(key=abs, ascending=False)
```

## 14. What happens when you call `predict` on a fitted pipeline with raw input?

**Answer**  
Each intermediate transformer runs **only** `.transform()` (never `.fit()`), passing its output forward sequentially until the final estimator calls `.predict()` on the transformed matrix. Raw rows therefore undergo the exact same imputation, scaling, and encoding learned during training.

## 15. How would you reference a parameter of a nested step in a search grid?

**Answer**  
Join every layer's step name with double underscores (`__`) down to the parameter name—for example, `prep__num__impute__strategy` or `model__C`.

```python
param_grid = {
    "prep__num__impute__strategy": ["median", "mean"],
    "model__C": [0.1, 1.0, 10.0],
}
```

## 16. Why does placing preprocessing inside the pipeline matter during validation?

**Answer**  
In `cross_val_score` or `GridSearchCV`, scikit-learn clones and refits the entire pipeline separately inside every training fold. Imputation medians, scaler means/stds, and one-hot vocabularies are therefore computed *without ever seeing validation rows*, preventing optimistic data leakage that occurs when preprocessing is fitted once before splitting.

## 17. Why is a sampling step in an imbalanced-learn pipeline treated differently during prediction?

**Answer**  
Steps like `SMOTE` or `RandomUnderSampler` alter the number of rows and labels (`fit_resample`) to rebalance training classes. At `.predict()` or `.score()` time, `imblearn.pipeline.Pipeline` skips resampling so every real evaluation or production row gets exactly one prediction without distorting true class prevalence.

## 18. How would you test a saved pipeline on a row with missing values and an unseen city?

**Answer**  
Reload the serialized pipeline with `joblib.load()`, build a single-row DataFrame carrying the exact expected column names with `np.nan` in a numeric field and a brand-new city string, and assert that `predict`/`predict_proba` succeed with no NaNs, expected shape `(1, n_classes)`, and valid probabilities summing to `1`.

```python
import joblib, numpy as np, pandas as pd

loaded = joblib.load("model.joblib")
probe = pd.DataFrame([{"income": np.nan, "age": 30, "city": "UnseenCity"}])
probs = loaded.predict_proba(probe)
assert probs.shape == (1, len(loaded.classes_)) and np.isclose(probs.sum(), 1.0)
```

## 19. How would you write `ColumnTransformer` for age and city while keeping a clean numeric balance field through `remainder="passthrough"`?

**Answer**  
Explicitly route `age` and `city` to their transformers and set `remainder="passthrough"`—making sure the input DataFrame contains *only* approved feature columns (`age`, `city`, `balance`) so no ID or target slips through.

```python
from sklearn.compose import ColumnTransformer

prep = ColumnTransformer(
    [
        ("age", num_pipe, ["age"]),
        ("city", cat_pipe, ["city"]),
    ],
    remainder="passthrough",
)
```

## 20. If the input has two scaled numeric columns, a three-city column and a binary column, how many outputs should you expect with `drop="if_binary"` and no other columns?

**Answer**  
Expect **6** output columns total: `2` scaled numeric columns + `3` one-hot columns for the three-category city feature (unchanged because cardinality ≠ 2) + `1` column for the binary feature (dropped from `2` down to `1` by `drop="if_binary"`). Note: combining `drop="if_binary"` with `handle_unknown="ignore"` works in modern scikit-learn (unseen binary values encode to `0`), but verify your installed version's behavior.

## 21. How would you extract the fitted numeric imputer from a nested pipeline to inspect the medians it learned?

**Answer**  
Chain `named_steps` and `named_transformers_` down to the imputer step and read its fitted `statistics_` attribute (one median per column in the numeric branch's input order).

```python
imputer = clf_pipe.named_steps["prep"].named_transformers_["num"].named_steps["impute"]
medians = imputer.statistics_
```
