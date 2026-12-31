1. What distinguishes an ndarray from a nested Python list?
2. How do shape, size, ndim and dtype describe an array?
3. Why can homogeneous arrays use less memory than lists?
4. What does `np.array([1, 2, 3]) * 2` produce compared with `[1, 2, 3] * 2`?
5. How does NumPy choose a common type for `np.array([1, 2.5, 3])`?
6. How would you create a two-row array from two lists of three numbers each?
7. What is the difference between shapes `(4,)`, `(1, 4)` and `(4, 1)`?
8. How would you initialize a three-by-four table of integer counts with `np.zeros`?
9. How do `np.arange` and `np.linspace` differ in their third argument?
10. What values does `np.arange(2, 11, 3)` produce?
11. How would you generate five evenly spaced values from 0 to 1 including both endpoints?
12. How would you extract the first column and last row of a two-dimensional array?
13. What does `np.arange(12).reshape(3, 4)[1, 2]` return?
14. Why does reshaping ten elements into three rows and four columns fail?
15. How does NumPy infer the missing dimension in `reshape(-1, 3)`?
16. How would you convert a two-dimensional table into a one-dimensional array with `flatten()`?
17. If you change a value in a flattened copy, what happens to the original table?
18. What does elementwise multiplication mean for two arrays of equal shape?
19. How would you convert an array of Celsius readings to Fahrenheit without a loop?
20. What does `np.sqrt` return for the array [0, 1, 4, 9]?
21. How do `max()` and `argmax()` differ when finding the hottest day?
22. For `a = np.array([[1,2,3],[4,5,6]])`, what do `a.sum()`, `a.sum(axis=0)` and `a.sum(axis=1)` return?
23. How would you calculate each student's mean score if rows represent students and columns represent subjects?
24. How do you count the values greater than 50 with a boolean mask?
25. How would you select entries between 10 and 20 inclusive using two conditions?
26. What does `np.where(a >= 40, "pass", "fail")` return for `a = np.array([39,40,41])`?
27. What changes if you replace np.where with boolean indexing?
28. How could you replace negative entries with zero without changing the input?
29. How does broadcasting compare dimensions?
30. What shape results from adding arrays of shapes (3,1) and (1,4)?
31. Why might adding shapes (4,3) and (4,) fail?
32. How would you add a different discount to each product column in a store-by-product matrix?
33. How would you reshape three row totals so that each row of a three-by-four table can be divided by its own total?
34. What happens to a percentage calculation when a row total is zero?
35. How would you use `np.random.randint` to generate simulated dice rolls from 1 through 6?
36. What does `np.random.seed(42)` change when you rerun an experiment?
37. How would you compare the total of a million numbers using a list and a NumPy array without timing data creation?
