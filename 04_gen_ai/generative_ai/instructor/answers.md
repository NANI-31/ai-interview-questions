# Instructor — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does Instructor add to a language model client?

**Answer**  
Instructor wraps an LLM client so calls accept a Pydantic `response_model`, inject the model's JSON schema into the request (via tool calling or structured JSON modes), and automatically parse and validate the output. If validation fails, it feeds the error back to the model for bounded retries. A common pitfall is assuming schema validity guarantees factual accuracy—Instructor enforces shape and constraints, not truth.

## 2. How would you connect `instructor.from_openai` to an OpenAI client configured for OpenRouter?

**Answer**  
Build a standard `OpenAI` client pointing at OpenRouter's base URL with an explicit timeout and an environment-loaded API key, then wrap it with `instructor.from_openai`. Use `Mode.JSON` when targeting providers or models that handle JSON mode more reliably than tool calling.

```python
import os
import instructor
from openai import OpenAI

api_key = os.environ["OPENROUTER_API_KEY"]
base_client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key=api_key,
    timeout=30.0,
    max_retries=2,
)
client = instructor.from_openai(base_client, mode=instructor.Mode.JSON)
```

## 3. What does the `response_model` argument to `client.chat.completions.create` specify?

**Answer**  
`response_model` specifies the Pydantic `BaseModel` class (or container such as `Iterable[Item]`) that defines the expected structured output contract. Instructor derives the JSON schema, field descriptions, and validation rules from that class to constrain the LLM call and parse the reply. Watch out for overly deep or vague schemas—missing field descriptions often force the model to guess intent.

## 4. What object should the caller receive after successful validation?

**Answer**  
After successful validation, the caller receives a typed instance of the requested Pydantic class, not a raw dictionary or JSON string. That gives downstream code attribute access, IDE autocompletion, and guaranteed types and bounds—for example, `ticket.urgency` is already verified against its allowed `Literal` values. If you still need raw metadata like token usage, use `create_with_completion`.

## 5. How would you define an `ExtractedTicket` model for a category, summary and urgency level?

**Answer**  
Subclass `BaseModel` and constrain `category` and `urgency` with `Literal` values, keep `summary` concise with `Field`, and add explicit descriptions so the LLM maps edge cases accurately. Allowing `extra="forbid"` rejects hallucinated keys early.

```python
from typing import Literal
from pydantic import BaseModel, ConfigDict, Field

class ExtractedTicket(BaseModel):
    model_config = ConfigDict(extra="forbid")

    category: Literal["billing", "delivery", "technical", "account", "other"] = Field(
        description="Primary issue type stated by the customer."
    )
    summary: str = Field(
        min_length=5,
        max_length=240,
        description="One-sentence summary using only facts in the message.",
    )
    urgency: Literal["low", "medium", "high"] = Field(
        description="Urgency based on stated deadlines or service blockage."
    )
```

## 6. How would you extract a rating and feedback summary using a `FeedbackEntry` model?

**Answer**  
Define a bounded integer `rating` and a concise `summary` on `FeedbackEntry`, then pass `response_model=FeedbackEntry` along with bounded retries and a low temperature for repeatable extraction. Catch `InstructorRetryException` separately from provider errors so failed extractions don't crash the pipeline.

```python
from instructor.exceptions import InstructorRetryException
from pydantic import BaseModel, Field

class FeedbackEntry(BaseModel):
    rating: int = Field(ge=1, le=5, description="Explicit customer rating from 1 to 5.")
    summary: str = Field(min_length=3, max_length=200, description="Brief factual summary.")

def extract_feedback(client, review: str) -> FeedbackEntry | None:
    try:
        return client.chat.completions.create(
            model="openai/gpt-4o-mini",
            response_model=FeedbackEntry,
            temperature=0.0,
            max_retries=2,
            messages=[
                {"role": "system", "content": "Extract rating and summary from the review."},
                {"role": "user", "content": review},
            ],
        )
    except InstructorRetryException:
        return None
```

## 7. How would you turn several successful Instructor responses into a list of dictionaries for a Pandas DataFrame?

**Answer**  
Call `model_dump()` on each validated Pydantic instance to convert it into a plain Python dictionary, then pass the resulting list to `pd.DataFrame`. Filtering out `None` entries prevents failures when partial batches include skipped rows.

```python
import pandas as pd

records = [item.model_dump() for item in results if item is not None]
df = pd.DataFrame(records)
```

## 8. How do validation failures differ from provider errors?

**Answer**  
Validation failures occur after the API responds successfully, when the returned JSON fails Pydantic parsing or field constraints such as a missing key or out-of-range integer. Provider errors happen at the transport or API layer—authentication (`401`), rate limits (`429`), timeouts, or `5xx` outages—and won't be fixed by altering the prompt. Separating them lets you retry network blips blindly while sending schema feedback only for validation errors.

## 9. What information should be supplied during a corrective retry?

**Answer**  
Supply the exact Pydantic validation error (field path, violated constraint, and brief message) alongside the prior malformed output and the original source text. Keep the feedback strictly scoped to the contract without suggesting fabricated placeholder values. For example, telling the model "`urgency` must be one of `low`, `medium`, `high`" fixes casing mistakes like `"High"` without distorting the underlying facts.

## 10. When could repeated validation retries make an extraction less trustworthy?

**Answer**  
Repeated retries become harmful when a required field cannot be answered from the input, because persistent error feedback pressures the model to hallucinate a plausible value just to satisfy the schema. For example, if a complaint omits an order ID on a non-nullable field, retry 3 often invents one like `"ORD-12345"`. Fix the schema to allow `None` or an explicit `insufficient_info` status instead of increasing `max_retries`.

## 11. What should a safe extraction function return if an input contains no meaningful ticket details?

**Answer**  
Return a clearly tagged outcome—either `None` alongside a reason code or a discriminated result such as `status="insufficient_information"` with nullable ticket fields—rather than forcing dummy values. Downstream routers can then send vague inputs (like `"help"` or an empty string) to a clarification flow instead of filing misleading tickets. Explicitly representing absence keeps schema pass rates honest and prevents silent hallucinations.

## 12. How would you compare the same extraction with plain JSON parsing and Instructor?

**Answer**  
Run both approaches on the exact same held-out dataset, model, prompt intent, and target schema, then log invalid-output rate, per-field accuracy, total tokens (including retries), latency, and lines of glue code. Plain `json.loads` has zero retry overhead and exposes raw failure modes, while Instructor automates validation and self-correction. Comparing cost per *valid, factually correct* record reveals whether retries pay for themselves.

## 13. How would you test that an extracted order ID appears in the original customer message?

**Answer**  
Normalize both the extracted ID and source text consistently (stripping whitespace, unifying case, and handling optional `#` or hyphens), then verify membership using word boundaries so partial matches like `"123"` inside `"12345"` fail. Treat `None` as valid only when no ID exists in the text.

```python
import re

def normalize_id(value: str) -> str:
    return re.sub(r"[^A-Z0-9]", "", value.upper())

def test_order_id_grounded(extracted_id: str | None, message: str) -> None:
    if extracted_id is None:
        return
    token = normalize_id(extracted_id)
    candidates = [normalize_id(m) for m in re.findall(r"[A-Za-z0-9#-]{4,}", message)]
    assert token in candidates, f"Order ID {extracted_id!r} not found in message"
```

## 14. How would you test Instructor integration with a malformed first response followed by a valid one?

**Answer**  
Use a fake client returning a sequence of two scripted responses—the first violating a constraint (such as an invalid `Literal` or out-of-range rating), the second valid—and assert that two calls were made and the returned object passes Pydantic validation. This verifies the retry wiring deterministically without live API costs or flakiness.

```python
from types import SimpleNamespace
import instructor
from pydantic import BaseModel, Field

class FeedbackEntry(BaseModel):
    rating: int = Field(ge=1, le=5)
    summary: str

def _make_reply(payload: str):
    return SimpleNamespace(
        id="fake",
        choices=[SimpleNamespace(message=SimpleNamespace(role="assistant", content=payload, tool_calls=None))],
        usage=SimpleNamespace(prompt_tokens=10, completion_tokens=10, total_tokens=20),
    )

def test_retry_recovers_from_malformed_json(monkeypatch):
    replies = iter([_make_reply('{"rating": 9, "summary": "bad"}'), _make_reply('{"rating": 5, "summary": "great"}')])
    calls = []

    def fake_create(**kwargs):
        calls.append(kwargs)
        return next(replies)

    fake = SimpleNamespace(chat=SimpleNamespace(completions=SimpleNamespace(create=fake_create)))
    client = instructor.from_openai(fake, mode=instructor.Mode.JSON)
    result = client.chat.completions.create(
        model="test-model",
        response_model=FeedbackEntry,
        max_retries=2,
        messages=[{"role": "user", "content": "Loved it, 5/5"}],
    )
    assert len(calls) == 2
    assert result == FeedbackEntry(rating=5, summary="great")
```

## 15. What would you record when all attempts fail?

**Answer**  
Record a structured failure log containing the input reference ID, model and schema version, attempt count, elapsed latency, total tokens billed, and a sanitized error class with failing field paths (such as `loc=["urgency"], type="literal_error"`). Never dump raw secrets or unredacted customer PII into error logs. Those fields make failures debuggable, alertable, and directly usable for expanding regression test sets.
