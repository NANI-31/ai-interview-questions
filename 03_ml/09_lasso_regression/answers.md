# Lasso Regression — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is the L1 penalty in Lasso?

**Answer**  
Lasso adds an L1 regularization term proportional to the sum of absolute coefficient magnitudes to ordinary least squares: `J(β) = (1 / 2n) × Σᵢ (yᵢ − ŷᵢ)² + α × ‖β‖₁`, where `‖β‖₁ = Σⱼ |βⱼ|` and `α ≥ 0` sets penalty strength. The intercept is left unpenalized, and sklearn normalizes the squared loss by `2n`.

## 2. Why can Lasso return exactly zero coefficients?

**Answer**  
The L1 penalty `|βⱼ|` has a sharp, non-differentiable corner at `βⱼ = 0`, producing a constant subgradient pull of `±α` even for tiny weights (soft-thresholding). Geometrically, the diamond-shaped L1 constraint region has corners on the coordinate axes, where residual contours frequently touch and set weak coefficients to exact zero.

## 3. How does alpha affect the number of retained features?

**Answer**  
Increasing `α` raises the cost of every nonzero weight, shrinking coefficients toward zero and progressively dropping more predictors so the active set shrinks. At `α = 0` Lasso approaches unpenalized OLS (no sparsity); above a data-dependent maximum `α_max`, every slope collapses to exactly zero, leaving only the intercept.

## 4. How does Lasso differ from dropping a feature by hand?

**Answer**  
Lasso performs continuous, joint feature selection directly inside the optimization objective, shrinking retained weights while zeroing weak ones simultaneously. Manual dropping makes a hard binary choice—often guided by intuition or unregularized p-values—leaving remaining slopes unshrunk and risking bias or overfitting when many features are tested.

## 5. Why should features have comparable scales before fitting?

**Answer**  
The L1 penalty applies the same `α` to every `|βⱼ|` regardless of input units. A feature measured in rupees has a tiny coefficient compared to the same feature in crores, so an unscaled fit penalizes crores far more heavily even though the predictions should be identical. Always fit `StandardScaler` inside a pipeline on training data only.

## 6. How would you train `Lasso` using a numeric preprocessing pipeline?

**Answer**  
Wrap `StandardScaler` and `Lasso` inside a `Pipeline` so scaling statistics are learned strictly from `X_train` and applied consistently to validation and test rows without leakage.

```python
from sklearn.linear_model import Lasso
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

pipe = Pipeline([
    ("scale", StandardScaler()),
    ("model", Lasso(alpha=0.1, max_iter=5000, random_state=42)),
])
pipe.fit(X_train, y_train)
```

## 7. How would you pair nonzero coefficients with the correct transformed feature names?

**Answer**  
Extract feature names from the fitted preprocessor in output order, align them with `model.coef_`, and filter for weights exceeding a tiny tolerance (e.g., `!= 0`).

```python
import pandas as pd

names = pipe.named_steps["scale"].get_feature_names_out()
coefs = pd.Series(pipe.named_steps["model"].coef_, index=names)
active = coefs[coefs != 0].sort_values(key=abs, ascending=False)
```

## 8. What happens when two predictors are almost identical?

**Answer**  
Because the L1 penalty treats `|β₁| + |β₂|` identically along the diagonal `β₁ + β₂ = c`, Lasso tends to pick one correlated predictor arbitrarily and shrink the other toward zero. Slight changes in the training sample can flip which column survives, making individual feature selection unstable without ElasticNet or grouping.

## 9. What might explain an all-zero coefficient vector?

**Answer**  
An all-zero vector most commonly happens when `α` exceeds `α_max` (over-regularizing the model down to the target mean). It can also signal genuinely uninformative predictors, severe target/feature scale mismatch (tiny `X` variances or huge `α` relative to target scale), or an unscaled feature matrix where coordinate descent stops early.

## 10. How would you investigate a convergence warning for Lasso?

**Answer**  
First inspect feature scaling, near-constant or collinear columns, and extreme outliers—poor conditioning is the main reason coordinate descent fails to converge. Check whether `α` is very close to `0` (where `Ridge` or `OLS` is better suited), try `LassoCV` over a reasonable log-grid, and only then raise `max_iter` or adjust `tol`.

## 11. How do you check whether selected features change across splits?

**Answer**  
Refit the full scaling-plus-Lasso pipeline inside each cross-validation fold (or bootstrap resample) and tally how often each feature stays nonzero. Features selected in 90%+ of splits represent stable signal; features appearing only occasionally are likely noise or interchangeable with a correlated neighbor.

```python
import numpy as np
from sklearn.model_selection import KFold

counts = np.zeros(X.shape[1], dtype=int)
for tr_idx, _ in KFold(n_splits=5, shuffle=True, random_state=42).split(X):
    pipe.fit(X.iloc[tr_idx], y.iloc[tr_idx])
    counts += (pipe.named_steps["model"].coef_ != 0).astype(int)
```

## 12. Why does a zero coefficient fail to establish that a raw variable is useless?

**Answer**  
A zero weight only means that variable did not improve the penalized linear objective beyond what other active features already explained. It may be strongly predictive yet shadowed by a collinear proxy, tied to the target through a nonlinear relationship or interaction, or simply too weak to overcome the chosen `α`.

## 13. How would you compare Lasso and ElasticNet for a group of related features?

**Answer**  
Evaluate both inside identical scaling pipelines across the same cross-validation folds, tuning `α` (and `l1_ratio` for ElasticNet) strictly inside training splits. Compare out-of-fold error (RMSE/MAE), active feature counts, and selection stability—ElasticNet adds an L2 component that typically retains correlated feature groups together instead of arbitrarily dropping members.

## 14. When would a smaller feature set justify a slight increase in validation error?

**Answer**  
A sparser model is preferable when the small, validated error loss is outweighed by real operational benefits—lower data-collection or API cost, faster inference latency, simpler compliance explanations, or fewer brittle upstream dependencies. Always confirm the error gap is genuinely minor relative to fold-to-fold variance and business cost.
