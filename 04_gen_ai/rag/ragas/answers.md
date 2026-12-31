# RAGAS — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Which parts of a RAG pipeline can you evaluate with RAGAS?

**Answer**  
RAGAS evaluates **both** retrieval quality (via `context_precision` and `context_recall`) and generation quality (via `faithfulness` and `answer_relevancy`), pinpointing whether errors come from missing/noisy evidence or from hallucinated/off-topic generation. It uses LLM-as-a-judge decomposition and embedding similarity rather than brittle exact-string overlap like BLEU or ROUGE.

## 2. What information would you collect for each question before calling `ragas.evaluate`?

**Answer**  
For every evaluation item, log four aligned fields from a single pipeline run: the original `question`, the actual generated `answer`, the exact ordered list of retrieved passage strings (`contexts`) passed into the prompt, and a human-verified `ground_truth` reference answer (required for reference-based metrics like `context_recall`). Keep metadata like `row_id` and `doc_type` alongside for error slicing.

## 3. How do the original question, generated answer, retrieved contexts and reference answer differ?

**Answer**  
The `question` is the user's input query; `contexts` are the exact passages the retriever fetched and sent to the LLM; `answer` is the model's generated reply; and `ground_truth` is the curated, verified target answer representing what the system *should* say. Confusing `ground_truth` with `contexts` breaks both faithfulness and recall attribution.

## 4. Why should each answer stay paired with the passages actually supplied to the model?

**Answer**  
Faithfulness measures whether the answer follows from what the generator **actually saw**, not what lives somewhere in the database or what a later retrieval run returns. Re-running retrieval separately after generation introduces index/non-determinism drift, falsely accusing the LLM of hallucinating facts it did see—or excusing hallucinations that weren't in its prompt.

## 5. How would you prepare evaluation rows with `Dataset.from_dict` using the fields from your course notebook?

**Answer**  
Pass equal-length lists for `question`, `answer`, `contexts` (a `list[list[str]]`, one passage list per question), and `ground_truth` into Hugging Face `Dataset.from_dict`. Validate types and lengths first so empty answers or flat string contexts don't silently fail metric calls.

```python
from datasets import Dataset

assert len(questions) == len(answers) == len(contexts) == len(references)
assert all(isinstance(c, list) and all(isinstance(p, str) for p in c) for c in contexts)

eval_dataset = Dataset.from_dict({
    "question": questions,
    "answer": answers,
    "contexts": contexts,
    "ground_truth": references,
})
```

## 6. What does `faithfulness` measure about a generated answer?

**Answer**  
`faithfulness` measures factual grounding in the retrieved context on a `[0, 1]` scale. The judge decomposes the generated answer into atomic claims and checks each against `contexts`: `faithfulness = supported_claims ÷ total_claims`. A score of `1.0` means every claim is entailed by the supplied passages; values below `1.0` flag hallucinations or unsupported extrapolations.

## 7. How can an answer be faithful to a passage but fail to address the user's question?

**Answer**  
Faithfulness checks entailment strictly against `contexts`, ignoring the user's intent. If the retriever accidentally returns the shipping policy when the user asked about refunds, and the LLM faithfully paraphrases "Standard shipping takes 5–7 business days," `faithfulness` scores `1.0` even though the response completely fails to help the user. That is why faithfulness must be paired with `answer_relevancy`.

## 8. What does `answer_relevancy` tell you when a response is fluent but unrelated?

**Answer**  
`answer_relevancy` generates hypothetical questions that the actual answer would plausibly answer, embeds them alongside the original `question`, and averages their cosine similarity: `mean(cos(e(q), e(qᵢ)))`. A polished, grammatical refusal or off-topic summary produces very different reverse-engineered questions, yielding a low score even when fluency and faithfulness look high.

## 9. How does `context_precision` reflect the placement of useful passages in the results?

**Answer**  
`context_precision` is a rank-aware metric (mean Precision@k across relevant retrieved positions): `Σ_{k=1..K} (Precision@k × v_k) ÷ total_relevant_in_top_K`, where `v_k ∈ {0, 1}` indicates whether chunk `k` is useful for the reference answer. Placing relevant chunks at ranks 1–2 yields a much higher score than burying them at ranks 4–5 behind irrelevant distractors.

## 10. What does `context_recall` reveal when a reference answer requires two facts but only one is retrieved?

**Answer**  
`context_recall` decomposes the `ground_truth` reference answer into atomic statements and measures the fraction attributable to `contexts`: `context_recall = attributed_reference_statements ÷ total_reference_statements`. When a reference needs two facts and only one appears in `contexts`, recall drops to `0.50`—exposing an incomplete retrieval, chunking split, or too-small `k`.

## 11. How would you interpret high context recall and low context precision?

**Answer**  
High `context_recall` with low `context_precision` means the retriever **found** the necessary evidence, but polluted the prompt with irrelevant chunks or ranked noisy passages ahead of the true answer. Common fixes include lowering `k`, adding metadata prefiltering, tuning chunk size, or inserting a cross-encoder reranker to push relevant chunks to the top.

## 12. Which stage would you inspect if the context contains the right facts but the model invents an additional condition?

**Answer**  
Because `context_recall` is already satisfied, inspect the **generation stage**—specifically the system prompt's grounding rules, temperature/decoding settings, conflicting instructions, and context clutter that might distract attention. Also verify whether the judge LLM misread a subtle exception in the context before blaming the generator model.

## 13. How would you pass the four course metrics to `ragas.evaluate` in a notebook?

**Answer**  
Pass the prepared `Dataset`, the list of four metric objects, and explicit `llm` (judge) and `embeddings` instances to `ragas.evaluate`. Setting them explicitly ensures reproducibility and prevents RAGAS from silently defaulting to a missing API key or wrong model.

```python
from ragas import evaluate
from ragas.metrics import (
    answer_relevancy,
    context_precision,
    context_recall,
    faithfulness,
)

result = evaluate(
    dataset=eval_dataset,
    metrics=[faithfulness, answer_relevancy, context_precision, context_recall],
    llm=judge_llm,
    embeddings=eval_embeddings,
)
df = result.to_pandas()
```

## 14. What roles do the evaluation language model and embeddings play in the scoring process?

**Answer**  
The judge `llm` handles semantic reasoning steps: decomposing answers and references into atomic claims, checking entailment for `faithfulness` and `context_recall`, judging chunk usefulness for `context_precision`, and reverse-generating questions for `answer_relevancy`. The `embeddings` model computes cosine similarities between the original and reverse-generated questions inside `answer_relevancy`.

## 15. How would you examine individual evaluation rows before trusting an average score?

**Answer**  
Convert the evaluation output to a DataFrame via `result.to_pandas()`, inspect score distributions (min, median, p10, NaN count), and sort ascending by each metric to inspect the worst rows side-by-side (`question`, `ground_truth`, `answer`, `contexts`). Averages routinely mask bimodal failure modes—like perfect easy FAQs hiding 0.0 scores on multi-hop questions.

## 16. What would you check if a metric returned missing values for several questions?

**Answer**  
First check row inputs for empty strings, malformed `contexts` (flat string instead of list), or missing `ground_truth` on reference-dependent metrics. Next inspect judge LLM errors: malformed JSON outputs, context-window overflows, HTTP 429 rate limits, or timeouts. Enable per-row error logging or lower concurrency (`RunConfig(max_workers=...)`) and rerun failed rows to confirm stability.

## 17. How would you compare two chunk sizes using the same questions, references and evaluation settings?

**Answer**  
Hold the documents, embedding model, `k` (or token budget), generator prompt, judge LLM, and reference answers strictly constant while rebuilding two separate indexes (e.g., 300 vs. 800 tokens). Compute **paired per-question score deltas** (`Δ = score_B − score_A`) across all four RAGAS metrics, plus latency and total context tokens, so a small overall gain doesn't hide regressions on specific query types.

## 18. Why should you review low-scoring examples manually before changing the retriever?

**Answer**  
RAGAS relies on an LLM judge and human-written references, so a low score does not automatically indicate a retriever bug. Manual inspection often uncovers noisy or outdated `ground_truth` references, over-strict judge entailment errors, phrasing-induced generation slips, or unanswerable test queries. Auditing 10–20 low-scoring rows prevents spending weeks optimizing the wrong pipeline stage.
