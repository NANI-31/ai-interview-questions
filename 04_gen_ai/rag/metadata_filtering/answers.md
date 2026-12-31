# Metadata Filtering — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Which document attributes belong in retrieval metadata?

**Answer**  
Store structured, filterable provenance and eligibility fields: `doc_id`, `source`/`title`, `page`, `chunk_index`, `category`, `product`, `version`, `effective_date`, `status` (active/superseded), and authorization fields like `tenant_id` or `access_role`. Keep values flat and strongly typed (strings, numbers, booleans) rather than nested objects so vector stores can filter efficiently and enforce tenant boundaries accurately.

## 2. How would you store a source name, category and page number in a LangChain Document?

**Answer**  
Pass the searchable passage in `page_content` and a flat dictionary of consistently typed attributes in `metadata` when constructing each `Document`. Normalizing string casing and integer types at construction prevents subtle filter misses later.

```python
from langchain_core.documents import Document

doc = Document(
    page_content=text.strip(),
    metadata={
        "source": name.strip(),
        "category": category.strip().lower(),
        "page": int(page),
    },
)
```

## 3. How would you filter an FAQ search to a single product category?

**Answer**  
Pass an exact metadata filter (such as `filter={"category": "billing"}` in LangChain or `where={"category": "billing"}` in Chroma) into the vector search call, then assert in tests that every returned document matches the requested category. Normalize both indexed category tags and user filter inputs to the same canonical casing.

```python
hits = store.similarity_search(
    query=question,
    k=3,
    filter={"category": category.strip().lower()},
)
assert all(d.metadata.get("category") == category.strip().lower() for d in hits)
```

## 4. What would you check if a filter for `"Refund"` returns no documents tagged `"refund"`?

**Answer**  
Check case sensitivity first—most vector databases perform exact string equality, so `"Refund" ≠ "refund"`. Also inspect stored metadata values for stray leading/trailing whitespace, pluralization (`"refunds"`), hidden Unicode characters, or a typo in the field name (`"catagory"` vs. `"category"`). Enforce lowercase enum normalization at both ingestion and query time to eliminate this class of bug.

## 5. What happens when a year is stored as text but compared as a number?

**Answer**  
In strictly typed metadata stores (Chroma, MongoDB, Qdrant, Pinecone), comparing string `"2025"` against integer `2025`—or applying range operators like `$gte: 2024`—silently matches zero documents or raises a type error. Even lexical string comparisons misbehave on numeric bounds (`"9" > "10"`). Validate and cast numeric and date fields to consistent types via a schema during ingestion.

## 6. How would you keep the same source label on all chunks from one input file?

**Answer**  
Attach the file-level provenance dictionary (`source`, `doc_id`, `version`, `category`) once at load time before chunking, so splitters automatically copy those attributes onto every child chunk. Then append chunk-specific fields (`chunk_index`, `page`, `char_start`) to each child without mutating the shared base dictionary.

## 7. How would you use `similarity_search` with a metadata filter to look for a particular table description?

**Answer**  
Supply the table identifier in `filter` alongside the query and `k` (plus a larger `fetch_k` for post-filtered stores like LangChain FAISS). Handle an empty result explicitly if no table matches the filter.

```python
hits = store.similarity_search(
    query=question,
    k=3,
    filter={"table": table_name.strip().lower()},
)
if not hits:
    print(f"No chunks matched table={table_name!r}")
```

## 8. How does a filter differ from appending the desired category to the query text?

**Answer**  
A metadata filter enforces a hard boolean eligibility constraint: unauthorized, obsolete, or wrong-category chunks are mathematically excluded regardless of how similar their wording is. Appending a category word to the query text only nudges semantic ranking softly, so a strongly worded chunk from the wrong category or tenant can still leak into top-k. Never rely on prompt/query wording for security or version boundaries.

## 9. How do prefiltering and postfiltering affect candidate selection?

**Answer**  
Prefiltering removes ineligible records **before** (or during) approximate nearest-neighbor traversal, guaranteeing that top-k contains only valid matches and preserving high recall even on selective filters (e.g., 1% of the corpus). Postfiltering searches the unfiltered index for `fetch_k` candidates first and discards ineligible ones afterward—which is faster to implement but can silently return fewer than `k` (or zero) results when matching chunks fall outside `fetch_k`.

## 10. Why can filtering the top five matches return fewer authorized results than expected?

**Answer**  
With postfiltering, if the top five unfiltered neighbors belong mostly to another tenant, obsolete policy version, or restricted department, removing them leaves only one or two eligible passages—even when dozens of valid matches sit at ranks 6–50. The fix is native prefiltering (preferred) or over-fetching a larger candidate pool before filtering while still never relaxing authorization constraints.

## 11. How would you test a filter where no records match?

**Answer**  
Execute a query with a valid embedding and a filter referencing a guaranteed-absent category or tenant ID, and assert that the retriever returns `[]` cleanly (no exceptions, no fallback to unfiltered records). Also verify the downstream generator emits its proper insufficient-evidence abstention rather than answering from unrelated documents.

## 12. How would you compare the returned sources before and after adding a filter?

**Answer**  
Run the exact same query text, embedding, and `k` twice—once unfiltered and once with the filter—and inspect side-by-side IDs, source metadata, scores, ranks, and result counts. Verify that every post-filter item satisfies the predicate, previously out-of-scope sources disappear, and expected in-scope sources either remain or move up in rank.

## 13. How could you determine whether a missing passage was excluded by the filter or ranked below the requested k?

**Answer**  
First fetch the target passage directly by ID and inspect whether its metadata actually satisfies every filter condition (checking casing, types, and field names). If it passes, rerun the query with the same filter and a much larger `k` (or score that single chunk directly): appearing at rank 12 proves a ranking/depth issue, whereas never appearing points to an index lag, missing vector, or postfilter `fetch_k` cutoff.
