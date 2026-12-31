1. Why save a fitted estimator after training?
2. What do `joblib.dump` and `joblib.load` do?
3. What would be lost if you saved only the final classifier of a fitted pipeline?
4. How would you save a fitted preprocessing and model pipeline to a file?
5. How would you load a saved model and score one new row?
6. How would you check predictions before and after a save and load cycle?
7. How would you preserve a custom decision threshold with the model?
8. Which feature and class information should accompany a saved model?
9. Why might a file load in training but fail in the API environment?
10. Why should a service load only trusted model files?
11. How would you prevent loading the model on every request?
12. How would you handle a missing model at application startup?
13. How would you detect a mismatch between a model file and its input schema?
14. How would you roll back a model update if a smoke test fails?
15. How would you save `search.best_estimator_` to `creditguard.joblib` with `joblib.dump` and restore it with `joblib.load` in a new Python process?
16. How would you use NumPy to verify that the original and loaded models give matching probabilities for several rows?
