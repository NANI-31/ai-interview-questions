1. What problem does a Pydantic model solve at an API boundary?
2. How does a `BaseModel` differ from a plain type annotation?
3. What happens when a numeric string is supplied to an integer field?
4. How would you define a `SupportTicket` class using `BaseModel` with a summary, priority and confidence score?
5. What does `Literal["low", "medium", "high"]` allow for a priority field?
6. How would you use `Field(ge=0, le=1, description=...)` to describe a confidence score?
7. What happens at exactly zero and one when a field is defined with `ge=0` and `le=1`?
8. Why does a helpful field description matter when an LLM fills in a schema?
9. What would happen if a ticket contained the priority `"urgent"` when only low, medium and high are permitted?
10. How does a required field that accepts `None` differ from a field that defaults to `None`?
11. How do `model_validate` and `model_validate_json` differ?
12. What distinguishes `model_dump` from `model_dump_json`?
13. How would you print a validated support ticket as readable JSON with `model_dump_json(indent=2)`?
14. What does `SupportTicket.model_fields.keys()` tell you about a schema?
15. How do you access a field on a validated Pydantic object?
16. How would you catch `ValidationError` and inspect `e.errors()` to identify a missing field?
17. How would you test the same model against a valid ticket, an invalid category and an out-of-range score?
18. How would you prevent one invalid entry from stopping a loop over customer reviews?
