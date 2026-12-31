# Joblib — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Why save a fitted estimator after training?

**Answer**  
Serializing a fitted estimator persists learned weights, tree structures, and preprocessing statistics to disk so production services, batch jobs, and audits can run identical inference immediately without retraining. It also supports reproducibility, versioned rollbacks, and decoupled training versus low-latency serving infrastructure.

## 2. What do `joblib.dump` and `joblib.load` do?

**Answer**  
`joblib.dump(obj, path)` serializes a Python object to disk (built on pickle, with specialized fast handling and optional compression for large NumPy arrays inside scikit-learn estimators). `joblib.load(path)` deserializes and reconstructs that Python object in memory so it can be used immediately for prediction.

## 3. What would be lost if you saved only the final classifier of a fitted pipeline?

**Answer**  
Saving only the final estimator discards every upstream learned state: imputation medians/modes, scaler means/standard deviations, one-hot encoder category vocabularies, feature selector masks, dimensionality reducers, and exact column ordering. At serving time, raw inputs would fail shape/type checks or silently score on wrong scales and misaligned columns.

## 4. How would you save a fitted preprocessing and model pipeline to a file?

**Answer**  
Save the entire fitted `Pipeline` (ideally wrapped in a versioned bundle dictionary with metadata like feature names, class order, library versions, and threshold) using `joblib.dump`. Optional `compress=3` shrinks large tree ensembles substantially with modest read/write overhead.

```python
import joblib
import sklearn

bundle = {
    "pipeline": fitted_pipeline,
    "feature_columns": list(X_train.columns),
    "classes": fitted_pipeline.classes_.tolist(),
    "sklearn_version": sklearn.__version__,
}
joblib.dump(bundle, "pipeline.joblib", compress=3)
```

## 5. How would you load a saved model and score one new row?

**Answer**  
Wrap the incoming dictionary in a 1-row `pd.DataFrame` ordered to match the training feature schema, then pass it into the loaded pipeline so every preprocessing step runs identically to training.

```python
import joblib
import pandas as pd

bundle = joblib.load("pipeline.joblib")
X_one = pd.DataFrame([row]).loc[:, bundle["feature_columns"]]
prob = float(bundle["pipeline"].predict_proba(X_one)[0, 1])
```

## 6. How would you check predictions before and after a save and load cycle?

**Answer**  
Keep a fixed golden validation slice (covering normal, boundary, and missing-value rows), record both `predict()` labels and `predict_proba()` arrays before saving, reload the artifact (ideally in a fresh Python process), and assert exact label equality and floating-point probability equivalence with `np.allclose(..., rtol=1e-6, atol=1e-6)`.

## 7. How would you preserve a custom decision threshold with the model?

**Answer**  
Never hardcode a threshold separately in API source code where it can drift from the model artifact. Store `threshold`, `pos_label`, comparison rule (`">="`), and `pipeline` together inside one versioned dict saved via `joblib.dump`, and apply that bundled threshold directly after scoring probabilities.

```python
import joblib

artifact = {
    "pipeline": fitted_pipeline,
    "pos_label": 1,
    "threshold": 0.35,
    "operator": ">=",
}
joblib.dump(artifact, "model_bundle.joblib")

loaded = joblib.load("model_bundle.joblib")
pos_idx = list(loaded["pipeline"].classes_).index(loaded["pos_label"])
probs = loaded["pipeline"].predict_proba(X_new)[:, pos_idx]
preds = (probs >= loaded["threshold"]).astype(int)
```

## 8. Which feature and class information should accompany a saved model?

**Answer**  
Include exact input column names and order, expected dtypes and units, missing-value and unseen-category policies, `classes_` order and positive-class label, target definition/prediction horizon, training date range, evaluation metrics, decision threshold metadata, and pinned Python/scikit-learn/joblib/NumPy versions (plus a SHA-256 artifact checksum).

## 9. Why might a file load in training but fail in the API environment?

**Answer**  
Because `joblib` relies on pickle, deserialization breaks or silently misbehaves across mismatched Python, NumPy, or scikit-learn versions (renamed internal classes/attributes), missing custom transformer modules on `PYTHONPATH` (e.g., functions defined in `__main__` inside a notebook), OS/architecture changes, or truncated/corrupted artifact transfers.

## 10. Why should a service load only trusted model files?

**Answer**  
`joblib.load` executes pickle deserialization, which can run arbitrary Python code (`__reduce__`) immediately when loading a crafted or tampered file. Only load artifacts produced by your controlled CI/CD training pipeline, stored in access-restricted object storage, and verified against a cryptographic SHA-256 digest before calling `joblib.load`.

## 11. How would you prevent loading the model on every request?

**Answer**  
Load the artifact exactly once during application startup (e.g., module initialization or FastAPI `lifespan` handler), store it in read-only app state, and reuse that in-memory object across incoming requests. Check thread-safety/concurrency and memory per worker process (in multi-worker servers, consider `mmap_mode="r"` for large read-only NumPy arrays).

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
import joblib

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.bundle = joblib.load("model_bundle.joblib")
    yield

app = FastAPI(lifespan=lifespan)
```

## 12. How would you handle a missing model at application startup?

**Answer**  
Fail fast: log a structured critical error identifying the expected artifact path/version, refuse to mark the readiness health check green (so orchestrators never route live traffic to a broken container), and avoid serving dummy or fallback random predictions silently. Trigger automated alerting so operators restore the verified artifact or roll back the release.

## 13. How would you detect a mismatch between a model file and its input schema?

**Answer**  
At startup, compare the API's declared request schema (column names, order, dtypes, and enums) directly against the bundle's stored metadata (`feature_columns`, `dtypes`, `feature_names_in_`), and execute a smoke-test prediction on a bundled golden sample row—asserting both valid output shape and expected reference probability within tolerance before accepting traffic.

## 14. How would you roll back a model update if a smoke test fails?

**Answer**  
Keep immutable, versioned artifacts (`model_v1.joblib`, `model_v2.joblib`) alongside matching feature schemas and config manifests—never overwrite `latest.joblib` in place. On smoke-test failure, atomically repoint the deployment config to the previous validated version (`v1`), restart/reload workers, rerun golden smoke tests to confirm expected outputs, and quarantine `v2`.

## 15. How would you save `search.best_estimator_` to `creditguard.joblib` with `joblib.dump` and restore it with `joblib.load` in a new Python process?

**Answer**  
Dump `search.best_estimator_` (the refitted pipeline, not the entire CV object unless you need `cv_results_`) and load it in a fresh process running pinned matching library versions.

```python
# Training process
import joblib
joblib.dump(search.best_estimator_, "creditguard.joblib", compress=3)

# New serving process
import joblib
model = joblib.load("creditguard.joblib")
```

## 16. How would you use NumPy to verify that the original and loaded models give matching probabilities for several rows?

**Answer**  
Assert identical `classes_` order first so columns match, then compare full `predict_proba` arrays element-wise with `np.allclose` (and check discrete `predict` arrays for exact equality).

```python
import numpy as np

assert np.array_equal(original.classes_, loaded.classes_)
p_orig = original.predict_proba(X_sample)
p_load = loaded.predict_proba(X_sample)
assert np.allclose(p_orig, p_load, rtol=1e-6, atol=1e-6)
assert np.array_equal(original.predict(X_sample), loaded.predict(X_sample))
```
