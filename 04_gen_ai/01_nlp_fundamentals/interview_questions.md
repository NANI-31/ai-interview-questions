1. What is Natural Language Processing (NLP), and what are five everyday applications of it?
2. What is the difference between structured data and unstructured text data?
3. What is a token in NLP, and how does tokenization break a sentence into tokens?
4. What is a vocabulary in NLP, and how does a computer convert words into numbers?
5. What is a corpus, a document, and a term in NLP terminology?
6. What is the difference between rule-based NLP and machine-learning-based NLP?
7. What are stopwords in simple terms, with a few common examples?
8. What is the difference between sentence segmentation and word tokenization?
9. What is text classification, and what are three common real-world examples?
10. What is the difference between syntax, semantics, and pragmatics in NLP?
11. What does classical text preprocessing include, and when should you avoid stripping punctuation or lowercasing?
12. How do stemming and lemmatization differ in speed, accuracy, and output, with concrete examples?
13. When does stop-word removal help an NLP pipeline, and when does it actively hurt performance?
14. How do Bag-of-Words (BoW) and n-grams differ, and what sparsity tradeoffs arise as `n` increases?
15. What is the TF-IDF formula, why does it work, and when can it still beat dense embeddings?
16. How do BPE, WordPiece, and Unigram (SentencePiece) subword tokenizers differ in how they build a vocabulary?
17. How do static word embeddings (Word2Vec CBOW/Skip-gram, GloVe) differ from contextual embeddings (BERT/GPT)?
18. Why does Word2Vec use negative sampling instead of computing a full softmax over the vocabulary `V`?
19. How do Masked Language Modeling (MLM) and Causal Language Modeling (CLM) training objectives differ?
20. What is Named Entity Recognition (NER), and how does the BIO tagging scheme represent multi-token entities?
21. What are Part-of-Speech (POS) tagging and syntactic parsing, and where do they still matter in NLP pipelines?
22. How would you build a fast sentiment analysis baseline using `TfidfVectorizer` and `LogisticRegression`?
23. How does Latent Dirichlet Allocation (LDA) topic modeling compare to embedding-based clustering like BERTopic?
24. How do Jaccard similarity, Levenshtein edit distance, and cosine similarity differ in what they measure?
25. How do perplexity, BLEU, ROUGE, and BERTScore evaluate generated text, and what are their main failure modes?
26. How do you handle out-of-vocabulary (OOV) tokens, noisy typos, and code-mixed text such as Hinglish or Tanglish?
27. When should you choose zero-shot or few-shot LLM prompting over fine-tuning a small encoder like DeBERTa or DistilBERT?
28. Why is fitting `TfidfVectorizer` before splitting data a leakage bug, and how should you run error analysis?
