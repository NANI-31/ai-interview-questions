1. How does a local SQLite database differ from a MySQL server for practicing SQL?
2. How would you open an existing database file with `sqlite3.connect`?
3. What does `sqlite3.connect(":memory:")` create and how long does the data remain available?
4. Why might connecting to a misspelled file path produce an empty database?
5. How would you use `conn.executescript` to prepare a small practice table with sample rows?
6. What arguments does `pd.read_sql_query` need to return a DataFrame?
7. How would you read the first five rows of a table named orders into Pandas?
8. How would you write a small `sql(query)` function that reuses an existing connection?
9. How would you inspect a returned DataFrame before using its numeric columns?
10. How would you check whether a query returned zero rows or a row containing a missing value?
11. How would you compare SQL `COUNT(*)` with a Pandas count when a column contains missing values?
12. How would you load total spending per customer from `orders(customer_id,amount)` into a DataFrame sorted by spending?
13. How would you find customers with no orders in two small SQLite tables and check the result manually?
14. What would you check when a query that worked in another notebook reports no such table?
15. When should you close the SQLite connection in a notebook?
