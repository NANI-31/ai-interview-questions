1. What makes a failure retryable?
2. How do retries differ from total attempts?
3. Why might resending an unchanged invalid prompt fail again?
4. What is the purpose of a retry counter in graph state?
5. How would you define a `RetryableState` containing the current attempt count, category and last response?
6. Where would you initialize and increment the attempt count in a classification graph?
7. How would you implement a `check_classification` function that returns success, retry or give up?
8. How many model calls are possible when the first attempt is followed by at most two retries?
9. How would you route the retry path back to the classifier using a conditional edge?
10. How would you prevent an earlier error flag from forcing a retry after a valid response?
11. What should a `give_up_node` return when the retry limit is reached?
12. How would you end the graph after both the success and fallback paths?
13. How would you use a list of predetermined responses to test an invalid label followed by a valid one?
14. What would you check if a workflow reaches its limit one call too early?
15. How does retrying an invalid classification differ from retrying an HTTP 429 response?
16. What information should a verifier pass back to a generator?
17. How does a retry delay affect end-to-end latency?
18. How would you track whether retries improve success enough to justify their cost?
