# Retrieval Evaluation — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes a document relevant to a query?

**Answer**  
A document is relevant if it supplies concrete evidence required to answer the user's actual question accurately—including essential conditions, dates, units, exceptions, and scope qualifiers. Mere keyword overlap or sharing the same broad topic (for instance, returning an archived 2022 policy or a different subscription tier) does not make a passage truly relevant evidence.

## 2. How would you label the expected source passage for a set of FAQ questions?

**Answer**  
Before running any retriever (to prevent confirmation bias), record each question alongside a list of acceptable gold `doc_id`/`chunk_id` (or `source + page`) values and a verbatim supporting text snippet. Distinguish single-source questions from multi-hop questions requiring *all* listed sources, and mark unanswerable questions explicitly as `expected_ids = []`.

## 3. How would you track whether the correct source appeared among the first three results?

**Answer**  
Compute **Hit Rate@3** (also called Recall@3 when there is one gold source): for each answerable query, record `1` if at least one gold ID appears in `retrieved_ids[:3]` else `0`, then average across queries. Also track **MRR** (`mean(1 ÷ rank_of_first_relevant)`, or `0` if missed) to reward ranking the hit at position 1 over position 3.

```python
def hit_and_mrr_at_k(expected: list[set[str]], retrieved: list[list[str]], k: int = 3) -> tuple[float, float]:
    hits, rrs = [], []
    for gold, preds in zip(expected, retrieved):
        if not gold:
            continue  # evaluate unanswerable queries separately
        top_k = preds[:k]
        hits.append(1.0 if any(pid in gold for pid in top_k) else 0.0)
        rr = next((1.0 / rank for rank, pid in enumerate(top_k, start=1) if pid in gold), 0.0)
        rrs.append(rr)
    n = len(hits)
    return (sum(hits) / n if n else 0.0), (sum(rrs) / n if n else 0.0)
```

## 4. How would you compare retrieval performance before and after changing chunk overlap?

**Answer**  
Rebuild both indexes from the identical source corpus using the same embedding model, `k`, and metadata schema while changing only chunk overlap. Evaluate on the same labeled question set, comparing **source/page-level Recall@k**, **MRR**, **chunk count / storage size**, and **duplicate-passage rate** (overlapping chunks crowding out distinct pages).

## 5. How would you decide whether an incorrect response came from irrelevant context or a generation error?

**Answer**  
Run a two-step oracle check: first inspect the actual `contexts` supplied to the LLM—if the gold fact is missing or truncated, the failure is in ingestion/chunking/retrieval. Second, rerun generation with **oracle gold context** injected directly; if the model now answers accurately, retrieval was at fault, whereas if it still fails, generation or prompt instructions are to blame.

## 6. What is the difference between retrieving all necessary evidence and ranking the most useful evidence first?

**Answer**  
**Recall@k** measures *coverage*—whether all required evidence appears anywhere inside the top-k cutoff regardless of order. **Ranking metrics** like **MRR** and **NDCG@k** (`DCG@k ÷ IDCG@k`, where `DCG@k = Σ (2^(relᵢ) − 1) ÷ log₂(i + 1)`) also reward placing the most relevant evidence at ranks 1–2, which matters directly for small `k` and LLM "lost-in-the-middle" sensitivity.

## 7. How do duplicate chunks from one page affect page-level scoring?

**Answer**  
Counting raw chunk matches inflates apparent precision when three overlapping chunks from the same relevant page all match the query—rewarding redundancy over coverage. Deduplicate retrieved IDs at the evaluation unit (e.g., unique `(doc_id, page)` pairs) before computing Recall@k or Precision@k, while separately tracking the duplicate ratio as a context-efficiency diagnostic.

## 8. What should happen when a query has no relevant document in the corpus?

**Answer**  
Tag the query as `unanswerable` (empty gold set) and evaluate it separately from Recall@k on answerable queries—otherwise division by zero or fake hits distort metrics. For unanswerables, measure **score threshold rejection rate** (retriever returning empty or low-confidence results) and **correct abstention rate** (generator refusing cleanly without fabricating claims).

## 9. How would you compare two retrievers fairly on the same questions?

**Answer**  
Lock every confounding variable: identical corpus documents and version, identical train/eval question split, identical gold relevance labels, identical `k` (or equal token budget if chunk sizes differ), and identical scoring code and deduplication rules. Log paired per-query differences and p50/p95 latency so you can see both overall gains and worst-case regressions.

## 10. How would you avoid tuning and reporting on the same small set?

**Answer**  
Split your labeled questions into a **development (tuning) split**—used to pick chunk size, `k`, `lambda_mult`, thresholds, and prompts—and a strictly untouched **held-out test split** evaluated only once for final reporting. On small datasets where one split is noisy, use k-fold cross-validation by document or query cluster and disclose uncertainty clearly.

## 11. How would you diagnose quality loss for a single document type?

**Answer**  
Slice Recall@k and MRR by metadata `doc_type` (e.g., PDFs with tables, scanned invoices, Markdown, HTML, CSV) to isolate the lagging format. Then trace a few failing queries from raw file → extracted text → chunks → metadata filters → ranks: PDF table flattening, OCR glitches, bad heading splits, or missing metadata fields are the most frequent culprits.

## 12. How would you report the number of relevant passages found for each question alongside the final answer?

**Answer**  
Build a per-query evaluation table recording `question`, `expected_ids`, `retrieved_ids`, `n_relevant_in_top_k` (`len(set(top_k) & gold)`), `total_expected` (`len(gold)`), `recall_at_k`, `answer`, and `faithfulness_flag`. Presenting both counts (`2/2` vs. `1/2` evidence found) alongside the reply immediately highlights lucky guesses versus genuinely supported answers.

## 13. How would you inspect failures where the retrieved passages were on topic but missed a required detail?

**Answer**  
Pinpoint the exact missing fact inside the gold source text, then check three places: (1) adjacent chunks before/after the retrieved chunk (split-boundary truncation), (2) rank positions beyond `k` up to `k=20` (ranking/embedding weakness), and (3) whether the detail sits inside a table, footnote, or image lost during extraction. Fix the specific stage exposed by that check.
