# Logistic Regression — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Why is logistic regression used for classification?

**Answer**  
Despite its name, logistic regression is a linear classifier that passes a weighted sum of features through a sigmoid function to output valid class probabilities in `(0, 1)`. Those probabilities can then be thresholded for hard class decisions or ranked directly for metrics like ROC-AUC and risk scoring, unlike OLS which outputs unbounded numbers.

## 2. How does a sigmoid transform a linear score?

**Answer**  
The sigmoid function maps any real-valued logit `z = β₀ + βᵀx` smoothly into `(0, 1)`: `σ(z) = 1 / (1 + e⁻ᶻ)`. Large positive scores saturate toward `1`, large negative scores saturate toward `0`, and `σ(z)` is strictly monotonic with slope peaking at `z = 0` (`σ′(z) = σ(z) × (1 − σ(z))`).

## 3. What probability corresponds to a linear score of zero?

**Answer**  
A linear score (logit) of `z = 0` yields `σ(0) = 1 / (1 + e⁰) = 1 / (1 + 1) = 0.5`. Geometrically, `z = 0` defines the linear decision boundary where both classes have equal odds (`1:1`) under the default `0.5` cutoff.

## 4. How do odds differ from probability?

**Answer**  
Probability `p` is the event fraction `events ÷ total` bounded in `[0, 1]`, while odds measure the ratio of occurrence to non-occurrence: `odds = p / (1 − p)` in `[0, ∞)`. For example, `p = 0.8` corresponds to odds of `0.8 ÷ 0.2 = 4` (4 to 1), and log-odds (`ln(p / (1 − p))`) equals the model's linear score `z`.

## 5. What does a positive coefficient imply about the positive class?

**Answer**  
A positive weight `βⱼ > 0` means a one-unit increase in `xⱼ` increases the log-odds of the positive class by `βⱼ` (multiplying the odds by `e^(βⱼ) > 1`), holding all other features fixed. Because the sigmoid is strictly increasing, higher log-odds always translate to higher predicted probability—though the probability jump depends on the starting logit.

## 6. What are the roles of `C` and `max_iter` in `LogisticRegression`?

**Answer**  
`C = 1 / λ` is the inverse regularization strength: smaller `C` imposes heavier coefficient shrinkage (simpler boundary, higher bias), while larger `C` relaxes the penalty toward unregularized MLE. `max_iter` caps the optimizer's iteration budget; hitting it without converging triggers a `ConvergenceWarning`.

## 7. Why might feature scaling help convergence?

**Answer**  
Gradient- and quasi-Newton solvers like `lbfgs` struggle when features span wildly different scales because the loss contours become narrow, elongated valleys requiring tiny steps. Standardizing features with `StandardScaler` improves numerical conditioning, speeds up convergence, and ensures the regularization penalty treats every feature fairly.

## 8. How do you fit a classifier to numeric and encoded categorical inputs?

**Answer**  
Combine imputation/scaling for numeric columns and imputation/one-hot encoding for categorical columns in a `ColumnTransformer`, then chain it with `LogisticRegression` inside a single `Pipeline` to prevent leakage.

```python
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

prep = ColumnTransformer([
    ("num", Pipeline([("imp", SimpleImputer(strategy="median")), ("sc", StandardScaler())]), num_cols),
    ("cat", Pipeline([("imp", SimpleImputer(strategy="most_frequent")), ("ohe", OneHotEncoder(handle_unknown="ignore"))]), cat_cols),
])
clf = Pipeline([("prep", prep), ("model", LogisticRegression(max_iter=1000))])
clf.fit(X_train, y_train)
```

## 9. What shape does `predict_proba` return for five rows and two classes?

**Answer**  
It returns a 2D NumPy array of shape `(5, 2)`—one row per sample and one column per class in `model.classes_` order. Each row consists of nonnegative probabilities that sum to `1.0`.

## 10. How would you interpret predicted probabilities [0.3,0.7] for classes [0,1]?

**Answer**  
The model estimates a `30%` probability that the sample belongs to class `0` and a `70%` probability that it belongs to class `1`. At the default threshold of `0.5`, `predict()` outputs class `1`—though remember raw probabilities should be checked for calibration before interpreting them as true frequencies.

## 11. When could a probability of 0.42 be classified as positive?

**Answer**  
Whenever the chosen decision threshold is `≤ 0.42` (e.g., `0.35` or `0.40`). Lowering the cutoff below `0.5` is common when false negatives are costlier than false positives—such as fraud screening or cancer triage—because it boosts recall at the expense of precision.

## 12. What changes when you reduce C while leaving the data fixed?

**Answer**  
Because `C` is inverse regularization strength, decreasing `C` strengthens the penalty on coefficient magnitudes. Slopes shrink toward zero (with L1, weak ones hit exact zero), predicted probabilities pull closer to the class prior (less extreme), training fit drops slightly, and overfitting usually decreases.

## 13. What would you check before increasing `max_iter` after a convergence warning?

**Answer**  
Inspect feature scaling, extreme outliers, unencoded or near-constant columns, and severe class separation (where weights diverge toward infinity without regularization). Check whether `StandardScaler` is applied inside the pipeline and whether `C` is overly huge; only bump `max_iter` once conditioning and data quality are sound.

## 14. How would you inspect coefficients for transformed text features?

**Answer**  
Extract vocabulary feature names from the fitted vectorizer (e.g., `TfidfVectorizer.get_feature_names_out()`), pair them with `clf.coef_[0]` for binary classification, and inspect the largest positive and negative weights. Large positive weights push toward `classes_[1]`; large negative weights push toward `classes_[0]`.

```python
import pandas as pd

names = pipe.named_steps["tfidf"].get_feature_names_out()
weights = pd.Series(pipe.named_steps["model"].coef_[0], index=names)
top_pos = weights.nlargest(10)
top_neg = weights.nsmallest(10)
```

## 15. Why might a linear decision boundary miss an interaction between features?

**Answer**  
Logistic regression computes an additive logit `β₀ + β₁x₁ + β₂x₂`, so the effect of `x₁` cannot change depending on `x₂`'s value. It therefore fails on XOR-like or threshold-interaction patterns unless you add explicit interaction/polynomial features (`PolynomialFeatures(interaction_only=True)`) or switch to a tree-based model.

## 16. How would you compare logistic regression and a tree on the same stratified folds?

**Answer**  
Create one shared `StratifiedKFold` splitter, wrap each model's preprocessing (scaling/encoding for logistic regression; encoding for trees) inside its own `Pipeline`, and run `cross_validate` with the same task-appropriate metric (e.g., ROC-AUC or PR-AUC). Fitting preprocessing inside each fold prevents leakage and ensures a fair apples-to-apples comparison.

## 17. How would you tell whether a poor default recall comes from the model or the cutoff?

**Answer**  
Evaluate the precision-recall curve or ROC curve across all thresholds using predicted probabilities. If recall jumps sharply with acceptable precision at a lower threshold (say `0.25`), the ranking is good and only the `0.5` cutoff is misaligned. If precision collapses across every threshold, the model itself lacks class separation.

## 18. How would you evaluate a document classifier with more than two categories?

**Answer**  
Report a multiclass confusion matrix alongside per-class precision, recall, F1, and support (`classification_report`). Include both macro-F1 (treats rare and frequent topics equally) and weighted-F1 (reflects overall volume), and inspect which pairs of categories the model most frequently confuses.

## 19. How would you fit `LogisticRegression(C=0.5, max_iter=1000)` and extract positive-class scores for a binary target encoded as 0 and 1?

**Answer**  
Fit the model on scaled training data, verify which column in `classes_` corresponds to class `1`, and slice that column from `predict_proba` rather than hardcoding blindly.

```python
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

pipe = make_pipeline(StandardScaler(), LogisticRegression(C=0.5, max_iter=1000))
pipe.fit(X_train, y_train)
pos_idx = list(pipe.classes_).index(1)
p_pos = pipe.predict_proba(X_test)[:, pos_idx]
```

## 20. What would you inspect if every predicted label were zero but predicted probabilities varied considerably?

**Answer**  
First inspect the distribution of positive-class probabilities (`min`, `max`, quantiles)—all scores may sit below the `0.5` default threshold (common under severe class imbalance). Also verify `classes_` column ordering, check for convergence warnings, ensure test features match training scaling, and test whether a lower threshold or `class_weight="balanced"` recovers positives.

## 21. How would you compare the precision and recall of two C values without changing the split or threshold?

**Answer**  
Fit each `C` inside an identical scaling pipeline on the exact same `X_train`/`y_train`, compute positive-class probabilities on the same validation set, and apply one fixed threshold (e.g., `0.5`) before calling `precision_score` and `recall_score`.

```python
from sklearn.metrics import precision_score, recall_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

threshold = 0.5
for c in [0.1, 1.0]:
    m = make_pipeline(StandardScaler(), LogisticRegression(C=c, max_iter=1000)).fit(X_train, y_train)
    pos_idx = list(m.classes_).index(1)
    y_pred = (m.predict_proba(X_val)[:, pos_idx] >= threshold).astype(int)
    print(f"C={c}: P={precision_score(y_val, y_pred, zero_division=0):.3f}, R={recall_score(y_val, y_pred):.3f}")
```
