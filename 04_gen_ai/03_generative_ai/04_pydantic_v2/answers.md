# Pydantic v2 — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What problem does a Pydantic model solve at an API boundary?

**Answer**  
A Pydantic model defines a single runtime-enforced data contract at your API or LLM boundary: it parses incoming untrusted JSON/dicts, converts compatible types, rejects invalid shapes with structured errors, and emits clean JSON Schema. Without it, bad upstream payloads silently propagate as `KeyError`, `TypeError`, or corrupted business state deep inside your application.

## 2. How does a `BaseModel` differ from a plain type annotation?

**Answer**  
Plain Python type annotations (`x: int`, `priority: str`) are purely static hints—Python ignores them at runtime and happily stores a string or `None`. Subclassing `pydantic.BaseModel` actively compiles validators (in Rust via `pydantic-core` in v2) that parse, coerce, constrain, and reject bad data whenever an object is constructed or validated.

## 3. What happens when a numeric string is supplied to an integer field?

**Answer**  
In Pydantic's default *lax* mode, a valid integer string like `"42"` is coerced into the Python `int` `42` (and floats like `42.0` may coerce too), whereas `"42.5"` or `"abc"` raises a `ValidationError`. In *strict* mode (`ConfigDict(strict=True)` or `StrictInt`), `"42"` is rejected because its runtime type is `str`, not `int`.

## 4. How would you define a `SupportTicket` class using `BaseModel` with a summary, priority and confidence score?

**Answer**  
Declare typed fields using `Literal` for the closed priority set and `Field(ge=0, le=1)` for the bounded confidence score. Add `extra="forbid"` so unexpected hallucinated fields fail loudly.

```python
from typing import Literal
from pydantic import BaseModel, ConfigDict, Field

class SupportTicket(BaseModel):
    model_config = ConfigDict(extra="forbid")

    summary: str = Field(min_length=5, max_length=300, description="Brief factual issue summary.")
    priority: Literal["low", "medium", "high"] = Field(description="Ticket urgency level.")
    confidence: float = Field(ge=0, le=1, description="Model confidence between 0 and 1.")
```

## 5. What does `Literal["low", "medium", "high"]` allow for a priority field?

**Answer**  
It restricts the field strictly to those three exact case-sensitive string values—anything else (`"High"`, `"urgent"`, `"medium "`, or `1`) fails validation with a `literal_error`. In JSON Schema export, Pydantic emits an `enum` list `["low", "medium", "high"]`, which directly helps LLMs and structured-output decoders stick to valid choices.

## 6. How would you use `Field(ge=0, le=1, description=...)` to describe a confidence score?

**Answer**  
Attach `Field` metadata directly as the field's default so Pydantic enforces inclusive numeric bounds (`0 ≤ confidence ≤ 1`) at runtime and embeds the `description` into generated JSON Schema.

```python
from pydantic import BaseModel, Field

class ScoredResult(BaseModel):
    confidence: float = Field(
        ge=0,
        le=1,
        description="Confidence in the assigned category, from 0.0 (no confidence) to 1.0 (certain).",
    )
```

## 7. What happens at exactly zero and one when a field is defined with `ge=0` and `le=1`?

**Answer**  
Both `0` (or `0.0`) and `1` (or `1.0`) pass validation because `ge` (greater than or equal) and `le` (less than or equal) are **inclusive** bounds. If you wanted to exclude the endpoints, you would use strict bounds `gt=0` and `lt=1` instead.

## 8. Why does a helpful field description matter when an LLM fills in a schema?

**Answer**  
Validation constraints catch *format* errors (`confidence=1.4`), but they can't tell an LLM *what a field means*—units, scale, perspective, or tie-breaking rules. Clear `Field(description=...)` strings are emitted directly into the JSON Schema sent to the model, reducing semantic errors like returning percentages (`85`) instead of decimals (`0.85`).

## 9. What would happen if a ticket contained the priority `"urgent"` when only low, medium and high are permitted?

**Answer**  
Pydantic raises a `ValidationError` containing a `literal_error` entry at `loc=("priority",)` explaining that the input should be `'low'`, `'medium'`, or `'high'`. The invalid `SupportTicket` object is never constructed, preventing downstream routing rules from crashing or silently dropping the ticket.

## 10. How does a required field that accepts `None` differ from a field that defaults to `None`?

**Answer**  
`order_id: str | None` keeps the key **required**—omitting it raises a `missing` error, while explicitly passing `null`/`None` succeeds. Adding `= None` makes the key **optional**, allowing both omission and explicit `null`.

```python
from pydantic import BaseModel

class RequiredNullable(BaseModel):
    order_id: str | None          # Key MUST be present; value may be None

class OptionalNullable(BaseModel):
    order_id: str | None = None   # Key may be omitted OR explicitly None
```

## 11. How do `model_validate` and `model_validate_json` differ?

**Answer**  
`model_validate()` validates an existing Python object (such as a `dict` or ORM instance), whereas `model_validate_json()` parses *and* validates raw JSON `str`/`bytes` directly in Rust in a single pass—faster and catching malformed JSON syntax as a `ValidationError` (`json_invalid`).

```python
from pydantic import ValidationError

ticket_from_dict = SupportTicket.model_validate(data_dict)
try:
    ticket_from_json = SupportTicket.model_validate_json(raw_json_str)
except ValidationError as exc:
    print(exc.errors())
```

## 12. What distinguishes `model_dump` from `model_dump_json`?

**Answer**  
`model_dump()` returns a Python `dict` (preserving native Python types like `datetime` or `Enum` unless `mode="json"` is set). `model_dump_json()` serializes directly into a valid JSON `str`, converting complex types automatically for API responses, logs, or file storage.

```python
as_dict = ticket.model_dump()              # Python dict
as_json_safe_dict = ticket.model_dump(mode="json")
as_json_str = ticket.model_dump_json()     # JSON string
```

## 13. How would you print a validated support ticket as readable JSON with `model_dump_json(indent=2)`?

**Answer**  
Call `model_dump_json(indent=2)` on the validated instance—optionally passing `exclude_none=True` if you want to omit unset nullable fields from display output.

```python
ticket = SupportTicket(
    summary="Customer charged twice for invoice #402",
    priority="high",
    confidence=0.94,
)
print(ticket.model_dump_json(indent=2))
```

## 14. What does `SupportTicket.model_fields.keys()` tell you about a schema?

**Answer**  
It returns a view of all declared field names on the `SupportTicket` class (e.g., `dict_keys(['summary', 'priority', 'confidence'])`). That's handy for quick introspection, building CSV headers, or asserting schema fields haven't drifted—note that Pydantic v2 uses `model_fields` (replacing v1's deprecated `__fields__`).

## 15. How do you access a field on a validated Pydantic object?

**Answer**  
Use standard Python attribute access—such as `ticket.priority`, `ticket.summary`, or `ticket.confidence`—not dictionary subscripting (`ticket["priority"]` raises `TypeError`). Attribute access preserves static type checking, IDE autocompletion, and guarantees the value already passed validation.

## 16. How would you catch `ValidationError` and inspect `e.errors()` to identify a missing field?

**Answer**  
Catch `ValidationError` and iterate through `e.errors()`, checking each item's `loc` (field path tuple), `type` (e.g., `"missing"`, `"literal_error"`), and `msg`. Set `include_input=False` when serializing error details to logs that shouldn't retain sensitive user payloads.

```python
from pydantic import ValidationError

try:
    SupportTicket.model_validate({"priority": "high", "confidence": 0.9})
except ValidationError as exc:
    missing = [err["loc"] for err in exc.errors() if err["type"] == "missing"]
    details = [{"loc": err["loc"], "type": err["type"], "msg": err["msg"]} for err in exc.errors()]
    print("Missing fields:", missing, "Details:", details)
```

## 17. How would you test the same model against a valid ticket, an invalid category and an out-of-range score?

**Answer**  
Write independent assertions checking that valid data parses cleanly, invalid `priority` triggers a `literal_error` at `("priority",)`, and out-of-range `confidence` triggers `less_than_equal` / `greater_than_equal` at `("confidence",)`.

```python
import pytest
from pydantic import ValidationError

def test_support_ticket_validation():
    ok = SupportTicket(summary="Late delivery on order 9", priority="medium", confidence=0.8)
    assert ok.priority == "medium"

    with pytest.raises(ValidationError) as bad_cat:
        SupportTicket(summary="Late delivery on order 9", priority="urgent", confidence=0.8)
    assert bad_cat.value.errors()[0]["loc"] == ("priority",)
    assert bad_cat.value.errors()[0]["type"] == "literal_error"

    with pytest.raises(ValidationError) as bad_score:
        SupportTicket(summary="Late delivery on order 9", priority="low", confidence=1.2)
    assert bad_score.value.errors()[0]["loc"] == ("confidence",)
    assert bad_score.value.errors()[0]["type"] == "less_than_equal"
```

## 18. How would you prevent one invalid entry from stopping a loop over customer reviews?

**Answer**  
Wrap validation inside the loop with `try / except ValidationError`, append valid models to a results list, and record failed row IDs plus sanitized error summaries separately so the entire batch finishes cleanly.

```python
from pydantic import ValidationError

valid_tickets, failures = [], []
for row_id, raw in enumerate(raw_reviews):
    try:
        valid_tickets.append(SupportTicket.model_validate(raw))
    except ValidationError as exc:
        failures.append({
            "row_id": row_id,
            "errors": [(e["loc"], e["type"]) for e in exc.errors()],
        })
```
