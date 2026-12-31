1. How do MySQL and MySQL Workbench serve different purposes?
2. How would you select a schema and inspect the available tables before writing a query?
3. How would you confirm that you are querying the intended database in Workbench?
4. Which column would you choose as a key in a customer table and why?
5. How would you identify a join column shared by customers and orders?
6. How would you check a newly imported table for missing values and duplicate customer IDs?
7. How would you write a query to find missing email addresses in `customers(id,email)`?
8. How would you return the three best-selling products by quantity from `sales(product_id,quantity)`?
9. How would you use `LEFT JOIN` and `IS NULL` to find products in `products(id)` that never appear in `sales(product_id)`?
10. Why can filtering rows before grouping produce a different total from filtering groups after aggregation?
11. How would you break a long report into named steps using two CTEs?
12. How would you show a running monthly sales total per store in `monthly(store,month,total)`?
13. How would you use `ROW_NUMBER()` to keep one latest payment per invoice from `payments(id,invoice_id,paid_at)`?
14. What would you inspect when Workbench reports an unknown column after you add a table alias?
15. How would you determine whether a displayed row limit is hiding records from your report?
16. How would you confirm that a result grid and an exported spreadsheet contain the same totals?
