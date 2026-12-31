# MMR Retrieval — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does maximal marginal relevance try to balance?

**Answer**  
Maximal Marginal Relevance (MMR) balances **query relevance** against **novelty/diversity** relative to passages already selected. It optimizes the greedy objective `MMR(d) = λ × Sim(d, q) − (1 − λ) × max_{s ∈ S} Sim(d, s)`, where `q` is the query, `S` is the set of already chosen documents, and `λ ∈ [0, 1]` controls the tradeoff. This maximizes information coverage per context-window token.

## 2. How does MMR differ from returning the nearest k vectors?

**Answer**  
Standard top-k similarity search ranks every chunk strictly by its distance to the query, so near-duplicate paragraphs or overlapping chunks from one document frequently monopolize all `k` slots. MMR re-ranks candidates iteratively, penalizing any candidate highly similar to an already selected chunk so subsequent slots bring distinct facts, sections, or viewpoints.

## 3. How is the first result selected when there are no previously chosen passages?

**Answer**  
When the selected set `S` is empty, there is no redundancy penalty term (`max_{s ∈ S} Sim(d, s)` is undefined / skipped), so the standard initialization simply chooses the single candidate with the highest similarity to the query `q`. Diversity penalties only kick in starting from the second selected slot onward.

## 4. How does similarity to selected passages affect the next choice?

**Answer**  
For each remaining candidate `d`, MMR computes its **maximum** cosine similarity to any passage already in `S`, multiplied by `(1 − λ)`, and subtracts that penalty from its weighted query relevance `λ × Sim(d, q)`. Using the maximum (rather than the average) ensures that duplicating even one already-chosen passage heavily downgrades a candidate, pushing unique evidence upward.

## 5. How would you call `max_marginal_relevance_search(query=question, k=3, fetch_k=10, lambda_mult=0.5)` and inspect the returned documents?

**Answer**  
Call `max_marginal_relevance_search` with `fetch_k ≥ k` and iterate over the returned `Document` list to inspect source metadata and snippet content in selection order. Cap `k` and `fetch_k` to the store size on small test collections.

```python
docs = store.max_marginal_relevance_search(
    query=question,
    k=3,
    fetch_k=10,
    lambda_mult=0.5,
)
for rank, doc in enumerate(docs, start=1):
    print(f"[{rank}] source={doc.metadata.get('source')} | {doc.page_content[:90]}")
```

## 6. How do `k` and `fetch_k` affect different stages of selection?

**Answer**  
`fetch_k` defines the size of the initial candidate pool fetched by standard vector similarity (stage 1), while `k` limits how many diverse passages MMR greedily selects from that pool (stage 2). Always ensure `fetch_k ≥ k`: if `fetch_k == k`, MMR merely reorders the same candidates without adding any new sources; if `fetch_k` is too large, selection slows down and risks pulling off-topic chunks.

## 7. What does `lambda_mult` control and how would you compare values of 0.2 and 0.8?

**Answer**  
`lambda_mult` (`λ`) sets the weight placed on query relevance versus diversity. At `λ = 0.2` (diversity-heavy), redundancy is penalized 4× more strongly than relevance, pulling varied sections even if slightly less central; at `λ = 0.8` (relevance-heavy), scores stay close to pure top-k while trimming only blatant duplicates. Compare both on the same multi-part queries using unique source coverage, duplicate overlap, and downstream answer completeness.

## 8. What behavior would you expect at relevance weights zero and one?

**Answer**  
At `λ = 1`, the penalty term `(1 − λ) = 0` vanishes completely, so MMR reduces identically to standard top-k relevance search. At `λ = 0`, after picking the single most relevant first chunk, MMR ignores query similarity completely and chooses whichever remaining candidate in `fetch_k` is least similar to the already-selected set—which can inject irrelevant tail chunks if `fetch_k` is loose.

## 9. For a relevance weight of 0.6, which candidate wins if relevance and redundancy are (0.9,0.8) and (0.8,0.2) respectively?

**Answer**  
The second candidate wins. Using `MMR = λ × rel − (1 − λ) × red` with `λ = 0.6` and `1 − λ = 0.4`: Candidate A scores `0.6 × 0.9 − 0.4 × 0.8 = 0.54 − 0.32 = 0.22`, whereas Candidate B scores `0.6 × 0.8 − 0.4 × 0.2 = 0.48 − 0.08 = 0.40`. Despite slightly lower raw relevance, B's much lower redundancy makes it nearly twice as valuable marginally.

## 10. How can two overlapping chunks reduce useful page coverage?

**Answer**  
Sliding-window chunking with overlap intentionally repeats sentences across adjacent chunks so facts aren't split. However, under pure similarity search, both adjacent chunks match the query with nearly identical vectors and claim two of a small `k` budget (e.g., `k = 3`), crowding out a distinct page containing an exception, pricing tier, or second premise needed to answer accurately.

## 11. When can diversity exclude evidence needed for a precise answer?

**Answer**  
When a policy has tightly worded amendments, footnotes, or exceptions covering the same topic, two chunks can share high vector similarity yet carry opposite or complementary facts (e.g., general rule vs. California exception, or 2024 vs. 2025 limits). Aggressive MMR (low `λ`) can mistake that critical exception for a redundant duplicate and drop it from the context.

## 12. How would you configure `.as_retriever(search_type="mmr", search_kwargs=...)` to return four chunks from twelve candidates?

**Answer**  
Pass `search_type="mmr"` and specify `k=4`, `fetch_k=12`, and your chosen `lambda_mult` inside `search_kwargs`. Always validate `fetch_k ≥ k` so the selector has a meaningful candidate pool.

```python
retriever = store.as_retriever(
    search_type="mmr",
    search_kwargs={"k": 4, "fetch_k": 12, "lambda_mult": 0.5},
)
```

## 13. How would you invoke an MMR retriever and display the sources in returned order?

**Answer**  
Call `retriever.invoke(question)` and preserve the returned list order, because MMR places the highest-value selection first and subsequent diverse picks afterward. Guard against missing metadata keys with `.get()`.

```python
docs = retriever.invoke(question)
if not docs:
    print("No documents returned.")
for rank, doc in enumerate(docs, start=1):
    src = doc.metadata.get("source", "unknown")
    page = doc.metadata.get("page", "?")
    print(f"{rank}. {src} (p. {page})")
```

## 14. How would you compare repeated passages in ordinary similarity search and MMR for the same question?

**Answer**  
Fix the query set, embedding model, and `k`, run both `similarity_search` and `max_marginal_relevance_search`, and measure: (1) count of unique `source`/page IDs per query, (2) average pairwise cosine similarity (or Jaccard token overlap) among the `k` returned chunks, and (3) Recall@k over distinct gold evidence passages. Lower intra-list similarity paired with equal or higher gold coverage confirms useful deduplication.

## 15. How would you tune the weight using labeled multi-page questions?

**Answer**  
Sweep `λ` across a grid (e.g., `0.2, 0.4, 0.5, 0.6, 0.8, 1.0`) along with `fetch_k` multipliers (`2k–5k`) on a development set of multi-page questions where every required passage is labeled. Optimize for **all-evidence recall** (fraction of queries where all required passages appear in top-k) and downstream answer accuracy, then validate the winning `λ` on a held-out test split to avoid overfitting.

## 16. How would you measure additional latency from reranking?

**Answer**  
Run a warmed-up benchmark across identical queries comparing plain similarity search against MMR (and cross-encoder reranking if used) with fixed `k` and `fetch_k`, logging per-query elapsed time using `time.perf_counter()`. Report p50 (median), p95, and p99 latencies—not just means—plus the incremental millisecond overhead (`Δt = t_mmr − t_sim`) relative to total LLM generation latency.
