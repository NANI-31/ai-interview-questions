1. Which parts of a RAG pipeline can you evaluate with RAGAS?
2. What information would you collect for each question before calling `ragas.evaluate`?
3. How do the original question, generated answer, retrieved contexts and reference answer differ?
4. Why should each answer stay paired with the passages actually supplied to the model?
5. How would you prepare evaluation rows with `Dataset.from_dict` using the fields from your course notebook?
6. What does `faithfulness` measure about a generated answer?
7. How can an answer be faithful to a passage but fail to address the user's question?
8. What does `answer_relevancy` tell you when a response is fluent but unrelated?
9. How does `context_precision` reflect the placement of useful passages in the results?
10. What does `context_recall` reveal when a reference answer requires two facts but only one is retrieved?
11. How would you interpret high context recall and low context precision?
12. Which stage would you inspect if the context contains the right facts but the model invents an additional condition?
13. How would you pass the four course metrics to `ragas.evaluate` in a notebook?
14. What roles do the evaluation language model and embeddings play in the scoring process?
15. How would you examine individual evaluation rows before trusting an average score?
16. What would you check if a metric returned missing values for several questions?
17. How would you compare two chunk sizes using the same questions, references and evaluation settings?
18. Why should you review low-scoring examples manually before changing the retriever?
