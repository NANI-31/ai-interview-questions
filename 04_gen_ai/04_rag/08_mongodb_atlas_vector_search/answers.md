# MongoDB Atlas Vector Search — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does a vector search index add to a MongoDB collection?

**Answer**  
An Atlas Vector Search index builds an approximate nearest-neighbor (HNSW) graph over specified array-of-number embedding fields, enabling fast semantic similarity queries via the `$vectorSearch` aggregation stage without modifying normal CRUD queries. It can also index sibling filter fields so Atlas applies prefiltering directly inside the vector search engine alongside standard document storage.

## 2. Which fields would you store beside a document embedding?

**Answer**  
Alongside the numeric `embedding` array, store the chunk `text`, `chunk_id`, `doc_id`, `source`/`title`, `page`, `version`, `effective_date`, `status` (active/superseded), and authorization/scoping keys like `tenant_id` or `allowed_roles`. Keeping content, provenance, and permission metadata in the same MongoDB document eliminates extra joins and keeps updates atomic.

## 3. How do dimension and similarity settings relate to the embedding configuration?

**Answer**  
The index's `numDimensions` must match the exact vector length produced by your embedding model (e.g., `1536` for `text-embedding-3-small`, `384` for `all-MiniLM-L6-v2`), or indexing/querying fails. Choose `similarity` to match how the model was trained: `cosine` for standard angle similarity (recommended unless you enforce normalization), `dotProduct` for unit-normalized vectors, or `euclidean` for L2 distance.

```json
{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 1536,
      "similarity": "cosine"
    },
    { "type": "filter", "path": "tenant_id" },
    { "type": "filter", "path": "status" }
  ]
}
```

## 4. How would you choose which metadata fields need filter support?

**Answer**  
Declare `"type": "filter"` only on fields that appear inside `$vectorSearch.filter` to restrict candidate eligibility—typically `tenant_id`, `org_id`, `status`, `category`, `doc_type`, and `effective_date`. Atlas supports prefiltering solely on fields explicitly declared in the index definition; omitting a needed filter field causes runtime query errors, while indexing unused high-cardinality fields wastes memory and rebuild time.

## 5. How does a vector search stage fit into an aggregation pipeline?

**Answer**  
`$vectorSearch` **must be the first stage** of a MongoDB aggregation pipeline because it runs on the Atlas Search (`mongot`) node to retrieve and score candidate documents. Subsequent stages run on `mongod`—typically `$project` to shape fields and expose `$meta: "vectorSearchScore"` while dropping the heavy embedding array, or `$match` for rare secondary checks.

```python
pipeline = [
    {
        "$vectorSearch": {
            "index": "chunks_v1",
            "path": "embedding",
            "queryVector": query_vec,
            "numCandidates": 100,
            "limit": 5,
            "filter": {"tenant_id": tenant_id, "status": "active"},
        }
    },
    {
        "$project": {
            "_id": 0,
            "chunk_id": 1,
            "text": 1,
            "source": 1,
            "page": 1,
            "score": {"$meta": "vectorSearchScore"},
        }
    },
]
results = list(collection.aggregate(pipeline))
```

## 6. What are the separate roles of the candidate count and the result limit?

**Answer**  
`numCandidates` controls how many nearest neighbors the ANN (HNSW) search explores internally across shards, trading latency and compute for higher recall. `limit` sets the final maximum number of top-ranked documents returned to your application after ranking. Atlas requires `numCandidates ≥ limit` (commonly `10×–20× limit` as a starting heuristic when not using exact search).

## 7. How would you restrict search to documents belonging to one organization?

**Answer**  
Derive `org_id` strictly from the authenticated server-side session or token (never from raw untrusted user input or LLM tool arguments), index `org_id` as a `"type": "filter"` field, and pass `filter: {"org_id": auth_org_id}` inside `$vectorSearch`. Add automated cross-tenant tests confirming documents from Org B never leak into Org A's queries.

## 8. How would you return a search score without returning the full vector?

**Answer**  
Add a `$project` stage immediately after `$vectorSearch` that explicitly includes needed fields plus `"score": {"$meta": "vectorSearchScore"}` and omits the `embedding` field. Returning 1536–3072 floats per hit wastes network bandwidth, serialization time, and memory without helping the LLM or caller.

```python
{"$project": {"_id": 0, "chunk_id": 1, "text": 1, "source": 1, "score": {"$meta": "vectorSearchScore"}}}
```

## 9. Why might a newly inserted chunk be absent from search results?

**Answer**  
Atlas Vector Search indexes update asynchronously on `mongot`, so a freshly written document can experience brief eventual-consistency indexing lag before becoming searchable. Other common culprits include a missing or wrong-typed `embedding` array (length mismatch causes Atlas to skip indexing that document silently), an unindexed/mismatched filter field value, or `numCandidates` being too small.

## 10. How would you diagnose an empty result with a valid query vector?

**Answer**  
Work top-down: (1) confirm the index status is `READY` and matches the exact `index` name and `path`, (2) verify `len(queryVector)` equals `numDimensions` and contains finite floats, (3) run a normal `collection.find_one(filter)` to check that documents actually pass your filter with matching field types, and (4) temporarily drop the filter or raise `numCandidates` (or try `exact: true`) to isolate filtering from ANN recall.

## 11. How would you compare retrieval quality with a local exact index?

**Answer**  
Freeze the exact same document vectors, query vectors, similarity metric, and prefiltered document subset, then run both Atlas `$vectorSearch` (with chosen `numCandidates`) and brute-force exact search (`exact: true` in Atlas or local `faiss.IndexFlatIP`). Measure Recall@k (overlap between Atlas top-k and exact top-k IDs), score drift, and p50/p95 query latency to tune `numCandidates`.

## 12. How would you rebuild the search index after changing dimensions?

**Answer**  
Use a zero-downtime blue/green field migration: write the new embeddings into a fresh field (e.g., `embedding_v2`) alongside existing `embedding`, create a new versioned vector search index (`chunks_v2`) pointing at `embedding_v2` with the new `numDimensions`, wait until it reaches `READY`, verify recall on golden queries, switch application queries atomically, and only then drop the old index and field.

## 13. How can storing documents and vectors together simplify an application?

**Answer**  
Co-locating text, metadata, permissions, and embeddings inside MongoDB provides a single source of truth—so updates and deletes stay atomic with no dual-write drift between a primary database and a separate vector store. Queries return ready-to-prompt passages with provenance and tenant fields in one round-trip, simplifying backups, access control, and hybrid full-text (`$search`) pipelines.
