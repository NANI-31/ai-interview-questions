# RAG — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What problem does retrieval-augmented generation address?

**Answer**  
RAG grounds LLM outputs in external evidence retrieved at answer time, solving knowledge cutoffs, lack of access to private data, and unsupported hallucinations. Rather than relying solely on parametric memory or costly fine-tuning, it separates knowledge storage from language generation. For example, updating a company refund policy only requires re-indexing that document instead of retraining the model.

## 2. Which steps happen during indexing and which happen at query time?

**Answer**  
Indexing runs offline to ingest, clean, chunk, embed, and store documents alongside source metadata in a searchable index. Query time runs online per user request: rewrite or normalize the question, embed it with the same model, retrieve top-k passages, and prompt the LLM to answer from them. A common pitfall is switching embedding models at query time without re-indexing, which breaks vector space alignment.

## 3. How do retrieved passages enter a model request?

**Answer**  
Retrieved passages are serialized into a labeled context section inside the user or system prompt alongside the question and explicit grounding rules. Assigning bracketed IDs (such as `[1]`, `[2]`) and source metadata lets the model attribute each claim cleanly. Avoid pasting raw unseparated text, because clear delimiters help prevent instruction confusion and prompt injection from untrusted documents.

## 4. How does RAG differ from pasting a whole document into a prompt?

**Answer**  
RAG dynamically selects only the most relevant chunks instead of sending the entire corpus, reducing token cost, latency, and "lost-in-the-middle" distraction across long contexts. The tradeoff is retrieval risk: if the right passage is missed during search, the model cannot answer even if the fact exists in the corpus. Full-document stuffing still works better for small, single-file tasks needing exhaustive synthesis.

## 5. When can keyword search outperform semantic search?

**Answer**  
Keyword search (such as BM25 or exact term matching) outperforms dense semantic search on exact identifiers, error codes, SKUs, acronyms, and rare proper nouns. Dense embeddings compress words into general concepts and can map distinct codes like `ERR-4012` and `ERR-4019` dangerously close together. Combining both via hybrid search typically delivers stronger recall across diverse queries.

## 6. How would you build a small FAQ knowledge base from a CSV with question and answer columns?

**Answer**  
Read the CSV, validate and strip empty rows, combine each question-answer pair into one self-contained text with stable IDs and metadata, then index it. Keeping the pair together ensures retrieval matches how users phrase questions while supplying the full answer.

```python
import csv

def load_faq_records(path: str) -> list[dict]:
    records = []
    with open(path, newline="", encoding="utf-8") as f:
        for i, row in enumerate(csv.DictReader(f), start=1):
            q = (row.get("question") or "").strip()
            a = (row.get("answer") or "").strip()
            if not q or not a:
                continue  # skip incomplete rows
            records.append({
                "id": f"faq-{row.get('id') or i}",
                "text": f"Q: {q}\nA: {a}",
                "metadata": {"source": path, "row": i, "question": q},
            })
    return records
```

## 7. How do you decide whether a CSV row should be one document or several chunks?

**Answer**  
Keep a short, single-topic FAQ row as one document so the question and its qualifiers stay inseparable during retrieval. Split a row into multiple chunks only when it contains long, independent sections or exceeds the embedding model's token limit—otherwise unrelated topics dilute the vector representation. Whenever splitting, copy the row ID and header metadata onto every child chunk.

## 8. What makes a chunk useful as evidence?

**Answer**  
A useful chunk is self-contained, coherent, and carries the core fact alongside its conditions, exceptions, and identifiable source metadata. Losing a nearby qualifier—such as "applies only to annual plans"—turns a technically accurate sentence into misleading evidence. Preserving section headings and short overlaps prevents facts from being severed from their subject or scope.

## 9. How does the retrieval depth affect context quality?

**Answer**  
Increasing `k` improves recall by giving the generator more chances to see the answer, but lowers precision by adding tokens, latency, and loosely related passages. Too small a `k` drops vital evidence on multi-part questions; too large a `k` crowds the context window and dilutes attention. Tune `k` against Recall@k and downstream faithfulness, or fetch broadly and rerank down to a tight top-k.

## 10. Why can retrieving more text make an answer worse?

**Answer**  
Extra passages introduce redundant phrasing, obsolete versions, and distracting near-matches that compete for the model's attention. Long, noisy prompts increase "lost-in-the-middle" failures where the model overlooks the true answer buried between irrelevant chunks, and they raise cost and latency. For example, pulling five old policy memos alongside the current one often causes the LLM to blend conflicting rules.

## 11. What should a `retrieve_context(question, k)` function return?

**Answer**  
Return an ordered list of up to `k` structured records containing chunk ID, text, similarity/relevance score, and source metadata (file, page, version)—or an empty list if nothing meets the threshold. Returning plain strings loses traceability and makes downstream deduplication, threshold gating, and citation verification impossible. Consistent structured output also simplifies swapping vector stores or adding a reranker later.

```python
from dataclasses import dataclass

@dataclass
class RetrievedChunk:
    id: str
    text: str
    score: float
    metadata: dict
```

## 12. How would you turn retrieved text strings into a numbered context block with Python?

**Answer**  
Filter out blank entries and join the remaining passages with 1-based bracketed labels so the model can cite exact passage numbers unambiguously. Returning an explicit sentinel string when the list is empty avoids sending a misleading blank context block.

```python
def format_context(texts: list[str]) -> str:
    cleaned = [t.strip() for t in texts if t and t.strip()]
    if not cleaned:
        return "No relevant context retrieved."
    return "\n\n".join(f"[{i}] {text}" for i, text in enumerate(cleaned, start=1))
```

## 13. How would you build a grounded prompt containing the question, context and a rule for missing evidence?

**Answer**  
Separate instructions, retrieved evidence, and the user question with clear delimiters, require inline citations tied to chunk IDs, and specify an exact fallback phrase when evidence is missing. Treating context as untrusted data also reduces prompt-injection risk.

```python
def build_grounded_prompt(question: str, chunks: list[dict]) -> list[tuple[str, str]]:
    context = "\n\n".join(
        f"[{i}] (source: {c.get('source', 'unknown')}) {c['text'].strip()}"
        for i, c in enumerate(chunks, start=1)
        if c.get("text", "").strip()
    ) or "None."
    system = (
        "Answer ONLY using the provided context passages. "
        "Cite supporting passages like [1]. "
        "If the context does not contain enough evidence, reply exactly: "
        "'I do not have enough information in the provided sources to answer this.'"
    )
    user = f"<context>\n{context}\n</context>\n\nQuestion: {question.strip()}"
    return [("system", system), ("human", user)]
```

## 14. How would you pass a formatted prompt to `llm.invoke` and read the generated answer?

**Answer**  
Pass the formatted message list directly to `llm.invoke()` and safely extract the text from `.content`. Guarding against empty responses or non-string content blocks (common in multimodal or tool-calling models) keeps downstream formatting reliable.

```python
messages = build_grounded_prompt(question, chunks)
response = llm.invoke(messages)
content = response.content
if isinstance(content, list):
    answer = "".join(part.get("text", "") if isinstance(part, dict) else str(part) for part in content)
else:
    answer = str(content or "")
answer = answer.strip()
```

## 15. How would you compare a grounded and an ungrounded response to the same policy question?

**Answer**  
Hold the question, model, temperature, and decoding parameters fixed while toggling only the retrieved context block. Score both responses on factual accuracy against the source policy, citation correctness, unsupported claims (hallucinations), and proper abstention when facts are missing. Running this across a curated set reveals whether RAG actually improves grounding or merely repeats parametric guesses.

## 16. How would you handle a follow-up question that omits the subject?

**Answer**  
Rewrite the follow-up into a standalone query using the recent conversation history before embedding and retrieving—for example, turning "What about contractors?" into "What is the parental leave policy for contractors?" If multiple prior subjects could match, ask a concise clarifying question instead of guessing. Always display or log the rewritten query so retrieval bugs remain debuggable.

## 17. How would you answer a question needing evidence from two documents?

**Answer**  
Decompose the question into targeted sub-queries (or run iterative retrieval) so each document's evidence enters the context rather than letting one document fill all top-k slots. Synthesize the answer by explicitly linking each premise to its corresponding source citation, and state clearly if only one half of the evidence was found instead of filling the gap by assumption.

## 18. How should a system handle conflicting versions of a policy?

**Answer**  
Store `effective_date`, `version`, `status` (active/superseded), and `region`/scope in metadata, and filter to the currently applicable version at retrieval time. When both versions genuinely apply or no authoritative version is marked, surface both sources with dates and report the conflict explicitly rather than silently merging rules. A common pitfall is trusting vector similarity over recency, since old policies share identical vocabulary.

## 19. How would you trace an answer back to the source file and page?

**Answer**  
Propagate stable provenance fields—such as `doc_id`, `file_path`, `version`, `page`, and `chunk_id`—from ingestion through chunking and indexing into every retrieval response. Prompt the model to emit bracketed passage IDs (`[1]`), then resolve those IDs deterministically in application code against the exact chunks passed into the prompt. Never let the LLM invent raw URLs or page numbers from memory.

## 20. What should happen when no retrieved passage supports an answer?

**Answer**  
The system should abstain cleanly by stating that the available documents do not establish an answer, and optionally ask for the missing document or clarify scope. Enforce this at two layers: a minimum relevance threshold (or reranker cutoff) before generation, and a strict prompt instruction prohibiting extrapolation from prior knowledge. Returning a confident guess here destroys user trust in a RAG system.

## 21. How would you diagnose correct retrieval followed by an incorrect answer?

**Answer**  
Inspect the exact rendered prompt sent to the LLM—not just raw retrieved chunks—to check for truncation, broken delimiters, conflicting instructions, or distracting near-duplicate passages. Next, compare each atomic claim in the answer against the context to separate synthesis errors (misreading negations or qualifiers) from parametric overrides (ignoring evidence). Verify whether lowering temperature or reordering key chunks fixes the error.

## 22. How would you isolate a retrieval failure from a chunking failure?

**Answer**  
Run a manual or exact-substring search directly over the stored chunks for the expected answer. If the fact is missing, garbled, or split across chunk boundaries so no single chunk supports it, the root cause is ingestion or chunking. If the complete answer sits intact inside a chunk but did not rank in top-k, the root cause is embeddings, query formulation, filters, or ranking.

## 23. How would you add a new policy to the knowledge base and confirm that a previously unanswerable question is now answered?

**Answer**  
Ingest and chunk the new policy with full provenance metadata (`version`, `effective_date`, `source`), upsert it into the index without duplicating existing records, and verify the chunk count increased as expected. Then rerun the previously failing evaluation question end-to-end and confirm three things: the new chunk is retrieved in top-k, its exact claim is reflected accurately, and the citation points to the new policy file.

## 24. How would you choose between direct retrieval and letting a ReAct agent decide when to retrieve?

**Answer**  
Use direct (fixed) retrieval when almost every query requires the same knowledge base—it is faster, cheaper, deterministic, and easier to evaluate. Choose a ReAct agent only when requests vary widely between casual chat, multi-step lookups, calculators, or distinct tools where skipping or repeating retrieval adds real value. Avoid agentic RAG as a default because extra tool-selection turns increase latency and failure modes.

## 25. How would you test a RAG pipeline on answerable, ambiguous and unrelated questions?

**Answer**  
Build a stratified golden set covering all three classes and evaluate retrieval and generation separately. On answerable questions, verify gold-chunk Recall@k, grounded accuracy, and valid citations; on ambiguous questions, check for clarifying questions or balanced disambiguation; on unrelated/out-of-scope questions, verify low-score gating and clean abstention with zero fabricated facts. Track regressions across every chunking, embedding, or prompt change.
