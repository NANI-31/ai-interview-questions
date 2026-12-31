# OpenAI Embeddings — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What inputs would you send to an embeddings endpoint?

**Answer**  
Send the target embedding `model` identifier (for example, `text-embedding-3-small`) and a non-empty string or batch list of non-empty strings, each safely under the model's token limit (8191 tokens for `text-embedding-3-*`). Optionally pass `dimensions` if using Matryoshka truncation on v3 models—and always record that dimension so queries match identically.

## 2. Which settings would you supply to `OpenAIEmbeddings(model=..., api_key=..., base_url=...)`?

**Answer**  
Pass the exact `model` name, the secret `api_key` loaded from environment/secrets management (never hardcoded), and `base_url` when routing through an OpenAI-compatible gateway, Azure endpoint, or proxy. Optionally set `dimensions` (if supported), `timeout`, and `max_retries` for production reliability.

```python
import os
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings(
    model="text-embedding-3-small",
    api_key=os.environ["OPENAI_API_KEY"],
    base_url=os.getenv("OPENAI_BASE_URL") or None,
)
```

## 3. How would you load the key from an environment variable before setting up the embedding model?

**Answer**  
Load a local `.env` file during development (via `python-dotenv`, keeping `.env` out of git), read the variable from `os.environ`, and fail fast with a clear message if missing or blank so errors never surface as cryptic HTTP 401 failures mid-ingestion.

```python
import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv("OPENAI_API_KEY", "").strip()
if not api_key:
    raise RuntimeError("Missing OPENAI_API_KEY environment variable.")
```

## 4. Why does an embedding model return a vector instead of an assistant reply?

**Answer**  
Embedding models are encoder architectures trained to project input text into a continuous geometric representation capturing semantic similarity—not autoregressive generators trained to predict next response tokens. Returning a fixed-length numeric vector lets systems index millions of passages offline and rank relevance in milliseconds via dot product or cosine similarity instead of calling an LLM on every document.

## 5. How would you supply an `OpenAIEmbeddings` instance to `FAISS.from_documents`?

**Answer**  
Construct the configured `OpenAIEmbeddings` object and pass it as the `embedding` parameter to `FAISS.from_documents`, which calls `embed_documents()` on every `Document.page_content` and stores the resulting vectors in the FAISS index alongside document metadata.

```python
from langchain_community.vectorstores import FAISS

if not docs:
    raise ValueError("Cannot build FAISS index from empty document list.")
store = FAISS.from_documents(documents=docs, embedding=embeddings)
```

## 6. What information must be retained with each returned vector?

**Answer**  
Persist the chunk's unique `id`, source text (or pointer to it), provenance metadata (`doc_id`, `source`, `page`, `version`), exact embedding `model` name/version, `dimensions`, and a content hash/timestamp. Without storing the model identifier and dimension alongside vectors, future upgrades or debugging can silently mix incompatible embedding spaces.

## 7. How would you verify the vector dimension before creating an index?

**Answer**  
Embed a short non-empty probe string via `embed_query("sample")` and inspect the returned list length (plus check that all entries are finite floats) before allocating or creating a fixed-dimension index.

```python
probe = embeddings.embed_query("dimension check")
dim = len(probe)
assert dim > 0 and all(isinstance(x, (int, float)) for x in probe)
print(f"Verified embedding dimension: {dim}")
```

## 8. How do you map a batch response back to its input chunks?

**Answer**  
Keep a parallel list of chunk IDs matching the batch order sent to the API, and align returned vectors using the response's explicit `index` field (when using the raw OpenAI SDK, sort `response.data` by `item.index`). Never assume async or parallelized worker responses return in completion order.

```python
# Raw OpenAI client response alignment
ordered = sorted(response.data, key=lambda item: item.index)
assert len(ordered) == len(batch_ids)
id_to_vec = {cid: item.embedding for cid, item in zip(batch_ids, ordered)}
```

## 9. How would you handle empty strings and overlong inputs?

**Answer**  
Filter out empty or whitespace-only chunks before calling the API (recording skipped IDs for audit), because some endpoints reject blank inputs or return useless vectors. Measure token length with `tiktoken` and split any chunk exceeding the model's max token cap (e.g., 8191 tokens) with modest overlap rather than letting requests fail or silently truncate trailing facts.

## 10. How would you confirm that query and document embeddings were produced by the same model?

**Answer**  
Write an index manifest JSON storing `embedding_model`, `dimensions`, `normalized`, and provider/endpoint at ingestion time. On service startup or before querying, assert that the runtime query embedder's configuration matches the manifest exactly—because two different models (or even different `dimensions` settings) produce incompatible vector spaces.

## 11. How would you retry a failed batch without duplicating completed work?

**Answer**  
Persist each successfully embedded batch checkpointed by stable `chunk_id` (plus content hash) immediately upon completion. On retry—using exponential backoff with jitter for HTTP 429/5xx errors—diff your full target ID list against already-stored IDs and re-request only the missing or failed chunks, then upsert idempotently.

## 12. How would you estimate embedding costs before ingesting a folder?

**Answer**  
Run the exact chunking pipeline locally first (no API calls), count tokens for every final chunk using `tiktoken` (matching the target model's encoding—this automatically includes overlap and repeated headers), sum total tokens, and multiply by the published per-million-token price: `estimated_cost = (total_tokens ÷ 1,000,000) × price_per_1M`. Always check dry-run totals on large corpora before spending budget.

## 13. What should happen if a query vector and the stored index use different model versions?

**Answer**  
Fail fast and refuse to run similarity search across mismatched model versions—log an alert and either restore the exact matching query model or re-embed the entire corpus into a new versioned index and swap atomically. Even minor model version bumps can shift coordinate spaces enough to degrade Recall@k silently.

## 14. How would you compare two embedding configurations using the same relevance labels?

**Answer**  
Hold the corpus chunks, chunking strategy, query set, `k`, and similarity metric strictly constant; index two separate collections (one per embedding config) and compute Recall@k, MRR, and NDCG@k against the same labeled relevant chunk IDs. Inspect per-query wins and regressions—especially on domain terms, typos, and paraphrases—before switching.

## 15. How would you compare local and API embeddings using a small set of known FAQ matches?

**Answer**  
Run both embedders against the same FAQ corpus and a labeled set of paraphrased user questions, comparing top-1/top-3 hit rates (Recall@3, MRR) alongside disagreement cases, encoding latency (p50/p95), privacy requirements, and estimated recurring API cost. If a small local model matches API recall on your FAQs, it saves cost and keeps data on-device; otherwise API quality often justifies the spend.
