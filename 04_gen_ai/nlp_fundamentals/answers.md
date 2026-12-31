# NLP Fundamentals — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is Natural Language Processing (NLP), and what are five everyday applications of it?

**Answer**  
Natural Language Processing (NLP) is the branch of AI that helps computers read, understand, and generate human language like English or Hindi. Five everyday applications are spam filters in email, voice assistants like Siri or Alexa, machine translation like Google Translate, autocorrect and autocomplete on phones, and chatbots for customer support.

## 2. What is the difference between structured data and unstructured text data?

**Answer**  
Structured data lives in neat rows and columns with fixed types—like a spreadsheet storing `age`, `price`, or `order_date`—so computers can query it directly. Unstructured text data has no fixed schema, such as emails, product reviews like `"I love this phone"`, or support chats. NLP turns that messy text into features models can analyze.

## 3. What is a token in NLP, and how does tokenization break a sentence into tokens?

**Answer**  
A token is the smallest unit of text a model processes—usually a word, subword, number, or punctuation mark. Tokenization splits raw text into these pieces so a computer can count or encode them. For example, `"I love this phone!"` becomes `["I", "love", "this", "phone", "!"]`, letting models treat each piece separately.

## 4. What is a vocabulary in NLP, and how does a computer convert words into numbers?

**Answer**  
A vocabulary is the complete list of unique tokens a model knows, each assigned a fixed integer ID. Because computers only process numbers, every word is mapped to its ID first—for example, `"love"` → `42` and `"phone"` → `108`—and then turned into a vector like one-hot encoding, counts, or embeddings.

## 5. What is a corpus, a document, and a term in NLP terminology?

**Answer**  
A document is a single piece of text, such as one movie review or one email. A corpus is the entire collection of documents you work with—for example, 50,000 customer reviews from an app store. A term is a unique word or phrase appearing in them, like `"battery"` or `"fast delivery"`.

## 6. What is the difference between rule-based NLP and machine-learning-based NLP?

**Answer**  
Rule-based NLP relies on hand-written `if-then` rules, dictionaries, and patterns—like flagging any email containing `"win free money"` as spam. It is easy to inspect but breaks on new phrasing. Machine-learning-based NLP learns patterns automatically from labeled examples, so it generalizes much better to messy, unseen text like typos, slang, or sarcasm.

## 7. What are stopwords in simple terms, with a few common examples?

**Answer**  
Stopwords are very common words that appear in almost every sentence and add little unique topic meaning on their own—like `"the"`, `"is"`, `"in"`, `"at"`, `"and"`, or `"of"`. In `"The phone is in the box"`, keywords `"phone"` and `"box"` carry the main meaning, so basic search pipelines often ignore stopwords.

## 8. What is the difference between sentence segmentation and word tokenization?

**Answer**  
Sentence segmentation splits a block of text into individual sentences, while word tokenization splits each sentence into individual words or tokens. For example, `"I love this phone. The battery lasts all day."` first segments into two sentences, and word tokenization then breaks the first sentence into `["I", "love", "this", "phone", "."]`.

## 9. What is text classification, and what are three common real-world examples?

**Answer**  
Text classification assigns a predefined label or category to a piece of text based on its meaning. Three common real-world examples are spam detection (`spam` vs. `not spam` in email), sentiment analysis (labeling `"I love this phone"` as `positive` vs. `negative`), and support-ticket routing (`billing`, `technical`, or `refund`).

## 10. What is the difference between syntax, semantics, and pragmatics in NLP?

**Answer**  
Syntax is grammar and sentence structure—knowing `"I love this phone"` is valid while `"phone love I this"` is broken. Semantics is literal meaning—understanding `"The bank is by the river"` refers to a riverbank, not finance. Pragmatics is implied meaning from context—knowing `"Can you open the window?"` is a polite request, not a yes/no question.

## 11. What does classical text preprocessing include, and when should you avoid stripping punctuation or lowercasing?

**Answer**  
Classical preprocessing covers Unicode normalization (NFC/NFKC), whitespace cleanup, HTML/URL removal, lowercasing, and punctuation stripping. Avoid aggressive lowercasing when case carries meaning—such as named entity recognition (`Apple` vs. `apple`, `US` vs. `us`) or acronyms. Preserve punctuation for sentiment (`!`), sentence boundaries, code, math, currency, and modern transformer models trained on cased, punctuated text.

```python
import unicodedata

def normalize_text(text: str) -> str:
    return " ".join(unicodedata.normalize("NFKC", text).split())
```

## 12. How do stemming and lemmatization differ in speed, accuracy, and output, with concrete examples?

**Answer**  
Stemming applies fast heuristic suffix-stripping rules that can produce non-words—for example, Porter stems `studies` → `studi` and `better` → `better`. Lemmatization uses a dictionary and morphological/POS analysis to return valid base forms: `studies` → `study`, `running` (verb) → `run`, and `better` → `good`. Stemming favors speed in search indexing; lemmatization favors linguistic accuracy.

## 13. When does stop-word removal help an NLP pipeline, and when does it actively hurt performance?

**Answer**  
Removing high-frequency function words (`the`, `is`, `of`) shrinks sparse matrices and reduces noise in keyword search, TF-IDF baselines, and topic modeling. It actively hurts whenever small words alter meaning—negation in sentiment (`not good` → `good`), intent classification (`to` vs. `from`), exact phrase queries (`to be or not to be`), and dense RAG embeddings.

## 14. How do Bag-of-Words (BoW) and n-grams differ, and what sparsity tradeoffs arise as `n` increases?

**Answer**  
Bag-of-Words represents text as unordered unigram counts, losing phrase meaning so `not good` and `good, not` look identical. Adding bigrams or trigrams (`ngram_range=(1, 3)`) restores local word order and negation cues. However, vocabulary size explodes combinatorially with `n`, causing extreme sparsity, higher RAM usage, slower training, and overfitting unless pruned with `min_df` or `max_features`.

## 15. What is the TF-IDF formula, why does it work, and when can it still beat dense embeddings?

**Answer**  
TF-IDF scores term `t` in document `d` across corpus size `N` as `TF(t, d) × log(N ÷ df(t))`, typically smoothed as `log((1 + N) ÷ (1 + df(t))) + 1`. It boosts frequent local terms while downweighting words appearing everywhere. TF-IDF still beats dense embeddings on exact IDs, SKUs, error codes, rare jargon, and low-latency CPU baselines.

## 16. How do BPE, WordPiece, and Unigram (SentencePiece) subword tokenizers differ in how they build a vocabulary?

**Answer**  
All three split rare words into subwords to curb unknown tokens, but choose merges differently. BPE merges the most frequent adjacent character pairs greedily. WordPiece (BERT) merges pairs that maximize training-data likelihood relative to individual token frequencies. Unigram (used in SentencePiece for T5/Llama-style multilingual pipelines) starts large and iteratively prunes subwords whose removal minimally reduces corpus likelihood.

## 17. How do static word embeddings (Word2Vec CBOW/Skip-gram, GloVe) differ from contextual embeddings (BERT/GPT)?

**Answer**  
Word2Vec predicts a center word from context (CBOW) or context from a center word (Skip-gram), while GloVe factorizes global word co-occurrence counts. Both assign one fixed vector per word, collapsing polysemy (`bank` of a river vs. finance). Contextual embeddings from BERT or GPT compute dynamic token vectors conditioned on surrounding words, separating distinct senses per sentence.

## 18. Why does Word2Vec use negative sampling instead of computing a full softmax over the vocabulary `V`?

**Answer**  
Full softmax computes `exp(u · v) ÷ ∑ exp(uₖ · v)` over all `V` words (often 100k–1M+) on every single training step, making gradients `O(V)` and prohibitively slow. Negative sampling replaces multi-class softmax with binary logistic regression: distinguish the true context pair from `k` randomly sampled noise words (typically 5–20), cutting step cost to `O(k)` with similar quality.

## 19. How do Masked Language Modeling (MLM) and Causal Language Modeling (CLM) training objectives differ?

**Answer**  
MLM (used by BERT) randomly masks roughly 15% of tokens and trains bidirectional attention to predict them from both left and right context—ideal for classification, NER, and embeddings. CLM (used by GPT) applies a causal mask so each token predicts only the next token from left context alone, directly enabling autoregressive text generation and in-context prompting.

## 20. What is Named Entity Recognition (NER), and how does the BIO tagging scheme represent multi-token entities?

**Answer**  
NER locates and classifies text spans into categories such as `PER`, `ORG`, `LOC`, or `DATE` using token-level classification. The BIO scheme marks the start of an entity with `B-<TYPE>`, continuation tokens with `I-<TYPE>`, and non-entities with `O`—for example, `New York` → `B-LOC I-LOC`. BIO cleanly separates adjacent same-type entities where bare entity tags would merge them.

## 21. What are Part-of-Speech (POS) tagging and syntactic parsing, and where do they still matter in NLP pipelines?

**Answer**  
POS tagging assigns grammatical roles (`NOUN`, `VERB`, `ADJ`) to each token, while dependency or constituency parsing maps hierarchical relationships like subject–verb–object. Though end-to-end transformers replace them for many tasks, they still matter for accurate lemmatization, rule-based information extraction, linguistic annotation, low-resource languages, relation/triple mining, and explainable grammar or compliance checks in production pipelines.

## 22. How would you build a fast sentiment analysis baseline using `TfidfVectorizer` and `LogisticRegression`?

**Answer**  
Vectorize cleaned text with unigrams plus bigrams to preserve negation (`not bad`), cap rare noise via `min_df`, and fit an L2-regularized `LogisticRegression`—which scales well to high-dimensional sparse matrices and outputs calibrated probabilities. Wrap both inside a scikit-learn `Pipeline` and evaluate macro F1 on a stratified holdout set before investing in neural models.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline

clf = make_pipeline(
    TfidfVectorizer(ngram_range=(1, 2), min_df=2, sublinear_tf=True),
    LogisticRegression(max_iter=1000, C=1.0),
)
clf.fit(X_train, y_train)
preds = clf.predict(X_test)
```

## 23. How does Latent Dirichlet Allocation (LDA) topic modeling compare to embedding-based clustering like BERTopic?

**Answer**  
LDA is a generative bag-of-words model viewing each document as a mixture of latent topics and each topic as a word distribution; it handles multi-topic long docs and needs `k` chosen upfront, but misses synonyms and short-text context. BERTopic embeds documents, reduces dimensions (UMAP), clusters densely (HDBSCAN), and extracts keywords via c-TF-IDF—handling semantics automatically with zero predefined `k`.

## 24. How do Jaccard similarity, Levenshtein edit distance, and cosine similarity differ in what they measure?

**Answer**  
Jaccard computes token-set overlap `|A ∩ B| ÷ |A ∪ B|`, ignoring term frequency and word order—great for near-duplicate checks. Levenshtein counts minimum single-character insertions, deletions, or substitutions between strings, ideal for typos and fuzzy name matching. Cosine similarity computes `(a · b) ÷ (‖a‖ × ‖b‖)` to measure angle alignment in TF-IDF or embedding spaces, remaining invariant to length.

```python
def jaccard(a: str, b: str) -> float:
    sa, sb = set(a.lower().split()), set(b.lower().split())
    return len(sa & sb) / len(sa | sb) if (sa or sb) else 0.0
```

## 25. How do perplexity, BLEU, ROUGE, and BERTScore evaluate generated text, and what are their main failure modes?

**Answer**  
Perplexity (`exp(−(1 ÷ T) × ∑ log p(xₜ))`) measures language-model surprise but correlates weakly with helpfulness. BLEU checks n-gram precision (translation), while ROUGE checks n-gram recall (summarization); both penalize valid paraphrases and miss factual errors. BERTScore compares contextual token embeddings to reward paraphrases, yet still struggles with subtle hallucinations, negation flips, and numerical inaccuracy.

## 26. How do you handle out-of-vocabulary (OOV) tokens, noisy typos, and code-mixed text such as Hinglish or Tanglish?

**Answer**  
Replace word-level vocabularies with byte-level or SentencePiece subword tokenizers so unseen words decompose into known pieces rather than `[UNK]`. For noisy typos, combine character n-grams (`char_wb`), fuzzy matching, or light spell normalization. For code-mixed text like Hinglish or Tanglish, avoid English-only stopwords or stemmers; use multilingual backbones (e.g., XLM-R, mDeBERTa) and evaluate on Romanized plus native-script slices.

## 27. When should you choose zero-shot or few-shot LLM prompting over fine-tuning a small encoder like DeBERTa or DistilBERT?

**Answer**  
Use zero-shot or few-shot LLM prompting when labeled data is scarce, requirements shift frequently, tasks span multiple instructions, or volume is low—delivering fast time-to-value. Fine-tune a small encoder (DeBERTa, DistilBERT) once you have hundreds to thousands of labeled examples, stable schemas, strict latency SLAs (<50 ms), privacy constraints, or high request volume where per-token LLM cost dominates.

## 28. Why is fitting `TfidfVectorizer` before splitting data a leakage bug, and how should you run error analysis?

**Answer**  
Calling `fit_transform` before `train_test_split` leaks test-set vocabulary and IDF weights into training features, inflating validation metrics that collapse on unseen production text. Always fit inside a `Pipeline` strictly on `X_train`. For error analysis, inspect the confusion matrix, slice F1 by class or length, and read the highest-loss false positives and negatives to surface label noise or missing features.

```python
from sklearn.metrics import classification_report
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    texts, labels, test_size=0.2, stratify=labels, random_state=42
)
clf.fit(X_train, y_train)
print(classification_report(y_test, clf.predict(X_test)))
```
