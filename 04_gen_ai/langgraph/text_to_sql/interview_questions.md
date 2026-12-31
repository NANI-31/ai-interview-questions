1. What steps turn a business question into an executable query?
2. What information about a database belongs in model context?
3. How do you map a business term to a column with a different name?
4. When should the assistant ask for clarification before generating SQL?
5. How would you describe `orders(id, customer_id, amount)` and `customers(id, city)` in a prompt without including actual customer data?
6. How would you select relevant table descriptions with FAISS for a question about revenue by city?
7. How would you use a prompt template to request a single read-only query for a SQLite database?
8. How would you represent the proposed SQL and an explanation using a Pydantic model?
9. Why might a plausible join multiply totals?
10. How would you verify that every referenced table and column exists?
11. What checks should occur before executing generated SQL?
12. How would you check a generated query against a small example with known totals?
13. How would you read a validated SELECT result into Pandas using `pd.read_sql_query`?
14. How would you route an invalid column reference to one correction attempt and stop after a second failure?
15. How would you distinguish an empty result from a failed query?
16. Why can matching an expected SQL string be an unreliable evaluation method?
17. How would you test two different queries that return identical rows on a small dataset?
18. How would you verify a generated chart reflects the grouping and units of the result?
