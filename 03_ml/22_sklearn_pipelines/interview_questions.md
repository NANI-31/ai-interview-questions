1. What problem does `Pipeline(steps=[...])` solve?
2. How does a sequential pipeline differ from `ColumnTransformer`?
3. What must each intermediate step provide?
4. What determines which columns reach each transformer?
5. What happens to unlisted features under `remainder="passthrough"`?
6. When could passing through unused columns expose a target or identifier?
7. How would you combine median imputation and scaling for numeric inputs?
8. How would you combine most-frequent imputation and one-hot encoding for categorical inputs?
9. How would you route income and age to one branch and city to another?
10. How do you connect preprocessing to a logistic classifier?
11. How would you inspect an intermediate fitted step using `named_steps`?
12. How would you get the feature names from a fitted preprocessor with `get_feature_names_out()`?
13. How would you verify transformed column order against model coefficients?
14. What happens when you call `predict` on a fitted pipeline with raw input?
15. How would you reference a parameter of a nested step in a search grid?
16. Why does placing preprocessing inside the pipeline matter during validation?
17. Why is a sampling step in an imbalanced-learn pipeline treated differently during prediction?
18. How would you test a saved pipeline on a row with missing values and an unseen city?
19. How would you write `ColumnTransformer` for age and city while keeping a clean numeric balance field through `remainder="passthrough"`?
20. If the input has two scaled numeric columns, a three-city column and a binary column, how many outputs should you expect with `drop="if_binary"` and no other columns?
21. How would you extract the fitted numeric imputer from a nested pipeline to inspect the medians it learned?
