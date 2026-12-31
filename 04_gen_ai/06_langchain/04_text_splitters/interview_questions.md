1. Why split documents before embedding them?
2. What distinguishes chunk length from chunk overlap?
3. How would you configure `RecursiveCharacterTextSplitter(chunk_size=300, chunk_overlap=50)` for a policy document?
4. What does `split_text()` return when given a long string?
5. How does a recursive splitter decide where to split?
6. What happens when no preferred separator occurs in a long paragraph?
7. Why can two chunks have different lengths even when the same chunk size is configured?
8. How would you use `enumerate` and `len` to inspect the first three chunks?
9. What would happen if you chose an overlap larger than the chunk size?
10. How would you compare the output of two splitters with overlap set to zero and fifty characters?
11. How would you choose separators for headings, lists and sentences?
12. Why can a token budget differ from a character budget across languages?
13. For 1,000 characters, a window of 300 and overlap of 50, how many chunks cover the text without redundant final chunks?
14. How would you preserve the section name with every clause?
15. When can overlap increase redundancy in a top-three search?
16. How would you test whether boundaries separate questions from their answers?
17. How would you compare chunk sizes under the same total context budget?
18. How would you keep a question and its short FAQ answer together during splitting?
