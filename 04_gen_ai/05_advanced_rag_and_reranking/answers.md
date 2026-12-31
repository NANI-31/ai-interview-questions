# Advanced RAG and Reranking — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is basic RAG in simple terms, and why not just ask the LLM directly?

**Answer**  
RAG stands for Retrieval-Augmented Generation, which is like giving an LLM an open-book exam instead of forcing it to answer from memory. Before replying, the system looks up relevant notes from your documents and pastes them into the prompt. Asking an LLM directly fails for private, brand-new, or company-specific facts and increases guessing.

## 2. What are the two main phases of a RAG pipeline (indexing vs. querying)?

**Answer**  
Indexing happens offline beforehand, like organizing books into a library: you load documents, split them into chunks, turn each chunk into searchable vectors or keywords, and store them in a database. Querying happens live when a user asks something: you search that store for the best chunks, add them to the prompt, and generate an answer.

## 3. What is chunking, and why do we split large PDFs into smaller pieces before storing them?

**Answer**  
Chunking means cutting a long document, like a 100-page employee handbook, into short passages of roughly one paragraph each. We do it because LLMs have limited prompt space, huge pages blur multiple unrelated topics into one vague vector, and searching smaller pieces lets the system hand over only the exact paragraph that answers the question.

## 4. What is chunk overlap, and why is a small overlap (such as 10–20%) useful?

**Answer**  
Chunk overlap means repeating the last few lines of one chunk at the start of the next, like overlapping photo strips in a panorama. Without overlap, a sentence or rule split right at a page cut loses half its meaning, such as separating a product name from its price. A 10–20% overlap keeps boundary context intact.

## 5. What is keyword search versus semantic (meaning-based) search in plain English?

**Answer**  
Keyword search matches exact words, like pressing Ctrl+F—great for product IDs, error codes, or names such as "ERR-404." Semantic search turns text into meaning vectors, so it finds related ideas even when the wording differs—for example, matching "laptop won't turn on" with "computer fails to power up." One catches exact terms; the other catches intent.

## 6. What is hybrid search in simple terms, and why does combining keyword and meaning search help?

**Answer**  
Hybrid search runs keyword search and semantic search side by side, then merges their top results into one list. Alone, semantic search can miss exact invoice numbers or acronyms, while keyword search misses paraphrases and synonyms. Combining both is like asking both a librarian who understands topics and a computer running exact Ctrl+F—you rarely miss the right page.

## 7. What is reranking in simple terms, using an everyday analogy?

**Answer**  
Reranking is a second, more careful sorting step after your initial search pulls a rough shortlist of candidate chunks. Imagine a recruiter quickly scanning 100 resumes with simple filters, then slowly reading the top 20 closely to pick the best 5 to interview. The reranker scores each query-and-chunk pair together so the strongest answers land first.

## 8. What does `top_k` mean in RAG, and what happens if `top_k` is too small or too large?

**Answer**  
`top_k` is simply how many matching chunks your search returns to feed into the LLM—for example, `top_k = 5` sends the five closest passages. If it is too small, like `1`, you risk missing the real answer spread across two chunks. If it is too large, like `50`, you add noise, slow responses, raise cost, and confuse the model.

## 9. What is retrieval precision versus retrieval recall in plain English?

**Answer**  
Suppose a folder holds 4 pages that truly answer your question, and your retriever returns 5 pages total—3 relevant and 2 irrelevant. Precision asks, "Of what I fetched, how much was actually useful?" (3 out of 5). Recall asks, "Of all the useful pages that existed, how many did I find?" (3 out of 4).

## 10. What happens in a RAG chatbot when the user asks something that is NOT in any uploaded document?

**Answer**  
If the question is outside the uploaded files, the retriever still grabs the least-bad chunks, which look vaguely related. Without guardrails, the LLM may guess from its general memory or invent an answer from those weak snippets. A good RAG chatbot checks relevance scores and instructs the model to say plainly, "I could not find this in the documents."

## 11. How do dense vector retrieval and sparse BM25 retrieval complement each other?

**Answer**  
Dense retrieval maps queries and chunks into semantic embeddings, excelling at paraphrases, synonyms, and conceptual similarity. Sparse BM25 scores exact lexical overlap weighted by inverse document frequency, excelling at error codes, SKUs, acronyms, and rare proper nouns. Running both in hybrid search captures semantic intent while preventing exact-match misses, raising overall recall across diverse enterprise queries.

## 12. How does Reciprocal Rank Fusion (RRF) combine rankings from hybrid search without score calibration?

**Answer**  
Dense cosine scores and unbounded BM25 scores live on incompatible scales, so averaging raw scores breaks across queries. RRF merges lists using only ordinal ranks via `score(d) = Σ 1 ÷ (k + rankᵢ(d))`, with `k = 60` typically smoothing top-rank dominance. Documents surfaced high by both retrievers jump ahead cleanly without per-query normalization.

```python
def rrf_fuse(rankings: list[list[str]], k: int = 60) -> list[tuple[str, float]]:
    scores: dict[str, float] = {}
    for ranked_ids in rankings:
        for rank, doc_id in enumerate(ranked_ids, start=1):
            scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (k + rank)
    return sorted(scores.items(), key=lambda item: item[1], reverse=True)
```

## 13. What is the difference between a bi-encoder and a cross-encoder, and what is the latency tradeoff in reranking?

**Answer**  
A bi-encoder embeds queries and documents independently into vectors, enabling precomputed offline indexing and millisecond approximate nearest-neighbor lookup at scale. A cross-encoder concatenates query and passage together so every token attends across both sides, yielding much sharper relevance scores. Because it cannot precompute document vectors, running a cross-encoder costs linear inference time per candidate pair.

## 14. When should you use a two-stage retrieve-then-rerank pipeline instead of direct vector search?

**Answer**  
Use retrieve-then-rerank when direct top-k search misses subtle distinctions—like negations, version numbers, or policy exceptions—yet you still need low latency over millions of documents. First pull a broad candidate pool (for example, `top_k = 50` to `100`) with fast hybrid retrieval, then rerank only those candidates with a cross-encoder to send the sharpest `3` to `8` passages to the LLM.

## 15. How do query rewriting, multi-query expansion, and HyDE improve recall on vague or mismatched queries?

**Answer**  
Query rewriting turns conversational follow-ups into standalone, keyword-rich search queries using chat history. Multi-query expansion generates several phrasings of one question, runs parallel searches, and merges results with RRF to widen recall. HyDE (Hypothetical Document Embeddings) asks the LLM to draft a fake answer first, then embeds that answer so the vector matches document-style prose instead of short questions.

## 16. When does HyDE hurt retrieval quality compared to embedding the original query?

**Answer**  
HyDE hurts when the LLM lacks domain knowledge and hallucinates wrong terminology, entity names, or numbers, pulling retrieval toward irrelevant clusters. It also degrades performance on exact identifier lookups (SKUs, clause numbers, stack traces) and adds an extra LLM call of latency and token cost before search even begins. Gate HyDE behind ambiguity checks or reserve it for conceptual questions.

## 17. How does parent-document (small-to-big) chunking balance retrieval precision with generation context?

**Answer**  
Small chunks (`128` to `256` tokens) produce focused embeddings that match specific questions accurately, while larger parent blocks (`800` to `1500` tokens) preserve surrounding tables, caveats, and definitions needed for faithful answers. Index child chunks with a `parent_id` pointer, retrieve by child similarity, then deduplicate and return the full parent blocks to the LLM.

```python
def expand_to_parents(child_hits: list[dict], parents: dict[str, str], limit: int = 5) -> list[str]:
    seen, contexts = set(), []
    for hit in child_hits:
        pid = hit["parent_id"]
        if pid not in seen and pid in parents:
            seen.add(pid)
            contexts.append(parents[pid])
        if len(contexts) >= limit:
            break
    return contexts
```

## 18. What is contextual retrieval (contextual chunk headers), and why does it reduce orphaned-chunk errors?

**Answer**  
Splitting a document leaves pronouns, dates, and company names stripped from individual chunks, creating orphaned text like "revenue grew 12% YoY" with no subject. Contextual retrieval prepends a concise header—either structured metadata or a short LLM-generated summary of document, section, and timeframe—before embedding and BM25 indexing. That restores local identity so retrieval matches entity- and period-specific queries.

```python
def prepend_context_header(doc_title: str, section: str, summary: str, chunk: str) -> str:
    return f"Document: {doc_title} | Section: {section}\nContext: {summary}\n\n{chunk}"
```

## 19. How do semantic chunking and fixed-size recursive chunking compare in quality, cost, and predictability?

**Answer**  
Fixed-size recursive chunking splits along paragraph, line, and sentence boundaries using token caps plus small overlap, offering predictable sizes, zero embedding overhead, and fast ingestion. Semantic chunking embeds sentences and splits where cosine similarity drops below a threshold, keeping topic shifts cleaner. However, it costs more at indexing time, creates uneven chunk sizes, and often shows modest gains over well-tuned recursive chunking.

## 20. What causes the lost-in-the-middle problem, and how do reranking and context ordering mitigate it?

**Answer**  
Attention patterns in many LLMs create a U-shaped recall curve: facts placed at the very start or end of a long prompt are used reliably, while passages buried in the middle get overlooked. Mitigate it by tightening candidate counts via cross-encoder reranking, dropping redundant chunks, and reordering survivors so the highest-relevance passages sit first and last instead of strictly descending.

```python
def sandwich_reorder(docs: list[str]) -> list[str]:
    front = docs[0::2]
    back = list(reversed(docs[1::2]))
    return front + back
```

## 21. What are the primary causes of hallucinations in a RAG pipeline, and which grounded mitigations address each?

**Answer**  
RAG hallucinations stem from four causes: missing evidence from poor retrieval, conflicting or stale chunks, parametric memory overriding weak context, and over-extrapolation beyond retrieved facts. Counter them by improving hybrid recall, attaching timestamps to resolve version conflicts, prompting strict abstention when evidence is absent, requiring inline source citations, and validating claims with post-generation faithfulness checks.

## 22. How do you handle document freshness, incremental re-indexing, and deletions without leaving stale tombstones in a vector store?

**Answer**  
Assign every source document a stable `doc_id` and compute a content hash on ingestion. During sync jobs, skip unchanged hashes, atomically upsert new or modified chunks, and delete both orphaned chunks from shortened docs and removed `doc_id` entries across vector and BM25 indexes together. Track schema and embedding-model versions so index migrations happen cleanly via blue-green swaps.

```python
def diff_docs(current_hashes: dict[str, str], indexed_hashes: dict[str, str]) -> tuple[list[str], list[str]]:
    to_upsert = [doc_id for doc_id, h in current_hashes.items() if indexed_hashes.get(doc_id) != h]
    to_delete = [doc_id for doc_id in indexed_hashes if doc_id not in current_hashes]
    return to_upsert, to_delete
```

## 23. How does multi-hop RAG solve questions that require chaining facts across multiple documents?

**Answer**  
Single-shot retrieval fails when answering requires bridge entities—for example, finding which vendor owns a product before looking up that vendor's SLA. Multi-hop RAG decomposes the question into sub-queries, retrieves initial facts, extracts the intermediate entity, and runs follow-up searches iteratively before synthesizing one grounded answer. Cap hop depth (`≤ 3`) and deduplicate evidence to bound latency and drift.

## 24. What is GraphRAG, and when does a knowledge graph justify its indexing overhead over standard vector RAG?

**Answer**  
GraphRAG extracts entities, relationships, and community summaries into a knowledge graph during indexing so queries can traverse multi-hop links or summarize global themes across an entire corpus. Unlike flat vector search, it excels at questions like "which themes connect all incident reports this quarter?" Because LLM entity extraction is expensive and fragile, use it only when relational or corpus-wide reasoning beats hybrid RAG.

## 25. What are the risks and strategies for caching retrieval results and LLM answers in production RAG?

**Answer**  
Caching cuts latency and cost, but exact or semantic cache hits risk leaking data across users or serving stale answers after document updates. Always scope cache keys by tenant, user permissions, index version, and normalized query text. Prefer caching embeddings and retrieval lists with short TTLs or event-driven invalidation, and apply tighter similarity thresholds (`≥ 0.95`) before reusing full generated answers.

```python
import hashlib

def retrieval_cache_key(tenant_id: str, acl_group: str, index_ver: str, query: str) -> str:
    norm = " ".join(query.lower().split())
    raw = f"{tenant_id}|{acl_group}|{index_ver}|{norm}"
    return hashlib.sha256(raw.encode("utf-8")).hexdigest()
```

## 26. How do you evaluate retrieval errors separately from generation errors using offline metrics?

**Answer**  
Build a golden dataset of question, gold-chunk-ID, and reference-answer triples. Score retrieval first with `Recall@k`, `MRR`, and `NDCG@k` to verify whether supporting passages enter the prompt and rank near the top. Score generation separately—feeding both retrieved and gold contexts—using faithfulness, answer correctness, and abstention accuracy. Comparing those runs isolates search failures from prompt or reasoning errors.

```python
def recall_and_mrr(retrieved_ids: list[str], gold_ids: set[str], k: int = 5) -> tuple[float, float]:
    top_k = retrieved_ids[:k]
    recall = len(set(top_k) & gold_ids) / len(gold_ids) if gold_ids else 0.0
    mrr = next((1.0 / rank for rank, doc_id in enumerate(top_k, 1) if doc_id in gold_ids), 0.0)
    return recall, mrr
```

## 27. How do you choose `top_k` for initial retrieval and the final cutoff after cross-encoder reranking?

**Answer**  
Set initial retrieval `top_k` high enough (`30` to `100`) to maximize `Recall@k` on your evaluation set before latency or memory budgets tighten. Then tune the post-rerank cutoff (`top_n`, often `3` to `8`) plus a minimum cross-encoder score threshold to discard noisy tail chunks. Plot answer faithfulness against token cost across cutoffs and pick the knee of the curve.

## 28. How do you tune a RAG pipeline's citation verification step so every generated claim maps to a retrieved span?

**Answer**  
Force structured generation that attaches bracketed passage IDs to each atomic claim, then run a lightweight NLI verifier or small judge model checking whether the cited span entails that claim. Flag or strip unsupported sentences, log ungrounded rates per prompt version, and return an explicit refusal when core claims lack support. Keep verification deterministic and low-latency for user-facing paths.
