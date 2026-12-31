1. What is basic RAG in simple terms, and why not just ask the LLM directly?
2. What are the two main phases of a RAG pipeline (indexing vs. querying)?
3. What is chunking, and why do we split large PDFs into smaller pieces before storing them?
4. What is chunk overlap, and why is a small overlap (such as 10–20%) useful?
5. What is keyword search versus semantic (meaning-based) search in plain English?
6. What is hybrid search in simple terms, and why does combining keyword and meaning search help?
7. What is reranking in simple terms, using an everyday analogy?
8. What does `top_k` mean in RAG, and what happens if `top_k` is too small or too large?
9. What is retrieval precision versus retrieval recall in plain English?
10. What happens in a RAG chatbot when the user asks something that is NOT in any uploaded document?
11. How do dense vector retrieval and sparse BM25 retrieval complement each other?
12. How does Reciprocal Rank Fusion (RRF) combine rankings from hybrid search without score calibration?
13. What is the difference between a bi-encoder and a cross-encoder, and what is the latency tradeoff in reranking?
14. When should you use a two-stage retrieve-then-rerank pipeline instead of direct vector search?
15. How do query rewriting, multi-query expansion, and HyDE improve recall on vague or mismatched queries?
16. When does HyDE hurt retrieval quality compared to embedding the original query?
17. How does parent-document (small-to-big) chunking balance retrieval precision with generation context?
18. What is contextual retrieval (contextual chunk headers), and why does it reduce orphaned-chunk errors?
19. How do semantic chunking and fixed-size recursive chunking compare in quality, cost, and predictability?
20. What causes the lost-in-the-middle problem, and how do reranking and context ordering mitigate it?
21. What are the primary causes of hallucinations in a RAG pipeline, and which grounded mitigations address each?
22. How do you handle document freshness, incremental re-indexing, and deletions without leaving stale tombstones in a vector store?
23. How does multi-hop RAG solve questions that require chaining facts across multiple documents?
24. What is GraphRAG, and when does a knowledge graph justify its indexing overhead over standard vector RAG?
25. What are the risks and strategies for caching retrieval results and LLM answers in production RAG?
26. How do you evaluate retrieval errors separately from generation errors using offline metrics?
27. How do you choose `top_k` for initial retrieval and the final cutoff after cross-encoder reranking?
28. How do you tune a RAG pipeline's citation verification step so every generated claim maps to a retrieved span?
