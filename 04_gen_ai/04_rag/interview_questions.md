1. What problem does retrieval-augmented generation address?
2. Which steps happen during indexing and which happen at query time?
3. How do retrieved passages enter a model request?
4. How does RAG differ from pasting a whole document into a prompt?
5. When can keyword search outperform semantic search?
6. How would you build a small FAQ knowledge base from a CSV with question and answer columns?
7. How do you decide whether a CSV row should be one document or several chunks?
8. What makes a chunk useful as evidence?
9. How does the retrieval depth affect context quality?
10. Why can retrieving more text make an answer worse?
11. What should a `retrieve_context(question, k)` function return?
12. How would you turn retrieved text strings into a numbered context block with Python?
13. How would you build a grounded prompt containing the question, context and a rule for missing evidence?
14. How would you pass a formatted prompt to `llm.invoke` and read the generated answer?
15. How would you compare a grounded and an ungrounded response to the same policy question?
16. How would you handle a follow-up question that omits the subject?
17. How would you answer a question needing evidence from two documents?
18. How should a system handle conflicting versions of a policy?
19. How would you trace an answer back to the source file and page?
20. What should happen when no retrieved passage supports an answer?
21. How would you diagnose correct retrieval followed by an incorrect answer?
22. How would you isolate a retrieval failure from a chunking failure?
23. How would you add a new policy to the knowledge base and confirm that a previously unanswerable question is now answered?
24. How would you choose between direct retrieval and letting a ReAct agent decide when to retrieve?
25. How would you test a RAG pipeline on answerable, ambiguous and unrelated questions?
