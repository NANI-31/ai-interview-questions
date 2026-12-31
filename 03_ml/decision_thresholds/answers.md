# Decision Thresholds — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What role does a cutoff play in binary classification?

**Answer**  
A decision threshold (cutoff `t`) translates a continuous risk score or predicted probability `p` into a discrete action (`1` if `p ≥ t`, else `0`). Separating score ranking from thresholding lets you adapt the same trained model to shifting business costs, alert capacities, or regulatory requirements without retraining.

## 2. When is a probability cutoff of 0.5 justified?

**Answer**  
`t = 0.5` is Bayes-optimal only when two conditions hold: predicted probabilities are well calibrated to true class frequencies, and false positives and false negatives carry equal costs (`C_FP = C_FN`, with zero correct-decision cost). In imbalanced or asymmetric tasks like fraud, default, or medical screening, `0.5` is almost always suboptimal.

## 3. How do `predict()` and `predict_proba()` differ?

**Answer**  
`predict(X)` returns hard discrete class labels directly (applying the model's default rule, typically `0.5` or `argmax`). `predict_proba(X)` returns continuous probability estimates of shape `(n_samples, n_classes)` ordered by `model.classes_`, allowing custom thresholding, cost optimization, probability calibration, and ranking metrics like ROC-AUC or PR-AUC.

## 4. What does `predict_proba(X)[:, 1]` select?

**Answer**  
It slices all rows (`:`) and column index `1` from the 2D probability array, returning a 1D vector of length `n_samples` representing estimated probabilities for the class stored at `model.classes_[1]`. For standard binary `0/1` targets, that is the positive class `1`—always confirm `classes_` before assuming.

## 5. How would you verify which class column 1 represents?

**Answer**  
Inspect `model.classes_` (e.g., `assert model.classes_[1] == 1` or look up `pos_idx = list(model.classes_).index(pos_label)`). Alphabetical string sorting can surprise you: for `["paid", "default"]`, column `0` is `"default"` and column `1` is `"paid"`, which silently inverts scores if hardcoded.

```python
import numpy as np

pos_label = "default"
pos_idx = int(np.where(model.classes_ == pos_label)[0][0])
p_pos = model.predict_proba(X_val)[:, pos_idx]
```

## 6. How would you convert predicted probabilities to labels at a threshold of 0.35?

**Answer**  
Apply an explicit comparison operator and cast the boolean array to integer `0/1`. Document whether boundary equality uses `>=` or `>`, and keep that exact rule consistent between offline evaluation and production serving.

```python
threshold = 0.35
y_pred = (y_proba >= threshold).astype(int)
```

## 7. How would you sweep thresholds from 0.1 to 0.9 and record precision, recall and F1?

**Answer**  
Evaluate each cutoff on validation (or out-of-fold) probabilities using `zero_division=0` so high thresholds with zero positive predictions do not emit warnings or NaNs.

```python
import numpy as np
import pandas as pd
from sklearn.metrics import f1_score, precision_score, recall_score

rows = []
for t in np.arange(1, 10) / 10:
    y_pred = (y_proba >= t).astype(int)
    rows.append({
        "threshold": round(float(t), 2),
        "precision": precision_score(y_val, y_pred, zero_division=0),
        "recall": recall_score(y_val, y_pred, zero_division=0),
        "f1": f1_score(y_val, y_pred, zero_division=0),
    })
df_sweep = pd.DataFrame(rows)
```

## 8. Why do the precision and recall arrays have one extra element compared with the thresholds from `precision_recall_curve`?

**Answer**  
`sklearn.metrics.precision_recall_curve` appends a sentinel anchor point `(precision = 1.0, recall = 0.0)` at index `-1` corresponding to predicting no positives at all (effectively threshold `t > max(scores)`). That final point guarantees the curve reaches the y-axis cleanly for plotting and area computation, so slice `precision[:-1]` and `recall[:-1]` when aligning with `thresholds`.

## 9. How would you pick a threshold from the curve that meets a minimum precision of 80%?

**Answer**  
Slice off the sentinel last element (`p[:-1]`, `r[:-1]`), mask entries meeting `precision >= 0.80`, explicitly guard against an empty match, and select the eligible threshold maximizing recall.

```python
import numpy as np
from sklearn.metrics import precision_recall_curve

p, r, t = precision_recall_curve(y_val, y_proba)
mask = p[:-1] >= 0.80
if not np.any(mask):
    raise ValueError("No threshold achieves precision >= 0.80")
best_idx = np.flatnonzero(mask)[np.argmax(r[:-1][mask])]
best_t = float(t[best_idx])
print(f"threshold={best_t:.4f}, precision={p[best_idx]:.3f}, recall={r[best_idx]:.3f}")
```

## 10. What happens to recall as a positive-class threshold increases?

**Answer**  
Recall (`TP ÷ (TP + FN)`) is monotonically non-increasing as the cutoff rises. Raising `t` can only shrink (or leave unchanged) the predicted-positive set, so `TP` can stay flat or drop—never increase—while the denominator `TP + FN` (actual positives) remains fixed.

## 11. How would you compute a confusion matrix for scores 0.1, 0.5, 0.7 and labels 0, 1, 0 with a cutoff of at least 0.5?

**Answer**  
Applying `score >= 0.5` yields predictions `[0, 1, 1]` against true labels `[0, 1, 0]`: `TN = 1` (0→0), `FP = 1` (0→1), `FN = 0`, `TP = 1` (1→1). In scikit-learn's `labels=[0, 1]` layout `[[TN, FP], [FN, TP]]`, the matrix is `[[1, 1], [0, 1]]`.

```python
from sklearn.metrics import confusion_matrix

scores = [0.1, 0.5, 0.7]
y_true = [0, 1, 0]
y_pred = [int(s >= 0.5) for s in scores]
print(confusion_matrix(y_true, y_pred, labels=[0, 1]))
```

## 12. How should tied scores at the cutoff be handled?

**Answer**  
Define and document whether the comparison is inclusive (`>=`) or exclusive (`>`), and apply it identically across offline validation and production serving. For quantized scores—like decision-tree leaf probabilities where many rows share identical values—also inspect how many rows sit exactly at `t`, since flipping `>=` to `>` can swing alert volume sharply.

## 13. How would you find the highest precision subject to a recall floor?

**Answer**  
Compute the PR curve on validation probabilities, filter `r[:-1] >= min_recall`, guard for no feasible cutoff, and choose the candidate maximizing `p[:-1]`. If multiple thresholds tie on maximum precision, apply a deterministic tie-breaker such as picking the highest threshold (fewest alerts) or largest F1.

## 14. Where should you choose the threshold when model settings are also tuned?

**Answer**  
Select the threshold using out-of-fold validation predictions or a dedicated validation split separate from both the training fits (to avoid overfitting optimism) and the final test set (to preserve an unbiased final estimate). Ideally, tune hyperparameters first via CV, then optimize `t` on out-of-fold probabilities, and evaluate the locked `(model, t)` pair once on the untouched test set.

## 15. What happens when review capacity varies each day?

**Answer**  
A fixed probability threshold produces wildly fluctuating alert counts during volume or risk spikes. Instead, sort cases descending by calibrated risk score and review the top `K` slots available that day, logging the effective daily cutoff and tracking both estimated missed-case cost outside the top `K` and precision inside it.

## 16. How would you assess whether a profit-maximizing threshold is stable?

**Answer**  
Bootstrap or cross-validate the profit curve across folds and out-of-time cohorts, inspecting the spread of optimal cutoffs and the flatness of the profit curve around the peak. A broad plateau (similar profit across `0.22–0.32`) signals a robust choice, whereas a jagged spike on a narrow cutoff warns of overfitting to a few high-exposure rows.

## 17. What should be versioned with the threshold when deploying a classifier?

**Answer**  
Bundle the threshold inside the same immutable artifact manifest as the fitted preprocessing+model pipeline, `classes_` ordering, positive-class definition, exact comparison operator (`>=` vs `>`), probability calibration metadata (if used), cost/capacity assumptions, and the validation dataset hash that produced it—ensuring rollbacks restore consistent decision behavior.

## 18. If predicted default probabilities are [0.12, 0.33, 0.49, 0.76] and labels are [0, 1, 0, 1], how do precision and recall compare at thresholds 0.3 and 0.5?

**Answer**  
At `t = 0.3`, predictions are `[0, 1, 1, 1]` (`TP = 2, FP = 1, FN = 0`), giving `Precision = 2 ÷ 3 ≈ 66.7%` and `Recall = 2 ÷ 2 = 100%`. At `t = 0.5`, predictions are `[0, 0, 0, 1]` (`TP = 1, FP = 0, FN = 1`), giving `Precision = 1 ÷ 1 = 100%` and `Recall = 1 ÷ 2 = 50%`.

## 19. How would you create a Pandas table containing threshold, false positives, false negatives and total cost for each candidate cutoff?

**Answer**  
Iterate over candidate cutoffs, unpack `confusion_matrix(..., labels=[0, 1]).ravel()` to prevent shape errors when a class is unpredicted, compute `fp * c_fp + fn * c_fn`, and build a clean DataFrame sorted by cost.

```python
import pandas as pd
from sklearn.metrics import confusion_matrix

rows = []
for t in thresholds:
    tn, fp, fn, tp = confusion_matrix(y_val, (y_proba >= t).astype(int), labels=[0, 1]).ravel()
    rows.append({"threshold": t, "fp": int(fp), "fn": int(fn), "cost": fp * c_fp + fn * c_fn})
cost_df = pd.DataFrame(rows).sort_values("cost").reset_index(drop=True)
```

## 20. What would you do if no threshold met both minimum precision and minimum recall requirements?

**Answer**  
This means the model's underlying ranking power (PR curve) cannot satisfy both constraints simultaneously—no threshold tweak can fix it. Present the full Pareto frontier of achievable precision–recall pairs to stakeholders, negotiate whether to relax one constraint or add manual review capacity, and pursue stronger features, better data quality, or a higher-capacity model family.
