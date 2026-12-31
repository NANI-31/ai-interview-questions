# Structured Outputs — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What makes a response machine-readable?

**Answer**  
A response is machine-readable when it follows a strict, predictable syntax and contract—consistent field names, stable types, closed enums, and unambiguous nulls—so downstream code parses it deterministically without regex guessing or brittle string splitting. Formatting like Markdown prose or conversational preambles (`"Sure! Here is the JSON:"`) breaks naive parsers.

## 2. How does valid JSON differ from schema compliance?

**Answer**  
Valid JSON only guarantees syntactically parseable data (`{"foo": "bar"}` passes `json.loads`). Schema compliance additionally verifies the required keys, exact value types, enum sets, numeric ranges, array bounds, and whether extra keys are forbidden. A response like `{"rating": "five"}` is valid JSON yet fails a schema requiring an integer `1–5`.

## 3. What is the distinction between an omitted key and an explicit null?

**Answer**  
An omitted key means the property was not supplied at all (often triggering a default or `missing` validation error), whereas an explicit `null` means the sender intentionally acknowledged the field and reported no value (`"order_id": null`). That distinction matters during extraction: requiring explicit `null` proves the model checked the field instead of silently forgetting it.

## 4. How do required fields and default values interact?

**Answer**  
In most schema libraries (like Pydantic), a field without a default is required—omitting it fails validation—while adding a default supplies a fallback value when omitted. The common trap is giving a critical field a silent default (like `urgency: str = "low"`): missed extractions look valid while skewing real metrics and routing.

## 5. What fields would you request to turn a customer complaint into a support ticket?

**Answer**  
Request tightly scoped routing and extraction fields—issue category, factual summary, urgency, nullable order ID, and any missing info needed for follow-up—so downstream queues can act immediately without re-reading raw text.

```json
{
  "category": "billing",
  "summary": "Customer reports being charged twice for the same order.",
  "urgency": "high",
  "order_id": "ORD-4821",
  "needs_clarification": false,
  "missing_details": []
}
```

## 6. How would you distinguish the ticket category from its urgency?

**Answer**  
`category` answers *what kind of problem* it is (routing ownership: billing, delivery, technical, account), while `urgency` answers *how soon* someone must act (SLA/severity: low, medium, high). Combining them into labels like `"urgent_billing"` explodes the label space and makes independent analytics and routing rules brittle.

## 7. When should an extraction schema allow a missing order ID?

**Answer**  
Allow `null` whenever a valid message might not reference an order—pre-sales questions, login/account issues, general feedback, or complaints where the customer forgot to paste the ID. Making `order_id` strictly non-nullable on all messages forces the model to either fail validation or hallucinate a fake ID just to complete the JSON.

## 8. Why should a category be restricted to a short list of values?

**Answer**  
Constraining categories to a small, mutually exclusive `enum`/`Literal` eliminates near-duplicate drift (`"refund"`, `"Refunds"`, `"money back"`) that fragments dashboards and breaks deterministic routing rules. Keep the list concise enough that reviewers and LLMs can distinguish every boundary cleanly, and include `"other"` or `"unknown"` for out-of-scope inputs.

## 9. How would you represent an amount that the customer never mentioned?

**Answer**  
Use a nullable numeric field (`amount: float | None`) and represent an unmentioned value as explicit JSON `null`—never `0`, `0.0`, or `""`. Storing `0` corrupts average order value and refund totals because code cannot tell `"customer mentioned $0"` apart from `"no amount was stated."`

## 10. How would you distinguish a missing score from a genuine zero?

**Answer**  
Always test explicitly for `None` (`if score is None:`), never truthiness (`if not score:`), because numeric `0` and `0.0` are falsy in Python yet represent valid observed measurements. Using `if not score:` is a classic silent bug that drops genuine zero ratings or confidence values as if they were missing.

## 11. How could you check whether each extracted value is supported by the original review?

**Answer**  
Run targeted grounding checks after parsing: verify extracted IDs, dates, and amounts actually appear in the normalized source text, require short verbatim evidence quotes for free-text claims when risk is high, and audit a sample against human labels (or a separate verifier model) for paraphrased fields like `summary`.

## 12. What would you do with an unexpected extra property?

**Answer**  
Apply an explicit schema policy: use `extra="forbid"` to reject unexpected keys on action, routing, or tool-call payloads where rogue fields could alter behavior; use `extra="ignore"` only for tolerant read paths where forward compatibility matters. Silently accepting unvalidated extra keys can mask prompt drift or provider wrapper bugs.

## 13. Why can a structurally correct answer still contain fabricated facts?

**Answer**  
Schema validation checks *shape, types, and bounds*—not grounding or truth. A hallucinated `"order_id": "ORD-9999"` or wrong `"urgency": "low"` passes every JSON and Pydantic check cleanly. Treat structural validity as the minimum entry gate, then layer factual grounding checks, deterministic lookups (e.g., verify order ID exists in DB), and evals on top.

## 14. How would you handle a truncated JSON response?

**Answer**  
Inspect `finish_reason` (`"length"` signals truncation) before parsing, reject incomplete JSON rather than trying fragile bracket-patching hacks, and inspect whether `max_tokens` was too small or the model entered a repetitive loop. Retry once with an appropriate token budget or tighter schema/prompt, and otherwise record a clean `truncated_output` failure.

## 15. How would you collect one valid result or one failure record per input when processing several reviews?

**Answer**  
Preserve each input's unique `id` and append exactly one tagged record—either `"ok"` with the dumped validated payload or `"error"` with a sanitized failure reason—so output length always equals input length and nothing silently vanishes.

```python
from pydantic import ValidationError

def process_reviews(items: list[dict], extract_fn) -> list[dict]:
    records = []
    for item in items:
        item_id = item["id"]
        try:
            parsed = extract_fn(item["text"])
            records.append({"id": item_id, "status": "ok", "data": parsed.model_dump(), "error": None})
        except ValidationError as exc:
            records.append({
                "id": item_id,
                "status": "schema_error",
                "data": None,
                "error": [e["type"] for e in exc.errors()],
            })
        except Exception as exc:
            records.append({"id": item_id, "status": "error", "data": None, "error": type(exc).__name__})
    return records
```

## 16. How would you measure schema failures separately from extraction errors?

**Answer**  
Compute two distinct stages in your eval funnel: first measure **schema failure rate** (parse, truncation, and Pydantic errors ÷ total inputs) across *all* attempts, then measure **field-level extraction accuracy** (missing, wrong, and unsupported values) strictly among schema-valid records—plus end-to-end usable rate across everything. Separating them reveals whether to fix formatting/retries or improve prompts/grounding.
