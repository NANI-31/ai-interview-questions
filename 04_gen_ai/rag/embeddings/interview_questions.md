1. What does a text embedding represent?
2. How do dense embeddings differ from one-hot representations?
3. What does embedding dimension mean?
4. Why can semantically similar sentences be close despite little shared vocabulary?
5. Why might two sentences with opposite meanings appear close?
6. How does a query embedding relate to a document embedding?
7. How would you build a simple word-count vector for two sentences using a shared vocabulary?
8. Why might a keyword search miss a question worded differently from its matching FAQ?
9. How would you load `SentenceTransformer("all-MiniLM-L6-v2")` and call `model.encode` on three sentences?
10. What is the difference between encoding a single string and a list of strings?
11. How would you determine the embedding dimension from the resulting array shape?
12. How would you calculate similarity scores between one query and several FAQ embeddings?
13. How would you sort the documents and scores together without losing their original IDs?
14. What does `HuggingFaceEmbeddings` provide when connecting a sentence model to LangChain?
15. How would you choose between local sentence embeddings and an embedding API for a notebook?
16. What happens when an input exceeds a model's token limit?
17. How can a single vector lose information about a long document?
18. What effect does normalization have on vector length?
19. Why can equal-dimensional vectors from two models be incompatible?
20. How would you evaluate embeddings for domain-specific abbreviations?
21. When do you need to regenerate stored embeddings?
22. What could explain identical embeddings for many distinct records?
