1. How does concurrency differ from parallelism?
2. What happens to the caller when an awaited operation suspends?
3. How does an event loop choose work while a request waits for I/O?
4. Why can a blocking library stall an async service?
5. When should two requests run sequentially?
6. How would you run several independent requests and preserve their input order?
7. How do you limit concurrent calls to an upstream service?
8. What should happen to unfinished tasks when one task fails?
9. How do you ensure a cancelled task releases its resources?
10. How can a race occur even with a single event loop?
11. When is a lock useful around shared state?
12. How would you enforce one overall deadline across several awaits?
13. How would you spot a task that was created but never awaited?
14. Why might unbounded concurrency reduce throughput?
