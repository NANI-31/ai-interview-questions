1. What problem does `GridSearchCV` automate?
2. How is a search parameter different from a model coefficient?
3. How do you specify a parameter grid for tree depth and leaf size?
4. How many validation fits are required for three depths, four leaf sizes and five folds?
5. How does refitting change the total fit count?
6. What does the `scoring` argument control?
7. How would you use `StratifiedKFold` with a search for a default classifier?
8. How would you tune the C of a logistic regression step named model?
9. How do `best_params_`, `best_estimator_` and `best_score_` differ?
10. Why can the best validation score differ from the final test score?
11. How would you inspect the mean and spread of scores using `cv_results_`?
12. What would you check if every candidate fit failed?
13. How would you compare two configurations with nearly identical scores?
14. Why can a very large grid waste time on unrelated settings?
15. How would you reduce search time while keeping the holdout untouched?
16. At a conceptual level, how does `RandomizedSearchCV` choose candidates differently from a grid?
17. How would you use the best fitted pipeline to produce final holdout probabilities?
18. How would you search over `n_estimators=[50,100]` and `max_depth=[3,6,None]` using five folds and recall as the scoring metric?
19. How would you print `best_score_` and evaluate `best_estimator_` with `classification_report` using the holdout set?
20. How would you name the `max_depth` parameter in a search grid if the final pipeline step is called `clf`?
