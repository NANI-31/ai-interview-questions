1. What does a validation fold estimate?
2. How would you configure `KFold` for five shuffled folds with reproducible splits?
3. What changes when you replace `KFold` with `StratifiedKFold`?
4. What does `cross_val_score` return for five folds?
5. How do you request recall rather than the default score in `cross_val_score`?
6. How would you summarize five scores using NumPy?
7. How would you interpret fold scores of 0.91, 0.90, 0.52, 0.89 and 0.92?
8. What does a negative score mean when scoring with `neg_mean_absolute_error`?
9. How many training and validation rows does each fold contain for 1,000 samples and five equal folds?
10. Why keep the test data out of `cross_val_score`?
11. How many times is each observation validated in ordinary five-fold validation?
12. How does the choice of k affect computation and stability?
13. How do you fit a preprocessing step independently in each fold?
14. How should unequal fold sizes affect score aggregation?
15. How would you compare two classifiers using exactly the same validation folds?
16. How would you write `cross_val_score` for a `DecisionTreeClassifier` using recall and a five-fold shuffled `StratifiedKFold` with seed 42?
17. How would you print the train and validation class counts for every fold using `split(X, y)`?
18. How would you run `KFold` validation for `LinearRegression` and summarize the R-squared values?
