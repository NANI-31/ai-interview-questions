# Gradient Boosting and XGBoost — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How do bagging (Random Forest) and boosting (GBDT) differ in their bias-variance tradeoff?

**Answer**  
Bagging trains deep, independent trees in **parallel** on bootstrap samples and averages them, keeping low bias while aggressively cutting **variance**. Boosting trains shallow trees **sequentially**, where each new tree corrects the previous ensemble's errors. Boosting primarily slashes **bias**, though running too many trees or overly deep splits can gradually increase variance and overfit.

## 2. How does gradient boosting fit residuals or negative gradients sequentially?

**Answer**  
Gradient boosting starts with a constant baseline prediction `F₀(x)` (such as the mean or log-odds). At step `m`, it computes pseudo-residuals—the negative gradient of the loss with respect to current predictions, `rᵢₘ = −∂L(yᵢ, F(xᵢ)) ÷ ∂F(xᵢ)`—fits a shallow tree `hₘ(x)` to `rᵢₘ`, and updates `Fₘ(x) = Fₘ₋₁(x) + η · hₘ(x)`.

## 3. What makes XGBoost faster and stronger than vanilla GBDT?

**Answer**  
XGBoost uses a **second-order Taylor expansion** (gradient `gᵢ` and Hessian `hᵢ`) for more accurate split gains and leaf weights, plus explicit `L₁` (`α`) and `L₂` (`λ`) leaf penalties in the objective to curb overfitting. Systems optimizations—compressed sorted column blocks for parallel split finding, cache-aware access, and sparsity-aware defaults—deliver major speedups.

## 4. What do the key XGBoost hyperparameters control?

**Answer**  
`n_estimators` sets boosting rounds, while `learning_rate` (`η`) shrinks each tree's contribution. `max_depth` caps tree complexity and `min_child_weight` enforces minimum leaf Hessian sum (regularizing splits). `subsample` and `colsample_bytree` randomize rows and features per tree to decorrelate rounds. `reg_alpha` (`L₁`) promotes sparse leaf weights, and `reg_lambda` (`L₂`) smoothly shrinks leaf outputs.

## 5. How does early stopping work with a validation set in XGBoost?

**Answer**  
Early stopping evaluates a chosen metric (such as `logloss` or `auc`) on a held-out `eval_set` after every boosting round. If the validation score fails to improve for `early_stopping_rounds` consecutive trees, training halts and the model reverts to the best iteration (`best_iteration`). This automatically selects optimal tree count without running wasteful extra rounds.

## 6. How should you handle severe class imbalance in XGBoost?

**Answer**  
First evaluate with imbalance-aware metrics like PR-AUC, F₁, or recall at fixed precision rather than raw accuracy. Set `scale_pos_weight = count(negatives) ÷ count(positives)` to upweight minority-class gradients during training. Because reweighting shifts predicted probabilities away from true calibration, tune the final decision threshold on a validation fold—or calibrate probabilities—to match business error costs.

## 7. How does XGBoost handle missing values natively?

**Answer**  
XGBoost skips imputation by treating missing entries as a learned **sparsity-aware default direction** at every split. During training, for each candidate split it tests routing all `NaN` rows left versus right and picks whichever branch maximizes split gain. At inference, unseen missing values simply follow that stored default path—handling informative missingness seamlessly.

## 8. How do XGBoost, LightGBM, and CatBoost differ in tree growth and categorical handling?

**Answer**  
XGBoost grows trees **depth-wise** (level by level), offering balanced trees and strong regularization. LightGBM grows **leaf-wise** (splitting the highest-gain leaf) using histogram binning, GOSS, and EFB for faster training on huge datasets, though it needs `num_leaves` tuning to avoid overfitting. CatBoost builds symmetric **oblivious trees** and excels on raw categoricals via ordered target encoding, reducing prediction shift.

## 9. How do XGBoost feature importances (gain, weight, cover) differ from SHAP values?

**Answer**  
`weight` counts how often a feature splits across trees, favoring high-cardinality columns. `cover` sums the Hessian (weighted samples) affected by those splits. `gain` measures average loss reduction per split—usually the most meaningful built-in score. **SHAP** values use game-theoretic Shapley attributions to provide consistent, direction-aware (`+`/`−`), per-instance explanations summing directly to each prediction's deviation from baseline.

## 10. What strategies best prevent overfitting in gradient-boosted trees?

**Answer**  
Start with shallow trees (`max_depth` `3–6`) and a conservative `min_child_weight`. Lower `learning_rate` (`0.01–0.05`) paired with early stopping on a clean validation split. Inject randomness via `subsample` and `colsample_bytree` (`0.6–0.8`). Increase `reg_lambda`, `reg_alpha`, and minimum split gain (`gamma`), and remove noisy or leaky features discovered through cross-validation.

## 11. Why is feature scaling generally unnecessary for gradient-boosted trees?

**Answer**  
Decision trees partition data using axis-aligned threshold inequalities (`xⱼ ≤ t`) based purely on feature **rank ordering**, not Euclidean distances or dot-product magnitudes. Any strictly monotonic transformation (standardization, min-max scaling, or `log`) preserves row order and yields identical splits. Scaling only matters if you feed features to distance-based or linear models alongside trees.

## 12. How should you encode high-cardinality categorical features for boosted trees?

**Answer**  
One-hot encoding explodes column count and fragments trees into sparse, low-support splits. Prefer **regularized target encoding** (with smoothing and out-of-fold computation to prevent leakage), **frequency encoding**, or native categorical support (`enable_categorical=True` in XGBoost with `hist`, or LightGBM/CatBoost built-ins). Grouping ultra-rare categories into an `"other"` bucket further stabilizes splits and lowers variance.

## 13. How do you combine cross-validation and early stopping without causing data leakage?

**Answer**  
Never pass the **test set**—or the same validation fold used to report final generalization error—as `eval_set` for early stopping, because stopping on it optimistically biases the score. Instead, run K-fold CV where each fold fits preprocessing strictly inside training data, uses a held-out inner split (or nested CV) for stopping, and evaluates predictions on untouched outer folds.

## 14. What does a minimal Python XGBClassifier training example with early stopping look like?

**Answer**  
Instantiate `XGBClassifier` with a small `learning_rate`, bounded `max_depth`, row and column subsampling, `eval_metric="logloss"`, and `early_stopping_rounds`, then pass `(X_val, y_val)` in `eval_set` during `.fit()`. Use `predict_proba()` to obtain positive-class scores or tune a threshold on validation predictions; evaluate strictly once on an untouched test split.

```python
from xgboost import XGBClassifier

model = XGBClassifier(
    n_estimators=1000,
    learning_rate=0.05,
    max_depth=4,
    subsample=0.8,
    colsample_bytree=0.8,
    eval_metric="logloss",
    early_stopping_rounds=50,
    random_state=42,
)
model.fit(X_train, y_train, eval_set=[(X_val, y_val)], verbose=False)
y_proba = model.predict_proba(X_test)[:, 1]
```

## 15. What is the practical rule of thumb for choosing GBDT versus neural networks on tabular data?

**Answer**  
Default to GBDTs (XGBoost, LightGBM, or CatBoost) first on structured tabular problems with heterogeneous features, missingness, and roughly under `1M` rows—they typically match or beat neural nets with far less tuning, compute, and latency. Consider deep tabular architectures or embeddings when combining raw text/images, doing multi-task learning, or streaming online updates.

## 16. How do you debug a gradient-boosted model whose train AUC is 0.99 but validation AUC is 0.72?

**Answer**  
A `0.27` AUC gap signals severe **overfitting** or a **train-validation shift**. First verify your split matches deployment (no leaked IDs, duplicates, or temporal leakage reversed). Then inspect distribution drift and label noise. Next tighten regularization: reduce `max_depth` (`3–4`), raise `min_child_weight`, `reg_lambda`, and `gamma`, lower `subsample`/`colsample_bytree`, drop suspicious high-importance features, and enable early stopping with lower `learning_rate`.
