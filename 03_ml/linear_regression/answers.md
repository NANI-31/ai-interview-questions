# Linear Regression — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What type of target can linear regression predict?

**Answer**  
Linear regression predicts a continuous numerical target such as house price, monthly sales, temperature, or demand. It outputs unbounded real values, so it is poorly suited for binary labels or unordered categories where predicted probabilities outside `[0, 1]` are invalid—use logistic regression for classification instead.

## 2. How do simple and multiple linear regression differ?

**Answer**  
Simple linear regression models the target from a single predictor (`ŷ = β₀ + β₁x₁`), fitting a line in 2D space. Multiple linear regression combines two or more predictors (`ŷ = β₀ + β₁x₁ + … + βₚxₚ`), fitting a hyperplane where each slope reflects a partial effect holding all other features constant.

## 3. What do slope and intercept represent?

**Answer**  
Each slope `βⱼ` measures the expected change in `ŷ` for a one-unit increase in `xⱼ` while holding all other predictors fixed. The intercept `β₀` is the predicted value when every feature equals `0`. When zero lies outside realistic data (e.g., age = 0 for a mortgage), `β₀` acts purely as a vertical anchor rather than an interpretable baseline.

## 4. What quantity does ordinary least squares minimize?

**Answer**  
Ordinary least squares (OLS) minimizes the residual sum of squares (RSS): `RSS = Σᵢ₌₁ⁿ (yᵢ − ŷᵢ)² = Σᵢ₌₁ⁿ (yᵢ − β₀ − Σⱼ βⱼxᵢⱼ)²`. When features are linearly independent (full column rank), this convex quadratic has a unique closed-form solution `β̂ = (XᵀX)⁻¹Xᵀy` (computed numerically via SVD/QR in scikit-learn).

## 5. Given `y = 5 + 3x`, what prediction do you get for x equal to 4?

**Answer**  
Substitute `x = 4` directly into the linear equation: `ŷ = 5 + 3 × 4 = 5 + 12 = 17`. Here `5` is the intercept (prediction when `x = 0`) and `3` is the slope (each unit increase in `x` adds `3` to `ŷ`).

## 6. What is a residual and how do you calculate it?

**Answer**  
A residual is the signed difference between the observed target and the model's prediction: `eᵢ = yᵢ − ŷᵢ`. A positive residual means the model under-predicted the actual outcome; a negative residual means it over-predicted. With an intercept included, OLS training residuals always sum to zero (`Σ eᵢ = 0`).

## 7. Why do squared errors emphasize large misses?

**Answer**  
Squaring grows quadratically with error magnitude: doubling a residual from `2` to `4` quadruples its loss from `4` to `16`, and a miss of `10` counts as much as one hundred misses of `1`. This makes OLS smooth and differentiable, but also sensitive to extreme outliers compared with L1/MAE loss.

## 8. How would you fit `LinearRegression` to one feature stored as a Pandas Series?

**Answer**  
scikit-learn estimators require a 2D feature matrix of shape `(n_samples, n_features)`, so passing a 1D Series raises a `ValueError`. Convert the Series to a single-column DataFrame with `to_frame()` (or double brackets `df[["col"]]`) before calling `.fit()`.

```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(series.to_frame(), y)
```

## 9. What are the shapes of `coef_` and `intercept_` for one target and three columns?

**Answer**  
For a 1D target `y` of shape `(n,)` and feature matrix `X` of shape `(n, 3)`, `model.coef_` is a 1D array of shape `(3,)`—one slope per input column—and `model.intercept_` is a Python float scalar. (For multi-output `y` of shape `(n, 2)`, shapes become `(2, 3)` and `(2,)`.)

## 10. How would you write the fitted equation using feature names?

**Answer**  
Pair each column name in `X_train.columns` with its corresponding weight in `model.coef_` and prepend `model.intercept_` so the linear equation is readable and verifiable.

```python
terms = [f"({coef:.3f} * {col})" for col, coef in zip(X_train.columns, model.coef_)]
equation = f"y_hat = {model.intercept_:.3f} + " + " + ".join(terms)
print(equation)
```

## 11. What does a negative coefficient mean when other features stay fixed?

**Answer**  
A negative coefficient `βⱼ < 0` means that increasing feature `xⱼ` by one unit lowers the predicted target by `|βⱼ|` units, holding all other predictors constant (ceteris paribus). It describes a conditional *association*, not causation, and can flip sign if correlated features are added or removed.

## 12. How does changing a feature from rupees to thousands of rupees affect its coefficient?

**Answer**  
The coefficient becomes exactly `1,000` times larger because a one-unit step now represents `₹1,000` instead of `₹1`, leaving `βⱼ × xⱼ` and every prediction unchanged. For unregularized OLS, rescaling affects coefficients inversely but does not alter `R²`, residuals, or fitted values.

## 13. When would forcing a zero intercept make sense?

**Answer**  
Set `fit_intercept=False` only when theory guarantees `y = 0` whenever all inputs are zero (e.g., distance = speed × time from rest) *and* the observed data behaves linearly down to the origin. Otherwise, forcing the line through `(0, 0)` biases slopes and can produce misleading `R²` values.

## 14. What pattern in a residual plot suggests a missing nonlinear relationship?

**Answer**  
A systematic curve—such as a U-shape, arch, or wave—when plotting residuals against fitted values or a predictor indicates the linear model misses curvature. Well-specified linear models show residuals scattered randomly around zero with roughly constant spread; fan shapes signal heteroscedasticity instead of curvature.

## 15. How can correlated features make individual coefficients difficult to interpret?

**Answer**  
Under multicollinearity, two or more predictors carry overlapping information, so inflating one slope and shrinking another yields nearly identical predictions (`XᵀX` becomes ill-conditioned). Individual coefficients develop huge standard errors, erratic magnitudes, or counterintuitive signs even when overall prediction accuracy remains strong. Use Ridge regression, VIF checks, or drop redundant columns.

## 16. How would you compare a fitted model with a mean dummy baseline?

**Answer**  
Fit both `LinearRegression` and `DummyRegressor(strategy="mean")` on the exact same training split, then evaluate MAE, RMSE, and `R²` on the same held-out test rows. A useful model should meaningfully beat the baseline's error (whose expected `R²` is roughly `0` on held-out data).

```python
from sklearn.dummy import DummyRegressor
from sklearn.metrics import mean_absolute_error, root_mean_squared_error, r2_score

dummy = DummyRegressor(strategy="mean").fit(X_train, y_train)
for name, m in [("Baseline", dummy), ("OLS", model)]:
    pred = m.predict(X_test)
    print(name, mean_absolute_error(y_test, pred), root_mean_squared_error(y_test, pred), r2_score(y_test, pred))
```

## 17. What would you check if training R-squared is high but test R-squared is negative?

**Answer**  
A negative test `R²` means the model predicts worse than simply guessing the test set's mean. Check for severe overfitting (too many features or outliers), data leakage or preprocessing mismatches between splits, distribution shift across time or segments, wrong column order, or extreme test values causing wild extrapolation.

## 18. Why is extrapolation outside the observed range risky?

**Answer**  
Linear regression extends a flat hyperplane indefinitely even though real-world relationships often saturate, curve, or hit physical bounds outside the training domain. For instance, predicting price for a 10,000 sq ft mansion from 500–2,000 sq ft homes—or negative demand at high prices—can yield nonsensical errors.

## 19. How would you explain a prediction error of ₹2,000 to a stakeholder?

**Answer**  
State it in plain business terms: for that specific case, the predicted value missed the actual outcome by `₹2,000`, specifying whether it was an overestimate or underestimate. Anchor it with relative context—such as typical item price (e.g., `₹2,000` on a `₹50,000` order is `4%`) and how it compares to the model's average error (MAE).

## 20. How would you train `LinearRegression` on `X_train` and `y_train` and compare `model.score(X_test, y_test)` with `r2_score` on its predictions?

**Answer**  
Fit `LinearRegression` on training data and evaluate both `model.score()` and `r2_score()` on `X_test`/`y_test`; both compute `R²` so the two numbers must match up to floating-point precision.

```python
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score

model = LinearRegression().fit(X_train, y_train)
s1 = model.score(X_test, y_test)
s2 = r2_score(y_test, model.predict(X_test))
assert np.isclose(s1, s2)
```

## 21. If the fitted equation is `price = 10 + 2 * area - 3 * age`, what is the prediction for area 20 and age 5?

**Answer**  
Plug in `area = 20` and `age = 5`: `price = 10 + (2 × 20) − (3 × 5) = 10 + 40 − 15 = 35`. Notice the positive slope adds `40` for area while the negative depreciation slope subtracts `15` for age.

## 22. How would you plot predicted values against actual values and identify the rows with the largest errors?

**Answer**  
Plot `y_test` on the x-axis against predictions on the y-axis with a `y = x` reference line so vertical distance shows each error directly, then sort absolute residuals descending to audit the worst misses.

```python
import matplotlib.pyplot as plt
import pandas as pd

pred = model.predict(X_test)
plt.scatter(y_test, pred, alpha=0.6)
bounds = [min(y_test.min(), pred.min()), max(y_test.max(), pred.max())]
plt.plot(bounds, bounds, "r--", label="Perfect fit")
plt.xlabel("Actual")
plt.ylabel("Predicted")
plt.legend()
plt.show()

errors = pd.DataFrame({"actual": y_test, "pred": pred, "abs_err": (y_test - pred).abs()})
worst = errors.sort_values("abs_err", ascending=False).head(5)
```
