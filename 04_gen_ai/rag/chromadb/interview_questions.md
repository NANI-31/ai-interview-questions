1. What belongs in a Chroma collection?
2. How do IDs, documents, embeddings and metadata relate?
3. How do `chromadb.Client()` and `chromadb.PersistentClient(path=...)` differ across notebook restarts?
4. When would you choose `get_or_create_collection` instead of `create_collection`?
5. How do you associate a sentence-transformer embedding function with a collection?
6. How would you use `collection.add` with a list of documents and matching string IDs?
7. Why do IDs have to be unique within a collection?
8. How would you use `collection.count()` to check that the intended rows were stored?
9. How would you query for three FAQ passages with `collection.query(query_texts=[question], n_results=3)`?
10. Why are the returned documents grouped by query when only one question was supplied?
11. What changes when you supply query text instead of query embeddings?
12. How would you inspect documents and distances returned for multiple queries?
13. What happens if a collection receives vectors of a different length?
14. How do `Chroma.from_texts` and `Chroma.from_documents` differ in the inputs they accept?
15. How would you add metadata to an FAQ collection and verify it after retrieval?
16. How would you use a LangChain Chroma store as an MMR retriever?
17. How would you avoid adding the same FAQ entries twice when rerunning a notebook cell?
18. How would you test persistence after a service restart?
