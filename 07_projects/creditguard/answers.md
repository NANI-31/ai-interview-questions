# CreditGuard — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What underwriting decision does CreditGuard support?

**Answer**  
In CreditGuard, I support the binary approve-versus-review/reject credit underwriting decision by predicting each applicant's probability of default and applying a cost-sensitive decision threshold. Instead of stopping at a raw risk score, the React dashboard pairs the calibrated decision with the estimated portfolio profit impact so underwriters can act on asymmetric lending risk.

## 2. What does one row in the 150,000-borrower dataset represent?

**Answer**  
Each row in the 150,000-borrower dataset represents a single borrower credit application or account snapshot, pairing historical financial attributes with a binary default outcome label. I treat rows as independent observations during splitting after checking for duplicates and identifier columns. [Personalize: name the exact dataset source and unit of observation — e.g., unique loan vs. borrower snapshot.]

## 3. How did you define a positive case and the time at which a prediction is made?

**Answer**  
I define the positive class (`1`) as a borrower who defaulted during the outcome window and `0` as a borrower who repaid without defaulting. Prediction time is anchored strictly at underwriting application time, so only information observable before approval is eligible as an input feature. [Personalize: state the exact delinquency/default horizon, e.g., 90+ days past due over 2 years.]

## 4. Which input fields would be available before a lending decision?

**Answer**  
Eligible pre-decision features are attributes captured on the application or credit bureau pull before disbursal—such as borrower income, debt-to-income ratio, credit utilization, loan amount, credit history length, and prior delinquency counts. Any post-origination repayment, recovery, or write-off field must be excluded to prevent target leakage. [Personalize: list your exact final feature columns.]

## 5. How did you check for repeated borrowers and information recorded after default?

**Answer**  
I checked for exact duplicate rows and repeated borrower IDs so the same applicant could not appear in both train and holdout splits, and I audited every column against underwriting time to drop post-default or status-derived fields. I also inspected unusually high single-feature validation scores as a leakage sanity check. [Personalize: cite the exact columns dropped, if any.]

## 6. What proportion of borrowers defaulted and how did that affect the evaluation?

**Answer**  
Credit default datasets are strongly imbalanced, with far fewer defaulters than non-defaulters, which makes raw accuracy misleading because predicting "approve everyone" looks high while missing defaults. That imbalance drove my decision to use stratified splitting, track recall alongside profit, and optimize the decision threshold using asymmetric underwriting costs rather than the default 0.50 cutoff. [Personalize: insert exact default rate %. ]

## 7. How did you create the train and holdout sets using `train_test_split`?

**Answer**  
I split the 150,000 rows once into a training set for cross-validated model selection and an untouched holdout set reserved strictly for final recall and profit evaluation, using `stratify=y` and a fixed `random_state`. [Personalize: insert exact `test_size` and `random_state` values.]

```python
X_train, X_holdout, y_train, y_holdout = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)
```

## 8. Why use stratification and a fixed random state for this experiment?

**Answer**  
Stratification preserves the exact default rate across both the training and holdout sets, which matters when the positive class is rare because random variance can skew recall and profit estimates. A fixed `random_state` guarantees reproducible splits so baseline comparisons, `GridSearchCV` tuning, and threshold sweeps run on identical rows.

## 9. How would you establish a baseline with `DummyClassifier`?

**Answer**  
I would fit a `DummyClassifier` inside the same evaluation split—using `strategy="most_frequent"` to expose the accuracy trap and `strategy="stratified"` to measure chance-level recall—before fitting any real model. That anchors how much predictive lift the `RandomForest` pipeline actually adds over naive approval rules.

```python
dummy = DummyClassifier(strategy="most_frequent").fit(X_train, y_train)
baseline_preds = dummy.predict(X_holdout)
```

## 10. Which preprocessing steps were needed before fitting the forest?

**Answer**  
Tree ensembles like `RandomForestClassifier` do not require feature scaling, so preprocessing focuses on imputing missing values, encoding any categorical attributes into numeric columns, and dropping non-predictive identifiers. I also kept clipping or derived ratios inside the pipeline so transformations stay identical between training and FastAPI serving. [Personalize: note any domain-specific engineered features.]

## 11. How would you reproduce the numeric and categorical branches with `ColumnTransformer`?

**Answer**  
I pair separate `Pipeline` branches inside a `ColumnTransformer` so numeric and categorical columns are processed deterministically in one Scikit-learn artifact, then chain that directly into `RandomForestClassifier`. Keeping everything in one `Pipeline` ensures FastAPI passes raw request DataFrames through the exact training transforms.

```python
preprocessor = ColumnTransformer([
    ("num", SimpleImputer(strategy="median"), num_cols),
    ("cat", Pipeline([
        ("imputer", SimpleImputer(strategy="most_frequent")),
        ("encoder", OneHotEncoder(handle_unknown="ignore")),
    ]), cat_cols),
])
pipe = Pipeline([("prep", preprocessor), ("clf", RandomForestClassifier(random_state=42))])
```

## 12. Which values were imputed and how did you choose the strategy?

**Answer**  
Missing numeric values in skewed credit data—such as income or monthly obligations—are safer to impute with the training median rather than the mean, because extreme high earners distort the mean. For categorical fields, most-frequent imputation or a dedicated `"missing"` label preserves records without dropping applicants. [Personalize: specify exact columns with missing values and chosen strategies.]

## 13. How did you prevent preprocessing statistics from crossing validation folds?

**Answer**  
I wrapped preprocessing and the `RandomForest` inside a single Scikit-learn `Pipeline` passed directly to `GridSearchCV`. During 5-fold CV, each fold fits imputers and encoders only on its 4 training folds before transforming the held-out fold, preventing any mean, median, or category leakage across folds.

## 14. How would you verify final feature names before interpreting model importance?

**Answer**  
After fitting the pipeline, I call `pipe.named_steps["prep"].get_feature_names_out()` and assert its length matches `len(clf.feature_importances_)`. Pairing those aligned arrays inside a sorted Pandas DataFrame prevents silent off-by-one mislabeling when one-hot encoding expands categorical columns.

## 15. Why did you select a random forest instead of logistic regression or a single tree?

**Answer**  
A single decision tree overfits noisy borrower data and has high variance, while logistic regression assumes linear log-odds unless you manually engineer interactions. `RandomForest` reduces variance through bagging and captures non-linear interactions—like high utilization combined with prior delinquencies—while remaining fast to serialize and serve via Joblib. [Personalize: cite whether you benchmarked logistic regression directly.]

## 16. Which forest parameters did you vary in `GridSearchCV` and why?

**Answer**  
I tuned forest complexity and class-balance controls—typically `n_estimators`, `max_depth`, `min_samples_leaf`, `max_features`, and `class_weight`—to curb overfitting on 150,000 rows while improving minority-class detection. Constraining depth and leaf size also keeps probability estimates smoother for downstream threshold optimization. [Personalize: insert your exact `param_grid` dictionary and winning values.]

## 17. How did you configure the five validation folds?

**Answer**  
I used 5-fold stratified cross-validation (`StratifiedKFold(n_splits=5, shuffle=True, random_state=...)`) inside `GridSearchCV` so every fold maintains the same default proportion and every training row is evaluated out-of-fold exactly once. [Personalize: confirm `shuffle` and `random_state` settings.]

## 18. Which metric determined the best configuration?

**Answer**  
Rather than optimizing raw accuracy on an imbalanced default dataset, `GridSearchCV` should select hyperparameters using a class-imbalance-aware or probability-ranking metric—such as PR-AUC (`average_precision`), ROC-AUC, F1, or recall—aligned with downstream threshold tuning. [Personalize: state the exact `scoring=` argument used in your `GridSearchCV` call.]

## 19. How would you explain `best_score_` and `best_estimator_` in this experiment?

**Answer**  
`best_score_` is the highest mean cross-validation score achieved across the 5 folds inside `X_train`, using whichever `scoring` metric we configured. `best_estimator_` is the winning `Pipeline` automatically refit (`refit=True`) on the entire training split with those optimal hyperparameters—never touched by the holdout set until final evaluation.

## 20. How did you account for the cost of fitting multiple forests on 150,000 rows?

**Answer**  
Each hyperparameter combination fits 5 separate forests, so grid size multiplies runtime quickly on 150,000 rows. I kept the grid focused on high-impact parameters, enabled parallel workers (`n_jobs=-1`), and controlled tree depth/`min_samples_leaf` to bound both training time and Joblib artifact size. [Personalize: note runtime or hardware specs if measured.]

## 21. What does the reported baseline recall of 16.56% correspond to?

**Answer**  
On the CreditGuard resume results, the baseline recall is **16.56%**, meaning the baseline configuration caught only about one in six actual defaulters while letting the vast majority slip through as false negatives. [Personalize: confirm whether 16.56% came from the untuned `RandomForest` at the default 0.50 threshold on the holdout set.]

## 22. How did you obtain the final recall of 50.87%?

**Answer**  
I reached **50.87%** recall by combining my leakage-safe, 5-fold `GridSearchCV`-tuned `RandomForest` pipeline with an asymmetric cost-sensitive decision threshold rather than relying on the default 0.50 cutoff. Lowering the alert cutoff flags more risky borrowers so the model captures over half of actual defaults. [Personalize: state the exact final threshold value.]

## 23. What is the improvement in recall in percentage points versus relative percentage terms?

**Answer**  
Moving from **16.56%** to **50.87%** is an absolute gain of **+34.31 percentage points** (`50.87 − 16.56`). In relative terms, that is roughly a **+207.2% increase** (`34.31 / 16.56`), or slightly more than **3.07×** the baseline recall. I always report both so stakeholders do not confuse percentage points with relative lift.

## 24. Were both recall figures measured on the same rows and with the same definition of default?

**Answer**  
Yes—for a valid apples-to-apples comparison, both the 16.56% baseline and the 50.87% final recall must be computed on the exact same held-out borrower rows using the identical default label definition. Comparing across different splits or outcome windows would confound real model gains with sampling differences. [Personalize: confirm exact holdout row count.]

## 25. How would you separate the effect of model tuning from the effect of moving the threshold?

**Answer**  
I run a 2×2 ablation on the same validation rows: untuned model at 0.50, untuned model at the optimal threshold, tuned model at 0.50, and tuned model at the optimal threshold. Comparing rank metrics like ROC-AUC/PR-AUC isolates tuning quality, while moving along a single model's curve isolates the pure threshold effect.

## 26. Which cells of the confusion matrix represent missed defaults and rejected reliable borrowers?

**Answer**  
With default as the positive class (`1`), **false negatives (FN)** are missed defaults—risky borrowers approved who then fail to repay, driving large credit losses. **False positives (FP)** are rejected reliable borrowers—good applicants turned away, representing lost interest revenue and customer opportunity cost.

## 27. What happened to precision and F1 when recall increased?

**Answer**  
Raising recall from 16.56% to 50.87% by lowering the decision threshold generally increases false positives, which pulls **precision down**—a deliberate tradeoff when missing a default costs far more than declining a good loan. F1 can either rise or fall depending on how strongly the recall gain offsets the precision drop. [Personalize: insert exact baseline vs. final precision and F1 values.]

## 28. How did you confirm which column of `predict_proba` represents default?

**Answer**  
I never hardcode column index `1` blindly—I inspect `pipe.named_steps["clf"].classes_` and look up the index of the positive default label (`1`), guaranteeing the threshold sweep and FastAPI response always score the true default probability.

```python
classes = list(pipe.named_steps["clf"].classes_)
default_idx = classes.index(1)
p_default = pipe.predict_proba(X_holdout)[:, default_idx]
```

## 29. How would you reproduce the threshold sweep from the positive-class probabilities?

**Answer**  
I evaluate a dense grid of candidate thresholds from 0.01 to 0.99 against the out-of-fold positive-class probabilities, computing TP, FP, TN, and FN at each step and scoring total profit under the underwriting payoff matrix. I pick the threshold maximizing expected profit rather than F1 or accuracy.

```python
thresholds = np.linspace(0.01, 0.99, 99)
best_t, best_profit = max(
    ((t, calc_profit(y_val, (p_val >= t).astype(int))) for t in thresholds),
    key=lambda x: x[1],
)
```

## 30. Which data did you use to choose the threshold before evaluating the holdout?

**Answer**  
The threshold should always be selected on training-side out-of-fold predictions or a dedicated validation split, then frozen and applied once to the untouched holdout set to report the final **₹26.75Cr** profit. Tuning the threshold directly on the holdout would optimistically bias the reported profit. [Personalize: confirm whether you used CV out-of-fold probabilities or a separate validation split.]

## 31. How did you assign a financial value to each possible prediction outcome?

**Answer**  
I modeled an asymmetric payoff matrix where each outcome maps to its lending economics: true negatives (approved good borrowers) earn net interest profit, false negatives (approved defaulters) incur principal loss net of recovery, and rejecting applicants (TP and FP) avoids default loss or forfeits margin/incurs review cost. [Personalize: insert your exact rupee profit/loss assumptions per cell.]

## 32. What assumptions went into the reported ₹26.75 crore holdout profit estimate?

**Answer**  
The **₹26.75Cr** figure is a deterministic expected-profit calculation combining holdout confusion-matrix counts with fixed average unit economics per approved good loan, missed default, and rejected application. It assumes stable portfolio default rates, uniform recovery/margin parameters, and no macroeconomic shifts or adverse selection from changing approval rules. [Personalize: specify exact loan size, interest margin, and loss-given-default assumptions.]

## 33. What baseline does the additional ₹1.78 crore refer to?

**Answer**  
A **₹26.75Cr** holdout profit with a **+₹1.78Cr** improvement implies a comparison baseline of **₹24.97Cr** on the same holdout evaluation. [Personalize: confirm explicitly whether that ₹24.97Cr baseline is the same tuned model at the default 0.50 cutoff or the untuned baseline model.]

## 34. How would you verify the profit calculation manually using a small set of borrowers?

**Answer**  
I construct a tiny synthetic fixture of 4 borrowers—one TP, one FP, one TN, and one FN—compute their payoff by hand using the exact rupee weights, and assert the function output matches `TP×V_TP + FP×V_FP + TN×V_TN + FN×V_FN`. I then check that the full holdout matrix counts sum exactly to the holdout row count.

## 35. How would higher losses on missed defaults affect your threshold choice?

**Answer**  
If loss-given-default rises, false negatives become much more expensive relative to false positives, pushing the profit-optimal threshold **lower**. That flags more marginal applicants to prevent costly defaults, raising recall while sacrificing some precision and approval volume—until the marginal cost of rejecting good borrowers balances the avoided losses.

## 36. Why could the best recall and the best estimated profit come from different thresholds?

**Answer**  
Recall alone reaches 100% at a threshold near `0.0` by rejecting every applicant, which yields zero lending revenue and terrible profit. Profit maximization balances avoided default losses against forfeited interest on rejected good borrowers, so its optimum almost always sits strictly between 0.0 and 0.50 rather than at maximum recall.

## 37. How would you explain the difference between estimated holdout profit and realized income?

**Answer**  
Estimated holdout profit is a **backtest** scored on historical outcomes using average payoff assumptions, whereas realized income reflects live future borrowers, macroeconomic shifts, fraud drift, actual loan sizes, partial recoveries, and servicing costs. I present ₹26.75Cr as an evidence-backed decision-policy simulation, not a guaranteed P&L forecast.

## 38. How would you inspect a single tree using the forest's `estimators_` attribute?

**Answer**  
Once fitted, the underlying `RandomForestClassifier` exposes every individual decision tree in `clf.estimators_`. I can pick one estimator—say `clf.estimators_[0]`—check its depth and leaf count, or export its split rules with `sklearn.tree.export_text` against the aligned feature names to trace a concrete prediction path.

```python
tree = pipe.named_steps["clf"].estimators_[0]
print(f"depth={tree.get_depth()}, leaves={tree.get_n_leaves()}")
print(export_text(tree, feature_names=list(feature_names), max_depth=3))
```

## 39. What limitations would you mention when presenting `feature_importances_` to an underwriter?

**Answer**  
Scikit-learn's default Gini/MDI `feature_importances_` is **global** (it does not explain an individual applicant's rejection), biased toward high-cardinality numeric features, and splits credit unpredictably across correlated variables like utilization and debt ratio. For underwriting explanations, I note those caveats and recommend permutation importance or local SHAP values.

## 40. What did you save using Joblib and how did you keep the threshold consistent with that artifact?

**Answer**  
I serialized the full preprocessing-plus-`RandomForest` pipeline via Joblib so the FastAPI service loads one exact artifact for inference. To keep the threshold synchronized, I store the selected cutoff alongside the model (inside a versioned metadata dictionary or config JSON loaded at startup) rather than duplicating a magic number in React. [Personalize: confirm whether you bundled `threshold` inside the Joblib dict or a separate JSON file.]

## 41. How did you check that local predictions and FastAPI predictions match?

**Answer**  
I run a parity check that passes the same fixture borrower records through the local notebook pipeline and through the FastAPI scoring endpoint, asserting `np.isclose` on returned default probabilities and identical binary decisions against the saved threshold. That catches payload parsing, column-ordering, or library-version mismatches immediately.

## 42. What happens when a request contains a missing income value or an unseen category?

**Answer**  
The API enforces strict Pydantic validation first—rejecting malformed types or out-of-range inputs with HTTP 422—while legitimately optional missing fields pass into the serialized `ColumnTransformer` imputers (`median`/`most_frequent`), and unseen categorical values are handled gracefully by `OneHotEncoder(handle_unknown="ignore")` instead of crashing inference. [Personalize: note which fields your Pydantic schema marks required vs. optional.]

## 43. What data does the MySQL-compatible TiDB Cloud database store in this workflow?

**Answer**  
CreditGuard persists application records, scoring outputs, and historical underwriting logs in MySQL-compatible TiDB Cloud so the dashboard can display saved assessments, audit past predictions, and track portfolio trends across reloads rather than treating every request as ephemeral. [Personalize: name your exact TiDB Cloud tables and key columns.]

## 44. How do the Vercel frontend and Render backend exchange a scoring request?

**Answer**  
The React + Tailwind dashboard hosted on Vercel sends a JSON `POST` request containing the applicant fields to the FastAPI endpoint on Render over HTTPS (with CORS configured for the Vercel origin). Render loads the Joblib pipeline, computes the default probability and threshold-based decision, logs the result to TiDB Cloud, and returns JSON for the UI to render. [Personalize: include your exact endpoint path and response fields.]

## 45. How would you investigate a dashboard decision that disagrees with the returned probability?

**Answer**  
First, compare the raw API JSON payload against the rendered UI state to rule out stale frontend caching or mismatched display rounding. Next, verify the backend threshold constant matches the version saved with the Joblib model, check whether the comparison operator uses `≥` vs. `>`, and confirm no duplicate client-side rule overrides the server decision.

## 46. What additional validation would you need before anyone used this demonstration to make lending decisions?

**Answer**  
Before real lending use, I would run **out-of-time** validation across later economic periods, verify probability calibration (reliability curves / Brier score), perform **fairness and disparate-impact audits** across protected groups, add adverse-action explainability (e.g., SHAP reason codes), run shadow-mode monitoring for drift, and obtain formal model-risk and regulatory sign-off.
