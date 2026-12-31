1. What belongs in a preprocessing pipeline?
2. When would you choose mean imputation over median imputation?
3. How would you explain the difference between standardization and min-max scaling?
4. What distinguishes deletion from imputation?
5. When would you choose clipping over log transformation?
6. Which `SimpleImputer` strategy would you choose for a skewed salary column?
7. How would you fill missing city values with `most_frequent`?
8. If the training values are 10, 20, 90 and one missing entry, how do the mean and median imputations differ?
9. What does `StandardScaler` learn during fitting?
10. If the training minimum is 10 and maximum is 30, how would `MinMaxScaler` transform 40 with its default range?
11. How many columns does `OneHotEncoder(drop="if_binary")` produce for features with two and four distinct values respectively?
12. What would `SimpleImputer(strategy="most_frequent")` learn from ["A", "B", "A", missing] in a city column?
13. If training values are 2, 4 and 6, what mean does `StandardScaler` store and how would it transform 4?
14. How would you fit `OneHotEncoder(sparse_output=False)` on a DataFrame containing only the city column and inspect the resulting array?
15. How would you combine `SimpleImputer(strategy="median")` and `MinMaxScaler` so that missing ages are filled before scaling?
16. What changes with `sparse_output=False`?
17. Where would you use `LabelEncoder` in a classification dataset?
18. How would you map an encoded prediction back to the original target label?
19. Why should a label mapping stay consistent across training and testing?
20. How does a missingness indicator change what a model can learn?
21. What happens when a test category was absent during training?
22. Why can encoding nominal labels as integers create false structure?
23. How would you treat a feature that is entirely missing in one fold?
24. How would you write code to convert mixed currency strings to consistent numeric amounts?
25. How would you distinguish malformed timestamps from absent timestamps?
26. What approach would you take to apply different transformations to text and numbers?
27. How would you validate feature types before scoring a request?
28. How would you write code to preserve training column order in a deployed API?
29. How would you investigate a sudden rise in imputed inputs?
30. Why can converting a sparse matrix to dense cause deployment failures?
