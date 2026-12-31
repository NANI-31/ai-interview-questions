1. How do Series and DataFrames represent labeled data?
2. How would you create a DataFrame from a dictionary containing product names and prices?
3. What happens if the lists used to build a DataFrame have unequal lengths?
4. How would you load `sales.csv` with `pd.read_csv` and check whether the header loaded correctly?
5. What do `head()` and `tail()` help you inspect?
6. How would you obtain the row count, column count and column names?
7. How do `df.info()`, `df.dtypes` and `df.describe()` complement one another?
8. Why might an amount column appear as text after importing a CSV?
9. How do you preserve leading zeros in account IDs?
10. How do `df["city"]` and `df[["city"]]` differ?
11. What does `df.isnull().sum()` measure?
12. How do `unique()`, `nunique()` and `value_counts()` answer different questions?
13. Why might the total from `value_counts()` be lower than the number of rows?
14. How do `.loc` and `.iloc` interpret an integer when the row labels are [10, 20, 30]?
15. Which rows are selected by `df.loc[1:3]` and `df.iloc[1:3]` on a default integer index?
16. How would you select just name and amount for paid orders with amount above 500?
17. How do `&`, `|` and `~` combine or reverse boolean masks in Pandas?
18. Why do separate comparisons need parentheses when constructing a compound filter?
19. How would you use `.isin()` to exclude three cities from a sales report?
20. How would you use `sort_values` to sort by region ascending and revenue descending?
21. What does `isna()` identify that a comparison with zero does not?
22. How would you use `dropna` to remove only rows with a missing customer ID?
23. How would you fill missing amounts with the median of the available values using `fillna`?
24. When could filling missing values with zero misrepresent a dataset?
25. How do `duplicated()` and `drop_duplicates()` differ?
26. How could you keep the latest row per account using timestamp and event ID?
27. How would you calculate total revenue per region using `groupby`?
28. How would you use `groupby().agg()` to compute minimum, maximum, mean and total spend for each customer?
29. What is the difference between `size()` and `count()` on grouped data?
30. Why might you call `reset_index()` after aggregation?
31. What does `idxmax()` return if several rows share the highest score?
32. How would you use `idxmax()` and `.loc` to return the original highest-value order in each city?
33. How would you count distinct buyers in each product category?
34. How do merge and concat differ?
35. How does `pd.merge` handle unmatched keys in a left join?
36. How would you use `pd.merge` on two DataFrames whose customer ID columns have different names?
37. How does an index-based `.join()` differ from merging on a named column?
38. What would happen if a key appears twice in both tables of an inner merge?
39. How could you find customers present only in the first of two datasets?
40. How would you diagnose an unexpected row explosion after a merge?
41. How would you use `pd.concat` to combine January and February sales and assign a fresh row index?
42. How does concatenating columns align rows when the indices differ?
43. How would you check that a join preserved the expected total order value?
