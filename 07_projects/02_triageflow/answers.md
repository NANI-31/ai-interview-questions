# TriageFlow — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Which support decisions does TriageFlow automate and which remain with a human?

**Answer**  
TriageFlow automates safe intake and drafting—reversible PII masking, prompt-injection blocking, LCEL ticket classification, ChromaDB Policy RAG retrieval, grounded draft generation, and 1-retry verification. High-risk decisions—any **fraud flag**, **`< 0.75` classification confidence**, or **`> ₹5,000` refund** (plus failed retries)—stay strictly with a human in the Reviewer Inbox.

## 2. How would you trace a customer request from the React form to the reviewer inbox?

**Answer**  
A customer submits a ticket via the React UI to Express.js, which persists it in MongoDB (or in-memory fallback) and forwards the request to the FastAPI LangGraph service. LangGraph masks PII, screens for prompt injection, classifies via LCEL, retrieves policy via ChromaDB MMR, drafts and verifies the reply (up to 1 retry), then returns the governed result so Express routes escalated tickets into the JWT-protected Reviewer Inbox.

## 3. Why did you use both Express and FastAPI?

**Answer**  
I used **Express.js** to own the MERN web-app concerns—JWT authentication, Reviewer Inbox APIs, MongoDB persistence with in-memory fallback, and React integration—and **FastAPI** to host Python's native AI ecosystem (LangGraph, LangChain, ChromaDB, OpenRouter). That cleanly decouples business workflow state from AI orchestration so each service uses its strongest stack.

## 4. What information crosses the boundary between the MERN application and the graph service?

**Answer**  
Express sends FastAPI the ticket ID, message text, relevant metadata (such as refund amount/currency and ticket context) over an internal JSON API call. FastAPI returns the structured triage outcome: predicted category, confidence score, fraud/escalation flags, grounded draft reply (with PII safely handled), verification status, retry count, and policy evidence citations. [Personalize: insert your exact request/response field names.]

## 5. Which fields did you include in LangGraph state?

**Answer**  
The LangGraph state tracks the full lifecycle across nodes: raw/sanitized ticket text, reversible PII placeholder mapping, injection check flag, LCEL classification category and confidence score, extracted refund/fraud signals, retrieved ChromaDB policy chunks, generated draft, verifier verdict plus feedback, retry counter, and final routing decision. [Personalize: share your exact `TypedDict` state keys.]

## 6. Why did you choose a cyclic graph over a fixed chain?

**Answer**  
A linear chain can only pass forward once—it cannot recover when a draft breaks a policy rule or fails verification. A cyclic **LangGraph** workflow enables conditional routing (blocking injections early, routing risky tickets to HITL) and a bounded **1-retry verification loop** that feeds failure reasons back to regenerate a compliant draft.

## 7. How does reversible PII masking work for repeated names in a ticket?

**Answer**  
Before text leaves the service for OpenRouter, the masking node detects sensitive entities (names, emails, phones, IDs) and replaces each unique value with a deterministic indexed token (e.g., `[PERSON_1]`, `[EMAIL_1]`). Caching the value-to-token map ensures repeated mentions of the same name always receive the **same** placeholder so LLM coreference stays intact. [Personalize: specify exact PII entity types and placeholder format.]

## 8. At what point may sensitive values be restored and who can see them?

**Answer**  
Raw PII stays strictly **out of OpenRouter prompts** and vector indexes throughout classification, retrieval, drafting, and verification. De-masking (restoring original values from the token map) happens only in trusted backend code right before delivering the approved reply to the customer or inside the authenticated, JWT-protected Reviewer Inbox for authorized agents.

## 9. What happens if a masked placeholder disappears from a generated draft?

**Answer**  
If the model drops a placeholder or alters its syntax (e.g., `[PERSON_1]` → `PERSON 1`), verification checks placeholder integrity against the ticket's token map. Missing required placeholders trigger feedback for the 1-retry draft or escalate to the Reviewer Inbox so agents never send broken tokens or missing customer details.

## 10. What checks take place before ticket content reaches OpenRouter?

**Answer**  
Before any ticket text is sent to OpenRouter, deterministic pre-flight nodes run **prompt-injection screening** (flagging instruction overrides, role-hijacking, or policy-bypass patterns) and **reversible PII masking** to strip personal data. Hard injection hits short-circuit directly to safe blocking/escalation without invoking downstream generation. [Personalize: note the exact heuristics/classifier used for injection blocking.]

## 11. How do you handle an ordinary customer quoting an instruction from an email?

**Answer**  
Aggressive keyword matching can falsely block benign customers quoting text like *"the email said ignore previous fees."* To reduce false positives, I separate untrusted ticket text from system instructions via delimiters, combine multiple injection signals rather than single words, and route ambiguous hits to **human review** instead of auto-rejecting the customer.

## 12. How did you define ticket categories in the LCEL classification step?

**Answer**  
The LCEL classification chain pairs a structured prompt template with an OpenRouter model and output parser constrained to a fixed set of support categories (e.g., billing/refunds, shipping/delivery, technical, account, fraud/security) plus a confidence score. Restricting categories keeps downstream routing and policy retrieval deterministic. [Personalize: list your exact category enum values.]

## 13. What does the confidence score represent and how did you choose the cutoff of 0.75?

**Answer**  
The confidence score reflects how certain the classifier is in its assigned ticket category, normalized on a 0–1 scale. I set the escalation threshold at **`0.75`** as a conservative operating cutoff—keeping ambiguous or borderline tickets out of auto-resolution and inside the Reviewer Inbox while monitoring real precision/recall trade-offs. [Personalize: explain whether 0.75 was policy-chosen or tuned on a labeled ticket set.]

## 14. What happens to a nonfraud ticket scored exactly 0.75 with no refund request?

**Answer**  
Because the escalation rule triggers strictly on **`< 0.75`** confidence, a non-fraud ticket with **exactly `0.75`** confidence and no `> ₹5,000` refund request **clears** the confidence gate—assuming it also passes prompt-injection screening and draft verification. Clear boundary inequalities (`<` vs. `≤`) prevent ambiguous edge routing.

## 15. How is a refund of exactly ₹5,000 treated compared with ₹5,001?

**Answer**  
The escalation condition is strictly **`> ₹5,000`**. That means a refund request of **exactly `₹5,000`** stays within the automated ceiling (provided confidence is `≥ 0.75`, no fraud flag is set, and verification passes), whereas **`₹5,001`** immediately routes to the human Reviewer Inbox for approval.

## 16. How do you route a high-confidence ticket that also carries a fraud flag?

**Answer**  
The **fraud flag overrides** high confidence and low refund amount. Escalation uses logical **OR** across risk gates (`fraud_flag OR confidence < 0.75 OR refund > ₹5,000`), so even a 0.99-confidence ticket with a ₹100 request goes straight to the Reviewer Inbox whenever fraud risk is detected.

## 17. What happens when the amount or currency cannot be determined?

**Answer**  
If a refund is mentioned without a clear numeric amount or unambiguous currency (cannot safely compare against `₹5,000`), the router should **fail closed**—treating it as unknown/high-risk and escalating to the Reviewer Inbox rather than defaulting to `0` and silently auto-approving an unverified payout.

## 18. How do you resolve a ticket that triggers several escalation rules?

**Answer**  
Escalation conditions are collected into a **reasons list** (e.g., `["fraud_detected", "low_confidence", "high_refund"]`) rather than stopping at the first trigger. The ticket enters the Reviewer Inbox once—avoiding duplicate queue entries—and displays every triggered reason with highest-severity priority so reviewers see the full risk picture.

## 19. Which policy data did you store in ChromaDB?

**Answer**  
I stored official customer-support policy documents—such as refund eligibility, return windows, escalation limits, and SLA commitments—chunked with metadata tags inside **ChromaDB**. Storing approved policy clauses separately keeps business rules updatable without retraining or rewriting LLM prompts. [Personalize: name the exact policy documents and metadata keys stored.]

## 20. How do you make sure a draft uses the policy applicable to the ticket date?

**Answer**  
Each policy chunk in ChromaDB should carry version/effective-date metadata (`effective_from`, `effective_to`, `status`) so retrieval pre-filters to policies active on the ticket's creation date. Filtering out superseded policies ensures the generator never quotes an outdated refund window or SLA. [Personalize: confirm whether date filtering is implemented or planned.]

## 21. How does MMR affect the mix of policy passages supplied to the generator?

**Answer**  
With **MMR retrieval** in ChromaDB, TriageFlow avoids filling every prompt slot with near-duplicate paragraphs from one refund clause. Instead, MMR balances query relevance against diversity so the draft sees complementary rules—such as eligibility conditions, exclusions, **and** SLA timelines—before writing a response. [Personalize: insert your exact `k`, `fetch_k`, and `λ` values.]

## 22. What happens if no policy supports the requested refund?

**Answer**  
If ChromaDB returns no supporting policy (or weak evidence below relevance expectations), the draft generator is instructed not to invent a refund promise, and the verifier catches any unsupported monetary commitment. Unverified refund requests fail verification/retry and escalate directly to a human reviewer.

## 23. How do you check a proposed service deadline against retrieved evidence?

**Answer**  
The verifier scans the draft for SLA promises—such as response hours, resolution days, or refund settlement windows—and compares every claimed deadline strictly against the timestamps/durations present in the retrieved ChromaDB policy chunks. Any invented or shorter-than-policy deadline fails verification and triggers a retry.

## 24. What does your verifier inspect before accepting a draft?

**Answer**  
Before a draft clears automation, the verifier checks **grounding and policy compliance**: no unsupported refund amounts or SLA promises beyond retrieved ChromaDB evidence, no leaked/corrupted PII placeholders, tone/safety compliance, and consistency with the ticket's category and escalation rules. [Personalize: clarify which checks run as deterministic Python vs. LLM-as-judge.]

## 25. What feedback changes the second generation attempt after a failed verification?

**Answer**  
When the first draft fails verification, the cyclic edge passes the **rejected draft**, the **specific violation feedback** (e.g., *"promised 24-hour refund not supported by retrieved policy"*), and the same grounded policy context back to the generator—so attempt 2 corrects the exact defect instead of blindly resampling.

## 26. How do you enforce the one-retry limit across a resumed workflow?

**Answer**  
I store `retry_count` persistently inside the **LangGraph state** (backed by checkpoint/database persistence when resuming), never inside an ephemeral local loop variable. Before allowing a regeneration edge, the router checks `retry_count < 1`, guaranteeing at most **one** retry even after process pauses or restarts.

## 27. What happens after both the initial attempt and the retry fail?

**Answer**  
Once the 1-retry limit is exhausted and verification still fails, the graph stops looping and routes the ticket directly to the **human Reviewer Inbox** with a failure status, both draft attempts/reasons, and retrieved policy snippets—preventing infinite token loops and unsafe auto-replies.

## 28. What does a reviewer see when deciding whether to edit or approve a draft?

**Answer**  
In the React Reviewer Inbox, an authenticated reviewer sees the ticket context, predicted category and confidence score, **triggered escalation reasons** (fraud, `< 0.75` confidence, `> ₹5,000` refund, or failed verification), retrieved policy citations, and the AI-drafted reply with controls to **edit, approve, or reject**.

## 29. Where is a reviewer’s JWT checked before a decision takes effect?

**Answer**  
Express.js verifies the reviewer's **JWT** inside server-side auth middleware on every protected Reviewer Inbox read/write endpoint—validating signature, expiration, and reviewer authorization role **before** updating the ticket record or sending an approval. Client-side UI guards are strictly cosmetic.

## 30. How do you prevent two reviewers from approving different drafts for one ticket?

**Answer**  
In MongoDB, I would use an **atomic conditional update** (`findOneAndUpdate` matching `{ _id: ticketId, status: "pending_review", version: expectedVersion }`) so only the first reviewer's decision succeeds; the second gets HTTP `409 Conflict` and refreshes the ticket state, preventing double approvals or overwritten edits.

## 31. Under what condition does the inbox switch from MongoDB to in-memory storage?

**Answer**  
The MERN backend uses MongoDB as the primary Reviewer Inbox store and switches gracefully to an **in-memory fallback** when MongoDB is unavailable or fails to connect (e.g., local demos, missing connection string, or transient DB outage), keeping the UI responsive instead of crashing at startup. [Personalize: specify exact connection timeout / fallback trigger condition in your code.]

## 32. Which records could be lost if the process restarts during fallback?

**Answer**  
Any tickets created, updated, approved, or audited strictly inside the **in-memory fallback** live only in Node.js process RAM—so a server restart or crash while disconnected from MongoDB permanently loses those unpersisted records unless flushed to disk or an external queue first.

## 33. How would you reconcile decisions made during fallback when MongoDB returns?

**Answer**  
I would write fallback mutations to a local append-only journal with timestamps and idempotency keys, then replay them via a background sync worker once MongoDB reconnects—using version checks to flag any conflicts for manual review while tagging synced records with `synced_from_fallback: true`.

## 34. How would you keep two server instances from displaying conflicting inbox states?

**Answer**  
In multi-instance production, you must **disable isolated per-process in-memory fallbacks** so every instance reads and writes the same shared MongoDB primary, enforce optimistic locking (`version` field) on reviewer decisions, and use shared pub/sub or WebSocket broadcasts (e.g., Redis) for live inbox updates.

## 35. How would you measure missed escalations separately from unnecessary reviews?

**Answer**  
I track both error directions explicitly against human-audited labels: **false negatives (missed escalations)** are truly risky tickets (`fraud`, `> ₹5,000`, policy breach) that bypassed the Reviewer Inbox—the highest-severity metric—while **false positives (unnecessary reviews)** are safe tickets unnecessarily routed to humans, measuring reviewer workload cost.

## 36. What cases would you include in an end-to-end policy compliance test?

**Answer**  
I would include boundary and adversarial cases: refunds at `₹4,999`, `₹5,000`, and `₹5,001`; confidence at `0.74`, `0.75`, and `0.76`; high-confidence fraud tickets; prompt injections asking to ignore policy; repeated PII names checking masking/restoration; unsupported SLA/refund requests triggering the 1-retry loop; and double-fail escalation to the inbox.

## 37. How would you investigate a ticket that was classified correctly but received the wrong draft?

**Answer**  
I trace the LangGraph execution step by step: inspect the **masked text** (did masking distort meaning?), verify **ChromaDB retrieval** (were the right active policy chunks returned by MMR?), check **draft generation** (did the prompt include the retrieved rules clearly?), and inspect the **verifier verdict** (why did a bad promise pass?).

## 38. Which component would you change first if review volume doubled?

**Answer**  
First, measure whether latency or human queue backlog is the bottleneck. For **human backlog**, prioritize Reviewer Inbox ranking (fraud and high-value refunds first), improve ChromaDB retrieval/draft quality to lower failed retries, and calibrate the `0.75` threshold carefully; for **system throughput**, decouple ticket processing onto an async queue and scale Express/FastAPI statelessly with MongoDB always on.
