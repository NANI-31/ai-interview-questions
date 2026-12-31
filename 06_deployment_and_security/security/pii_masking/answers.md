# PII Masking — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What information can identify a person in a support ticket?

**Answer**  
Support tickets frequently contain direct identifiers—full names, emails, phone numbers, home addresses, government IDs, payment card numbers—plus quasi-identifiers like account IDs, IP addresses, order numbers, device serials, or unique medical/billing descriptions. Free-text bodies and screenshots also hide sensitive strings inside quoted email signatures, so masking must inspect structured fields, headers, and unstructured prose alike.

## 2. How do redaction, masking and reversible substitution differ?

**Answer**  
**Redaction** permanently removes sensitive data (replacing with `[REDACTED]`), making recovery impossible. **Masking** partially obscures values (like `••••-1234`) so operators recognize shape or confirm identity without seeing the full secret. **Reversible substitution** (pseudonymization/tokenization) replaces values with typed placeholders (`[EMAIL_1]`) backed by an isolated lookup vault so authorized downstream steps can restore originals securely.

## 3. When is reversible masking necessary?

**Answer**  
Use reversible substitution when an external or untrusted component (such as a third-party LLM) must reason over entity relationships or draft a personalized response referencing a specific customer, order, or email—yet must never see the real PII. Once the draft returns, a trusted internal boundary validates placeholders and restores original values strictly for authorized internal storage or delivery.

## 4. How would you assign consistent placeholders to repeated mentions within one message?

**Answer**  
Maintain a per-message mapping table keyed by `(entity_type, normalized_value)`—lowercasing emails, stripping formatting from phones—and assign incrementing typed tokens like `[EMAIL_1]` or `[PHONE_1]`. Reusing the same token whenever a normalized value repeats preserves coreference for downstream LLM reasoning so the model knows the sender referenced the same address twice.

```python
import re

EMAIL_RE = re.compile(r"\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b")

def mask_emails_consistent(text: str) -> tuple[str, dict[str, str]]:
    value_to_token: dict[str, str] = {}
    token_to_value: dict[str, str] = {}

    def replace(match: re.Match[str]) -> str:
        raw = match.group(0)
        key = raw.lower()
        if key not in value_to_token:
            token = f"[EMAIL_{len(value_to_token) + 1}]"
            value_to_token[key] = token
            token_to_value[token] = raw
        return value_to_token[key]

    return EMAIL_RE.sub(replace, text), token_to_value
```

## 5. How should identical names in separate tickets be handled?

**Answer**  
Scope placeholder mappings strictly to a single ticket or request (`ticket_id`), never globally across customers. Generating `[PERSON_1]` independently per ticket avoids cross-ticket correlation leaks, prevents merging two distinct people who happen to share a name ("Alex Chen"), and ensures deleting one ticket's temporary map never corrupts another ticket's processing.

## 6. Where should the map between placeholders and original values be stored?

**Answer**  
Keep the token-to-value vault inside your trusted security boundary—encrypted at rest with tenant/key isolation (such as ephemeral Redis with TLS/encryption or an encrypted database column with strict IAM)—never in LLM prompts, model memory, client-side responses, or unencrypted logs. Access to the vault must require explicit authorization separate from the model-facing pipeline.

## 7. How would you preserve a ticket's meaning after masking?

**Answer**  
Replace detected spans with **typed semantic placeholders** (`[EMAIL_1]`, `[PHONE_1]`, `[ORDER_ID_1]`) rather than uniform `***` blobs, keeping surrounding grammar, punctuation, and sentence structure intact. For non-sensitive business attributes (product tier, error codes, timestamps), leave them unmasked so classification, sentiment, and troubleshooting models retain full diagnostic signal without seeing personal identity.

## 8. What should happen if a model changes a placeholder?

**Answer**  
Never guess or fuzzy-match mutated placeholders (like `[EMAIL1]` or `[email_1]`), because restoring the wrong customer's value causes a cross-entity privacy breach. Run a strict post-generation check comparing output placeholders against the issued map: reject or route to human review any unknown, altered, or unexpectedly duplicated tokens before sending the response externally.

```python
import re

TOKEN_RE = re.compile(r"\[[A-Z_]+_\d+\]")

def restore_strict(text: str, token_to_value: dict[str, str]) -> str:
    def replace(match: re.Match[str]) -> str:
        token = match.group(0)
        if token not in token_to_value:
            raise ValueError(f"Unknown or mutated placeholder detected: {token}")
        return token_to_value[token]

    return TOKEN_RE.sub(replace, text)
```

## 9. How would you prevent restored values from reaching an external provider?

**Answer**  
Enforce an architectural trust boundary: run masking at egress *before* any external LLM, analytics, or webhook call, and execute restoration strictly in the final trusted formatting step right before delivering to an authorized user. Add automated egress assertions/scanners failing any outbound provider payload that contains raw vault values or unmasked PII regex matches.

## 10. Why can a rule that detects phone numbers also hide valid order numbers?

**Answer**  
Naive digit-count regexes (e.g., matching any 9–11 digit sequence) collide heavily with order IDs, tracking numbers, invoice references, and Unix timestamps. Reduce false positives by checking contextual anchors (`call me at`, `tel:`), validating country/format rules via dedicated libraries like `phonenumbers`, and maintaining explicit allow-patterns for structured internal prefixes (`ORD-`).

## 11. How would you measure missed sensitive values and unnecessary masking on synthetic tickets?

**Answer**  
Build a labeled synthetic evaluation set covering edge cases—international phones, obfuscated emails, names resembling common words, and realistic order numbers. Track **entity-level recall** (missed PII = false negatives, usually weighted highest for safety) and **precision** (over-masking valid business IDs = false positives), plus end-to-end task accuracy after masking, gating pipeline changes in CI.

## 12. How should placeholders be handled in logs and checkpoints?

**Answer**  
Log and checkpoint only the *masked* text containing placeholders (`[EMAIL_1]`), never raw PII or the plaintext restoration map. If durable workflow checkpoints must resume across restarts, store only an opaque vault reference ID pointing to an encrypted, TTL-bounded mapping record—so reading workflow debug traces or LangGraph checkpoints never exposes sensitive user attributes.

## 13. When should a temporary mapping be deleted?

**Answer**  
Apply the principle of shortest necessary retention: delete or TTL-expire the reversible map immediately once the request completes and its final restored output is delivered (or persisted to authorized storage). For asynchronous human-review queues, cap TTL tightly (e.g., hours to days) and purge immediately on closure or erasure requests so the vault cannot accumulate long-lived breach exposure.
