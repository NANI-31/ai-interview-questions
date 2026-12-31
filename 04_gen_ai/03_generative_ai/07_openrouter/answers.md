# OpenRouter — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What role does OpenRouter play between an application and a model provider?

**Answer**  
OpenRouter acts as a unified, OpenAI-compatible API gateway that normalizes authentication, request payloads, billing, and routing across dozens of upstream LLM providers. Your application sends requests to one endpoint while OpenRouter forwards them to the chosen model host and supports provider fallbacks. Tradeoff: you gain portability and centralized spend control at the cost of an extra network hop and dependency.

## 2. How do a model choice and a provider choice differ?

**Answer**  
The model choice selects *which* model weights and variant respond (e.g., `meta-llama/llama-3.3-70b-instruct`), while the provider choice selects *which company's infrastructure* actually serves that model (e.g., Fireworks, Together, Groq). Even for the exact same model slug, different providers can differ in throughput, quantization, prompt caching, uptime, and pricing—so latency or quality shifts aren't always model changes.

## 3. Why might a team use one interface for several models?

**Answer**  
A single standardized interface lets teams benchmark competing models side by side, route simple tasks to cheaper models and hard tasks to stronger ones, and fail over between providers by changing configuration rather than rewriting client code. The pitfall is assuming identical behavior: parameter support (like JSON schema mode or reasoning tokens) and tokenizer counts still vary per model.

## 4. How would you read an OpenRouter API key using `os.environ.get` and stop early if it is missing?

**Answer**  
Fetch the key with `os.environ.get`, strip stray whitespace, and raise a clear configuration error immediately before sending any HTTP request. Failing fast prevents confusing `401` errors mid-batch.

```python
import os

api_key = (os.environ.get("OPENROUTER_API_KEY") or "").strip()
if not api_key:
    raise RuntimeError("OPENROUTER_API_KEY is not set; export it before running.")
```

## 5. Which HTTP method, endpoint and headers would you use for a chat completion with OpenRouter?

**Answer**  
Send an HTTP `POST` request to `https://openrouter.ai/api/v1/chat/completions` with a `Bearer` token in `Authorization` and `Content-Type: application/json`. OpenRouter also accepts optional `HTTP-Referer` and `X-Title` headers for app attribution and dashboard filtering.

```python
url = "https://openrouter.ai/api/v1/chat/completions"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json",
    "HTTP-Referer": "https://example.com",
    "X-Title": "support-classifier",
}
```

## 6. How would you construct the JSON payload for a `requests.post` call containing a model, messages and temperature?

**Answer**  
Pass the Python dict via `requests.post(..., json=payload, headers=headers, timeout=...)` so `requests` handles JSON encoding automatically, and always set both connect and read timeouts to avoid hung threads. Check `response.status_code` before parsing.

```python
import requests

payload = {
    "model": "openai/gpt-4o-mini",
    "messages": [
        {"role": "system", "content": "Reply with one concise sentence."},
        {"role": "user", "content": "Summarize why retries need jitter."},
    ],
    "temperature": 0.2,
    "max_tokens": 128,
}
response = requests.post(
    "https://openrouter.ai/api/v1/chat/completions",
    headers=headers,
    json=payload,
    timeout=(5, 30),
)
```

## 7. What is the difference between the `json` argument to `requests.post` and the `response.json()` method?

**Answer**  
The `json=` keyword argument *serializes* an outgoing Python dictionary into a UTF-8 JSON request body and automatically sets the `Content-Type: application/json` header. In contrast, `response.json()` *deserializes* the incoming HTTP response body into Python dictionaries/lists—and raises `ValueError` (`JSONDecodeError`) if an upstream proxy returns HTML or an empty error body.

## 8. How would you use `status_code` to distinguish a successful request from an authentication problem or rate limit?

**Answer**  
Inspect `response.status_code` explicitly: `200` signals a successful HTTP response (still verify the body contains valid `choices` and no embedded error object), `401`/`403` means invalid credentials or missing permissions, `429` indicates rate limiting or quota exhaustion, and `5xx` signals upstream provider trouble. Only `429` and transient `5xx` errors are safe to retry automatically.

## 9. Why would retrying an unchanged request with an invalid key be unhelpful?

**Answer**  
Authentication errors (`401`) are deterministic: resending the exact same invalid or expired bearer token will fail identically every time, wasting retry budget, inflating tail latency, and potentially triggering abuse throttles. Fail fast on `401`/`403`, log the sanitized failure, and alert operators to rotate or configure `OPENROUTER_API_KEY`.

## 10. How would you write an `extract_reply` function to handle missing choices or missing message content?

**Answer**  
Defensively traverse nested keys with `.get()` and verify types at each level so missing `choices`, empty lists, or `None` content raise a clear, contextual error instead of `KeyError`/`IndexError`/`AttributeError`.

```python
def extract_reply(data: dict) -> str:
    if "error" in data and data["error"]:
        raise ValueError(f"Provider returned error payload: {data['error']}")
    choices = data.get("choices") or []
    if not isinstance(choices, list) or not choices:
        raise ValueError("Response payload has no choices")
    message = choices[0].get("message") or {}
    content = message.get("content")
    if not isinstance(content, str) or not content.strip():
        raise ValueError("First choice message has missing or empty content")
    return content.strip()
```

## 11. What should a bounded retry loop do after an HTTP 429 response?

**Answer**  
Check the `Retry-After` response header first (if numeric and within a sane cap), otherwise wait using bounded exponential backoff plus small random jitter so concurrent workers don't stampede together. Stop immediately once `max_attempts` is exhausted and raise a descriptive error.

```python
import random, time, requests

def post_with_retries(url: str, headers: dict, payload: dict, max_attempts: int = 3) -> dict:
    for attempt in range(max_attempts):
        resp = requests.post(url, headers=headers, json=payload, timeout=(5, 30))
        if resp.status_code == 200:
            return resp.json()
        if resp.status_code == 429 or 500 <= resp.status_code < 600:
            if attempt < max_attempts - 1:
                retry_after = resp.headers.get("Retry-After")
                delay = float(retry_after) if retry_after and retry_after.isdigit() else (2 ** attempt)
                time.sleep(min(delay, 30.0) + random.uniform(0, 0.25))
                continue
        resp.raise_for_status()
    raise RuntimeError("Exhausted retry budget without a usable response")
```

## 12. If the wait is `2 ** attempt` seconds and attempt starts at zero, what are the first four delays?

**Answer**  
The first four delays are `1`, `2`, `4`, and `8` seconds (2⁰ = 1, 2¹ = 2, 2² = 4, 2³ = 8). In production, always cap the maximum sleep duration (e.g., `min(delay, 30)`) and add small jitter so synchronized retries don't keep triggering repeated `429` spikes.

## 13. Where would you place `time.sleep` so a successful call incurs no delay?

**Answer**  
Place `time.sleep` strictly inside the retryable-failure branch, guarded by `attempt < max_attempts - 1`, so neither a first-try success nor the final failed attempt sleeps unnecessarily.

```python
for attempt in range(max_attempts):
    resp = requests.post(url, headers=headers, json=payload, timeout=(5, 30))
    if resp.status_code == 200:
        return resp.json()
    if resp.status_code in {429, 500, 502, 503, 504} and attempt < max_attempts - 1:
        time.sleep(2 ** attempt)
        continue
    resp.raise_for_status()
```

## 14. How would you stop after three attempts and report that no usable response arrived?

**Answer**  
Loop over `range(3)`, return immediately when a valid non-empty reply is extracted, and raise a domain-specific exception after the loop ends—recording the last status or error type without leaking raw credentials.

```python
def call_three_times(send_fn) -> str:
    last_error = None
    for attempt in range(3):
        try:
            data = send_fn()
            return extract_reply(data)
        except Exception as exc:
            last_error = type(exc).__name__
            if attempt < 2:
                time.sleep(2 ** attempt)
    raise RuntimeError(f"No usable response after 3 attempts (last_error={last_error})")
```

## 15. How would you keep a multi-turn conversation separate for two users in a notebook?

**Answer**  
Store each user's message list under its own key in a dictionary (or separate variables initialized via a factory function), never reusing a single global list or shallow-copied mutable default across users.

```python
from copy import deepcopy

SYSTEM_MSG = {"role": "system", "content": "You are a helpful support assistant."}
conversations: dict[str, list[dict[str, str]]] = {}

def add_user_turn(user_id: str, text: str) -> list[dict[str, str]]:
    history = conversations.setdefault(user_id, [deepcopy(SYSTEM_MSG)])
    history.append({"role": "user", "content": text})
    return history
```

## 16. How would you classify five reviews using one reusable Python function and preserve their input order?

**Answer**  
Iterate sequentially over `reviews[:5]` (or use `concurrent.futures.ThreadPoolExecutor.map`, which also preserves order) and wrap each call so one bad response records a structured error instead of aborting the remaining reviews.

```python
def classify_batch(reviews: list[str], classify_fn) -> list[dict]:
    output = []
    for idx, text in enumerate(reviews[:5]):
        try:
            output.append({"index": idx, "label": classify_fn(text), "error": None})
        except Exception as exc:
            output.append({"index": idx, "label": None, "error": type(exc).__name__})
    return output
```

## 17. How would you verify that the selected model supports the required output format?

**Answer**  
Check the model's documented capabilities in OpenRouter's metadata (e.g., `supported_parameters` for `response_format` or `tools`), then run a small smoke test covering both a normal case and a missing-field case, validating responses against your actual Pydantic schema. Not every routed model honors strict JSON Schema mode even if it accepts the parameter without throwing a `400`.

## 18. How would you compare two models on the same sample of support tickets?

**Answer**  
Freeze the prompt, schema, temperature, and labeled ticket sample, run both models under identical retry caps, and log schema-failure rate, per-class accuracy (or macro F1), `p50`/`p95` latency, and total billed cost *including retries*. Compare paired item-level wins and losses so you see *where* each model shines instead of trusting one headline average.

## 19. What could explain a latency change with the same model name?

**Answer**  
With a router like OpenRouter, identical model names can route to different upstream providers whose queue depth, GPU hardware, cold-start behavior, and tokens-per-second throughput fluctuate over time. Changes in prompt/output length, prompt-cache hit rates, network congestion, or hidden retries after `429`/`5xx` responses also shift observed latency even when your code hasn't changed.

## 20. How would you detect an unexpected increase in cost per resolved ticket?

**Answer**  
Track `total_billed_cost (including retries & fallbacks) ÷ resolved_tickets` as a time-series metric, sliced by model, provider, and ticket category. Alert on rolling-window jumps, then decompose spikes into input-token bloat (history/RAG growth), output-token inflation (verbose or looping replies), retry-rate increases, or automatic fallback to pricier providers.
