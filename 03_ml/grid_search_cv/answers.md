# GridSearchCV — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What problem does `GridSearchCV` automate?

**Answer**  
`GridSearchCV` exhaustively evaluates every combination in a hyperparameter grid using identical cross-validation splits and a chosen scoring metric, records full per-candidate diagnostics, selects the winning configuration, and (by default, `refit=True`) retrains it on the entire training split. This eliminates tedious manual loops and enforces fair, leak-free comparisons when paired with a `Pipeline`.

## 2. How is a search parameter different from a model coefficient?

**Answer**  
A search parameter (hyperparameter)—such as `max_depth`, `C`, or `n_estimators`—is configured externally before fitting and selected via validation performance. A model coefficient (learned parameter)—such as linear weights `w`, intercept `b`, or tree split thresholds—is optimized directly on training data during `fit()`. Mixing the two causes test-set leakage.

## 3. How do you specify a parameter grid for tree depth and leaf size?

**Answer**  
Pass a dictionary mapping exact estimator parameter names to lists of candidate values. If the estimator sits inside a `Pipeline` step (e.g., named `"clf"`), prefix each key with `clf__`.

```python
param_grid = {
    "max_depth": [3, 5, 8, None],
    "min_samples_leaf": [1, 5, 10],
}
```

## 4. How many validation fits are required for three depths, four leaf sizes and five folds?

**Answer**  
A Cartesian grid creates `3 × 4 = 12` unique hyperparameter combinations. Running 5-fold cross-validation executes `12 × 5 = 60` validation fits in total (before any final refit).

## 5. How does refitting change the total fit count?

**Answer**  
With the default `refit=True`, `GridSearchCV` performs **1 additional fit** of the winning hyperparameter combination on 100% of `X_train, y_train` after CV completes—raising the total from `60` to `61` fits. Setting `refit=False` skips that final fit (leaving `best_estimator_` unavailable) when you only want CV diagnostics or custom refit logic.

## 6. What does the `scoring` argument control?

**Answer**  
`scoring` specifies the evaluation metric used to rank candidates across validation folds (e.g., `"roc_auc"`, `"f1"`, `"recall"`, `"average_precision"`, or `"neg_mean_absolute_error"`). If passed a dict/list for multi-metric scoring, `refit` must specify which single metric chooses `best_estimator_`. Remember scikit-learn always maximizes scores, so loss metrics are negated.

## 7. How would you use `StratifiedKFold` with a search for a default classifier?

**Answer**  
Instantiate a seeded `StratifiedKFold` and pass it as `cv=` alongside an imbalance-appropriate metric such as `"average_precision"` (PR-AUC), `"roc_auc"`, or `"f1"` so every fold contains a representative fraction of rare defaults.

```python
from sklearn.model_selection import GridSearchCV, StratifiedKFold

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
search = GridSearchCV(
    estimator=pipe,
    param_grid=param_grid,
    cv=cv,
    scoring="average_precision",
    n_jobs=-1,
)
search.fit(X_train, y_train)
```

## 8. How would you tune the C of a logistic regression step named model?

**Answer**  
Scikit-learn pipelines address nested estimator parameters using double-underscore (`__`) syntax: `<step_name>__<param_name>`. So for a step named `"model"`, specify `"model__C"`.

```python
param_grid = {"model__C": [0.01, 0.1, 1.0, 10.0, 100.0]}
```

## 9. How do `best_params_`, `best_estimator_` and `best_score_` differ?

**Answer**  
`best_params_` is the dict of winning hyperparameter values (e.g., `{"clf__max_depth": 5}`). `best_score_` is the highest mean cross-validation score achieved across folds for that refit metric. `best_estimator_` is the actual estimator/pipeline object refitted on the full training set using `best_params_` (only populated when `refit=True`).

## 10. Why can the best validation score differ from the final test score?

**Answer**  
Selecting the maximum across many candidate CV scores introduces **winner's curse** (selection optimism): the winning configuration may have benefited slightly from favorable random fold noise. Additionally, an independent test set (especially an out-of-time holdout) has finite sampling variance and possible distribution shift, so report test performance as the true unbiased estimate.

## 11. How would you inspect the mean and spread of scores using `cv_results_`?

**Answer**  
Convert `search.cv_results_` to a pandas DataFrame, select key columns (`params`, `mean_test_score`, `std_test_score`, `mean_train_score` if `return_train_score=True`, `mean_fit_time`), and sort by `rank_test_score` to see both performance and stability side by side.

```python
import pandas as pd

cols = ["rank_test_score", "params", "mean_test_score", "std_test_score", "mean_fit_time"]
results_df = pd.DataFrame(search.cv_results_)[cols].sort_values("rank_test_score")
print(results_df.head(10).to_string(index=False))
```

## 12. What would you check if every candidate fit failed?

**Answer**  
Set `error_score="raise"` temporarily (instead of silent `np.nan`) to surface the exact traceback. Most total failures trace to a typo in a `step__param` name, incompatible parameter combinations (e.g., `l1` penalty with `lbfgs` solver), NaN/string inputs without a preprocessing step, wrong `pos_label`, or fewer minority samples than `n_splits`.

## 13. How would you compare two configurations with nearly identical scores?

**Answer**  
Apply the **one-standard-error rule** (or practical parsimony): when the gap between two candidates is smaller than fold-to-fold `std_test_score`, prefer the simpler, more regularized, faster-to-serve, or easier-to-explain model. Also inspect `mean_fit_time`, train–validation gap, and per-fold worst-case scores to break ties sensibly.

## 14. Why can a very large grid waste time on unrelated settings?

**Answer**  
Grid search grows exponentially with dimensionality (`Π |valuesᵢ|`), evaluating every cross-product blindly—including irrelevant dimensions where performance is flat or incompatible settings that fail or ignore parameters (e.g., `max_iter` changes that converge early). Every wasted combination multiplies full `k`-fold training time.

## 15. How would you reduce search time while keeping the holdout untouched?

**Answer**  
Run a fast coarse-to-fine search exclusively on the training split: first use `RandomizedSearchCV` or `HalvingRandomSearchCV` over wide log-scaled ranges (possibly on a stratified subsample or 3 folds), then narrow to a small targeted grid on full 5-fold CV. Enable `n_jobs=-1` and cache expensive `Pipeline` steps via `memory=...`. Never peek at the holdout to prune candidates.

## 16. At a conceptual level, how does `RandomizedSearchCV` choose candidates differently from a grid?

**Answer**  
`GridSearchCV` enumerates every vertex of a discrete Cartesian product, testing the same few values of important parameters repeatedly across irrelevant axes. `RandomizedSearchCV` draws exactly `n_iter` independent samples from discrete lists or continuous distributions (`scipy.stats.loguniform`), exploring far more distinct values per important hyperparameter within the same compute budget.

## 17. How would you use the best fitted pipeline to produce final holdout probabilities?

**Answer**  
Check `search.best_estimator_.classes_` first to confirm the positive-class column index, then call `.predict_proba(X_test)[:, pos_idx]` once on the untouched holdout set (never refitting the pipeline manually on `X_test`).

```python
import numpy as np

best_pipe = search.best_estimator_
pos_idx = int(np.where(best_pipe.classes_ == 1)[0][0])
y_test_proba = best_pipe.predict_proba(X_test)[:, pos_idx]
```

## 18. How would you search over `n_estimators=[50,100]` and `max_depth=[3,6,None]` using five folds and recall as the scoring metric?

**Answer**  
Use a seeded `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)` and seeded `RandomForestClassifier` for reproducible tree builds and splits, and pass `scoring="recall"` with `n_jobs=-1` to parallelize the `2 × 3 × 5 = 30` CV fits (+1 refit).

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import GridSearchCV, StratifiedKFold

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
param_grid = {"n_estimators": [50, 100], "max_depth": [3, 6, None]}
search = GridSearchCV(
    RandomForestClassifier(random_state=42),
    param_grid=param_grid,
    cv=cv,
    scoring="recall",
    n_jobs=-1,
)
search.fit(X_train, y_train)
```

## 19. How would you print `best_score_` and evaluate `best_estimator_` with `classification_report` using the holdout set?

**Answer**  
Print `search.best_score_` and `search.best_params_` for the CV summary, then predict once on `X_test` with `search.best_estimator_` and print `classification_report` (using `zero_division=0` to guard against unpredicted classes).

```python
from sklearn.metrics import classification_report

print(f"Best CV score: {search.best_score_:.4f} | Params: {search.best_params_}")
y_pred = search.best_estimator_.predict(X_test)
print(classification_report(y_test, y_pred, zero_division=0))
```

## 20. How would you name the `max_depth` parameter in a search grid if the final pipeline step is called `clf`?

**Answer**  
Use double-underscore notation: `"clf__max_depth"` (e.g., `{"clf__max_depth": [3, 5, 10, None]}`). For nested transformers (such as a `ColumnTransformer` named `"pre"` containing a step `"num"` and scaler `"imp"`), chain the step names similarly: `"pre__num__imp__strategy"`.
