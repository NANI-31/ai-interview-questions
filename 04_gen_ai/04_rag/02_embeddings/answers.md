# Embeddings — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does a text embedding represent?

**Answer**  
A text embedding is a fixed-length dense vector of floating-point numbers that maps text into a learned geometric space where semantically related passages sit close together. Unlike literal string matching, it encodes contextual meaning, phrasing patterns, and topic similarity derived from training data. For instance, "cancel my subscription" and "stop recurring billing" land near each other in vector space.

## 2. How do dense embeddings differ from one-hot representations?

**Answer**  
One-hot vectors have length equal to vocabulary size, contain a single `1` and thousands of zeros, and treat every word as equally orthogonal (zero similarity between "car" and "automobile"). Dense embeddings compress meaning into a few hundred continuous coordinates (e.g., 384–3072) shared across concepts, enabling similarity arithmetic and much lower storage and compute cost.

## 3. What does embedding dimension mean?

**Answer**  
Embedding dimension is the number of numeric components in a single vector (for example, `384` for `all-MiniLM-L6-v2` or `1536` for `text-embedding-3-small`). Higher dimensions can capture finer semantic nuances, but increase memory footprint, index build time, and search latency proportionally—and require matching dimensions across indexed documents and queries.

## 4. Why can semantically similar sentences be close despite little shared vocabulary?

**Answer**  
Embedding models are trained with contrastive or masked objectives on large corpora so sentences occurring in similar contexts and expressing equivalent intent are pulled together. As a result, paraphrases like "How do I reset my passcode?" and "Steps to recover a forgotten login PIN" share almost no exact words yet produce high cosine similarity.

## 5. Why might two sentences with opposite meanings appear close?

**Answer**  
Opposite statements usually share the exact same domain, entities, and grammatical structure, differing only by a small negation token like "not," "never," or "excludes." For example, "Refunds are allowed within 30 days" and "Refunds are not allowed within 30 days" often score very high in dense similarity—making negation-sensitive reranking or careful context reading essential.

## 6. How does a query embedding relate to a document embedding?

**Answer**  
Both must be produced by compatible embedding models in the exact same vector space so distance or dot-product scores reflect topical relevance rather than random coordinate alignment. Asymmetric models (such as retrieval-tuned encoders) may also prepend distinct prefixes like `query:` and `passage:` so short questions align accurately with longer answer passages.

## 7. How would you build a simple word-count vector for two sentences using a shared vocabulary?

**Answer**  
Lowercase and tokenize both sentences, construct one sorted shared vocabulary across both texts, and count each vocabulary token's frequency in each sentence. Using a shared vocabulary guarantees aligned indices and equal vector length for comparison.

```python
import re
from collections import Counter

def bow_vectors(a: str, b: str) -> tuple[list[str], list[int], list[int]]:
    tok = lambda s: re.findall(r"[a-z0-9]+", s.lower())
    ca, cb = Counter(tok(a)), Counter(tok(b))
    vocab = sorted(set(ca) | set(cb))
    return vocab, [ca[w] for w in vocab], [cb[w] for w in vocab]
```

## 8. Why might a keyword search miss a question worded differently from its matching FAQ?

**Answer**  
Pure keyword search (TF-IDF/BM25) relies on exact lexical overlap between query terms and indexed terms. When a user asks "Can I get my money back?" and the FAQ says "Refund eligibility policy," zero overlapping content words cause keyword retrieval to return poor or empty results unless synonyms or dense embeddings are used.

## 9. How would you load `SentenceTransformer("all-MiniLM-L6-v2")` and call `model.encode` on three sentences?

**Answer**  
Load the model once (caching it across queries), pass a list of non-empty strings to `model.encode()`, and optionally set `normalize_embeddings=True` so inner products equal cosine similarity.

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")
sentences = [
    "How do I reset my password?",
    "Refunds take five business days.",
    "Contact support for billing issues.",
]
vectors = model.encode(sentences, normalize_embeddings=True, convert_to_numpy=True)
print(vectors.shape)  # (3, 384)
```

## 10. What is the difference between encoding a single string and a list of strings?

**Answer**  
Encoding a single string returns a 1D vector of shape `(d,)` (one embedding). Encoding a list of `n` strings batches them on CPU/GPU and returns a 2D matrix of shape `(n, d)`—one row per input string—which is faster and avoids shape errors in vector stores expecting 2D arrays.

## 11. How would you determine the embedding dimension from the resulting array shape?

**Answer**  
Read `vectors.shape[-1]`, which works identically for both a single 1D vector `(d,)` and a batch 2D array `(n, d)`. For `all-MiniLM-L6-v2`, `vectors.shape[-1]` returns `384`; using index `[1]` would raise an `IndexError` on a 1D single-string embedding.

## 12. How would you calculate similarity scores between one query and several FAQ embeddings?

**Answer**  
Compute cosine similarity as `faq_vectors @ query_vector` when vectors are L2-normalized; otherwise divide each dot product by the product of norms while guarding against zero-norm vectors and dimension mismatches.

```python
import numpy as np

def cosine_scores(doc_vecs: np.ndarray, query_vec: np.ndarray) -> np.ndarray:
    if doc_vecs.size == 0:
        return np.array([], dtype=np.float32)
    if doc_vecs.shape[1] != query_vec.shape[0]:
        raise ValueError(f"Dimension mismatch: {doc_vecs.shape[1]} vs {query_vec.shape[0]}")
    q_norm = np.linalg.norm(query_vec)
    d_norms = np.linalg.norm(doc_vecs, axis=1)
    if q_norm == 0:
        return np.zeros(len(doc_vecs), dtype=np.float32)
    denom = np.where(d_norms == 0, 1.0, d_norms * q_norm)
    return np.where(d_norms == 0, 0.0, (doc_vecs @ query_vec) / denom)
```

## 13. How would you sort the documents and scores together without losing their original IDs?

**Answer**  
Zip `ids`, `docs`, and `scores` into tuples before sorting in descending order of score, keeping each ID permanently paired with its text and score. Validate equal lengths first so `zip` never silently truncates records.

```python
assert len(ids) == len(docs) == len(scores)
ranked = sorted(
    zip(ids, docs, scores),
    key=lambda row: float(row[2]),
    reverse=True,
)
for doc_id, doc, score in ranked[:3]:
    print(f"{doc_id}: {score:.4f} | {doc[:60]}")
```

## 14. What does `HuggingFaceEmbeddings` provide when connecting a sentence model to LangChain?

**Answer**  
`HuggingFaceEmbeddings` wraps a local SentenceTransformers/Hugging Face model behind LangChain's standard `Embeddings` interface (`embed_documents` and `embed_query`). That lets you plug the model straight into FAISS, Chroma, or other vector stores—and configure options like `model_kwargs={"device": "cpu"}` and `encode_kwargs={"normalize_embeddings": True}`—without rewriting downstream retrieval code.

## 15. How would you choose between local sentence embeddings and an embedding API for a notebook?

**Answer**  
Compare retrieval quality on your own labeled query set alongside data privacy, GPU/CPU hardware, latency, offline reproducibility, and recurring API cost. Local models (like `all-MiniLM-L6-v2`) are free, private, and reproducible for prototyping; API models often deliver stronger multilingual and long-context quality with zero local compute setup but require network access and keys.

## 16. What happens when an input exceeds a model's token limit?

**Answer**  
Most embedding models silently truncate tokens beyond their maximum sequence length (for example, `256` tokens for `all-MiniLM-L6-v2`, `8191` for OpenAI `text-embedding-3-small`), while strict API endpoints may reject the request with an error. Truncation silently drops facts at the end of a document, so chunk text safely below the token cap before embedding.

## 17. How can a single vector lose information about a long document?

**Answer**  
A fixed-size embedding averages or pools every topic in the text into one vector coordinate. In a long multi-topic policy covering billing, security, and hiring, distinct facts blur toward a generic centroid, lowering similarity to specific queries about any single subtopic. Chunking into focused passages preserves sharp, retrievable representations.

## 18. What effect does normalization have on vector length?

**Answer**  
L2 normalization divides every nonzero vector `v` by its Euclidean norm `‖v‖ = √(Σ vᵢ²)`, producing a unit vector with length `‖v̂‖ = 1` while preserving direction. A zero vector (`‖v‖ = 0`) cannot be normalized without division by zero and must be guarded explicitly. Once normalized, inner product equals cosine similarity, and Euclidean distance becomes strictly monotonic with cosine distance.

## 19. Why can equal-dimensional vectors from two models be incompatible?

**Answer**  
Each model learns its own arbitrary coordinate axes during training, so dimension `42` in Model A has no geometric relationship to dimension `42` in Model B even when both output 384 or 768 floats. Searching across mixed models does not throw a dimension error—it silently returns garbage rankings—so always version indexes by embedding model name.

## 20. How would you evaluate embeddings for domain-specific abbreviations?

**Answer**  
Build a paired evaluation set containing queries written with abbreviations (e.g., `MRR`, `SLA`, `PTO`) alongside equivalent expanded-phrase queries mapped to the same gold passages. Compare Recall@k and MRR across both groups; a large drop on abbreviations reveals vocabulary blind spots that require query expansion, hybrid BM25 search, or domain fine-tuning.

## 21. When do you need to regenerate stored embeddings?

**Answer**  
Regenerate embeddings whenever you change the embedding model (or model revision/dimension), alter pooling or normalization settings, change chunking or text preprocessing, or modify the underlying source document content. Keep a metadata manifest recording model name, version, dimension, and preprocessing hash so stale vectors are easy to detect and rebuild safely into a new collection.

## 22. What could explain identical embeddings for many distinct records?

**Answer**  
Common causes include accidentally passing a constant/blank string field (such as a wrong CSV column name), aggressive truncation leaving an identical boilerplate header on every chunk, a broken cache key collapsing different inputs, or loading a degenerate/uninitialized model checkpoint. Inspect the exact pre-tokenization text sent to `encode()` and verify unique hash counts first.
