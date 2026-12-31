# Bias-Variance — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does prediction bias mean in the bias-variance decomposition?

**Answer**  
Under squared-error loss, expected prediction error decomposes as `E[(y − ŷ)²] = Bias² + Variance + σ²`, where `Bias = E[ŷ] − f(x)` is the systematic gap between the average prediction across hypothetical training sets and the true expected target `f(x)`. High bias typically signals underfitting—a model too rigid or lacking informative features to capture the real signal.

## 2. How does model variance differ from noise in the target?

**Answer**  
Model variance, `E[(ŷ − E[ŷ])²]`, measures how strongly predictions fluctuate when re-trained on different samples from the same distribution, and can be reduced with regularization, ensembling, or more data. Irreducible noise (`σ²`) is randomness inherent in the target `y` even at fixed inputs `x`—such as unmeasured human behavior—so no model can eliminate it.

## 3. What do high training and validation errors suggest?

**Answer**  
When both training and validation errors are high and close together, the model is underfitting or fundamentally missing signal. Common root causes include overly rigid hyperparameters, weak or missing predictive features, noisy/mislabeled targets, or a broken preprocessing pipeline. Adding more rows rarely helps until you diagnose which of those causes dominates.

## 4. Why can a widening validation gap signal overfitting?

**Answer**  
As model flexibility rises, training error keeps dropping toward zero while validation error eventually flattens and climbs; the widening gap (`val_error − train_error`) shows the model is memorizing sample-specific noise instead of learning generalizable relationships. An important caveat is to check for distribution shift or data leakage before attributing every gap purely to variance.

## 5. How does increasing tree depth affect sensitivity to data changes?

**Answer**  
Each extra split halves the average region size, so a deep tree creates tiny, pure leaves driven by only a handful of rows. Flipping or removing just one observation can alter an upper split and reshape the entire subtree below it, raising variance sharply. Constraining `max_depth` or `min_samples_leaf` forces broader, more stable estimates.

## 6. How would you distinguish underfitting from a broken feature pipeline?

**Answer**  
Run three quick sanity checks: inspect transformed feature distributions and target alignment directly, compare against a dummy baseline, and ask an unconstrained model to overfit a tiny clean slice (e.g., 20 rows). A healthy pipeline lets a flexible model drive training error near zero on 20 rows; if it cannot, suspect corrupted features, misaligned indices, or wrong loss settings.

## 7. When might additional features increase variance?

**Answer**  
Adding noisy, sparse, high-cardinality, or weakly predictive features expands the hypothesis space, giving flexible models extra chances to fit spurious correlations by chance. This effect is strongest when row count `n` is small relative to feature count `p`. Counter it with regularization, feature selection performed inside CV, or dropping uninformative columns.

## 8. How does stronger regularization move a model along the bias-variance tradeoff?

**Answer**  
Increasing regularization strength—such as raising `alpha` in Ridge/Lasso or lowering `C` in logistic regression—shrinks parameter magnitudes and constrains effective model complexity. That intentionally introduces modest bias (slightly higher training error) to achieve a larger reduction in variance, lowering overall validation error until over-regularization pushes the model into underfitting.

## 9. What would you try if both training and validation errors stayed high as you added more data?

**Answer**  
That flat, high-error plateau signals high bias or noisy/corrupted targets, so collecting more of the same data will waste effort. First audit label accuracy, target definitions, and preprocessing bugs; then engineer stronger domain features, remove excessive regularization, or move to a more expressive model family capable of capturing non-linearities and feature interactions.

## 10. How could you use `max_depth` to reduce a decision tree’s variance?

**Answer**  
Lower `max_depth` to cap how many sequential splits the tree can make, forcing leaves to pool more training examples and preventing memorization of outliers. Select the depth using cross-validation rather than training score, and pair it with `min_samples_leaf` or cost-complexity pruning (`ccp_alpha`) for smoother complexity control.

```python
from sklearn.model_selection import cross_val_score
from sklearn.tree import DecisionTreeClassifier

for depth in [2, 4, 6, 10, None]:
    clf = DecisionTreeClassifier(max_depth=depth, min_samples_leaf=5, random_state=42)
    scores = cross_val_score(clf, X_train, y_train, cv=5, scoring="roc_auc")
    print(f"depth={depth}: mean={scores.mean():.3f} ± {scores.std():.3f}")
```

## 11. Why could a forest be more stable than one deep tree?

**Answer**  
A random forest trains many deep trees on bootstrapped samples and random feature subsets, then averages their predictions. Averaging weakly correlated estimators reduces variance roughly toward `ρσ² + (1 − ρ)σ² ÷ B`, where `ρ` is pairwise tree correlation and `B` is tree count—canceling individual split fluctuations without greatly increasing bias.

## 12. A depth-2 tree scores 72% on training and 71% on validation while a depth-20 tree scores 100% and 68% respectively. What would you try next?

**Answer**  
The depth-20 tree is severely overfitting (32-point gap), while depth-2 has a tiny 1-point gap and may be slightly underfitting. Keep depth-2 as the provisional winner, then sweep intermediate depths (e.g., 3–10), increase `min_samples_leaf`, or try `ccp_alpha` pruning on the same CV folds—and consider a regularized ensemble like Random Forest once a single-tree baseline is settled.

## 13. How would you plot training and validation accuracy against `max_depth`?

**Answer**  
Use `validation_curve` with identical cross-validation folds across candidate depths so every point is directly comparable, then plot mean train and validation scores with `±1` standard-deviation bands to spot where validation peaks and diverges.

```python
import matplotlib.pyplot as plt
import numpy as np
from sklearn.model_selection import StratifiedKFold, validation_curve
from sklearn.tree import DecisionTreeClassifier

depths = [1, 2, 3, 4, 6, 8, 12, 16]
cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
train_s, val_s = validation_curve(
    DecisionTreeClassifier(random_state=42), X_train, y_train,
    param_name="max_depth", param_range=depths, cv=cv, scoring="accuracy"
)
plt.plot(depths, train_s.mean(axis=1), label="Train")
plt.plot(depths, val_s.mean(axis=1), label="Validation")
plt.xlabel("max_depth"); plt.ylabel("Accuracy"); plt.legend(); plt.show()
```

## 14. How can two models have the same average fold score but differ in consistency?

**Answer**  
Identical means hide dispersion: Model A might score `[0.80, 0.81, 0.79, 0.80, 0.80]` (`mean = 0.80, std = 0.006`), while Model B scores `[0.92, 0.65, 0.88, 0.70, 0.85]` (`mean = 0.80, std = 0.107`). Always inspect fold standard deviation, min/max scores, and IQR—high fold variance signals sensitivity to specific subsets or outliers and makes deployment performance riskier.
