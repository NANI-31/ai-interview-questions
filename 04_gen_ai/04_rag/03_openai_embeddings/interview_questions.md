1. What inputs would you send to an embeddings endpoint?
2. Which settings would you supply to `OpenAIEmbeddings(model=..., api_key=..., base_url=...)`?
3. How would you load the key from an environment variable before setting up the embedding model?
4. Why does an embedding model return a vector instead of an assistant reply?
5. How would you supply an `OpenAIEmbeddings` instance to `FAISS.from_documents`?
6. What information must be retained with each returned vector?
7. How would you verify the vector dimension before creating an index?
8. How do you map a batch response back to its input chunks?
9. How would you handle empty strings and overlong inputs?
10. How would you confirm that query and document embeddings were produced by the same model?
11. How would you retry a failed batch without duplicating completed work?
12. How would you estimate embedding costs before ingesting a folder?
13. What should happen if a query vector and the stored index use different model versions?
14. How would you compare two embedding configurations using the same relevance labels?
15. How would you compare local and API embeddings using a small set of known FAQ matches?
