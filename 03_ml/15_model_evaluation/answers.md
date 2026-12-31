# Model Evaluation — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What are the four entries in a binary confusion matrix?

**Answer**  
In scikit-learn with `labels=[0, 1]`, rows represent actual classes and columns represent predicted classes: `[[TN, FP], [FN, TP]]`. True negatives (`TN`) and true positives (`TP`) sit on the main diagonal (correct predictions), while false positives (`FP`, Type I error) and false negatives (`FN`, Type II error) occupy the off-diagonal.

## 2. What distinguishes precision from recall?

**Answer**  
Precision measures how trustworthy positive predictions are: `TP ÷ (TP + FP)`. Recall (sensitivity) measures how many actual positives the model captures: `TP ÷ (TP + FN)`. Raising the classification threshold usually increases precision while lowering recall; choose precision when false alarms are costly (spam filter) and recall when misses are costly (disease screening).

## 3. What distinguishes MAE from RMSE?

**Answer**  
MAE averages absolute errors (`(1/n) × Σ |yᵢ − ŷᵢ|`), weighting every residual linearly. RMSE takes the square root of mean squared error (`√((1/n) × Σ (yᵢ − ŷᵢ)²)`), squaring residuals before averaging so large misses dominate. Both share the target's units, with `RMSE ≥ MAE` always (equal only when all error magnitudes are identical).

## 4. How do precision and recall change when the positive class is reversed?

**Answer**  
Swapping which class counts as positive swaps `TP ↔ TN` and `FP ↔ FN`. In terms of the original counts, the new precision becomes `TN ÷ (TN + FN)` (negative predictive value) and the new recall becomes `TN ÷ (TN + FP)` (specificity). Always confirm the positive label explicitly when reporting imbalanced metrics.

## 5. How would you compute `accuracy_score`, `precision_score`, `recall_score` and `f1_score` on the same predictions?

**Answer**  
Evaluate all four metrics against the exact same `y_true` and `y_pred` arrays, setting `zero_division=0` on precision/recall/F1 so undefined cases (e.g., zero predicted positives) report explicitly instead of raising warnings.

```python
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score

metrics = {
    "accuracy": accuracy_score(y_true, y_pred),
    "precision": precision_score(y_true, y_pred, zero_division=0),
    "recall": recall_score(y_true, y_pred, zero_division=0),
    "f1": f1_score(y_true, y_pred, zero_division=0),
}
```

## 6. How would you read a `confusion_matrix` with rows [[90,5],[3,2]] and labels [0,1]?

**Answer**  
Row 0 (actual class 0) contains `90` true negatives and `5` false positives; row 1 (actual class 1) contains `3` false negatives and `2` true positives. Despite high accuracy (`92 ÷ 100 = 92%`), precision is only `2 ÷ 7 ≈ 28.6%` and recall is `2 ÷ 5 = 40%`—a classic imbalanced-data warning sign.

## 7. How would you label a `ConfusionMatrixDisplay` to avoid reversing the two classes?

**Answer**  
Pass explicit `labels` matching the numeric class values in exact order alongside corresponding human-readable `display_labels` so class `0` and class `1` cannot swap silently.

```python
import matplotlib.pyplot as plt
from sklearn.metrics import ConfusionMatrixDisplay

ConfusionMatrixDisplay.from_predictions(
    y_test,
    y_pred,
    labels=[0, 1],
    display_labels=["Repaid", "Default"],
)
plt.show()
```

## 8. What is support in `classification_report`?

**Answer**  
Support is the count of true observations belonging to each class in the evaluation set (`y_true`), not the number of predictions. Checking support alongside precision, recall, and F1 prevents over-interpreting dramatic metrics driven by a handful of samples (e.g., `1.00` recall on a class with support `2`).

## 9. Why can the macro and weighted averages in a classification report disagree?

**Answer**  
Macro average computes the unweighted mean across classes, treating a rare class of `5` rows equally with a majority class of `995` rows. Weighted average weights each class score by its support, so majority performance dominates. On imbalanced datasets, a huge gap (high weighted F1, low macro F1) signals weak minority-class performance.

## 10. What does `precision_recall_curve` need as its second argument?

**Answer**  
It requires continuous target scores representing positive-class confidence—such as `model.predict_proba(X)[:, pos_idx]` or `model.decision_function(X)`—not binary `0/1` predictions from `.predict()`. Passing hard labels collapses the curve to just three trivial points instead of evaluating precision and recall across every candidate threshold.

## 11. What do the units of `mean_squared_error` represent?

**Answer**  
MSE (`(1/n) × Σ (yᵢ − ŷᵢ)²`) is expressed in **squared target units**—for example, squared rupees (`₹²`) or squared meters (`m²`). Because squared units are awkward to communicate to stakeholders, report RMSE (`√MSE`) or MAE when interpreting typical prediction error magnitude in business terms.

## 12. For true values [2,4,8] and predictions [1,4,10], what are MAE, MSE and RMSE?

**Answer**  
The residuals are `[1, 0, −2]`, giving absolute errors `[1, 0, 2]` and squared errors `[1, 0, 4]`. Therefore:
- `MAE = (1 + 0 + 2) ÷ 3 = 1.0`
- `MSE = (1 + 0 + 4) ÷ 3 = 5 ÷ 3 ≈ 1.667`
- `RMSE = √(5 ÷ 3) ≈ 1.291`
Notice `RMSE > MAE` because the single error of `2` gets amplified by squaring.

## 13. How would you compute RMSE from `mean_squared_error` using NumPy?

**Answer**  
Take the square root of `mean_squared_error(y_true, y_pred)` with `np.sqrt(...)` (in scikit-learn ≥ 1.4, `root_mean_squared_error(y_true, y_pred)` also computes this directly and avoids deprecated `squared=False`).

```python
import numpy as np
from sklearn.metrics import mean_squared_error

rmse = np.sqrt(mean_squared_error(y_true, y_pred))
```

## 14. How does `r2_score` compare a regression model with a constant prediction?

**Answer**  
`R² = 1 − [Σ (yᵢ − ŷᵢ)² ÷ Σ (yᵢ − ȳ)²]`, measuring the fraction of target variance explained relative to predicting the constant evaluation mean `ȳ` for every row. `R² = 1` indicates perfect predictions, `0` matches the mean baseline, and negative values mean the model performs worse than predicting `ȳ`.

## 15. How does `.score()` differ for `LinearRegression` and `LogisticRegression`?

**Answer**  
`LinearRegression.score(X, y)` returns the coefficient of determination (`R²`), whereas `LogisticRegression.score(X, y)` returns mean classification accuracy. Because default accuracy can mislead on imbalanced classes, always check which metric `.score()` returns and use explicit functions like F1, PR-AUC, or RMSE when your objective differs.

## 16. What does a negative `silhouette_score` suggest about clustering?

**Answer**  
A negative silhouette score (`s(i) < 0`) means the average distance from a sample to its *own* cluster (`a(i)`) exceeds its average distance to the nearest *other* cluster (`b(i)`). That indicates points are likely assigned to the wrong cluster, k is poorly chosen, or the clusters are non-spherical/heavily overlapping.

## 17. With 30 true positives, 10 false positives and 20 false negatives, what are precision, recall and F1?

**Answer**  
Compute directly from the confusion counts (`TP = 30`, `FP = 10`, `FN = 20`):
- `Precision = 30 ÷ (30 + 10) = 30 ÷ 40 = 0.75` (`75.0%`)
- `Recall = 30 ÷ (30 + 20) = 30 ÷ 50 = 0.60` (`60.0%`)
- `F1 = 2 × (0.75 × 0.60) ÷ (0.75 + 0.60) = 2 × TP ÷ (2 × TP + FP + FN) = 60 ÷ 90 ≈ 0.667` (`66.7%`)

## 18. What should a metric report if no positive predictions are made?

**Answer**  
When `TP + FP = 0`, precision (and F1 if `TP = 0`) has a zero denominator and is mathematically undefined. Explicitly declare your convention—such as `zero_division=0` (or `np.nan` in pandas aggregation)—and flag in the report that zero rows were flagged positive so stakeholders do not confuse a degenerate model with a normal low score.

## 19. What does an R-squared score of zero indicate when the target varies?

**Answer**  
An `R²` of `0` means the model's sum of squared residuals equals the variance baseline `Σ (yᵢ − ȳ)²`, so it provides no squared-error improvement over always predicting the sample mean. On a test set, this happens when features have zero linear signal or overfitting cancels out real signal.

## 20. How do you evaluate a model across customer segments with different base rates?

**Answer**  
Report per-segment confusion matrices, precision, recall, F1, calibration, and sample size alongside each segment's prevalence (`positive rate`). Aggregate metrics can hide severe underperformance on smaller high-risk cohorts, and precision naturally shifts with base rate even when sensitivity and specificity stay constant.

## 21. What evidence would support a meaningful improvement over a baseline?

**Answer**  
Look for consistent, statistically credible gains across matched cross-validation folds and an untouched holdout test set—not a lucky single split. Pair metric deltas with confidence intervals or fold standard deviations, verify the improvement matters in business cost/benefit terms, and check it does not regress key segments or latency.

## 22. How would you monitor model performance before ground truth arrives?

**Answer**  
Track leading proxy signals: input schema/null spikes, feature distribution drift (PSI, KS statistic), predicted probability distribution shifts, and positive prediction/approval rates over time. These catch broken pipelines and covariate shift immediately, though confirming actual accuracy, precision, or RMSE still requires delayed labels once ground truth arrives.

## 23. For `y_true = [0,0,1,1,1]` and `y_pred = [0,1,0,1,1]`, how would you compute accuracy manually and check it with `accuracy_score`?

**Answer**  
Matches occur at indices `0`, `3`, and `4` (`3` correct out of `5` total), so manual accuracy is `3 ÷ 5 = 0.60`. Cross-check programmatically with `accuracy_score`.

```python
from sklearn.metrics import accuracy_score

y_true = [0, 0, 1, 1, 1]
y_pred = [0, 1, 0, 1, 1]
manual_acc = sum(a == b for a, b in zip(y_true, y_pred)) / len(y_true)
sklearn_acc = accuracy_score(y_true, y_pred)
assert manual_acc == sklearn_acc == 0.6
```

## 24. How would you display a confusion matrix using `ConfusionMatrixDisplay` for a fitted classifier and held-out rows?

**Answer**  
Use `ConfusionMatrixDisplay.from_estimator`, which runs prediction internally on `X_test`, renders counts aligned with `model.classes_`, and supports explicit `display_labels` for clarity.

```python
import matplotlib.pyplot as plt
from sklearn.metrics import ConfusionMatrixDisplay

ConfusionMatrixDisplay.from_estimator(
    model, X_test, y_test, display_labels=model.classes_
)
plt.show()
```

## 25. How would you use `classification_report` to identify the class most often missed?

**Answer**  
Inspect `recall` for the highest *rate* of missed positives (lowest recall means the largest share of true cases was missed). For the largest *absolute count* of missed cases, multiply `support × (1 − recall)` per class using `output_dict=True`.

```python
from sklearn.metrics import classification_report

report = classification_report(y_test, y_pred, output_dict=True, zero_division=0)
per_class = {k: v for k, v in report.items() if isinstance(v, dict) and k not in ("macro avg", "weighted avg")}
worst_rate = min(per_class, key=lambda k: per_class[k]["recall"])
most_missed = max(per_class, key=lambda k: per_class[k]["support"] * (1 - per_class[k]["recall"]))
```

## 26. How would you calculate `mean_absolute_error` and `np.sqrt(MSE)` on the same regression test rows?

**Answer**  
Generate predictions once on `X_test` and compute both metrics on the exact same `y_test` and `pred` arrays so the comparison between typical error (MAE) and tail-sensitive error (RMSE) is strictly aligned.

```python
import numpy as np
from sklearn.metrics import mean_absolute_error, mean_squared_error

pred = model.predict(X_test)
mae = mean_absolute_error(y_test, pred)
rmse = np.sqrt(mean_squared_error(y_test, pred))
```

## 27. How would you plot precision and recall against threshold without misaligning the arrays?

**Answer**  
`precision_recall_curve` returns `precision` and `recall` arrays of length `len(thresholds) + 1` (the final point corresponds to `p=1, r=0` with no threshold). Drop the last element (`p[:-1]`, `r[:-1]`) when plotting against `thresholds`.

```python
import matplotlib.pyplot as plt
from sklearn.metrics import precision_recall_curve

pos_idx = list(model.classes_).index(1)
scores = model.predict_proba(X_test)[:, pos_idx]
prec, rec, thresholds = precision_recall_curve(y_test, scores)

plt.plot(thresholds, prec[:-1], label="Precision")
plt.plot(thresholds, rec[:-1], label="Recall")
plt.xlabel("Threshold")
plt.ylabel("Score")
plt.legend()
plt.show()
```

## 28. Which metric would you use to compare models when a few very large prediction errors matter most?

**Answer**  
Use **RMSE** (or MSE for optimization) because squaring residuals amplifies large misses quadratically, making a model with occasional catastrophic errors score much worse than one with slightly larger typical errors. Unlike MSE, RMSE remains in the target's original units; pair it with MAE and max-error inspection to see whether a few outliers drive the gap.
