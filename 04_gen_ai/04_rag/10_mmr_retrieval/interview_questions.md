1. What does maximal marginal relevance try to balance?
2. How does MMR differ from returning the nearest k vectors?
3. How is the first result selected when there are no previously chosen passages?
4. How does similarity to selected passages affect the next choice?
5. How would you call `max_marginal_relevance_search(query=question, k=3, fetch_k=10, lambda_mult=0.5)` and inspect the returned documents?
6. How do `k` and `fetch_k` affect different stages of selection?
7. What does `lambda_mult` control and how would you compare values of 0.2 and 0.8?
8. What behavior would you expect at relevance weights zero and one?
9. For a relevance weight of 0.6, which candidate wins if relevance and redundancy are (0.9,0.8) and (0.8,0.2) respectively?
10. How can two overlapping chunks reduce useful page coverage?
11. When can diversity exclude evidence needed for a precise answer?
12. How would you configure `.as_retriever(search_type="mmr", search_kwargs=...)` to return four chunks from twelve candidates?
13. How would you invoke an MMR retriever and display the sources in returned order?
14. How would you compare repeated passages in ordinary similarity search and MMR for the same question?
15. How would you tune the weight using labeled multi-page questions?
16. How would you measure additional latency from reranking?
