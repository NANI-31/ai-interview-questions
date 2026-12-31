1. What does FAISS index and what must the application store separately?
2. How would you build a FAISS vector store from LangChain documents with `FAISS.from_documents`?
3. How would you supply a `HuggingFaceEmbeddings` instance when constructing the store?
4. How would you run `similarity_search(query=question, k=2)` on a small collection?
5. How would you compare the first FAISS match with the result of a manual cosine similarity calculation on the same normalized vectors?
6. How would you restrict a search to documents from one source?
7. What is the difference between searching the vector store directly and calling a retriever created from it?
8. How would you persist a local index with `save_local` and reopen a trusted index using `FAISS.load_local`?
9. What should you verify about a saved index before loading it?
10. Why should the same embedding configuration be used when reopening an index?
11. How would you confirm that reloaded results match the original search?
12. What role does `faiss.IndexFlatIP` play in the notebook's direct NumPy example?
13. Why would you normalize document and query vectors before inner-product search?
14. How do you map indices from `index.search` back to text in the original list?
15. What would you check if a stored query vector had a different dimension from the index?
16. When would you choose the LangChain FAISS wrapper for an FAQ search?
