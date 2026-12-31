# Vector Search — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does nearest-neighbor search return?

**Answer**  
Nearest-neighbor search returns the top-k stored vectors (and their associated IDs/documents) closest to a query vector under a chosen metric such as cosine similarity, dot product, or Euclidean distance. Exact search guarantees the mathematically closest matches, while approximate nearest-neighbor (ANN) algorithms like HNSW or IVF trade tiny recall loss for orders-of-magnitude lower query latency.

## 2. Why store document embeddings before a user asks a question?

**Answer**  
Embedding thousands or millions of documents is the slowest, most expensive step in RAG. Precomputing and indexing document vectors offline means each live query only needs **one** query embedding plus a fast vector-index lookup (milliseconds)—rather than re-encoding the entire corpus on every user request.

## 3. How does semantic search differ from matching keywords in a string?

**Answer**  
Keyword search matches exact tokens (or stems) and scores term frequency/rarity (e.g., BM25), excelling at IDs, codes, and rare nouns. Semantic vector search compares dense meaning representations, matching paraphrases and synonyms even with zero shared words—such as linking "laptop won't boot" to "power failure troubleshooting"—but can miss exact SKU or error-code strings.

## 4. What is the role of the query vector in a similarity search?

**Answer**  
The query vector maps the user's question into the exact same learned coordinate space as the indexed document chunks, serving as the anchor point for nearest-neighbor distance comparisons. If the query uses a different embedding model, version, or missing query-prefix convention, its coordinates misalign with the index and rankings silently degrade.

## 5. How would you rank five document vectors by cosine similarity with a query using Python?

**Answer**  
Compute normalized dot products across all rows with NumPy, guard against empty matrices, dimension mismatches, and zero-norm vectors, then sort descending while keeping document IDs paired with their scores.

```python
import numpy as np

def rank_by_cosine(ids: list[str], doc_vecs: np.ndarray, q_vec: np.ndarray) -> list[tuple[str, float]]:
    if doc_vecs.size == 0:
        return []
    if len(ids) != doc_vecs.shape[0] or doc_vecs.shape[1] != q_vec.shape[0]:
        raise ValueError("Shape mismatch between ids, doc_vecs, and q_vec.")
    q_norm = np.linalg.norm(q_vec)
    d_norms = np.linalg.norm(doc_vecs, axis=1)
    if q_norm == 0.0:
        raise ValueError("Query vector cannot have zero norm.")
    scores = np.where(d_norms == 0.0, -np.inf, (doc_vecs @ q_vec) / np.where(d_norms == 0.0, 1.0, d_norms * q_norm))
    order = np.argsort(-scores)
    return [(ids[i], float(scores[i])) for i in order]
```

## 6. How would you use `similarity_search(query=question, k=3)` to retrieve three candidate passages?

**Answer**  
Call `store.similarity_search(query=question, k=3)` to embed the question automatically and receive up to three top-ranked `Document` objects. Use `similarity_search_with_score` whenever you need numeric relevance scores for cutoff gating or diagnostics.

```python
hits = store.similarity_search(query=question, k=3)
if not hits:
    print("No matching passages found.")
```

## 7. How would you inspect a returned document's text and metadata?

**Answer**  
Iterate over the returned `Document` list and access `.page_content` for the passage text and `.metadata` (using `.get()` for optional fields) for provenance attributes such as source, page, and chunk ID.

```python
for rank, doc in enumerate(hits, start=1):
    src = doc.metadata.get("source", "unknown")
    page = doc.metadata.get("page", "?")
    print(f"[{rank}] {src} (p. {page}): {doc.page_content[:120]}")
```

## 8. How do you turn a vector store into a retriever with `.as_retriever()`?

**Answer**  
Call `store.as_retriever(...)` with `search_type` (e.g., `"similarity"`, `"mmr"`, or `"similarity_score_threshold"`) and `search_kwargs` such as `{"k": 3}`. This wraps store-specific parameters behind a uniform `Runnable` interface composable inside chains and agents.

```python
retriever = store.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 3},
)
```

## 9. What does `retriever.invoke(question)` return for a document search?

**Answer**  
`retriever.invoke(question)` returns a `list[Document]` containing the ranked candidate passages and their metadata—it does **not** invoke an LLM or generate a natural-language answer. It returns `[]` when no records match the query or filter/threshold.

## 10. How would you compare results for k equal to one, three and five?

**Answer**  
Run the exact same labeled questions at `k = 1`, `3`, and `5`, comparing gold evidence Recall@k, duplicate/overlapping chunk ratio, total context tokens, and downstream answer faithfulness/accuracy. Moving from `k=1` to `k=3` often fixes multi-part or slightly misranked queries, whereas higher `k` values frequently show diminishing recall gains and rising noise.

## 11. How would you check whether the nearest passage actually answers the user's question?

**Answer**  
Do not trust a high similarity score alone—verify semantic **entailment** against the actual question: check whether the passage states the exact answer, subject, date, numeric value, negation, and applicability conditions requested. A near-neighbor FAQ can score `0.85` simply by sharing domain vocabulary while describing the wrong plan or omitting an exception.

## 12. What changes when a metadata filter is highly selective?

**Answer**  
When only a small fraction of indexed documents satisfy a filter (e.g., 1% of chunks), **postfiltering** often under-fills `k` or returns zero results because eligible items sit outside the initial `fetch_k` pool. **Prefiltering** preserves eligibility guarantees, though HNSW graph traversal may slow down or lose recall unless the index falls back to exact scan over the filtered subset.

## 13. How do you connect a returned vector ID to its source text?

**Answer**  
Resolve every returned vector/row ID through a synchronized document store or database table storing `{id → (text, doc_id, source, page, version)}`. Keep both stores updated atomically (or store vectors and text inside the same DB row/document) so deleted or replaced chunks never leave dangling IDs pointing to stale or missing text.

## 14. Why can a search return fewer results than requested?

**Answer**  
Common causes include having fewer than `k` total records in the index, a metadata filter leaving fewer than `k` eligible documents, a strict score threshold filtering out weak matches, postfiltering discarding most of the top `fetch_k` candidates, or tombstoned/deleted IDs still occupying slots prior to index compaction.

## 15. How would you measure the tradeoff between latency and retrieval quality?

**Answer**  
Run a warmed-up benchmark over a fixed query set while sweeping index parameters (such as HNSW `efSearch`, IVF `nprobe`, Atlas `numCandidates`, or `fetch_k`). Plot p50/p95/p99 query latency against Recall@k relative to an exact brute-force baseline, and pick the lowest-latency operating point that satisfies your recall SLA.

## 16. How should an index handle a deleted source document?

**Answer**  
Delete all child chunk vectors associated with that `doc_id` from the vector index (and docstore) immediately—or atomically flip a prefiltered `status="deleted"` tombstone followed by scheduled compaction—so removed or revoked content can never resurface in search results. Verify deletion by rerunning a query that previously returned that document and confirming zero hits from its `doc_id`.
