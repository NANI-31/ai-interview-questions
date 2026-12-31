# Data Leakage — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes a feature a source of target leakage?

**Answer**  
A feature causes target leakage when it directly or indirectly encodes information about the outcome that would not exist or be available at prediction time in production. For example, including `charge_off_amount` or `late_fee_total` when scoring a loan application lets the model achieve near-perfect CV scores yet collapse completely on live applicants.

## 2. How does train-test contamination differ from label leakage?

**Answer**  
Train-test contamination breaks split independence by letting information from validation or test rows leak into training—via pre-split scaling, duplicate records, or ungrouped entities. Label leakage (target leakage) embeds the future outcome inside input features themselves, even on a perfectly split dataset. Both inflate offline metrics, but target leakage also breaks single-row production inference.

## 3. Why can a high validation score prompt a data audit?

**Answer**  
Suspiciously high scores—or a sudden unexplained jump after adding one column—are classic leakage red flags ("too good to be true"). Before celebrating, inspect top feature importances/correlations, check exact and near-duplicate rows across splits, verify every feature's timestamp against the prediction cutoff, and test on a strictly out-of-time sample.

## 4. Which timestamps determine whether a feature is available at scoring time?

**Answer**  
Compare both `event_time` (when the fact actually occurred) and `ingestion_time` / `available_time` (when the system recorded and could query it) against the prediction cutoff `t₀`. A valid feature requires `event_time ≤ available_time ≤ t₀`. Ignoring ingestion delay leaks backfilled values, such as a credit bureau dispute resolved days after the loan decision.

## 5. Why does fitting a scaler before splitting contaminate evaluation?

**Answer**  
Calling `scaler.fit_transform(X)` before splitting computes global means and standard deviations using validation and test rows, silently passing held-out distribution information into the training features. Even when the numeric bias looks small for a simple scaler, the same habit breaks catastrophically for imputers, target encoders, PCA, or feature selectors—always fit inside a `Pipeline` after splitting.

## 6. How can duplicate borrowers inflate validation performance?

**Answer**  
If the same borrower appears in both training and validation splits—via repeat applications, resampled records, or household links—the model memorizes borrower-specific history instead of learning patterns that generalize to new applicants. Use `GroupKFold` / `StratifiedGroupKFold` keyed by `borrower_id` (and deduplicate exact rows) so every entity stays strictly on one side of the split.

## 7. How might oversampling before cross-validation affect fold independence?

**Answer**  
Duplicating minority rows or generating SMOTE neighbors on the full dataset before splitting places exact copies or closely interpolated siblings into both training and validation folds. The model gets rewarded for recognizing near-identical training points, producing massively inflated recall and AUC. Always wrap samplers inside `imblearn.pipeline.Pipeline` so resampling executes only inside each training fold.

## 8. How can hyperparameter tuning leak information from a test set?

**Answer**  
Repeatedly tweaking hyperparameters, thresholds, or features while checking the test score effectively optimizes the model to that specific finite test sample—turning the test set into an unacknowledged validation set. Use nested CV or a dedicated validation split for tuning, and reserve the test set for a single final evaluation.

## 9. When might an ID encode a hidden outcome?

**Answer**  
Auto-incrementing, prefixed, or batch-generated IDs often encode creation time, source channel, processing queue, or outcome class—for instance, fraud referrals receiving sequential IDs from a special range, or migrated legacy records bearing a distinct prefix. Drop surrogate IDs from modeling features and use them strictly for joins, grouping, and auditing.

## 10. How would you detect a feature computed from future payments?

**Answer**  
Perform a point-in-time reconstruction audit: take a sample of historical applications, recompute the feature strictly from raw event logs filtered to `available_time ≤ application_time`, and compare against the training table. Any discrepancy signals a look-ahead join or slowly changing dimension overwrite. Also inspect correlations with future delinquency flags.

## 11. How would you test that preprocessing fits only on training folds?

**Answer**  
Manually compute the expected statistic (e.g., training-fold median, mean, or category set) on a known split and assert that the fitted step inside your pipeline matches it closely—and differs when you perturb validation-only values.

```python
import numpy as np
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipe = Pipeline([("scaler", StandardScaler()), ("clf", LogisticRegression())])
pipe.fit(X_train, y_train)
assert np.allclose(pipe.named_steps["scaler"].mean_, np.mean(X_train, axis=0))
```

## 12. What should you do if leakage is discovered after reporting results?

**Answer**  
Immediately flag the invalidated metric to stakeholders so no downstream decision relies on it, trace the root cause and timeline, fix the pipeline with automated regression checks (e.g., point-in-time tests), retrain and re-evaluate on a clean untouched split, and publish the corrected numbers alongside a brief post-mortem documenting what changed and why.

## 13. How would you distinguish leakage from a genuinely strong signal?

**Answer**  
Ask three questions: is the feature genuinely observable before `t₀` in live production? Does the business mechanism causally explain its predictive power? And does performance hold on a strictly out-of-time dataset or live shadow deployment? A leaked feature fails at least one—usually collapsing completely when recomputed point-in-time or deployed live.

## 14. Why would filling missing values with the full dataset median affect a validation score?

**Answer**  
A full-dataset median uses held-out validation rows to compute the fill value, leaking distribution information across the split—especially damaging when missingness varies over time or by class. Always fit `SimpleImputer(strategy="median")` strictly inside each training fold, and evaluate missingness indicators separately inside the same pipeline.

## 15. How would you spot a loan status field that reveals default?

**Answer**  
Inspect every unique value (`df["loan_status"].value_counts(dropna=False)`), its cross-tabulation with the target (`pd.crosstab`), and its update timestamp relative to origination. Fields holding terminal states like `"Charged Off"`, `"Recovered"`, `"Closed-Paid"`, or `"Collections"` are post-outcome snapshots that directly leak the label and must be excluded from scoring features.

## 16. Which data should determine the list of categories for one-hot encoding?

**Answer**  
Fit `OneHotEncoder(handle_unknown="ignore")` exclusively on the training rows of each fold—never on the full dataset or test set. Fitting globally leaks which rare categories appear only in validation/test and can break pipeline reproducibility; ignoring unseen categories at transform time safely maps novel production values to all-zero columns instead of crashing.
