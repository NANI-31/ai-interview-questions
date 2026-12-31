# Regularization — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is a penalty term in a learning objective?

**Answer**  
A penalty term adds a complexity cost to the empirical loss: `J(β) = Loss(y, ŷ) + α × Ω(β)`, where `Ω(β)` grows with coefficient magnitudes (e.g., `‖β‖₁` or `‖β‖₂²`) and `α ≥ 0` controls strength. It discourages extreme weights that memorize training noise, trading a small increase in bias for lower variance and better generalization.

## 2. When would you choose L1 penalties over L2 penalties?

**Answer**  
Choose **L1 (Lasso)** when you expect only a sparse subset of features to matter and want automatic feature selection (exact zeros) for interpretability or lower feature-collection cost. Choose **L2 (Ridge)** when many predictors contribute small effects or are strongly correlated, since L2 stabilizes weights without arbitrarily dropping useful variables.

## 3. How do elastic net and ridge regression differ?

**Answer**  
Ridge uses a pure L2 penalty (`α × ‖β‖₂²`), shrinking coefficients smoothly toward zero without eliminating them. ElasticNet combines both L1 and L2 penalties: `α × ρ × ‖β‖₁ + (1/2) × α × (1 − ρ) × ‖β‖₂²` (where `ρ = l1_ratio`), enabling sparse zeros *while* grouping correlated predictors together.

## 4. Why does feature scale matter when coefficients are penalized?

**Answer**  
A predictor measured in millimeters requires a coefficient `1,000×` larger than the same predictor in meters to produce identical predictions. Because regularization penalizes raw coefficient magnitudes uniformly, unscaled features pay wildly unequal penalties—shrinking small-scale features aggressively while barely constraining huge-scale ones. Always standardize inside a pipeline before penalizing.

## 5. Why is the intercept often left unpenalized?

**Answer**  
The intercept `β₀` represents the baseline target offset (e.g., average house price of ₹50 lakh), not model complexity. Penalizing `β₀` would arbitrarily pull every prediction toward zero regardless of actual target level—and break shift invariance so adding a constant to `y` changes slopes. Only feature slopes `β₁…βₚ` are penalized.

## 6. What happens as the penalty approaches zero?

**Answer**  
As penalty strength `α → 0` (or `C → ∞` in `LogisticRegression`), the penalty term vanishes and the objective converges to unpenalized empirical risk minimization (OLS or MLE). With plenty of rows and uncorrelated features, that removes shrinkage bias; with noisy, wide, or collinear data, weights explode and the model overfits.

## 7. How can a penalty improve validation error while worsening training loss?

**Answer**  
Unpenalized models chase random training quirks, minimizing training error at the cost of wild coefficients that generalize poorly. Adding a penalty increases training error slightly (higher bias) by curbing extreme weights, which dramatically reduces variance on unseen validation rows—a direct win in the bias-variance tradeoff.

## 8. What does C control in a regularized logistic model?

**Answer**  
In scikit-learn's `LogisticRegression`, `C = 1 / λ` is the **inverse** regularization strength—the opposite direction of `alpha` in Ridge/Lasso. Decreasing `C` (e.g., `10 → 0.01`) applies *stronger* shrinkage and simplifies the boundary; increasing `C` weakens the penalty toward unregularized log-loss.

## 9. How would you choose a regularization strength without using test labels?

**Answer**  
Keep the final test set completely untouched. Search a log-spaced grid (e.g., `10⁻⁴` to `10³`) using k-fold cross-validation strictly inside training data—or built-in `RidgeCV` / `LassoCV` / `ElasticNetCV` / `LogisticRegressionCV`—wrapping `StandardScaler` inside each fold so scaling never leaks validation statistics.

## 10. When might strong shrinkage erase a rare but useful signal?

**Answer**  
If an informative indicator fires on only a small fraction of rows (e.g., a rare medical symptom or fraud flag), its total contribution to the aggregate training loss is modest. A heavy global penalty can outweigh that local loss reduction, forcing the coefficient to zero (L1) or near zero (L2) and harming minority-subgroup recall.

## 11. How would you use the same train-test split to compare the coefficients of Ridge and Lasso?

**Answer**  
Fit both models inside identical `StandardScaler` pipelines on the exact same `X_train`/`y_train`, then align their learned `coef_` arrays against `X_train.columns` in a single comparison DataFrame.

```python
import pandas as pd
from sklearn.linear_model import Lasso, Ridge
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

ridge = make_pipeline(StandardScaler(), Ridge(alpha=1.0)).fit(X_train, y_train)
lasso = make_pipeline(StandardScaler(), Lasso(alpha=0.1, max_iter=5000)).fit(X_train, y_train)

coef_df = pd.DataFrame({
    "ridge": ridge.named_steps["ridge"].coef_,
    "lasso": lasso.named_steps["lasso"].coef_,
}, index=X_train.columns)
```

## 12. What does `l1_ratio` change in `ElasticNet`?

**Answer**  
`l1_ratio` (`ρ ∈ [0, 1]`) sets the mixing proportion between L1 and L2 penalties at a fixed overall `alpha`. At `l1_ratio=1`, ElasticNet reduces to pure Lasso; as `l1_ratio → 0`, it behaves like Ridge (pure L2, though sklearn recommends calling `Ridge` directly for `l1_ratio=0` for numerical stability).

## 13. Which penalties are active at `l1_ratio=0.5`?

**Answer**  
At `l1_ratio=0.5`, **both** the L1 (`0.5 × α × ‖β‖₁`) and L2 (`0.25 × α × ‖β‖₂²`) penalties are active in scikit-learn's formulation. Equal `l1_ratio` does not mean equal numerical penalty contribution on a given fit, because actual size depends on whether coefficients are small (`|β| > β²`) or large (`β² > |β|`).

## 14. How would you compare Ridge, Lasso and ElasticNet using the same scaled features?

**Answer**  
Wrap each estimator with `StandardScaler` inside its own `Pipeline`, tune each model's hyperparameters via the exact same `KFold` cross-validation splitter inside training data, and compare their held-out validation RMSE/MAE alongside nonzero feature counts and fold-to-fold stability.

## 15. Which coefficient pattern would suggest excessive shrinkage?

**Answer**  
Almost all slopes collapse near zero (or hit exact zero under L1), predictions bunch tightly around the constant training mean, and **both** training and validation errors are high (underfitting). Plotting a validation curve over log-spaced `alpha` will confirm that weaker regularization reduces error substantially.

## 16. How would you fit `ElasticNet(alpha=0.1, l1_ratio=0.7)` on scaled training features and compute test MAE?

**Answer**  
Use a `Pipeline` so `StandardScaler` fits strictly on `X_train` and only calls `.transform()` on `X_test`, then score test predictions with `mean_absolute_error`.

```python
from sklearn.linear_model import ElasticNet
from sklearn.metrics import mean_absolute_error
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

pipe = make_pipeline(
    StandardScaler(),
    ElasticNet(alpha=0.1, l1_ratio=0.7, max_iter=5000, random_state=42),
)
pipe.fit(X_train, y_train)
test_mae = mean_absolute_error(y_test, pipe.predict(X_test))
```

## 17. How would you build a grid over `alpha` and `l1_ratio` for an ElasticNet pipeline?

**Answer**  
Use the pipeline step name followed by a double underscore (`model__alpha`, `model__l1_ratio`) inside `GridSearchCV` so scaling refits cleanly inside every CV fold without leakage.

```python
from sklearn.linear_model import ElasticNet
from sklearn.model_selection import GridSearchCV
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

pipe = Pipeline([("scale", StandardScaler()), ("model", ElasticNet(max_iter=5000, random_state=42))])
param_grid = {
    "model__alpha": [0.001, 0.01, 0.1, 1.0, 10.0],
    "model__l1_ratio": [0.2, 0.5, 0.8, 0.95],
}
search = GridSearchCV(pipe, param_grid, cv=5, scoring="neg_root_mean_squared_error")
search.fit(X_train, y_train)
```

## 18. If `l1_ratio` stays fixed, how does changing alpha affect both parts of the penalty?

**Answer**  
Because `alpha` multiplies the entire combined penalty `α × [ρ‖β‖₁ + 0.5(1 − ρ)‖β‖₂²]`, scaling `alpha` up or down strengthens or weakens **both** the L1 and L2 terms by the exact same factor while preserving their fixed ratio `l1_ratio`.

## 19. Which model would you choose if ElasticNet and Lasso have similar RMSE but different numbers of nonzero coefficients?

**Answer**  
If validation RMSE is statistically tied, prefer the sparser Lasso model when lower feature cost, latency, or simplicity matters—*provided* its selected feature set stays stable across CV folds. If correlated predictors cause Lasso to randomly flip columns between splits, favor ElasticNet for its more reliable grouped selection.
