# FAISS — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does FAISS index and what must the application store separately?

**Answer**  
FAISS indexes only numeric dense vectors and returns integer row IDs alongside distances/scores. It does not natively store document text, source metadata, or string keys—your application must persist a separate mapping (such as a docstore dict, SQLite table, or JSONL file) from FAISS integer position to the original text, ID, and metadata.

## 2. How would you build a FAISS vector store from LangChain documents with `FAISS.from_documents`?

**Answer**  
Pass a non-empty list of LangChain `Document` objects and an `Embeddings` instance to `FAISS.from_documents`. Under the hood, it embeds every `page_content`, inserts the vectors into a FAISS index, and tracks document IDs and metadata in an `InMemoryDocstore`.

```python
from langchain_community.vectorstores import FAISS

if not docs:
    raise ValueError("Document list cannot be empty.")
store = FAISS.from_documents(documents=docs, embedding=embeddings)
```

## 3. How would you supply a `HuggingFaceEmbeddings` instance when constructing the store?

**Answer**  
Instantiate `HuggingFaceEmbeddings` with the chosen model name and `encode_kwargs={"normalize_embeddings": True}` so vectors are unit-normalized, then pass it as the `embedding` argument when creating or loading the FAISS store. Reuse the exact same configuration at query time to keep spaces aligned.

```python
from langchain_huggingface import HuggingFaceEmbeddings
from langchain_community.vectorstores import FAISS

embeddings = HuggingFaceEmbeddings(
    model_name="all-MiniLM-L6-v2",
    model_kwargs={"device": "cpu"},
    encode_kwargs={"normalize_embeddings": True},
)
store = FAISS.from_documents(docs, embeddings)
```

## 4. How would you run `similarity_search(query=question, k=2)` on a small collection?

**Answer**  
Cap `k` to the number of indexed documents (or filter out empty stores) and call `store.similarity_search(query=question, k=...)` to retrieve the top matching `Document` objects ordered by relevance. Use `similarity_search_with_score` when you need numeric distances for thresholding or debugging.

```python
n_docs = store.index.ntotal
if n_docs == 0:
    hits = []
else:
    hits = store.similarity_search(query=question, k=min(2, n_docs))
for d in hits:
    print(d.metadata.get("source"), "->", d.page_content[:80])
```

## 5. How would you compare the first FAISS match with the result of a manual cosine similarity calculation on the same normalized vectors?

**Answer**  
Embed the documents and query with the exact same normalized encoder, compute `scores = doc_vecs @ q_vec`, find the argmax index (accounting for floating-point ties), and confirm it matches the top ID returned by FAISS. Near-exact score agreement confirms both metric type (`IndexFlatIP` vs. L2) and normalization are aligned.

```python
import numpy as np

scores = doc_vecs @ q_vec
manual_best = np.argmax(scores)
_, idx = index.search(q_vec.reshape(1, -1).astype("float32"), k=1)
assert idx[0, 0] == manual_best or np.isclose(scores[idx[0, 0]], scores[manual_best], atol=1e-5)
```

## 6. How would you restrict a search to documents from one source?

**Answer**  
Pass a metadata `filter` dict such as `filter={"source": "policy"}` (and optionally `fetch_k` larger than `k`) to `similarity_search`. Because LangChain FAISS applies metadata filtering after candidate vector retrieval, setting a small `fetch_k` can under-fill results when the matching source is rare in the corpus.

```python
hits = store.similarity_search(
    query=question,
    k=3,
    fetch_k=20,
    filter={"source": "policy"},
)
```

## 7. What is the difference between searching the vector store directly and calling a retriever created from it?

**Answer**  
Calling `store.similarity_search(...)` lets you vary `k`, filters, and scoring methods per request. Creating a retriever via `store.as_retriever(...)` locks those search policies behind LangChain's uniform `.invoke(query)` `Runnable` interface, making it easy to drop into chains, agents, or swap FAISS for Chroma without touching caller code.

## 8. How would you persist a local index with `save_local` and reopen a trusted index using `FAISS.load_local`?

**Answer**  
Call `store.save_local(folder)` to write both `index.faiss` and `index.pkl` (the pickled docstore/mapping). Reopen with `FAISS.load_local`, passing `allow_dangerous_deserialization=True` **only** for artifacts you created and trust, because pickle files can execute arbitrary code when loaded.

```python
store.save_local("./faiss_index")

# Only load trusted, locally verified artifacts!
reloaded = FAISS.load_local(
    "./faiss_index",
    embeddings,
    allow_dangerous_deserialization=True,
)
```

## 9. What should you verify about a saved index before loading it?

**Answer**  
Verify provenance and integrity (checksum/signature, because `index.pkl` uses unsafe pickle deserialization), confirm both `index.faiss` and `index.pkl` exist, and check a sidecar manifest recording the FAISS version, embedding model name, normalization flag, dimension, and document count. Never load an untrusted or externally uploaded FAISS pickle artifact.

## 10. Why should the same embedding configuration be used when reopening an index?

**Answer**  
FAISS only persists the raw vectors and index geometry—it does not validate which model or normalization created them. Loading with a different model (even of the same dimension) or toggling normalization silently compares incompatible coordinates and produces meaningless nearest-neighbor rankings without raising an exception.

## 11. How would you confirm that reloaded results match the original search?

**Answer**  
Run a small fixed set of benchmark queries before calling `save_local` and again after `load_local` in a fresh process. Assert that the total vector count (`index.ntotal`), ordered document IDs, metadata fields, and similarity scores match within floating-point tolerance (`≈ 10⁻⁵`).

## 12. What role does `faiss.IndexFlatIP` play in the notebook's direct NumPy example?

**Answer**  
`faiss.IndexFlatIP(dim)` builds an exact, brute-force inner-product index with zero compression or approximation error. It returns exact top-k matches ordered by highest dot product (`Σ aᵢ·bᵢ`), making it ideal for small-to-medium datasets and as a ground-truth baseline when tuning approximate indexes like IVF or HNSW.

## 13. Why would you normalize document and query vectors before inner-product search?

**Answer**  
For unit-length vectors (`‖a‖ = ‖b‖ = 1`), the inner product simplifies to cosine similarity: `a · b ÷ (‖a‖·‖b‖) = a · b`. Without normalization, longer or higher-magnitude document vectors receive artificially higher dot products even when their semantic angle is worse than a shorter, more relevant chunk.

## 14. How do you map indices from `index.search` back to text in the original list?

**Answer**  
Use each returned integer ID to index into your aligned Python list of texts, ensuring the array is `float32`, 2D, and C-contiguous—and always discard `-1` sentinel indices returned when `k > index.ntotal` or no neighbor exists.

```python
import numpy as np

q = np.asarray(query_vec, dtype="float32").reshape(1, -1)
assert q.shape[1] == index.d, f"Expected dim {index.d}, got {q.shape[1]}"
scores, idxs = index.search(q, k=min(3, index.ntotal))
results = [
    (int(i), texts[i], float(s))
    for i, s in zip(idxs[0], scores[0])
    if 0 <= i < len(texts)
]
```

## 15. What would you check if a stored query vector had a different dimension from the index?

**Answer**  
Compare `query_vec.shape[-1]` against `index.d`, verify the array is 2D `(n_queries, dim)` rather than 1D, check that the same embedding model name and revision produced both vectors, and confirm no dimensionality reduction or Matryoshka truncation was applied inconsistently to only one side.

## 16. When would you choose the LangChain FAISS wrapper for an FAQ search?

**Answer**  
Choose the LangChain FAISS wrapper when your prototype or application already uses `Document` objects, metadata filtering, retrievers, and chains, so you want seamless interoperability and easy migration to other stores later. For ultra-lean, custom NumPy pipelines or production multi-tenant filtering, raw `faiss` or a dedicated vector DB (like Chroma, Qdrant, or Atlas) is cleaner.
