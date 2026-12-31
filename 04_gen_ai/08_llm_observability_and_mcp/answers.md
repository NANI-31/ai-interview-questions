# LLM Observability and MCP — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is observability in simple words, and why do we need it for AI apps?

**Answer**  
Observability is like a car's dashboard for your software—it lets you see what happened inside a request without guessing. Traditional apps usually either work or crash loudly, but AI apps can return a polite, wrong answer silently. Observability helps you inspect prompts, costs, slow steps, and bad replies so you can fix issues quickly.

## 2. What are logs, metrics, and traces in plain English, using a simple example?

**Answer**  
Think of ordering coffee. Logs are individual notes, like "order received" or "milk finished." Metrics are summary numbers, like "average wait time is 3 minutes" or "100 cups sold." Traces follow one single cup from ordering to pickup, showing how long each step took. Together, they tell you what happened, how often, and where time went.

## 3. What is a token in an LLM API call, and how do input tokens and output tokens affect your bill?

**Answer**  
A token is a small piece of text, roughly three-quarters of an English word—like a syllable or punctuation mark. Input tokens count everything you send in, including instructions, chat history, and questions. Output tokens count what the model writes back. Providers charge per token, and output tokens usually cost more because generating text takes more compute.

## 4. What is latency in an LLM app, and why does streaming make an app feel faster?

**Answer**  
Latency is the delay between sending a question and receiving the answer—like waiting for a waiter to bring your food. Without streaming, users stare at a blank spinner until the entire paragraph finishes. Streaming sends words one by one as the model writes them, just like typing in a chat, so the app feels immediately responsive.

## 5. What is caching in simple terms, with one everyday example of caching an LLM answer?

**Answer**  
Caching means saving an answer once so you can reuse it later instead of doing the same expensive work again. For example, if 500 shoppers ask a support bot "What is your return policy?", you call the LLM once, store that reply, and return the saved copy instantly to the next 499 users—saving time and money.

## 6. What is a rate limit (`HTTP 429`) when calling an LLM API, and what is a simple retry?

**Answer**  
A rate limit is like a coffee shop saying "only 10 orders per minute" so one customer cannot overload the kitchen. When you exceed your API quota, the provider replies with `HTTP 429` ("Too Many Requests"). A simple retry pauses briefly—say one or two seconds—and sends the same request again instead of failing right away.

## 7. What is a prompt regression (when tweaking a prompt accidentally breaks an earlier case)?

**Answer**  
A prompt regression happens when you improve a prompt for one question and accidentally break another that used to work. Imagine shortening a customer-service prompt to sound friendlier, and suddenly the bot stops mentioning the refund deadline. That is why teams keep a small list of test questions and re-check them after every prompt edit.

## 8. What is the Model Context Protocol (MCP) in plain English, using the "USB-C port for AI" analogy?

**Answer**  
Think of MCP as the USB-C port for AI apps. Before USB-C, every phone and laptop needed its own custom charger. Without MCP, every AI app needs custom glue code for Slack, GitHub, or databases. MCP defines one standard plug, so any MCP-compatible AI app can connect to any MCP server cleanly without rewriting integrations each time.

## 9. What is the difference between an MCP tool and an MCP resource in simple terms?

**Answer**  
An MCP tool is an action the AI can run, like pressing a button—for example, "create a ticket" or "send an email." An MCP resource is read-only information the AI can look up, like reading a reference file, database schema, or company policy page. In short, tools do things, while resources give the AI facts to read.

## 10. Why should you avoid logging raw user messages or API keys in plain-text AI app logs?

**Answer**  
Plain-text logs are often shared across dashboards, debugging tools, and team members. If you log raw API keys, anyone reading the logs can steal your account and run up your bill. If you log raw user messages, you may expose private data like emails, passwords, or medical details—violating user trust and privacy rules like GDPR.

## 11. Why does LLM observability differ from traditional APM?

**Answer**  
Traditional APM tracks deterministic signals like HTTP 200 status, CPU usage, and latency, assuming a succeeding call behaved correctly. LLM calls are non-deterministic, slow, token-billed, and can return HTTP 200 while hallucinating, leaking PII, or picking the wrong tool. Therefore, LLM observability adds prompt-version tracking, token and cost attribution, retrieval context inspection, and automated output quality evaluations.

## 12. How are traces, spans, and sessions structured in an LLM application?

**Answer**  
A session groups multi-turn interactions from one user conversation. Each turn creates a root trace representing the complete request lifecycle, such as answering a chat message. Inside the trace, nested spans capture individual operations—embedding, vector retrieval, reranking, LLM generation, or tool execution—along with inputs, outputs, latency, tokens, and error metadata so bottlenecks are pinpointed quickly.

```rust
Session (conv_881)
  └─ Trace (turn_2, 1.42s, $0.0041)
       ├─ Span: embed_query     (45ms, 18 tokens)
       ├─ Span: retrieve_chunks (62ms, k=5)
       ├─ Span: rerank          (90ms, top_n=3)
       └─ Span: llm_generate    (1220ms, TTFT=280ms, 410 out tokens)
```

## 13. How do LangSmith and Langfuse compare, and what should you redact to avoid leaking PII?

**Answer**  
LangSmith integrates tightly with LangChain and LangGraph as a polished managed platform with built-in datasets and evaluators. Langfuse is open-source, MIT-licensed, self-hostable, and framework-agnostic with OpenTelemetry support, making it attractive for strict data-residency needs. Before exporting traces to either tool, scrub emails, phone numbers, API keys, auth headers, and raw sensitive documents—or log hashed IDs instead.

```python
import re

EMAIL_RE = re.compile(r"\b[\w.+-]+@[\w-]+\.[\w.-]+\b")
TOKEN_RE = re.compile(r"\b(sk-|Bearer\s+)[A-Za-z0-9._-]+\b")

def redact(text: str) -> str:
    text = EMAIL_RE.sub("[EMAIL]", text)
    return TOKEN_RE.sub("[SECRET]", text)
```

## 14. How do TTFT, tokens per second, and end-to-end latency differ when monitoring LLM apps?

**Answer**  
Time to First Token (TTFT) measures the wait until the first streamed token appears and drives perceived responsiveness. Tokens per second measures decoding throughput after generation starts, affecting reading smoothness. End-to-end latency covers the full request including retrieval, reranking, and generation, which governs worker concurrency and timeout budgets. Track p50, p95, and p99 separately because averages hide painful tail delays.

## 15. How do you track token usage and enforce cost budgets per user or tenant?

**Answer**  
Extract prompt, completion, and cached token counts from every provider response, multiply by model-versioned pricing, and emit an append-only usage ledger tagged by `tenant_id`, `user_id`, and feature. Maintain rolling counters in Redis or Postgres to enforce soft warnings (for example, 80% spent) and hard caps that downgrade models or return HTTP 429 before overspend occurs.

```python
PRICING_PER_1M = {"gpt-4o-mini": (0.15, 0.60)}  # (input, output) USD

def call_cost_usd(model: str, in_tok: int, out_tok: int) -> float:
    in_price, out_price = PRICING_PER_1M[model]
    return (in_tok * in_price + out_tok * out_price) / 1_000_000
```

## 16. How does semantic caching differ from exact caching for LLM requests?

**Answer**  
Exact caching hashes the normalized prompt, model name, temperature, and context to return identical responses in milliseconds with zero false hits. Semantic caching embeds the user query and serves a stored answer when cosine similarity crosses a strict threshold such as ≥ 0.93. It boosts hit rates on paraphrases, but risks serving wrong answers when subtle negations, dates, or numbers differ.

## 17. How do rate limiting, exponential backoff with jitter, and circuit breakers protect LLM calls?

**Answer**  
Client-side rate limiting smooths bursty traffic under provider RPM and TPM quotas before 429 errors occur. Exponential backoff with jitter retries transient 429 or 5xx errors while spreading retries apart to avoid thundering herds. A circuit breaker stops calling a degraded provider after repeated failures, failing fast to a fallback model until a periodic probe confirms recovery.

```python
import random

def backoff_seconds(attempt: int, base: float = 0.5, cap: float = 8.0) -> float:
    ceil = min(cap, base * (2 ** attempt))
    return random.uniform(0.0, ceil)  # full jitter
```

## 18. How do you design model fallback routing between a primary model and cheaper or backup models?

**Answer**  
Define an ordered list of model candidates grouped by quality tier and vendor so outages do not cascade across one provider. Route simple tasks to a cheaper, fast model and escalate complex or low-confidence cases to a stronger model. Wrap calls with strict per-attempt timeouts, retry only idempotent transient failures, and record which model actually served each trace for cost auditing.

```python
def generate_with_fallback(prompt: str, clients: list) -> tuple[str, str]:
    last_err = None
    for name, call in clients:
        try:
            return name, call(prompt)
        except (TimeoutError, RuntimeError) as exc:
            last_err = exc
    raise RuntimeError("All model routes failed") from last_err
```

## 19. How should you version prompts and run regression evaluations in CI?

**Answer**  
Store prompts alongside code in Git or a versioned prompt registry with immutable semantic tags, template schemas, and model parameters—never edit production prompts blindly in a UI. On every pull request changing prompts, chunking, or models, CI runs a pinned golden dataset against deterministic checks and LLM-as-judge graders, blocking merges if accuracy, groundedness, or latency regresses past defined thresholds.

## 20. How do you detect drift and silent quality degradation in a production LLM system?

**Answer**  
Since LLMs rarely crash when quality drops, monitor proxy signals continuously: rising "I don't know" or fallback rates, lower retrieval similarity scores, shifted query length or topic distributions, increased retry counts, and climbing user thumbs-down ratios. Pair those alerts with weekly LLM-as-judge sampling on fresh anonymized traffic and periodic human review of flagged conversations to catch subtle regressions early.

## 21. What is the Model Context Protocol (MCP), and how does it improve on plain tool calling?

**Answer**  
MCP is an open protocol that standardizes how LLM applications connect to external tools, data sources, and prompt templates through one reusable interface. Plain tool calling couples every app directly to custom JSON schemas, auth code, and SDK wrappers (M × N integrations). With MCP, each app implements one client and each service exposes one server (M + N integrations).

## 22. How do the host, client, and server roles interact in the MCP architecture?

**Answer**  
The host is the user-facing AI application (such as an IDE, chat app, or agent runtime) that enforces permissions and manages context. Inside it, one MCP client maintains a dedicated 1:1 protocol connection to each MCP server. Servers expose tools, resources, and prompts over JSON-RPC, keeping external credentials, database clients, and integrations cleanly isolated from the host.

```rust
User
 └─ MCP Host (IDE / Agent App + permission UI)
      ├─ MCP Client A ◄── stdio ───────────► Local Filesystem Server
      └─ MCP Client B ◄── Streamable HTTP ─► Remote Postgres / Ticket Server
```

## 23. What are the three core MCP primitives—tools, resources, and prompts—and when is each used?

**Answer**  
Tools are model-invoked executable actions with JSON Schema inputs, such as creating a ticket or querying an API, and can carry side effects. Resources are application-controlled read-only data URIs (files, schemas, records) attached as grounded context without triggering actions. Prompts are user- or app-selected reusable templates that standardize recurring workflows like code review or incident triage.

## 24. When should you choose stdio versus Streamable HTTP as an MCP transport?

**Answer**  
Use `stdio` for local, single-user servers spawned as a subprocess by the host—like CLI tools or local IDE extensions—because it requires zero open ports, minimal setup, and inherits OS user permissions. Use Streamable HTTP for remote, shared, multi-tenant servers behind TLS, load balancers, and OAuth 2.1, since it supports stateless scaling, centralized auditing, and optional SSE streaming.

## 25. How do you secure MCP servers against unauthorized access and tool-description injection?

**Answer**  
Require scoped authentication (such as OAuth 2.1 bearer tokens) and enforce least-privilege server permissions, read-only database roles, and strict input validation inside every tool handler. Treat third-party tool descriptions and tool outputs as untrusted data: pin server versions, allowlist approved tools, require human confirmation for destructive actions, and scan descriptions for hidden instructions aimed at hijacking the model.

## 26. What fields belong in structured JSON logs for debugging multi-step agent runs?

**Answer**  
Emit one JSON line per event containing correlation IDs (`trace_id`, `span_id`, `session_id`, `step_index`), tenant context, `prompt_version`, model ID, tool name and redacted arguments, token counts, computed USD cost, `ttft_ms`, `latency_ms`, retry count, and explicit status or error codes. Consistent schemas let you filter slow loops, runaway costs, and failing tools instantly in log aggregators.

```json
{
  "trace_id": "tr_91a4",
  "session_id": "sess_42",
  "step_index": 3,
  "event": "tool_call",
  "tool": "search_docs",
  "model": "gpt-4o-mini",
  "prompt_version": "rag-v2.3",
  "tokens_in": 640,
  "tokens_out": 85,
  "cost_usd": 0.000147,
  "latency_ms": 215,
  "status": "ok"
}
```

## 27. How do you turn user feedback like thumbs up or down into a regression evaluation set?

**Answer**  
Capture thumbs-up/down clicks, copy events, edits, and follow-up rephrases linked to the exact `trace_id`, retrieved chunks, and prompt version. Periodically triage negative traces to categorize root causes—retrieval miss, hallucination, stale doc, or policy violation—redact PII, write expected answers or rubric checks, and promote verified failures into a curated golden dataset so future releases never repeat fixed bugs.

## 28. Which production alert thresholds should you configure for an LLM service?

**Answer**  
Set alerts on actionable symptom ratios rather than noisy single requests: error rate > 2% over 5 minutes, p95 TTFT > 2 s, p95 end-to-end latency > 8 s, empty-retrieval rate jumping > 15% above baseline, fallback-model usage > 5%, and hourly tenant spend exceeding 100% of pace. Tune thresholds against historical baselines and tie each alert to a runbook.
