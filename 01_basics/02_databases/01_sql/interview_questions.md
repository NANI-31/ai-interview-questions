1. What is the difference between a relation and a row?
2. What is the logical processing order of a SELECT statement?
3. How would you select only the name and city columns from `customers(id,name,city)`?
4. How would you list distinct cities from `customers(id,city)` in alphabetical order?
5. How would you return the five largest paid orders from `orders(id,status,amount)` with ties broken by ID?
6. Why does `amount = NULL` fail to find missing values?
7. Why can LIMIT return different records without a deterministic ordering?
8. When would you choose COUNT(*) over COUNT(column)?
9. How do `SUM`, `AVG` and `COUNT` treat NULL amounts?
10. What distinguishes DISTINCT from GROUP BY?
11. How do WHERE and HAVING differ?
12. How would you calculate sales by store using `sales(store,amount)` and keep stores whose totals exceed 50,000?
13. How would you count unique customers per city using `COUNT(DISTINCT ...)` on `orders(city,customer_id)`?
14. How would you explain the difference between INNER JOIN and LEFT JOIN?
15. What happens to a left join when a right-side condition moves from ON to WHERE?
16. How would you list users from `users(id)` with no records in `orders(id,user_id)`?
17. How would you count paid orders for every customer using `customers(id)` and `orders(id,customer_id,status)` including customers with zero paid orders?
18. How can joining two one-to-many tables inflate totals?
19. What would an inner join and a left join return for left keys [1,2,3] and right keys [1,1,3]?
20. How would you use a subquery to find orders above the average amount in `orders(id,amount)`?
21. How would you return the second highest distinct salary from `employees(id,salary)`?
22. How would you find employees earning more than their department average in `employees(id,department,salary)`?
23. How would you explain the role of `WITH ... AS` in a common table expression?
24. How would you write a CTE to find customers whose total spend exceeds the average customer total in `orders(customer_id,amount)`?
25. How would you explain the difference between window functions and grouped aggregates?
26. How do ROW_NUMBER and RANK differ?
27. What distinguishes RANK from DENSE_RANK?
28. For scores 95, 90, 90 and 70, what values do `RANK()` and `DENSE_RANK()` assign in descending order?
29. How does `PARTITION BY` change the result of `ROW_NUMBER()` for orders from multiple customers?
30. How would you use `SUM(amount) OVER (...)` to show each order beside its customer's total in `orders(id,customer_id,amount)`?
31. How would you return the three highest distinct salaries and all tied employees per team from `staff(id,team,salary)`?
32. How would you return the latest ticket per user from `tickets(id,user_id,created_at)` breaking ties by greatest ID?
33. How would you compute a running account balance from `entries(id,account_id,posted_at,delta)` ordered by timestamp then ID?
34. How would you return products purchased by at least five different customers from `purchases(customer_id,product_id)`?
35. How would you find missing calendar dates using `calendar(day)` and `visits(visit_date)`?
36. How would you return each order's total payments and refunds from `orders(id)`, `payments(order_id,amount)` and `refunds(order_id,amount)` without double counting?
37. How would you verify a SQL aggregation against a Pandas groupby on the same rows?
