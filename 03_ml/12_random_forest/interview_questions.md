1. How does a random forest combine decision trees?
2. What is a bootstrap sample?
3. How does random feature selection encourage different trees?
4. Why does averaging reduce the effect of an unstable tree?
5. What does `n_estimators` control?
6. How do `max_features` and `max_depth` affect tree diversity?
7. What happens when `bootstrap=False`?
8. How would you train a reproducible `RandomForestClassifier`?
9. What is stored in `estimators_`?
10. How would you visualize the first tree in a fitted forest?
11. How does a forest combine tree probabilities into a prediction?
12. How could you inspect disagreement across trees for one borrower?
13. What does `feature_importances_` measure?
14. How would you connect feature importances to encoded column names?
15. Why can a feature with many distinct values receive a misleading importance?
16. What happens to importance when predictors are correlated?
17. Why could a forest have high accuracy but miss most defaults?
18. How would you tune tree count and depth without evaluating every choice on the test set?
19. What would you measure to decide whether 500 trees justify their cost over 100?
20. Why might repeat runs differ when no seed is set?
21. How would you build a sorted Pandas table from `feature_importances_` and `get_feature_names_out()` when the final estimator is a forest?
22. How would you compare the first two trees in `estimators_` on a single held-out row?
