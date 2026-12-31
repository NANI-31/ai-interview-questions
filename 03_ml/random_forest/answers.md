# Random Forest — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does a random forest combine decision trees?

**Answer**  
A random forest builds an ensemble of deep, decorrelated decision trees in parallel using bagging (bootstrap samples) plus random feature subsets at every split. For classification in scikit-learn, it averages each tree's predicted class probabilities (soft voting) and picks the highest average; for regression, it averages numeric tree predictions.

## 2. What is a bootstrap sample?

**Answer**  
A bootstrap sample draws `n` rows **with replacement** from a training set of size `n`. On average, each draw contains about `63.2%` (`1 − e⁻¹`) of unique training rows (some duplicated), leaving roughly `36.8%` as out-of-bag (OOB) rows usable for free internal validation (`oob_score=True`).

## 3. How does random feature selection encourage different trees?

**Answer**  
Without random feature selection, every bootstrapped tree greedily picks the single strongest predictor at its root, producing highly correlated trees whose errors reinforce each other. Restricting each split to a random subset of `max_features` columns (typically `√p` for classification) forces trees to explore secondary signals and lowers inter-tree correlation.

## 4. Why does averaging reduce the effect of an unstable tree?

**Answer**  
Deep single decision trees have low bias but high variance: small data perturbations flip top splits and predictions. Averaging `B` trees with variance `σ²` and pairwise correlation `ρ` yields ensemble variance `ρσ² + ((1 − ρ) ÷ B) × σ²`, so independent tree errors cancel out as `B` grows while bias stays nearly constant.

## 5. What does `n_estimators` control?

**Answer**  
`n_estimators` sets the total number of trees grown in the forest. Increasing it reduces Monte Carlo ensemble variance until performance plateaus, without overfitting in the way deep single trees do—though training time, memory footprint, and inference latency all grow roughly linearly with `n_estimators`.

## 6. How do `max_features` and `max_depth` affect tree diversity?

**Answer**  
Smaller `max_features` forces more varied split choices across trees, increasing diversity (lower correlation) at the risk of slightly higher per-tree bias. Deeper `max_depth` lets each tree capture finer interactions and idiosyncrasies, lowering bias while increasing individual variance—meaning diversity and noise fitting trade off together.

## 7. What happens when `bootstrap=False`?

**Answer**  
Every tree trains on the **entire** training dataset instead of a bootstrap resample, and out-of-bag scoring (`oob_score=True`) becomes unavailable. Trees can still differ through random feature subsampling (`max_features < p`) and tie-breaking, though removing row resampling typically increases correlation among trees.

## 8. How would you train a reproducible `RandomForestClassifier`?

**Answer**  
Fix `random_state` on both the train/test split and the `RandomForestClassifier` constructor so bootstrap draws and feature subsampling remain repeatable across runs.

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)
forest = RandomForestClassifier(
    n_estimators=200, max_features="sqrt", n_jobs=-1, random_state=42
)
forest.fit(X_train, y_train)
```

## 9. What is stored in `estimators_`?

**Answer**  
After fitting, `forest.estimators_` is a Python list of length `n_estimators` holding the individual fitted `DecisionTreeClassifier` or `DecisionTreeRegressor` objects. Each base tree can be inspected, plotted, queried on single rows, or used to measure prediction spread across the ensemble.

## 10. How would you visualize the first tree in a fitted forest?

**Answer**  
Index `forest.estimators_[0]` and pass it to `sklearn.tree.plot_tree` with a small `max_depth` so nodes stay readable; include `feature_names` and `class_names` for interpretation.

```python
import matplotlib.pyplot as plt
from sklearn.tree import plot_tree

plt.figure(figsize=(12, 6))
plot_tree(
    forest.estimators_[0],
    max_depth=2,
    feature_names=feature_names,
    class_names=["No", "Yes"],
    filled=True,
)
plt.show()
```

## 11. How does a forest combine tree probabilities into a prediction?

**Answer**  
In scikit-learn, `forest.predict_proba(X)` averages the predicted class probability vectors returned by every tree in `estimators_` (soft voting, rather than hard majority vote). `forest.predict(X)` then selects `argmax` over those averaged probabilities, unless you apply a custom threshold to one column of `predict_proba`.

## 12. How could you inspect disagreement across trees for one borrower?

**Answer**  
Pass the single transformed 2D borrower row through every tree in `forest.estimators_`, collect the positive-class probability from each, and summarize the distribution (mean, std, min, max, or quantiles). Wide spread signals high epistemic uncertainty for that borrower.

```python
import numpy as np

pos_idx = list(forest.classes_).index(1)
tree_probs = np.array([t.predict_proba(row_2d)[0, pos_idx] for t in forest.estimators_])
print(f"mean={tree_probs.mean():.3f}, std={tree_probs.std():.3f}, range=[{tree_probs.min():.2f}, {tree_probs.max():.2f}]")
```

## 13. What does `feature_importances_` measure?

**Answer**  
It reports Mean Decrease in Impurity (MDI): the average sample-weighted drop in Gini impurity, entropy, or squared error contributed by each feature's splits across all trees, normalized to sum to `1.0`. Because it is computed on **training** splits, it reflects in-sample split usage rather than true held-out causal impact.

## 14. How would you connect feature importances to encoded column names?

**Answer**  
Pull the exact ordered column names from the fitted preprocessor via `get_feature_names_out()` and index `forest.feature_importances_` with them. Note that one-hot encoding splits a single categorical variable across multiple binary columns, diluting its per-column importance unless summed by parent feature.

## 15. Why can a feature with many distinct values receive a misleading importance?

**Answer**  
High-cardinality numeric features or unique IDs offer far more candidate split thresholds than binary or low-cardinality columns, giving trees extra chances to find spurious impurity reductions on training data. MDI systematically over-rates them; verify importance on held-out data with `permutation_importance` instead.

## 16. What happens to importance when predictors are correlated?

**Answer**  
Correlated predictors act as substitutes: whichever one happens to be sampled at a split captures the impurity drop, splitting total importance across the group (or letting one mask the other). Individual rankings become unstable under resampling, and permutation importance can even underestimate both if the remaining copy compensates.

## 17. Why could a forest have high accuracy but miss most defaults?

**Answer**  
With imbalanced classes (e.g., `97%` non-defaults, `3%` defaults), predicting "no default" for nearly every borrower achieves `97%` accuracy while delivering near-zero default recall. Fix this by tracking PR-AUC/recall, tuning the decision threshold, and testing `class_weight="balanced"` or cost-sensitive weighting.

## 18. How would you tune tree count and depth without evaluating every choice on the test set?

**Answer**  
Run `GridSearchCV` or `RandomizedSearchCV` strictly inside the training set using stratified cross-validation (for classification), wrapping preprocessing and the forest in a `Pipeline`. Select hyperparameters by mean CV score, then evaluate the single winning model **once** on the untouched holdout test set.

## 19. What would you measure to decide whether 500 trees justify their cost over 100?

**Answer**  
Compare out-of-fold validation metric gain (and whether it exceeds fold-to-fold std), training duration, p95 inference latency, serialized model size on disk, and RAM usage. If 500 trees add `+0.0005` AUC while multiplying memory and scoring latency by `5×`, 100–200 trees is the smarter production choice.

## 20. Why might repeat runs differ when no seed is set?

**Answer**  
Without `random_state`, every fit draws fresh bootstrap row samples and fresh random feature subsets at each node split, producing a different ensemble and slightly different metrics, importances, and borderline predictions. Always fix `random_state` in both the splitter and estimator for reproducible experiments.

## 21. How would you build a sorted Pandas table from `feature_importances_` and `get_feature_names_out()` when the final estimator is a forest?

**Answer**  
Extract both objects from the fitted pipeline, pair them in a Series or DataFrame, verify lengths match, and sort descending so the top drivers appear first.

```python
import pandas as pd

names = pipe.named_steps["prep"].get_feature_names_out()
importances = pipe.named_steps["model"].feature_importances_
assert len(names) == len(importances)
imp_df = (
    pd.DataFrame({"feature": names, "importance": importances})
    .sort_values("importance", ascending=False)
    .reset_index(drop=True)
)
```

## 22. How would you compare the first two trees in `estimators_` on a single held-out row?

**Answer**  
Transform the held-out row using the fitted preprocessor (without refitting!), confirm it is 2D, and query `predict_proba` on `estimators_[0]` and `estimators_[1]` separately to inspect tree-level disagreement.

```python
X_row = pipe.named_steps["prep"].transform(X_test.iloc[[0]])
forest = pipe.named_steps["model"]
p_tree0, p_tree1 = [t.predict_proba(X_row)[0] for t in forest.estimators_[:2]]
print(f"Tree 0: {p_tree0}, Tree 1: {p_tree1}")
```
