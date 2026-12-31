# Train-Validation-Test Split — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What decisions belong to training, validation and test data?

**Answer**  
**Training** data fits model parameters (weights, splits, scalers, imputers). **Validation** data guides model selection, hyperparameters, feature choices, and decision thresholds. **Test** data is locked away and touched *once* at the end to give an unbiased estimate of generalization—using it to tune choices contaminates that estimate.

## 2. How would you use `train_test_split` to reserve 20% of X and y for testing?

**Answer**  
Call `train_test_split` once with `test_size=0.2` and a fixed `random_state` so `X` and `y` stay aligned and reproducible; add `stratify=y` for classification tasks to preserve class balance.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)
```

## 3. What does `stratify=y` preserve?

**Answer**  
`stratify=y` partitions rows so every class's relative proportion in the training and test sets closely matches its proportion in the original dataset. It is critical for imbalanced classification (e.g., 2% fraud), where an unstratified split could accidentally starve the test set of positives.

## 4. What changes if you omit `random_state`?

**Answer**  
Because `train_test_split` shuffles rows using the global RNG by default, omitting `random_state` produces a different random partition every time the script runs. Metrics will jitter across runs, bugs become harder to reproduce, and comparisons between two model versions stop being apples-to-apples.

## 5. How would you create 60% training, 20% validation and 20% test sets using two splits?

**Answer**  
First hold out `20%` as the test set (`80%` remains). Then split `25%` of that remaining `80%` (`0.25 × 0.80 = 0.20`) as validation, leaving `60%` for training; stratify both calls for classification.

```python
from sklearn.model_selection import train_test_split

X_dev, X_test, y_dev, y_test = train_test_split(
    X, y, test_size=0.20, stratify=y, random_state=42
)
X_train, X_val, y_train, y_val = train_test_split(
    X_dev, y_dev, test_size=0.25, stratify=y_dev, random_state=42
)
```

## 6. With 1,000 rows and 100 positives, how many positives would you expect in a 20% stratified test set?

**Answer**  
Expect **20 positives** (and `180` negatives): the test set holds `0.20 × 1,000 = 200` rows, and stratification preserves the `100 ÷ 1,000 = 10%` positive rate (`0.10 × 200 = 20`). Rounding can occasionally shift the count by `±1` when totals do not divide evenly.

## 7. How would you compare class proportions before and after splitting?

**Answer**  
Compute normalized value counts (`value_counts(normalize=True)`) alongside raw counts for the full, train, and test targets in one summary table to confirm proportions match closely and rare classes have enough examples.

```python
import pandas as pd

summary = pd.DataFrame({
    "full": y.value_counts(normalize=True),
    "train": y_train.value_counts(normalize=True),
    "test": y_test.value_counts(normalize=True),
})
```

## 8. How do stratified splits and random splits differ?

**Answer**  
An ordinary random split samples uniformly across all rows, so sampling variance can distort class ratios—especially on small or imbalanced datasets. A stratified split samples *separately within each class stratum*, keeping class balance nearly identical across splits. (For regression, you can approximate stratification by binning `y` into quantiles.)

## 9. How should dataset size affect split proportions?

**Answer**  
On small datasets (hundreds to a few thousand rows), use larger validation/test shares (e.g., 20–30%) or k-fold cross-validation so evaluation counts have tolerable variance while keeping enough training signal. On massive datasets (millions of rows), even 1–5% yields tens of thousands of test rows, freeing 90–98% for training.

## 10. Why can a fixed random seed be insufficient for reproducibility?

**Answer**  
A fixed `random_state` only reproduces shuffling given identical input ordering. Upstream SQL queries without `ORDER BY`, evolving dataset snapshots, library version upgrades (NumPy/scikit-learn RNG changes), floating-point nondeterminism on parallel/GPU code, or unseeded downstream estimators can still shift partitions and metrics.

## 11. How do you split records when a customer appears multiple times?

**Answer**  
Use **group-based splitting** (`GroupShuffleSplit` or `GroupKFold` / `StratifiedGroupKFold`) keyed on `customer_id` so *all* transactions from a given customer land strictly in either train or test. Random row splitting leaks customer identity across splits and wildly overestimates performance on new customers.

## 12. How would you handle a class with fewer examples than planned folds?

**Answer**  
Either reduce `n_splits` down to the smallest class count (if still ≥ 2), collect more labeled examples for that class, merge ultra-rare labels into an `"other"` bucket if domain-valid, or apply stratified holdout where feasible. A singleton class (count = 1) cannot appear in both train and validation simultaneously.

## 13. How would you confirm two partitions contain no shared document versions?

**Answer**  
Check for zero overlap (`set(a).isdisjoint(b)`) on canonical `doc_id`s **and** content hashes/near-duplicate fingerprints (e.g., normalized text SHA-256 or MinHash/SimHash) across train and test. Checking only exact row IDs misses edited copies, re-uploads, or forked document versions leaking across splits.

## 14. When is refitting on training and validation data appropriate?

**Answer**  
Once all model choices—architecture, preprocessing, hyperparameters, and decision thresholds—are completely locked using validation/CV, refit the winning pipeline on the combined development set (`train + val`) to give it maximum data before scoring **once** on the untouched holdout test set (note: refitting threshold-sensitive models requires care if the threshold was tuned on `val`).

## 15. What should happen after the final holdout influences a design change?

**Answer**  
The moment you tweak features, models, or thresholds based on test errors, that test set stops being an independent estimate—it becomes part of development data (validation). Record that it is spent and collect a fresh, untouched holdout sample (or future time slice) to evaluate the updated model honestly.

## 16. How would you split a DataFrame named loans into X and y when the target is `defaulted` and `loan_id` must stay out of the model?

**Answer**  
Drop **both** the target (`defaulted`) and non-predictive identifier (`loan_id`) when constructing `X`, keeping `y` as the target Series. Never leave IDs inside `X` where tree models can memorize them or leak creation order.

```python
X = loans.drop(columns=["defaulted", "loan_id"])
y = loans["defaulted"]
```

## 17. How would you write one call to `train_test_split` that returns matching rows for features, labels and record IDs?

**Answer**  
`train_test_split` accepts arbitrarily many aligned arrays/Series in one call and shuffles them with the exact same permutation, returning `(train, test)` pairs in matching order.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test, id_train, id_test = train_test_split(
    X, y, ids, test_size=0.2, stratify=y, random_state=42
)
```

## 18. Why might `stratify=y` fail when a class occurs only once?

**Answer**  
Stratified splitting tries to allocate every class proportionally across *both* the training and test sets, which requires at least **2** observations per class. With only 1 row for a class, scikit-learn raises `ValueError: The least populated class in y has only 1 member, which is too few`.
