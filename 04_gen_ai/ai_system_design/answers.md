# AI System Design — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is AI system design in simple terms, and how is it different from training a single model?

**Answer**  
Training a single model is like teaching a chef one recipe on a laptop. AI system design is building the whole restaurant around that chef: taking orders, checking ingredients, handling busy rushes, keeping kitchens clean, and serving food fast and reliably when hundreds of real users arrive together.

## 2. What are the basic building blocks of a simple AI web app from user click to final answer?

**Answer**  
A simple AI web app has five parts: a frontend UI where users type, a backend API that checks login and rules, a database storing users and chat history, an AI layer (prompt, search, and model call) that builds the answer, and logs to monitor errors, speed, and cost.

## 3. What is the difference between synchronous requests and asynchronous background jobs in an AI app?

**Answer**  
Synchronous means the user waits on the line until the answer finishes—like asking a quick question at a coffee counter, such as a short chat reply. Asynchronous means the app says "got it, working on it" and finishes later in the background—like ordering a custom cake, such as processing a huge PDF.

## 4. What is a message queue or task queue in plain English, and why is it useful for PDF uploads?

**Answer**  
A message queue is a waiting line of work tickets between your web server and background workers, like order slips clipped to a kitchen rail. When fifty users upload large PDFs at once, the API drops tickets into the queue and responds immediately, while workers safely parse files one by one without crashing.

## 5. What is a database versus a vector database in simple words, and why do many AI apps use both?

**Answer**  
A regular database stores exact facts in rows or documents—like usernames, prices, and file links—so lookups must match exactly. A vector database stores meaning as number lists (embeddings) to find similar ideas even with different wording. Most AI apps use both: regular DB for user data, vector DB for smart search.

## 6. What is horizontal scaling versus vertical scaling in plain English?

**Answer**  
Vertical scaling means buying one bigger, faster machine—adding more CPU, RAM, or GPU memory to handle heavier work, like hiring one stronger chef. Horizontal scaling means adding more copies of smaller machines side by side behind a traffic director, like adding extra chefs so more customer orders get cooked at once.

## 7. What is a timeout and a fallback in an AI app, with one simple example?

**Answer**  
A timeout is a maximum wait limit so one slow API call does not freeze your whole app. A fallback is the backup plan you run when that call times out or fails. For example, if your main LLM takes over five seconds, abort it and answer using a smaller, faster backup model.

## 8. What is multi-tenancy in simple terms, using an apartment building analogy?

**Answer**  
Multi-tenancy means one shared AI app safely serves many separate customers, called tenants, from the same servers. Think of an apartment building: everyone shares the plumbing, power, and elevator to save money, yet each apartment has its own locked door so Company A can never see Company B's documents or chats.

## 9. What is the difference between latency and throughput in an AI API?

**Answer**  
Latency is how long one single user waits for their own request to finish—like how many seconds it takes to get one cup of coffee. Throughput is how many total requests your system finishes per second—like how many cups the whole café serves every minute when a long morning line forms.

## 10. What are five basic questions you should always ask before drawing an AI system design diagram?

**Answer**  
Always ask five questions first: Who are the users and what exact problem are we solving? How many requests or files arrive per day? How fast must answers feel? What happens if an answer is wrong or private data leaks? And what budget do we have for model and hosting costs?

## 11. How would you design a multi-tenant PDF Q&A chatbot from ingestion to streaming Q&A?

**Answer**  
Split the system into an offline ingestion pipeline and an online streaming query path. On upload, authenticate the user, store the PDF in object storage under `tenant_id`, and enqueue a worker job to parse, chunk, embed, and upsert vectors with `tenant_id` and page metadata. On query, enforce tenant filters before vector search, build a cited prompt, and stream tokens via SSE.

```rust
Ingestion: Client ─► API (auth) ─► S3/Blob ─► Queue ─► Worker (parse/chunk/embed) ─► Vector DB
Query:     Client ◄─ SSE stream ─ API (auth + tenant filter) ─► Vector DB ─► Rerank ─► LLM
```

## 12. How do you make background document ingestion asynchronous and idempotent?

**Answer**  
Accept uploads immediately with HTTP 202 and push a job message to a durable queue (SQS, Celery, or Redis Streams) so heavy PDF parsing never blocks API threads. Compute a deterministic idempotency key from `tenant_id`, `doc_id`, content SHA-256 hash, and chunking version. Workers skip already-indexed keys, delete stale chunks before upserting new ones, and route poisoned files to a dead-letter queue.

```python
import hashlib

def ingestion_key(tenant_id: str, doc_id: str, data: bytes, chunker_ver: str) -> str:
    digest = hashlib.sha256(data).hexdigest()
    return f"{tenant_id}:{doc_id}:{chunker_ver}:{digest}"
```

## 13. How would you choose between FAISS, ChromaDB, pgvector, MongoDB Atlas Vector Search, and managed Qdrant or Pinecone?

**Answer**  
Choose FAISS for embedded, single-node prototypes needing ultra-fast raw vector search without built-in metadata filtering or persistence. Use ChromaDB for fast local dev. Pick pgvector when data already lives in PostgreSQL and you want transactional ACL joins at moderate scale. Pick MongoDB Atlas Vector Search if documents already reside in Atlas. Choose managed Qdrant or Pinecone for large multi-tenant scale, filtering, and zero-ops HA.

## 14. How do you handle LLM provider outages and slow streaming responses in production?

**Answer**  
Combine short connect and first-token timeouts (for example, 3–5 s TTFT budget) with circuit breakers that trip after consecutive failures and automatically route requests to a backup provider or smaller model. Send SSE heartbeat comments while waiting so proxies keep connections open. If a stream stalls mid-answer, abort cleanly, preserve partial text with a retry hint, and avoid silently duplicating tool side effects.

## 15. How do you bound end-to-end latency across retrieval, reranking, and LLM generation?

**Answer**  
Assign explicit latency budgets per stage inside a shared request deadline: roughly 50 ms query embedding, 100 ms hybrid retrieval (`k = 20`), 200 ms lightweight reranking (`top_n = 5`), and streaming generation starting at ≤ 800 ms TTFT. Cap `max_tokens`, trim bloated context windows, and parallelize independent calls like metadata lookup and embedding. When the reranker budget expires, degrade gracefully to vector order.

## 16. What levers would you use to control LLM API costs as traffic scales?

**Answer**  
Attack cost in order of highest leverage: route routine queries to small, cheap models and escalate only hard cases; trim retrieved context and enforce `max_tokens`; enable prompt caching for shared system instructions and exact/semantic caching for repeat FAQs; batch offline jobs like summarization at discounted async rates; and enforce per-tenant quotas with real-time token dashboards before traffic spikes surprise billing.

## 17. How do you handle stale or conflicting documents and enforce ACL-filtered retrieval?

**Answer**  
Attach `doc_id`, `version`, `effective_date`, `is_active`, and `allowed_roles` metadata to every chunk. On document updates, atomically deactivate or delete old versions and boost recency when policies overlap. Enforce ACL and `tenant_id` predicates inside the vector query *before* ranking—never retrieve globally and filter afterward, because post-filtering leaks unauthorized chunks into ranking counts and leaves authorized users with too few passages.

## 18. How would you design a safe Text-to-SQL system for non-technical business users?

**Answer**  
Give the LLM only curated, read-only schema views and sample values—never raw sensitive tables. Parse the generated SQL with an AST validator (such as `sqlglot`) to allow strictly single `SELECT` statements against allowlisted tables and columns. Inject mandatory tenant filters and `LIMIT`, run under a read-only DB role with statement timeouts, show the SQL alongside results, and auto-repair once on syntax errors.

```rust
Question ─► Schema Retriever ─► LLM (SQL gen) ─► AST Validator (SELECT-only + allowlist)
         ─► Tenant Filter + LIMIT ─► Read-Only DB (timeout) ─► Table + SQL Explanation
```

## 19. How would you design a human-in-the-loop customer support triage system?

**Answer**  
Classify incoming tickets into intent, urgency, and draft reply while outputting calibrated confidence scores. Auto-resolve only high-confidence, low-risk FAQs (for example, confidence ≥ 0.90) with clear citation links. Route medium-confidence drafts to an agent console as pre-filled suggestions requiring one-click approval, and escalate billing disputes, legal threats, or frustrated users immediately. Log every agent edit to continuously improve routing thresholds and prompts.

## 20. How would you design an automated LLM evaluation and release gate pipeline?

**Answer**  
Maintain a versioned golden set covering happy paths, edge cases, unanswerable questions, and adversarial prompts. Run offline evals on every prompt, chunking, or model PR using deterministic checks (schema validity, citation IDs, refusal rate) plus LLM-as-judge faithfulness and relevance scores. Block deployment when any metric regresses past threshold, then canary the release to 5% traffic with rollback alerts before full rollout.

```json
{
  "dataset": "golden_rag_v3.jsonl",
  "gates": {
    "faithfulness_min": 0.90,
    "retrieval_recall_at_5_min": 0.85,
    "refusal_accuracy_min": 0.92,
    "p95_ttft_ms_max": 1200,
    "cost_per_1k_queries_usd_max": 1.80
  }
}
```

## 21. How do you run a back-of-the-envelope estimate for vector storage and LLM token costs?

**Answer**  
Multiply document count by chunks per doc, dimension size, and bytes per float (4 bytes for float32), adding ≈ 1.5×–2× overhead for HNSW graphs and metadata. For LLM cost, multiply monthly queries by average input and output tokens, divide by 1,000,000, and apply per-million token prices. Explicitly state assumptions so interviewers can inspect your math and test sensitivity to growth.

```rust
Example: 100,000 PDFs × 20 chunks = 2,000,000 vectors (1,536 dims, float32)
Raw storage  = 2,000,000 × 1,536 × 4 bytes ≈ 12.29 GB
With 1.5× HNSW + metadata overhead ≈ 18.4 GB

Traffic: 1,000,000 queries/mo, 2,500 in tokens + 400 out tokens
Cost at $0.15/1M in, $0.60/1M out:
  Input  = 2,500 × $0.15 = $375.00
  Output =   400 × $0.60 = $240.00
  Total  ≈ $615/mo (before caching)
```

## 22. How do you handle many concurrent streaming LLM users in FastAPI without blocking the event loop?

**Answer**  
Use `async def` endpoints with async HTTP/SDK clients (`httpx.AsyncClient` or `AsyncOpenAI`) and return a `StreamingResponse` backed by an async generator yielding SSE chunks. Never call synchronous SDKs, blocking PDF parsers, or CPU-heavy rerankers directly inside the event loop; offload CPU work to a worker queue or threadpool, reuse connection pools, set client disconnect checks, and bound concurrency with a semaphore.

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

@app.post("/chat/stream")
async def chat_stream(question: str):
    async def events():
        for chunk in ("Hello ", "from ", "stream."):
            yield f"data: {chunk}\n\n"
    return StreamingResponse(events(), media_type="text/event-stream")
```

## 23. How do you defend a RAG or agent system against prompt injection and data exfiltration?

**Answer**  
Apply defense in depth rather than relying on one prompt. Isolate untrusted text with clear delimiters, instruct the model to ignore document commands, and keep tool privileges minimal with no raw egress URLs or arbitrary SQL. Validate tool arguments against strict schemas, require human approval for external writes, redact secrets before retrieval, and scan outputs for PII.

## 24. Which caching layers help most across ingestion, embedding, retrieval, and generation?

**Answer**  
Layer four cheap caches from bottom to top: cache parsed PDFs by content hash so re-chunking avoids OCR; cache embeddings by `(model_version, text_hash)` to avoid re-billing unchanged chunks; cache retrieval results briefly by `(tenant_id, normalized_query, index_version)` for bursty FAQs; and use exact prompt caching plus provider KV prefix caching for shared system instructions. Add semantic caching cautiously only after strict tenant scoping.

## 25. When should you avoid using an LLM or autonomous agent in a system design?

**Answer**  
Avoid LLMs when deterministic rules, regex, SQL, or classic ML (like logistic regression or gradient boosting) already solve the problem faster, cheaper, and with 100% repeatability—for example, tax calculations, exact lookups, permission checks, or fixed-schema form routing. Avoid autonomous multi-step agents when a fixed workflow graph handles every path cleanly, because extra loops multiply latency, token spend, and unpredictable failure modes.

## 26. How should you structure a 15-minute AI system design interview answer?

**Answer**  
Time-box strictly so you finish with tradeoffs rather than getting stuck drawing boxes. Spend 2 minutes clarifying users, traffic, latency, and privacy constraints; 3 minutes outlining the high-level ingestion and query architecture; 6 minutes deep-diving on the riskiest AI components (retrieval, ACLs, evals, fallbacks); 2 minutes on rough cost and latency math; and 2 minutes stating failure modes, monitoring, and v2 improvements.

```rust
00–02 min: Clarify scope, users, QPS, latency SLA, privacy/ACL rules
02–05 min: Draw offline ingestion + online query/streaming architecture
05–11 min: Deep dive (chunking, DB choice, security, evals, fallbacks)
11–13 min: Back-of-the-envelope storage, latency, and token cost math
13–15 min: Failure modes, observability alerts, and pragmatic v2 upgrades
```
