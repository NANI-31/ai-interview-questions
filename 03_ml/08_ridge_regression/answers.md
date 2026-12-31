# Ridge Regression — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does Ridge add to ordinary least squares?

**Answer**  
Ridge adds an L2 penalty proportional to the sum of squared slope coefficients to the least-squares objective: `J(β) = Σᵢ (yᵢ − ŷᵢ)² + α × Σⱼ βⱼ²` (where `α ≥ 0` and the intercept `β₀` is unpenalized). That penalty keeps weights well-behaved and guarantees a unique, invertible closed-form solution `β̂ = (XᵀX + αI)⁻¹Xᵀy` even under perfect collinearity.

## 2. How does the L2 penalty depend on coefficient size?

**Answer**  
The L2 penalty scales quadratically with coefficient magnitude: `α × ‖β‖₂² = α × Σⱼ βⱼ²`. Large coefficients pay a disproportionately steep cost while tiny coefficients near zero pay almost nothing, encouraging the model to distribute weight smoothly across informative predictors rather than concentrating heavily on one.

## 3. What happens to the penalty if a coefficient doubles?

**Answer**  
Because each weight is squared in `α × βⱼ²`, doubling `βⱼ` from `c` to `2c` multiplies its penalty contribution by `2² = 4` (it quadruples). For example, increasing a slope from `3` to `6` raises `βⱼ²` from `9` to `36`, strongly discouraging oversized weights.

## 4. What is the role of `alpha` in `Ridge`?

**Answer**  
`alpha` (`α ≥ 0`) controls the regularization tradeoff between fitting training residuals and keeping slope magnitudes small. Raising `alpha` applies stronger shrinkage (simpler model, higher bias, lower variance); lowering `alpha` moves toward unpenalized OLS. Note that sklearn's `Ridge` uses unnormalized SSE, so optimal `alpha` shifts when dataset size changes unless standardized carefully.

## 5. How does Ridge behave as alpha becomes very small?

**Answer**  
As `α → 0`, the `αI` diagonal term vanishes and Ridge converges to ordinary least squares (`(XᵀX)⁻¹Xᵀy`) whenever features have full column rank. With perfectly collinear features, even a tiny `α > 0` breaks singularity and picks the minimum-norm least-squares solution.

## 6. Why do coefficients generally shrink without becoming exactly zero?

**Answer**  
The derivative of `αβⱼ²` is `2αβⱼ`, which shrinks smoothly to zero as `βⱼ → 0`—unlike Lasso's constant `±α` pull. Geometrically, the circular/spherical L2 constraint boundary has no corners on the coordinate axes, so residual contours almost always meet it away from zero, leaving small nonzero weights.

## 7. How can Ridge help when two predictors carry similar information?

**Answer**  
Under multicollinearity, OLS can assign huge opposing weights (e.g., `+500` and `−498`) that cancel on training data but blow up on noisy test rows. Adding `αI` to `XᵀX` stabilizes its eigenvalues and pushes correlated predictors to share balanced, moderate weights, sharply reducing variance.

## 8. Why would a change of units affect an unscaled Ridge fit?

**Answer**  
Switching a feature from meters to millimeters shrinks its required slope by `1,000×`, slashing its squared penalty contribution by `1,000,000×` even though predictions should stay invariant. An unscaled Ridge model therefore penalizes features with smaller numeric scales unfairly; always fit `StandardScaler` inside a pipeline before Ridge.

## 9. How would you fit `StandardScaler` and `Ridge` in one pipeline?

**Answer**  
Chain `StandardScaler` and `Ridge` inside a `Pipeline` so training means and standard deviations fit strictly on `X_train` and apply identically during validation and inference.

```python
from sklearn.linear_model import Ridge
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

pipe = Pipeline([
    ("scale", StandardScaler()),
    ("ridge", Ridge(alpha=1.0)),
])
pipe.fit(X_train, y_train)
```

## 10. How would you compare alpha values 0.01, 1 and 100 using validation MAE?

**Answer**  
Fit each `alpha` inside an identical `StandardScaler + Ridge` pipeline on `X_train`/`y_train`, predict on the same validation set `X_val`, and pick the `alpha` achieving the lowest validation MAE (or better, use cross-validation across folds to reduce split noise).

```python
from sklearn.metrics import mean_absolute_error
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge

scores = {}
for a in [0.01, 1, 100]:
    m = make_pipeline(StandardScaler(), Ridge(alpha=a)).fit(X_train, y_train)
    scores[a] = mean_absolute_error(y_val, m.predict(X_val))
best_alpha = min(scores, key=scores.get)
```

## 11. How would you inspect coefficient changes across several penalty values?

**Answer**  
Refit the scaling-plus-Ridge pipeline over a log-spaced grid of `alpha` values, record `coef_` at each step, and plot a **ridge trace** (each named feature's coefficient vs. `log(alpha)`). This reveals which predictors shrink early, stay stable, or flip sign under collinearity.

```python
import matplotlib.pyplot as plt
import numpy as np
from sklearn.linear_model import Ridge
from sklearn.preprocessing import StandardScaler

X_tr_s = StandardScaler().fit_transform(X_train)
alphas = np.logspace(-2, 4, 30)
coefs = [Ridge(alpha=a).fit(X_tr_s, y_train).coef_ for a in alphas]

plt.plot(alphas, coefs)
plt.xscale("log")
plt.xlabel("alpha (log scale)")
plt.ylabel("Standardized coefficient")
plt.legend(X_train.columns, bbox_to_anchor=(1.02, 1))
plt.show()
```

## 12. How can a higher training error accompany a better test RMSE?

**Answer**  
Unregularized OLS fits both true signal and random sampling noise, driving training error artificially low while hurting generalization. Ridge deliberately introduces a small shrinkage bias (slightly higher training error) to lower estimator variance, preventing noisy fluctuations from corrupting predictions on unseen test data.

## 13. When would you prefer Ridge to Lasso for many weak predictors?

**Answer**  
When the target arises from many small, distributed effects across dense or correlated predictors—such as macroeconomic indices, pixel intensities, or broad survey scores—Lasso tends to arbitrarily zero out useful inputs and lose signal. Ridge retains every feature with proportional shrinkage, typically delivering lower prediction error and more stable weights.

## 14. What would make you choose plain linear regression over Ridge?

**Answer**  
Choose plain `LinearRegression` when `n ≫ p`, features are well-conditioned (low VIF), coefficients are already stable across folds, and tuning Ridge gives no meaningful validation improvement. Unpenalized OLS keeps estimates unbiased, simpler to explain, and avoids tuning an extra hyperparameter.
