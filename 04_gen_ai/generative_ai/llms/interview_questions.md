1. What does a language model predict at each generation step?
2. How do tokens differ from words?
3. Why can identical text use different token counts across models?
4. What does a context window contain?
5. How would you explain a token ID to someone who has only worked with words?
6. What does `tiktoken.get_encoding("cl100k_base")` return?
7. How would you count the tokens in a sentence using `encoding.encode`?
8. How would you use `encoding.decode` to reconstruct text from a list of token IDs?
9. Why might the strings `"hello"` and `" hello"` have different token IDs?
10. How would you compare token counts for a sentence, a number sequence and a code snippet?
11. Why is a character limit an unreliable substitute for a token budget?
12. How do you calculate the available response budget if the context limit is 8,000 tokens and input uses 6,300?
13. What information does the model use to decide which token to generate next?
14. What does self-attention allow a model to learn?
15. Why does token order need to be represented?
16. How do temperature and top-p sampling influence generation?
17. Why can low temperature still produce incorrect answers?
18. What determines the end of a generated response?
19. Why can a model answer fluently even when it lacks the relevant facts?
20. Why does a chat model need earlier messages supplied again in a stateless API call?
21. How would you handle a document longer than the available context?
22. Why might a model ignore evidence buried in a long prompt?
23. How do input length and output length affect cost?
24. When should an application use a deterministic rule instead of a language model?
