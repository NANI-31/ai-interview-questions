# Cross-Validation — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does a validation fold estimate?

**Answer**  
A validation fold provides an out-of-sample estimate of how well a model—and its full fitting pipeline—generalizes to unseen examples drawn from the same distribution as that fold. Averaging across folds reduces the luck of a single split, though it still reflects only historical data coverage and cannot guarantee performance under future distribution shift.

## 2. How would you configure `KFold` for five shuffled folds with reproducible splits?

**Answer**  
Set `n_splits=5`, `shuffle=True`, and a fixed `random_state` so row ordering patterns do not bias folds and reruns produce identical splits. Avoid shuffling for time-series data where chronological ordering must be preserved.

```python
from sklearn.model_selection import KFold

cv = KFold(n_splits=5, shuffle=True, random_state=42)
```

## 3. What changes when you replace `KFold` with `StratifiedKFold`?

**Answer**  
`KFold` splits rows without inspecting target labels, so rare classes can be unevenly distributed or missing entirely in some folds. `StratifiedKFold` keeps approximately identical class proportions in every fold, lowering metric variance for imbalanced classification and ensuring metrics like ROC-AUC stay defined. It only supports categorical classification targets, not continuous regression targets.

## 4. What does `cross_val_score` return for five folds?

**Answer**  
It returns a 1D NumPy array of length `5`, where entry `i` is the validation score computed by the specified metric on fold `i` after cloning and fitting the estimator on the other four folds. By default it uses the estimator's `.score()` method (accuracy for classifiers, `R²` for regressors).

## 5. How do you request recall rather than the default score in `cross_val_score`?

**Answer**  
Pass `scoring="recall"` for binary classification where the positive label is `1`. If your positive label is a string or non-default value (e.g., `"default"`), wrap it with `make_scorer(recall_score, pos_label="default")`, or use `"recall_macro"` / `"recall_weighted"` for multiclass targets.

```python
from sklearn.model_selection import cross_val_score

scores = cross_val_score(clf, X_train, y_train, cv=cv, scoring="recall")
```

## 6. How would you summarize five scores using NumPy?

**Answer**  
Report the mean, standard deviation (use `ddof=1` for the sample estimate across folds, or note default `ddof=0`), min/max range, and the raw fold array. Five scores are too few for the mean alone to expose a single failing fold or skewed spread.

```python
import numpy as np

print(f"Scores: {np.round(scores, 4)}")
print(f"Mean={np.mean(scores):.4f}, Std={np.std(scores, ddof=1):.4f}, Min={np.min(scores):.4f}, Max={np.max(scores):.4f}")
```

## 7. How would you interpret fold scores of 0.91, 0.90, 0.52, 0.89 and 0.92?

**Answer**  
The mean is `0.828`, but it hides a severe outlier: four folds cluster tightly around `0.89–0.92` while fold 3 collapses to `0.52`. Inspect fold 3 immediately for class-count sparsity, label noise, missing-data spikes, ungrouped entity overlap, or an unshuffled chronological block before trusting any summary statistic.

## 8. What does a negative score mean when scoring with `neg_mean_absolute_error`?

**Answer**  
Scikit-learn's cross-validation and search APIs follow a "higher is better" convention, so loss functions are negated (`score = −MAE`). For example, `-12.5` means the model's average absolute prediction error is `+12.5` in the target's original units; negate the returned array (`-scores`) before reporting errors to stakeholders.

## 9. How many training and validation rows does each fold contain for 1,000 samples and five equal folds?

**Answer**  
Each fold holds out `1,000 ÷ 5 = 200` rows for validation (`20%`) and trains on the remaining `1,000 − 200 = 800` rows (`80%`). Across all five iterations, five separate models are fitted, each seeing 80% of the data.

## 10. Why keep the test data out of `cross_val_score`?

**Answer**  
Cross-validation guides repeated decisions—feature choices, preprocessing tweaks, model family selection, and hyperparameter tuning. Including the test set in CV leaks test information into those choices, making the final reported score optimistically biased. Lock away an untouched holdout test set and run CV solely on the training split.

## 11. How many times is each observation validated in ordinary five-fold validation?

**Answer**  
Every observation appears in exactly `1` validation fold and in `4` (`k − 1`) training folds. That means you get one clean out-of-fold prediction per row across the entire dataset—useful for stacking, calibration, or threshold selection—provided no preprocessing leaked across splits.

## 12. How does the choice of k affect computation and stability?

**Answer**  
Larger `k` (e.g., 10 or leave-one-out) trains on a larger fraction of data (`(k − 1) ÷ k`, lower bias) and costs proportionally more compute (`k` model fits), yet produces smaller validation folds and higher overlap across training sets—increasing variance of the CV estimate. In practice, `k = 5` or `10` balances cost, bias, and stability well.

## 13. How do you fit a preprocessing step independently in each fold?

**Answer**  
Bundle all preprocessing transformers (imputers, scalers, encoders, feature selectors) and the estimator into a single scikit-learn `Pipeline` (or `ColumnTransformer` inside a `Pipeline`), then pass that pipeline to `cross_val_score`. CV clones the pipeline per fold so `.fit()` touches only that fold's training rows.

## 14. How should unequal fold sizes affect score aggregation?

**Answer**  
For additive row-level metrics (accuracy, MAE, MSE, log loss), compute a sample-size-weighted average: `Σ (nᵢ × sᵢ) ÷ Σ nᵢ`. For nonlinear metrics (F1, precision, recall, ROC-AUC), averaging fold scores can distort rare-class performance—concatenate out-of-fold predictions or sum `TP, FP, FN, TN` counts across folds instead, then compute the metric once.

## 15. How would you compare two classifiers using exactly the same validation folds?

**Answer**  
Materialize the fold index tuples once with `splits = list(cv.split(X_train, y_train))` and pass `cv=splits` to both evaluations (or pass the same seeded splitter object). Reusing identical indices removes split-randomness noise and enables paired comparisons across folds.

```python
from sklearn.model_selection import StratifiedKFold, cross_val_score

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
splits = list(cv.split(X_train, y_train))
scores_a = cross_val_score(model_a, X_train, y_train, cv=splits, scoring="roc_auc")
scores_b = cross_val_score(model_b, X_train, y_train, cv=splits, scoring="roc_auc")
```

## 16. How would you write `cross_val_score` for a `DecisionTreeClassifier` using recall and a five-fold shuffled `StratifiedKFold` with seed 42?

**Answer**  
Fix `random_state=42` on both the splitter and the tree classifier for full reproducibility, and pass `scoring="recall"` (assuming positive class `1`). If preprocessing is needed, wrap the tree in a `Pipeline`.

```python
from sklearn.model_selection import StratifiedKFold, cross_val_score
from sklearn.tree import DecisionTreeClassifier

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
clf = DecisionTreeClassifier(random_state=42)
scores = cross_val_score(clf, X_train, y_train, cv=cv, scoring="recall")
print(f"Recall mean={scores.mean():.3f} ± {scores.std():.3f}")
```

## 17. How would you print the train and validation class counts for every fold using `split(X, y)`?

**Answer**  
Iterate over `enumerate(cv.split(X, y), start=1)` and index `y` with `.iloc` (for a pandas `Series`) or positional brackets (for a NumPy array), converting counts to dictionaries for clean per-fold inspection.

```python
for fold, (tr_idx, va_idx) in enumerate(cv.split(X_train, y_train), start=1):
    tr_counts = y_train.iloc[tr_idx].value_counts().sort_index().to_dict()
    va_counts = y_train.iloc[va_idx].value_counts().sort_index().to_dict()
    print(f"Fold {fold} | train={tr_counts} | val={va_counts}")
```

## 18. How would you run `KFold` validation for `LinearRegression` and summarize the R-squared values?

**Answer**  
Enable `shuffle=True, random_state=42` unless the rows are ordered temporally, run `cross_val_score` with `scoring="r2"`, and report mean, standard deviation, and individual fold values (noting that negative `R²` means the fold model performed worse than predicting the fold mean).

```python
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import KFold, cross_val_score

cv = KFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(LinearRegression(), X_train, y_train, cv=cv, scoring="r2")
print(f"Folds: {np.round(scores, 4)} | Mean={scores.mean():.4f} | Std={scores.std(ddof=1):.4f}")
```
