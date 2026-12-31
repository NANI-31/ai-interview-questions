# Machine Learning — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How would you decide whether a problem needs machine learning?

**Answer**  
Use ML when patterns in historical examples are too complex or shifting for maintainable hand-written rules, and a measured gain justifies data, monitoring, and retraining overhead. Start by checking if a simple heuristic or SQL threshold already clears the business target; for example, blocking orders over \$5,000 from flagged regions rarely needs a classifier, whereas subtle fraud rings do.

## 2. What distinguishes supervised learning from unsupervised learning?

**Answer**  
Supervised learning maps input features `X` to known target labels `y` to predict outcomes on unseen data, while unsupervised learning finds hidden structure in `X` alone without target labels. Classification and regression evaluate directly against ground truth, whereas clustering or dimensionality reduction must be judged by internal cohesion or downstream business utility. A pitfall is treating unsupervised clusters as truth before validating stability.

## 3. When would you choose classification over regression?

**Answer**  
Choose classification when the decision requires discrete categories or class probabilities, such as predicting loan default versus repayment. Choose regression when you need a continuous numerical quantity, such as expected loss given default or house price. Converting a continuous target into arbitrary bins early discards ordering information, so often predicting the number first and thresholding later is stronger.

## 4. What labels would you need to turn customer segmentation into a classification problem?

**Answer**  
You need a known, consistently defined segment label for every historical customer, created without using future information that would be unavailable at scoring time. Those labels usually come from business rules, domain experts, or frozen historical cluster assignments validated by product teams. If clusters are re-fit on the full dataset including test rows, the classifier simply memorizes leaky boundaries.

## 5. How can two models with the same accuracy have very different costs for a lender?

**Answer**  
Accuracy weights every error equally, so identical error counts can hide very different mixes of false negatives (missed defaults) and false positives (rejected good borrowers). With `Total Cost = C_FN × FN + C_FP × FP`, if missing a default costs \$10,000 and rejecting a good loan costs \$500 in lost interest, 10 false negatives cost 20× more than 10 false positives.

## 6. Which steps learn from historical examples and which run when scoring a new row?

**Answer**  
Training (`fit`) learns both preprocessing statistics—such as imputation medians, scaling means/standard deviations, and encoder vocabularies—and model parameters from historical training rows. Scoring (`transform` + `predict`) only applies those frozen artifacts to incoming rows without updating any statistic. Recomputing means or encoders on new or test batches causes train–serve skew and leakage.

## 7. How would you fit `DummyClassifier(strategy="most_frequent")` as a baseline?

**Answer**  
Fit `DummyClassifier` exclusively on the training split and evaluate it on the exact same validation or test rows as candidate models. This establishes a zero-intelligence accuracy floor and reveals whether high accuracy merely reflects class imbalance.

```python
from sklearn.dummy import DummyClassifier
from sklearn.metrics import accuracy_score, f1_score

baseline = DummyClassifier(strategy="most_frequent")
baseline.fit(X_train, y_train)
y_pred = baseline.predict(X_test)
print("Acc:", accuracy_score(y_test, y_pred), "F1:", f1_score(y_test, y_pred, zero_division=0))
```

## 8. What does `DummyClassifier(strategy="prior")` return from `predict_proba`?

**Answer**  
It returns an array of shape `(n_samples, n_classes)` where every row identically repeats the empirical class proportions observed in `y_train`, ordered by `classes_`. For example, if `y_train` has 95% class `0` and 5% class `1`, every row predicts `[0.95, 0.05]`. Unlike `most_frequent`, it produces calibrated baseline probabilities for log loss and Brier score comparisons.

## 9. What would a most-frequent classifier predict for 95 paid loans and five defaults?

**Answer**  
It predicts "paid" for all 100 loans because paid is the majority class (`95 > 5`). That yields `95 ÷ 100 = 95%` accuracy, `0` true positives, `5` false negatives, and `0%` recall (and undefined or `0` precision/F1) on defaults. This is the classic accuracy paradox on imbalanced credit data.

## 10. When would you use `DummyRegressor(strategy="median")` instead of a mean prediction?

**Answer**  
Use `median` when evaluating with MAE (L1 loss) or when targets are heavily skewed with extreme outliers, because the median minimizes `Σ |yᵢ − c|`. Use `mean` when optimizing MSE or RMSE (L2 loss), since the mean minimizes `Σ (yᵢ − c)²`. On skewed insurance claims or incomes, a mean baseline severely overestimates the typical observation.

## 11. What values would mean and median dummy regressors predict after fitting targets 1, 2 and 30?

**Answer**  
The mean dummy regressor predicts `(1 + 2 + 30) ÷ 3 = 11` for every input, pulled upward by the outlier `30`. The median dummy regressor predicts the middle sorted value `2` for every input. Comparing both immediately shows how sensitive squared-error baselines are to extreme targets.

## 12. Why should the dummy model and trained model use identical test rows?

**Answer**  
Evaluating both on the exact same held-out rows isolates model skill from sampling noise, class-prevalence differences, and easy-versus-hard splits. Even a small split mismatch can swing metrics more than a real modeling improvement, especially on rare classes. Paired comparisons also let you run proper difference checks or bootstrap confidence intervals on prediction errors.

## 13. How would you compare a linear model, a tree classifier and KMeans by the type of output needed?

**Answer**  
Choose by output contract: linear regression produces a continuous scalar (`ŷ ∈ ℝ`), a tree classifier produces discrete class labels (`predict`) or class probabilities (`predict_proba`), and KMeans produces integer cluster IDs (`0..k−1`) or distances to centroids. While linear models extrapolate smoothly and trees capture non-linear thresholds, KMeans has no ground-truth label and requires manual interpretation of clusters.

## 14. How would you explain the difference between model parameters and hyperparameters?

**Answer**  
Parameters are internal values learned automatically from training data during `fit()`—such as linear regression weights `w`, intercept `b`, or tree split thresholds. Hyperparameters are external configuration choices set before training—such as `max_depth`, regularization strength `C`, or learning rate—tuned via validation rather than loss minimization on the training set. Confusing the two leads to tuning on the test set.

## 15. How do you turn a business objective into a target variable?

**Answer**  
Specify three unambiguous items: the prediction unit (e.g., loan application), the prediction timestamp (`t₀`, so only features known at or before `t₀` are allowed), and the measurable future event window (e.g., `1` if `≥ 90` days past due within 12 months of origination, else `0`). Also define how to handle censored records whose outcome window has not closed yet.

## 16. What makes a baseline informative?

**Answer**  
An informative baseline is simple, fast, reproducible, and evaluated using the exact same train/validation/test split, preprocessing contract, and business metric as the candidate model. Beyond a dummy predictor, include a simple domain rule or regularized linear model. If a complex model cannot meaningfully beat that baseline on the target metric, its added maintenance cost is unjustified.

## 17. Why might a low training error coexist with poor deployment results?

**Answer**  
Common causes include overfitting (memorizing training noise), data leakage (future or target info present during training), distribution shift between training and production inputs, or train–serve preprocessing skew. Delayed label errors or silently changing upstream feature definitions can create the same gap. Diagnose systematically by comparing train, local validation, out-of-time, and shadow-production scores.

## 18. When would a simpler model be preferable despite lower validation performance?

**Answer**  
Prefer a simpler model when the validation gain is statistically noisy or operationally negligible compared to higher latency, debugging complexity, regulatory explainability requirements, or retraining cost. For instance, choosing logistic regression over a stacked ensemble that adds 0.002 AUC in credit underwriting reduces audit risk and failure modes while keeping decisions easy to explain and roll back.

## 19. How do you compare models under a latency constraint?

**Answer**  
Measure end-to-end p95/p99 latency—including feature fetching, preprocessing, serialization, and inference—under realistic production concurrency and batch sizes, not just `model.predict()` in a notebook. Filter out every candidate exceeding the SLA budget (e.g., 50 ms), then choose the best quality metric among compliant models. Also test memory footprint and cold-start behavior for serverless or containerized serving.

## 20. How would you evaluate a classifier when labels arrive after 90 days?

**Answer**  
Log every prediction with its score, probability, model version, feature snapshot, and timestamp, then evaluate each cohort only once its full 90-day observation window closes—excluding immature rows so pending defaults are not miscounted as paid. In the interim, monitor leading proxies such as input drift, score distribution shifts, and early-delinquency signals (e.g., 30-day missed payments).

## 21. How do you tell whether collecting more data is likely to help?

**Answer**  
Plot learning curves by training the model on increasing subsets of the training data and scoring on a fixed validation set. If validation performance is still trending upward while a meaningful gap remains between training and validation scores (high variance), more rows should help. If both curves plateau together at a poor score (high bias), improve features or model capacity instead.

## 22. What evidence would justify retraining a live model?

**Answer**  
Require two pieces of evidence: sustained, statistically meaningful degradation on mature labels (beyond normal seasonal variance), and a candidate retrained on recent data that beats the incumbent model on an out-of-time holdout set and passes safety checks. Retraining blindly on a schedule—or on drifted/corrupted upstream features—can replace a healthy model with a worse one.

## 23. How would you roll back a model after a feature definition changes?

**Answer**  
Version models as immutable bundles containing the fitted estimator, preprocessing pipeline, exact feature schema/SQL definitions, and library versions. To roll back, repoint traffic to the prior artifact paired with its matching feature definitions—not just the old model weights—and run smoke tests against golden input–output examples to verify scores match historical predictions before closing the incident.

## 24. How do you communicate uncertainty around a single prediction?

**Answer**  
Present the calibrated probability (not just a hard class label), a confidence or calibration range based on historical bins of similar predictions, and key caveats such as out-of-distribution inputs or sparse segment coverage. For stakeholders, translate numbers into concrete frequencies—for example, "historically, roughly 18 of 100 loans scored around 0.18 defaulted within 90 days."
