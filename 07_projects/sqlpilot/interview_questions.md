1. Who would use SQLPilot and what kind of question is it designed to answer?
2. How would you walk through a request from the React dashboard to the final result?
3. Why did you use several agents for a read-only SQL assistant?
4. What does each agent receive and return?
5. Which steps use OpenRouter and which run as Python code?
6. How did you turn the 20 SQLite tables into searchable descriptions?
7. How did you decide which table and column metadata to embed?
8. What did you exclude to keep personally identifying sample values out of the index?
9. How did you handle unfamiliar business terms without exposing sample rows?
10. Why use FAISS instead of sending all 20 table definitions in every request?
11. How do metadata filters affect the result of your similarity search?
12. How does the system retrieve an intermediate join table when its name is absent from a question?
13. What happens if two tables have a column named revenue with different meanings?
14. How do you preserve foreign key relationships when building context?
15. What does your Pydantic output model require from the SQL generator?
16. How do you distinguish invalid structured output from a valid object containing incorrect SQL?
17. Which restrictions are enforced before the SQLite connection receives a query?
18. How do you verify the database itself is opened with read-only access?
19. How do you prevent unauthorized columns from appearing in a read-only result?
20. What limits protect the dashboard from an unexpectedly expensive query?
21. What information is sent back to the generator when SQLite reports an error?
22. How does the graph decide when to stop trying to repair a query?
23. How would you diagnose a query that runs successfully but duplicates order totals?
24. What would you show if a valid query returns no rows?
25. How do you decide which result columns are suitable for IQR outlier detection?
26. How do you prevent numeric identifiers from being treated as measurements?
27. What happens when all values in a selected column are the same?
28. How do you preserve the original data when flagging an unusual result?
29. How does the dashboard decide whether to show a table, a trend or a comparison?
30. How do you keep a chart synchronized with the query that produced it?
31. How would you test whether a generated query answers the intended business question?
32. How would you compare schema retrieval failures with SQL generation failures?
33. What must be rebuilt when a SQLite table is renamed?
34. How do you deploy the FAISS index and SQLite database as a compatible pair?
35. What would you change if the schema grew from 20 to 2,000 tables?
36. How would you explain to a business user why SQLPilot asked for clarification?
