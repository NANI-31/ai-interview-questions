# Decision Trees — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does a decision tree classify one observation?

**Answer**  
Starting at the root node, the tree evaluates one binary feature condition (`feature ≤ threshold`) per node and follows the true or false branch down the path until reaching a terminal leaf. It returns the leaf's dominant class for `predict()` (or its class proportion vector for `predict_proba()`).

## 2. What are root nodes, internal nodes and leaves?

**Answer**  
The root node is the single topmost node containing the entire training set and making the first split. Internal (decision) nodes sit beneath the root, partitioning incoming subsets via further feature thresholds. Leaf (terminal) nodes perform no further splits and output the final predicted class, probability distribution, or regression value.

## 3. What makes a node pure?

**Answer**  
A node is pure when 100% of its training examples belong to a single class (`p_k = 1` for one class `k`, and `0` for all others). At purity, Gini impurity (`1 − Σ p_k²`) and entropy (`−Σ p_k log₂ p_k`) both equal `0`, so no further split can improve class homogeneity.

## 4. How do Gini impurity and entropy guide a split?

**Answer**  
Both measure class mixing at a node: `Gini = 1 − Σ p_k²` and `Entropy = −Σ p_k log₂ p_k`. For every candidate feature and threshold, the tree computes the weighted average impurity of the left and right children and picks the split maximizing impurity reduction (information gain). Gini is faster (no logarithm) and usually yields very similar trees to entropy.

## 5. What is the Gini impurity for a node with three positives and one negative?

**Answer**  
The class proportions are `p₁ = 3 ÷ 4 = 0.75` and `p₀ = 1 ÷ 4 = 0.25`. Plugging into `Gini = 1 − Σ p_k²`: `1 − (0.75)² − (0.25)² = 1 − 0.5625 − 0.0625 = 0.375`. (By comparison, maximum binary Gini impurity is `0.50` at a 50/50 split.)

## 6. Why weight child impurities by sample count?

**Answer**  
The split objective is `Gain = I(parent) − (n_L ÷ n) × I(left) − (n_R ÷ n) × I(right)`. Weighting by `n_L ÷ n` and `n_R ÷ n` ensures a node affecting 99% of examples matters proportionally more than a tiny outlier leaf; equal unweighted averaging would reward isolating 1 pure row while leaving 99 mixed rows untouched.

## 7. What does a greedy split decision mean?

**Answer**  
At each node, CART evaluates only the immediate single-step impurity reduction without looking ahead to future splits or globally optimizing the entire tree (finding the globally optimal tree is NP-complete). Greedy splitting is fast and practical, though it can miss interacting feature pairs where neither feature looks strong alone—such as XOR patterns.

## 8. How do `max_depth`, `min_samples_split` and `min_samples_leaf` differ?

**Answer**  
`max_depth` caps the longest path of splits from root to leaf. `min_samples_split` sets the minimum number of samples an internal node must hold to even attempt a split. `min_samples_leaf` requires every resulting left and right child leaf to contain at least that many samples—directly preventing tiny, overfit leaves.

## 9. Why might a tree work without standard scaling?

**Answer**  
Decision trees split using rank-order threshold comparisons (`x ≤ t`), which are invariant under strictly monotonic transformations like standardization, min-max scaling, or logarithms. Scaling leaves every split decision, impurity gain, and prediction identical—unlike linear models, SVMs, kNN, or neural networks, which rely on distances or gradient scales.

## 10. How would you fit a `DecisionTreeClassifier` with reproducible behavior?

**Answer**  
Set `random_state` explicitly (scikit-learn breaks equal-gain split ties randomly and shuffles feature evaluation order) and constrain complexity (such as `max_depth` and `min_samples_leaf`) tuned via cross-validation rather than leaving the tree unconstrained.

```python
from sklearn.tree import DecisionTreeClassifier

tree = DecisionTreeClassifier(
    max_depth=4,
    min_samples_leaf=10,
    random_state=42,
)
tree.fit(X_train, y_train)
```

## 11. How would you display a fitted tree with `plot_tree` and readable class names?

**Answer**  
Pass explicit `feature_names` matching the training DataFrame order and stringify `tree.classes_` for `class_names` (so labels always align with column order), plus `filled=True` and `rounded=True` inside a sufficiently large Matplotlib figure.

```python
import matplotlib.pyplot as plt
from sklearn.tree import plot_tree

plt.figure(figsize=(14, 7))
plot_tree(
    tree,
    feature_names=list(X_train.columns),
    class_names=[str(c) for c in tree.classes_],
    filled=True,
    rounded=True,
    proportion=True,
)
plt.tight_layout(); plt.show()
```

## 12. How would you trace one record through the displayed split conditions?

**Answer**  
Read the root node's condition (e.g., `debt_ratio <= 0.42`) and compare the record's exact feature value: go left if `True`, right if `False`. Repeat at each subsequent internal node until reaching a leaf, then verify its class distribution (`value`) and predicted label match `tree.predict(row)`.

## 13. How do you interpret the samples and value entries in a plotted node?

**Answer**  
`samples` reports the count (or percentage when `proportion=True`) of training observations reaching that node. `value` shows the distribution across `tree.classes_` in order—raw counts for unweighted trees, weighted sums if `class_weight`/`sample_weight` is set, or fractions when `proportion=True` (in scikit-learn ≥1.4, normalized proportions can appear directly inside leaves).

## 14. How is a predicted class probability related to the examples in a leaf?

**Answer**  
For an unweighted tree, `P(y = k | leaf)` equals `n_k ÷ n_leaf`—the fraction of training examples in that leaf belonging to class `k`. When `sample_weight` or `class_weight="balanced"` is used, weighted counts replace raw counts. Note that shallow or pure tiny leaves often give poorly calibrated extreme probabilities (`0.0` or `1.0`).

## 15. What signs suggest that a tree memorized training rows?

**Answer**  
Classic overfitting symptoms include near-100% training accuracy paired with a large validation drop, excessive depth, dozens of pure leaves holding only 1–3 samples, and erratic predictions when minor noise is added to input values. Verify with learning/validation curves and prune via `max_depth`, `min_samples_leaf`, or `ccp_alpha`.

## 16. How would you select a depth using validation recall?

**Answer**  
Sweep candidate `max_depth` values using identical `StratifiedKFold` splits scored on recall, and inspect precision, false-positive volume, and fold variance alongside recall—picking strictly on recall alone risks choosing a degenerate tree that flags almost everything positive.

```python
from sklearn.model_selection import StratifiedKFold, cross_validate
from sklearn.tree import DecisionTreeClassifier

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
for depth in [2, 3, 4, 6, 8, None]:
    res = cross_validate(
        DecisionTreeClassifier(max_depth=depth, min_samples_leaf=5, random_state=42),
        X_train, y_train, cv=cv, scoring=["recall", "precision"]
    )
    print(f"d={str(depth):>4} | recall={res['test_recall'].mean():.3f} | prec={res['test_precision'].mean():.3f}")
```

## 17. Why can small data changes produce different root splits?

**Answer**  
Because trees split greedily and discretely, multiple candidate features often achieve nearly identical impurity reductions near the root. Adding, deleting, or perturbing a few training rows can slightly tip the balance toward a different feature, cascading into a completely different tree structure below—the core reason single trees have high variance.

## 18. When would a shallow tree be preferable to a more accurate forest?

**Answer**  
Choose a shallow tree when stakeholders or regulators require exact, human-auditable `if–then` rules, ultra-low inference latency, or tiny memory footprint, and the validation loss relative to a forest is operationally negligible. When accuracy, probability calibration, or stability matters most, prefer Random Forest or gradient boosting with SHAP explanations.

## 19. How would you use `plot_tree` to show only the first few levels of a large fitted tree without retraining it?

**Answer**  
Pass `max_depth=2` directly to `plot_tree(...)`—that parameter only truncates the visual rendering with `(...)` placeholders for deeper subtrees and does not modify or refit the underlying estimator.

```python
plot_tree(
    tree,
    max_depth=2,
    feature_names=list(X_train.columns),
    class_names=[str(c) for c in tree.classes_],
    filled=True,
)
```

## 20. How would you calculate the predicted class for a leaf with 18 nondefaults and 7 defaults using an unweighted tree?

**Answer**  
Total leaf samples equal `18 + 7 = 25`. Class proportions are `18 ÷ 25 = 0.72` (72% nondefault) and `7 ÷ 25 = 0.28` (28% default), so at the default majority/0.50 rule the tree predicts **nondefault** with probability `0.72`. (Note: under a cost-sensitive threshold of `0.25`, the same leaf would instead trigger a default alert.)
