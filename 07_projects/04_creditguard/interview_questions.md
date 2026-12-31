1. What underwriting decision does CreditGuard support?
2. What does one row in the 150,000-borrower dataset represent?
3. How did you define a positive case and the time at which a prediction is made?
4. Which input fields would be available before a lending decision?
5. How did you check for repeated borrowers and information recorded after default?
6. What proportion of borrowers defaulted and how did that affect the evaluation?
7. How did you create the train and holdout sets using `train_test_split`?
8. Why use stratification and a fixed random state for this experiment?
9. How would you establish a baseline with `DummyClassifier`?
10. Which preprocessing steps were needed before fitting the forest?
11. How would you reproduce the numeric and categorical branches with `ColumnTransformer`?
12. Which values were imputed and how did you choose the strategy?
13. How did you prevent preprocessing statistics from crossing validation folds?
14. How would you verify final feature names before interpreting model importance?
15. Why did you select a random forest instead of logistic regression or a single tree?
16. Which forest parameters did you vary in `GridSearchCV` and why?
17. How did you configure the five validation folds?
18. Which metric determined the best configuration?
19. How would you explain `best_score_` and `best_estimator_` in this experiment?
20. How did you account for the cost of fitting multiple forests on 150,000 rows?
21. What does the reported baseline recall of 16.56% correspond to?
22. How did you obtain the final recall of 50.87%?
23. What is the improvement in recall in percentage points versus relative percentage terms?
24. Were both recall figures measured on the same rows and with the same definition of default?
25. How would you separate the effect of model tuning from the effect of moving the threshold?
26. Which cells of the confusion matrix represent missed defaults and rejected reliable borrowers?
27. What happened to precision and F1 when recall increased?
28. How did you confirm which column of `predict_proba` represents default?
29. How would you reproduce the threshold sweep from the positive-class probabilities?
30. Which data did you use to choose the threshold before evaluating the holdout?
31. How did you assign a financial value to each possible prediction outcome?
32. What assumptions went into the reported ₹26.75 crore holdout profit estimate?
33. What baseline does the additional ₹1.78 crore refer to?
34. How would you verify the profit calculation manually using a small set of borrowers?
35. How would higher losses on missed defaults affect your threshold choice?
36. Why could the best recall and the best estimated profit come from different thresholds?
37. How would you explain the difference between estimated holdout profit and realized income?
38. How would you inspect a single tree using the forest's `estimators_` attribute?
39. What limitations would you mention when presenting `feature_importances_` to an underwriter?
40. What did you save using Joblib and how did you keep the threshold consistent with that artifact?
41. How did you check that local predictions and FastAPI predictions match?
42. What happens when a request contains a missing income value or an unseen category?
43. What data does the MySQL-compatible TiDB Cloud database store in this workflow?
44. How do the Vercel frontend and Render backend exchange a scoring request?
45. How would you investigate a dashboard decision that disagrees with the returned probability?
46. What additional validation would you need before anyone used this demonstration to make lending decisions?
