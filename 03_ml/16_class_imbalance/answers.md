# Class Imbalance — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How do you define the minority class in a multiclass problem?

**Answer**  
In multiclass settings, any class whose share is substantially smaller than the largest class (or than the uniform baseline `1 ÷ K`) can be treated as a minority class—there can be multiple simultaneously. For example, a 4-class dataset split 75% / 20% / 3% / 2% has two minority classes that macro-averaging weights equally with the 75% majority.

## 2. Why can a model with 99% accuracy be useless?

**Answer**  
When positives represent only 1% of observations, a trivial classifier that always predicts negative achieves `99 ÷ 100 = 99%` accuracy while capturing zero true positives (`Recall = 0%`, `F1 = 0`). Accuracy rewards majority volume rather than minority detection, so evaluate imbalanced tasks with PR-AUC, F1, recall at fixed precision, or cost-weighted metrics instead.

## 3. How would you explain the difference between undersampling and oversampling?

**Answer**  
Undersampling randomly or selectively removes majority-class rows to rebalance training, which speeds up fitting but discards real data and can hurt generalization. Oversampling duplicates or synthesizes minority-class rows to retain all majority evidence, which increases training time and risks overfitting to repeated minority examples. Both alter class priors and typically distort raw predicted probabilities.

## 4. Why can precision decrease if defaults become rarer even when the model behaves similarly?

**Answer**  
By Bayes' rule, `Precision = (TPR × π) ÷ (TPR × π + FPR × (1 − π))`, where `π` is positive prevalence. Even with fixed `TPR` and `FPR`, lowering `π` shrinks the true-positive numerator while enlarging the false-positive pool `FPR × (1 − π)`. For example, halving defaults from 10% to 5% can sharply cut precision even with an unchanged ROC curve.

## 5. Why preserve production prevalence in evaluation?

**Answer**  
Precision, PR-AUC, alert volume, calibration, and expected monetary cost all depend directly on the real-world class prior `π`. Evaluating on a balanced 50/50 test set artificially inflates precision and hides overwhelming false-positive queues that would appear in production. Apply resampling or class weighting strictly to training folds, keeping validation and test splits at natural prevalence.

## 6. What counts and percentages would you show to explain an imbalanced target?

**Answer**  
Report raw counts alongside percentages (including missing values via `dropna=False`) so stakeholders see both the class ratio and the statistical reliability of the minority count—2% of 100 rows is far noisier than 2% of 100,000 rows.

```python
import pandas as pd

counts = y_train.value_counts(dropna=False)
pcts = 100 * y_train.value_counts(normalize=True, dropna=False)
summary = pd.DataFrame({"count": counts, "percent": pcts.round(2)})
print(summary)
```

## 7. Where should resampling occur inside cross-validation?

**Answer**  
Resample strictly inside the training portion of each fold after splitting, leaving the validation fold untouched at natural prevalence. Resampling before splitting leaks duplicated or interpolated minority points across train and validation sets, inflating validation scores dramatically and selecting overfit hyperparameters that fail in production.

## 8. How would you evaluate recall when only ten positive cases exist?

**Answer**  
Always pair the percentage with exact integer counts (`k/10`), because each single case shifts recall by `10` percentage points. Also report a confidence interval (e.g., Wilson score interval)—detecting 7/10 positives gives 70% point recall, yet its 95% interval spans roughly 40%–89%. Consider repeating stratified CV or pooling out-of-fold predictions to reduce variance.

## 9. What would you do if higher recall overwhelms the review queue?

**Answer**  
Treat the alert queue as a hard operational budget: rank cases by calibrated risk score and choose a cutoff—or top-`K` daily rule—that matches investigator capacity while maximizing precision or recovered value at `K`. Then measure missed-case cost outside the cap; if losses remain unacceptable, improve model ranking (PR-AUC) or add automated secondary checks rather than blindly lowering the threshold.

## 10. How could rare labels reflect annotation errors?

**Answer**  
When positives are rare, even a small false-positive labeling rate can contaminate a large fraction of the minority class—for example, 1% labeling noise on 1% true positives turns half of positive labels into errors. Audit a sample of positive and borderline negative rows before tuning resampling or thresholds, since cleaning mislabeled examples often beats any algorithmic tweak.

## 11. What would the confusion matrix of a majority-only classifier reveal?

**Answer**  
In a binary matrix ordered `[[TN, FP], [FN, TP]]`, a majority-only model places `0` in the entire predicted-positive column (`FP = 0`, `TP = 0`), puts all negatives into `TN`, and pushes every true positive into `FN`. It immediately exposes zero recall, undefined/zero precision, and why accuracy looks falsely high.

## 12. What does a low minority-class F1 mean despite high accuracy?

**Answer**  
Since `F1 = 2 × Precision × Recall ÷ (Precision + Recall)` is the harmonic mean, a low value signals that precision, recall, or both are poor—even if the model gets most majority negatives right. Inspect precision and recall separately next: low recall points to a conservative threshold or missed patterns, whereas low precision points to excessive false alarms driven by base rate or weak separation.

## 13. Why is `StratifiedKFold` useful when defaults are rare?

**Answer**  
Plain `KFold` can accidentally put very few—or zero—rare positives into a validation fold, making metrics like ROC-AUC undefined and inflating fold variance. `StratifiedKFold` preserves roughly the same class proportion in every fold so each split yields reliable, comparable evaluation estimates. For grouped or temporal data, use `StratifiedGroupKFold` or time-ordered splits instead.

## 14. At a conceptual level, how does SMOTE differ from copying a minority example?

**Answer**  
Random oversampling duplicates existing minority points identically, pushing classifiers toward narrow, memorized pockets. SMOTE picks a minority sample `xᵢ` and one of its `k` minority nearest neighbors `xₙₙ`, then generates a synthetic point along the line segment: `x_new = xᵢ + λ × (xₙₙ − xᵢ)` for `λ ∈ [0, 1]`. It broadens decision boundaries, though it can create noisy points in overlapping regions or mishandle unscaled/categorical features.

## 15. Why would SMOTE belong inside an `imblearn.pipeline.Pipeline` during validation?

**Answer**  
Using `imblearn.pipeline.Pipeline` ensures SMOTE runs only during `fit()` on each training fold and is skipped completely during `predict()` or `score()` on validation/test rows. Placing preprocessing (like scaling) before SMOTE inside the same pipeline prevents both interpolation on raw unscaled distances and train–validation leakage.

```python
from imblearn.over_sampling import SMOTE
from imblearn.pipeline import Pipeline
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler

pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("smote", SMOTE(random_state=42)),
    ("clf", LogisticRegression(max_iter=1000, random_state=42)),
])
```

## 16. How could a lower threshold help identify more defaults without collecting more rows?

**Answer**  
Lowering the classification cutoff (say from `0.50` to `0.20`) converts borderline predicted probabilities into positive alerts, increasing recall without retraining or gathering more data. The tradeoff is more false positives and lower precision, so verify that predicted probabilities are reasonably calibrated and choose the threshold using a validation PR curve or explicit business cost matrix.
