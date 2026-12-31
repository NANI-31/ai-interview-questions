# OpenAI API — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does an application send to a text generation API?

**Answer**  
An application sends an authenticated HTTPS request containing a model identifier, structured input messages (or prompt), and decoding controls such as `temperature`, `max_tokens`, stop sequences, or response schema/tools. Any state—prior turns, retrieved documents, instructions—must be explicitly included inside that payload. Omitting timeouts or output caps is a common pitfall that leaves workers hung or bills unbounded.

## 2. How do input messages convey roles?

**Answer**  
Each item in the `messages` array is an object with a `role` and `content` pair, letting the model distinguish developer policy from untrusted user data and its own earlier replies. Mixing raw user text into the system message weakens that boundary and widens prompt-injection risk. Keeping roles cleanly separated also simplifies history trimming and logging.

## 3. What do the system, user and assistant roles mean in a chat history?

**Answer**  
`system` (or `developer` on newer OpenAI models) defines high-priority rules, persona, and output format; `user` carries end-user requests and supplied source text; `assistant` records prior model replies to preserve conversation continuity. Treating assistant history as ground truth is a pitfall—if an earlier turn hallucinated, keeping it uncorrected reinforces the error in subsequent turns.

## 4. How would you represent a two-turn conversation using a Python list of dictionaries?

**Answer**  
Order messages chronologically: optional `system` rules first, then turn 1's `user` and `assistant` pair, followed by turn 2's `user` prompt before sending the second API call. Avoid mutating a shared list across concurrent users.

```python
messages = [
    {"role": "system", "content": "Answer concisely using only supplied facts."},
    {"role": "user", "content": "List the top two shipping options."},
    {"role": "assistant", "content": "1. Standard (5 days)\n2. Express (2 days)"},
    {"role": "user", "content": "What about the second one?"},
]
```

## 5. What happens if the second request includes only a follow-up such as “What about the second one?”?

**Answer**  
Because the API is stateless, the model never sees the first turn and cannot resolve what `"the second one"` refers to. It will either ask for clarification or—worse—confidently guess an unrelated referent and hallucinate an answer. Always include the prior turn's messages (or an explicit resolved reference) when making follow-up calls.

## 6. How would you initialize `OpenAI(base_url="https://openrouter.ai/api/v1", api_key=...)` with a key read from the environment?

**Answer**  
Read `OPENROUTER_API_KEY` from `os.environ` so missing credentials fail fast at startup, and configure explicit `timeout` and bounded `max_retries` so hung sockets cannot stall your app. Never hard-code API keys in source control.

```python
import os
from openai import OpenAI

api_key = os.environ.get("OPENROUTER_API_KEY")
if not api_key:
    raise RuntimeError("Missing OPENROUTER_API_KEY environment variable")

client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key=api_key,
    timeout=30.0,
    max_retries=2,
)
```

## 7. What does the base URL determine independently of the model name?

**Answer**  
`base_url` determines which HTTP host and API gateway receives the request (for example OpenAI directly vs. OpenRouter, Azure, or a local vLLM server), along with its billing, auth, and routing policies. The `model` string only identifies which model that host should invoke. Sending an OpenRouter-style slug like `"anthropic/claude-3.5-sonnet"` to OpenAI's default URL fails with a model-not-found error.

## 8. What arguments would you supply to `client.chat.completions.create` for a simple classification task?

**Answer**  
Pass the target `model`, a concise `messages` list defining the exact allowed labels, `temperature=0` for repeatable selection, and a tight `max_tokens` ceiling large enough for the longest label (with extra room if using a reasoning model). Always check `finish_reason` so truncation isn't silently treated as a valid label.

```python
response = client.chat.completions.create(
    model="openai/gpt-4o-mini",
    temperature=0.0,
    max_tokens=16,
    messages=[
        {"role": "system", "content": "Classify sentiment as exactly one word: positive, negative, or neutral."},
        {"role": "user", "content": review_text},
    ],
)
```

## 9. How would you access the first assistant reply using `response.choices[0].message.content`?

**Answer**  
Guard against empty `choices` and `None` content (which happens with refusals or tool-call responses) before returning or stripping the text. Never index `choices[0]` blindly in production code.

```python
if not response.choices:
    raise ValueError("API response contained no choices")

content = response.choices[0].message.content
if content is None:
    raise ValueError("Assistant message had no text content")

reply = content.strip()
```

## 10. How does reading the SDK result differ from accessing nested keys in a Python dictionary returned by `response.json()`?

**Answer**  
The OpenAI SDK deserializes JSON into typed Pydantic objects, giving attribute access (`response.choices[0].message.content`) and static type hints/validation. Calling `response.json()` on a raw HTTP client returns untyped nested `dict`/`list` structures accessed with string keys (`data["choices"][0]["message"]["content"]`), requiring manual `.get()` guards against missing or `None` keys.

## 11. What would you do if the response has an empty list of choices?

**Answer**  
Inspect the HTTP status, `finish_reason`, refusal fields, or provider error payload rather than indexing `choices[0]` and crashing with `IndexError`. Log the request ID and metadata, retry only if the failure looks transient, and return a controlled error record to the caller. Empty choices often indicate upstream routing bugs, safety blocks, or malformed provider payloads.

## 12. How would you pass the assistant's previous reply into the next request without duplicating the history?

**Answer**  
Append the assistant reply exactly once right after receiving it, then append the next user turn when it arrives—keeping one canonical history list per conversation. Cloning with `list(history)` before sending avoids accidental mutation if a retry runs.

```python
history.append({"role": "assistant", "content": assistant_reply})
history.append({"role": "user", "content": next_user_message})
```

## 13. How would you read usage information to estimate cost?

**Answer**  
Check that `response.usage` is present (streaming calls require `stream_options={"include_usage": True}`), read `prompt_tokens` and `completion_tokens`, and multiply each by the model's per-token rate. Always sum across retries—cost spikes often hide in failed attempts.

```python
usage = response.usage
if usage is not None:
    cost_usd = (
        (usage.prompt_tokens / 1_000_000) * input_rate_per_m
        + (usage.completion_tokens / 1_000_000) * output_rate_per_m
    )
```

## 14. How would you set output limits for a short classification task?

**Answer**  
Set `max_tokens` just comfortably above the longest allowed label (e.g., `16` tokens for single-word classes, more for JSON wrappers or reasoning models that spend tokens before emitting text). Small limits cut worst-case latency and runaway-generation bills, while checking `finish_reason != "length"` catches accidental truncation of valid labels.

## 15. How would you distinguish an invalid request from a transient service error?

**Answer**  
Check the HTTP status and SDK exception class: `400`/`401`/`403`/`404`/`422` indicate client or config mistakes (bad schema, wrong model, invalid key) that fail identically if retried, whereas `429` (rate limit), timeouts, and `5xx` responses are transient. Fail fast on client errors; retry transient failures with bounded exponential backoff, jitter, and any `Retry-After` header.

## 16. How would you test the integration without calling the live provider?

**Answer**  
Inject a lightweight fake client (or use `unittest.mock` / HTTP mocking like `respx`) that replays scripted successes, empty `choices`, `None` content, and transient `429`/`500` exceptions. Asserting on captured request payloads (`model`, `messages`, `timeout`) catches regressions quickly, deterministically, and at zero API cost in CI.

```python
from types import SimpleNamespace

class FakeClient:
    def __init__(self, outcomes):
        self._outcomes = iter(outcomes)
        self.calls = []
        self.chat = SimpleNamespace(completions=SimpleNamespace(create=self._create))

    def _create(self, **kwargs):
        self.calls.append(kwargs)
        result = next(self._outcomes)
        if isinstance(result, Exception):
            raise result
        return result
```

## 17. What should you record for troubleshooting without retaining user prompts?

**Answer**  
Log the provider request ID, timestamp, model name (and served provider if routed), HTTP status, `finish_reason`, latency, prompt/completion token counts, attempt number, and sanitized exception type. Avoid recording raw user text, assistant text, or auth headers. That structured telemetry diagnoses outages, truncation, and cost anomalies while respecting privacy and compliance boundaries.

## 18. How would you wrap a chat completion call in a reusable `ask_llm` function that returns only the reply text?

**Answer**  
Centralize message construction, explicit timeout/max-token parameters, response validation, and empty-content checks in one small wrapper so every caller gets consistent failure behavior instead of duplicating indexing logic.

```python
from openai import OpenAI

def ask_llm(
    client: OpenAI,
    prompt: str,
    *,
    model: str = "openai/gpt-4o-mini",
    system: str | None = None,
    temperature: float = 0.0,
    max_tokens: int = 256,
) -> str:
    messages = ([{"role": "system", "content": system}] if system else []) + [
        {"role": "user", "content": prompt}
    ]
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        temperature=temperature,
        max_tokens=max_tokens,
        timeout=30.0,
    )
    if not response.choices or response.choices[0].message.content is None:
        raise ValueError(f"Empty response from model={model}")
    return response.choices[0].message.content.strip()
```
