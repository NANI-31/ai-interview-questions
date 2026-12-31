# ChromaDB — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What belongs in a Chroma collection?

**Answer**  
A Chroma collection groups related records—documents, unique IDs, optional metadata, and fixed-dimension embeddings—that are intended to be searched together under one embedding space and distance metric. Mixing unrelated domains with incompatible embedding models in a single collection degrades similarity scores and causes dimension mismatches. Use separate collections when embedding models, schemas, or access boundaries differ.

## 2. How do IDs, documents, embeddings and metadata relate?

**Answer**  
Each record is keyed by a unique string ID that aligns parallel lists of `documents` (raw text), `embeddings` (numeric vectors), and `metadatas` (flat filterable key-value dicts). At query time, Chroma searches the embeddings, applies metadata filters, and returns the matching IDs alongside their paired text and metadata. A common pitfall is misaligned list lengths or passing nested dicts/lists as metadata values.

## 3. How do `chromadb.Client()` and `chromadb.PersistentClient(path=...)` differ across notebook restarts?

**Answer**  
`chromadb.Client()` creates an ephemeral, in-memory client whose collections disappear whenever the Python process or notebook kernel restarts. `chromadb.PersistentClient(path="./chroma_db")` writes SQLite metadata and HNSW index files to disk so collections survive restarts and can be reopened from the same path. Use the ephemeral client only for quick experiments or unit tests.

## 4. When would you choose `get_or_create_collection` instead of `create_collection`?

**Answer**  
Use `get_or_create_collection` in idempotent startup scripts, notebooks, or services that may execute repeatedly against the same database, because it reuses an existing collection instead of raising an error. Use `create_collection` only when you explicitly require a brand-new collection and want execution to fail loudly if the name already exists.

## 5. How do you associate a sentence-transformer embedding function with a collection?

**Answer**  
Instantiate `SentenceTransformerEmbeddingFunction` with the desired model name and pass it via `embedding_function` when creating or retrieving the collection. Chroma then automatically embeds texts passed to `add()` and `query()` in the exact same vector space; remember to pass the same embedding function again whenever reopening a persisted collection.

```python
import chromadb
from chromadb.utils.embedding_functions import SentenceTransformerEmbeddingFunction

ef = SentenceTransformerEmbeddingFunction(model_name="all-MiniLM-L6-v2")
client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection(
    name="faq_v1",
    embedding_function=ef,
    metadata={"hnsw:space": "cosine"},
)
```

## 6. How would you use `collection.add` with a list of documents and matching string IDs?

**Answer**  
Supply `documents` and unique string `ids` of equal length (Chroma rejects integer IDs or mismatched lengths). Prefer deterministic IDs derived from content or primary keys rather than positional indices if rows can change later.

```python
texts = [d.strip() for d in raw_texts if d and d.strip()]
if not texts:
    raise ValueError("Cannot add an empty document list.")
ids = [f"faq-{i}" for i in range(len(texts))]
collection.add(documents=texts, ids=ids)
```

## 7. Why do IDs have to be unique within a collection?

**Answer**  
The ID is the primary key linking a stored vector to its document text and metadata for retrieval, updates, upserts, and deletions. Duplicate IDs make record identity ambiguous, so `collection.add` rejects or ignores conflicting entries instead of silently creating duplicates. Using stable IDs (like content hashes or database keys) enables clean idempotent updates with `upsert()`.

## 8. How would you use `collection.count()` to check that the intended rows were stored?

**Answer**  
Compare `collection.count()` against the number of unique non-empty records you expected to insert. Catching a mismatch immediately exposes skipped rows, failed reruns, or accidental appends into a non-empty collection.

```python
expected = len(set(ids))
actual = collection.count()
assert actual == expected, f"Expected {expected} records, found {actual}"
```

## 9. How would you query for three FAQ passages with `collection.query(query_texts=[question], n_results=3)`?

**Answer**  
Call `collection.query` with a single-element list, cap `n_results` at `collection.count()` to avoid requesting more items than exist, and unpack index `[0]` for the first query. Handle an empty collection cleanly before querying.

```python
total = collection.count()
if total == 0:
    hits = []
else:
    result = collection.query(
        query_texts=[question],
        n_results=min(3, total),
        include=["documents", "metadatas", "distances"],
    )
    hits = list(zip(
        result["documents"][0],
        result["metadatas"][0],
        result["distances"][0],
    ))
```

## 10. Why are the returned documents grouped by query when only one question was supplied?

**Answer**  
`collection.query()` is designed as a batch API accepting a list of queries (`query_texts` or `query_embeddings`), so it always returns a 2D list-of-lists keyed by query index. Even for a single question, `result["documents"][0]` gives its matches while `result["documents"]` holds one sublist per input query. Keeping the shape consistent prevents callers from special-casing single vs. multi-query calls.

## 11. What changes when you supply query text instead of query embeddings?

**Answer**  
With `query_texts`, Chroma invokes the collection's configured `embedding_function` to encode strings into vectors automatically. With `query_embeddings`, Chroma bypasses the embedding function and searches directly using the caller's numeric vectors—which must come from the exact same model and dimensionality as indexed documents, or scores become meaningless (or raise a dimension error).

## 12. How would you inspect documents and distances returned for multiple queries?

**Answer**  
Iterate over each query index alongside the original query string, pairing `documents[i]`, `metadatas[i]`, and `distances[i]`. Note that Chroma returns **distances** (smaller is more similar), not similarity scores.

```python
questions = ["What is the refund window?", "Do you support SSO?"]
result = collection.query(query_texts=questions, n_results=min(3, collection.count()))

for i, q in enumerate(questions):
    print(f"Query: {q}")
    docs = result["documents"][i] if result.get("documents") else []
    dists = result["distances"][i] if result.get("distances") else []
    for rank, (doc, dist) in enumerate(zip(docs, dists), start=1):
        print(f"  {rank}. dist={dist:.4f} | {doc[:80]}")
```

## 13. What happens if a collection receives vectors of a different length?

**Answer**  
Chroma locks a collection's vector dimensionality on the first insert and raises an `InvalidDimensionException` if a later `add`, `upsert`, or `query` supplies vectors of a different length. Never mix embeddings from different models—or truncated Matryoshka vectors of differing sizes—in one collection; create a new versioned collection and re-embed the corpus instead.

## 14. How do `Chroma.from_texts` and `Chroma.from_documents` differ in the inputs they accept?

**Answer**  
`Chroma.from_texts` accepts raw `list[str]` along with optional parallel `metadatas` and `ids` lists, making it concise for simple strings or CSV rows. `Chroma.from_documents` accepts LangChain `Document` objects that already bundle `page_content` and `metadata`, which fits naturally after document loaders and text splitters. Both embed and store the records under the hood.

## 15. How would you add metadata to an FAQ collection and verify it after retrieval?

**Answer**  
Pass one flat metadata dict (strings, ints, floats, or bools) per document via `metadatas`, then request `include=["documents", "metadatas", "distances"]` during querying (and optionally test a `where` filter). Inspect the returned metadata alongside each ID to confirm alignment.

```python
collection.upsert(
    ids=["faq-1", "faq-2"],
    documents=["Refunds take 5 business days.", "SAML SSO is available on Enterprise."],
    metadatas=[
        {"category": "billing", "version": 2},
        {"category": "security", "version": 1},
    ],
)
res = collection.query(
    query_texts=["How long do refunds take?"],
    n_results=1,
    where={"category": "billing"},
    include=["documents", "metadatas", "distances"],
)
assert res["ids"][0] == ["faq-1"] and res["metadatas"][0][0]["category"] == "billing"
```

## 16. How would you use a LangChain Chroma store as an MMR retriever?

**Answer**  
Call `as_retriever` with `search_type="mmr"` and pass `k` (final results), `fetch_k` (initial candidate pool, where `fetch_k ≥ k`), and `lambda_mult` (`0` = max diversity, `1` = pure relevance). Fetch a larger candidate pool so MMR has diverse chunks to pick from.

```python
retriever = db.as_retriever(
    search_type="mmr",
    search_kwargs={"k": 4, "fetch_k": 15, "lambda_mult": 0.5},
)
docs = retriever.invoke("What is the remote work policy?")
```

## 17. How would you avoid adding the same FAQ entries twice when rerunning a notebook cell?

**Answer**  
Assign deterministic IDs derived from the canonical FAQ key or a content hash (never fresh UUIDs or random IDs), and call `collection.upsert()` instead of `collection.add()`. Upsert updates existing matching IDs in place and inserts only new ones, keeping `collection.count()` stable across reruns.

```python
import hashlib

def make_id(text: str) -> str:
    return hashlib.sha256(text.strip().encode("utf-8")).hexdigest()[:16]

collection.upsert(ids=[make_id(t) for t in texts], documents=texts, metadatas=metadatas)
```

## 18. How would you test persistence after a service restart?

**Answer**  
Write known records using `PersistentClient(path=...)`, verify the initial `collection.count()` and a golden query result, then terminate that client/process completely. Open a brand-new process pointing `PersistentClient` at the exact same path (with the same embedding function), and assert that `count()`, returned IDs, metadata, and top-k query order match before the restart.
