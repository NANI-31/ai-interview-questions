1. What guarantees should a read-only reporting service provide?
2. How does a read-only connection differ from asking a model to generate only SELECT queries?
3. What permissions should a reporting account have?
4. Why is a text prefix check insufficient for SQL validation?
5. How would you verify that every referenced object belongs to an approved schema?
6. How should a reporting service handle multiple statements in one request?
7. Why must row and column permissions still apply to read-only queries?
8. How would you bind user-supplied filter values safely?
9. What limits would you put on query duration and returned rows?
10. Why might a small result set still require expensive processing?
11. How would you configure a local SQLite reporting connection to avoid changing the source file?
12. What should happen if a query cannot be validated confidently?
13. How would you test the absence of database changes on a disposable fixture?
14. What query information would you log without recording sensitive values?
