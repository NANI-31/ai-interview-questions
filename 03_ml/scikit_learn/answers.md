# scikit-learn — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What do X and y represent in scikit-learn?

**Answer**  
`X` is the 2D feature matrix of shape `(n_samples, n_features)`, where each row is one observation and each column is an input variable. `y` is the target array of shape `(n_samples,)` (or `(n_samples, n_outputs)` for multi-output tasks), holding labels or continuous outcomes—omitted in unsupervised tasks like K-Means.

## 2. How do estimators, transformers and predictors differ?

**Answer**  
An **estimator** is any object with `.fit()` that learns parameters from data. A **transformer** extends that with `.transform()` (and `.fit_transform()`) to modify inputs (e.g., `StandardScaler`). A **predictor** adds `.predict()` (and often `.predict_proba()` or `.score()`) to generate outputs. One object like `Pipeline` or `KMeans` can implement multiple roles.

## 3. What state does `fit` learn?

**Answer**  
`.fit(X, y)` computes and stores every data-dependent statistic needed for later transformation or inference—such as feature means/stds (`mean_`, `scale_`), imputation medians (`statistics_`), learned slopes/intercept (`coef_`, `intercept_`), cluster centroids (`cluster_centers_`), or one-hot categories (`categories_`). Calling `.fit()` overwrites any previously learned state.

## 4. When should you call `transform` instead of `fit_transform`?

**Answer**  
Call `.fit_transform()` **only** on the training split. On validation, test, and production rows, always call `.transform()` so the transformer reuses the training statistics instead of recomputing them. Calling `.fit_transform()` on test data leaks test distribution info and shifts feature scaling between splits.

## 5. How does `fit_predict` differ from `fit_transform`?

**Answer**  
`fit_predict(X)` learns model state and returns discrete predictions or cluster IDs of shape `(n_samples,)` (used in `KMeans`, `DBSCAN`, or `AgglomerativeClustering`). `fit_transform(X)` learns state and returns a transformed feature matrix of shape `(n_samples, n_new_features)` (used in scalers, imputers, `PCA`, and encoders).

## 6. What distinguishes an initialization parameter from an attribute ending in an underscore?

**Answer**  
Initialization parameters (hyperparameters like `alpha`, `max_depth`, or `n_clusters`) are passed to `__init__` before training and specify configuration. Attributes with a trailing underscore (like `coef_`, `classes_`, `n_features_in_`, or `inertia_`) are created *only* during `.fit()` and store learned state; reading them beforehand raises `NotFittedError`.

## 7. What input shape does a model expect for one example with three features?

**Answer**  
scikit-learn expects a 2D array of shape `(1, 3)`—one row, three feature columns—such as `[[25, 40000, 2]]` or `X_test.iloc[[0]]`. Passing a 1D vector `[25, 40000, 2]` of shape `(3,)` raises a `ValueError` asking you to reshape with `.reshape(1, -1)`.

## 8. Why can `X["age"]` fail where `X[["age"]]` works?

**Answer**  
Single brackets `X["age"]` return a 1D Pandas `Series` of shape `(n_samples,)`, violating scikit-learn's requirement for 2D feature inputs. Double brackets `X[["age"]]` preserve a 2D single-column `DataFrame` of shape `(n_samples, 1)` while retaining the column name for feature-name validation.

## 9. How would you ensure train and test label arrays remain aligned?

**Answer**  
Split `X` and `y` together in a **single** `train_test_split(X, y, ...)` call—never split or shuffle them separately. Before calling `.fit()`, verify row alignment (`len(X_train) == len(y_train)` and `X_train.index.equals(y_train.index)` for pandas objects) to catch accidental sorting or dropped NaNs.

## 10. How do `get_params` and `set_params` help compare settings?

**Answer**  
`get_params(deep=True)` returns a dictionary of every estimator hyperparameter (including nested pipeline steps using `__` notation), while `set_params(**updates)` modifies them in place. Automated tools like `GridSearchCV` and `clone` rely on this uniform API to swap candidate configurations cleanly before refitting.

## 11. How would you compare `DummyClassifier` with a trained classifier using identical rows?

**Answer**  
Fit both `DummyClassifier` (e.g., `strategy="most_frequent"` or `"stratified"`) and your trained classifier on the exact same `X_train`/`y_train`, then compute identical evaluation metrics on the exact same `X_test`/`y_test`—ensuring the model genuinely adds predictive lift beyond the class prior.

```python
from sklearn.dummy import DummyClassifier
from sklearn.metrics import f1_score, roc_auc_score

dummy = DummyClassifier(strategy="most_frequent").fit(X_train, y_train)
for name, m in [("Dummy", dummy), ("Model", clf)]:
    preds = m.predict(X_test)
    probs = m.predict_proba(X_test)[:, list(m.classes_).index(1)]
    print(f"{name}: F1={f1_score(y_test, preds, zero_division=0):.3f}, AUC={roc_auc_score(y_test, probs):.3f}")
```

## 12. What happens to a mean dummy regressor when a single extreme target is added to its training data?

**Answer**  
Because the arithmetic mean is sensitive to outliers, one extreme training target shifts `constant_` substantially toward that value and moves **every** prediction made by `DummyRegressor(strategy="mean")`. Using `strategy="median"` resists extreme values when skewed targets distort the baseline.

## 13. How does a classifier decide the order of columns in probability output?

**Answer**  
Column `k` of `predict_proba(X)` always corresponds to `model.classes_[k]`, which scikit-learn stores in sorted unique label order encountered during `.fit()` (e.g., `[0, 1]` or `["cat", "dog", "fox"]`). Always look up `list(model.classes_).index(pos_label)` instead of assuming column `1` is the positive class.

## 14. What would you inspect after an unexpected number of input features error?

**Answer**  
Compare `X_new.shape[1]` against `model.n_features_in_` and inspect `model.feature_names_in_` (if fitted on a DataFrame) to find missing or extra columns. When using preprocessing, check whether an unseen category, dropped constant column, or skipped `ColumnTransformer` step changed the transformed width between training and inference.

## 15. What happens if a fitted estimator receives columns in a different order?

**Answer**  
If fitted on a Pandas DataFrame, scikit-learn validates `feature_names_in_` and raises a `ValueError` when column names are reordered. If fitted on an unlabeled NumPy array, there is **no error**—values silently map to the wrong weights, producing garbage predictions without warning.

## 16. How would you reproduce an experiment that involves both random splits and a random forest?

**Answer**  
Pass fixed integer `random_state` values to **both** `train_test_split` (or CV splitter) and `RandomForestClassifier`, sort input rows deterministically if coming from SQL/unordered storage, and record exact dataset version, feature list, Python/scikit-learn/NumPy versions, and hyperparameters.

## 17. How do you decide whether to use a metric function or the estimator's score method?

**Answer**  
Use `estimator.score(X, y)` only for quick sanity checks when its default matches your goal (`R²` for regressors, accuracy for classifiers). For model selection, imbalanced classification, probability ranking, or cost-sensitive regression, always call explicit metric functions (`f1_score`, `roc_auc_score`, `average_precision_score`, `mean_absolute_error`, or `root_mean_squared_error`).
