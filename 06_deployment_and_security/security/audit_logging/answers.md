# Audit Logging — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What distinguishes an audit event from an application debug message?

**Answer**  
An audit event is an immutable, structured security record answering who did what to which resource, when, and with what outcome for compliance and forensics. Application debug messages are ephemeral diagnostic traces meant for engineers during troubleshooting. Unlike debug logs, audit records must never be randomly sampled out or silently dropped during high traffic.

## 2. Which fields identify the actor, action, resource and outcome?

**Answer**  
A canonical audit schema captures `actor` (`user_id`, `tenant_id`, role or service identity, source IP), `action` (dot-namespaced verb like `document.read` or `role.updated`), `resource` (type, ID, and optional version), and `outcome` (`allowed`, `denied`, or `error` plus reason code). Include `event_id` and `request_id` to deduplicate retries and correlate related events cleanly.

```json
{
  "event_id": "01J8Z9K2M4N6P8Q0R2S4T6V8W0",
  "request_id": "req_9f2a1c",
  "occurred_at": "2026-01-15T14:22:08.114Z",
  "ingested_at": "2026-01-15T14:22:08.492Z",
  "actor": {"user_id": "usr_42", "tenant_id": "org_7", "type": "user"},
  "action": "document.download",
  "resource": {"type": "document", "id": "doc_99", "version": 3},
  "outcome": "allowed",
  "reason_code": "rbac_role_match"
}
```

## 3. Which events would you capture for document access?

**Answer**  
Capture lifecycle and exposure events: upload initiated/completed, metadata viewed, content read, download, share/permission grant or revocation, export, version creation, and soft or hard deletion. Record both successful accesses and denied attempts so investigators can spot unauthorized enumeration or data exfiltration patterns. Avoid logging full document bodies—store only identifiers, byte counts, and hashes.

## 4. How should failed authorization attempts be represented?

**Answer**  
Log failed authorization as a distinct security event with `outcome: "denied"` and a coarse machine-readable `reason_code` (such as `missing_permission`, `tenant_mismatch`, or `ownership_required`) rather than a generic 500 error. Keep the authenticated actor ID, target resource ID, and requested action intact. Never leak sensitive resource metadata in user responses while retaining structured context internally for alerting.

## 5. How would you trace a user request across an API, worker and database?

**Answer**  
Generate a cryptographically unique `correlation_id` (or W3C `traceparent`) at the API edge and propagate it through HTTP headers, job-queue payloads, and audit records emitted by background workers. In SQL layers, attach the trace ID via session tags or SQL comments so slow or anomalous database activity links directly back to the initiating authenticated user action.

## 6. Why should event time and ingestion time be stored separately?

**Answer**  
`occurred_at` records when the action actually happened according to the emitting service, whereas `ingested_at` records when the central log pipeline persisted it. Separating them exposes queue backlogs, clock skew, and delayed offline retries without distorting the true causal order during incident reconstruction. Always store both in UTC ISO 8601 format with millisecond precision.

## 7. How would you correlate a reviewer decision with the version of a draft?

**Answer**  
Bind every approval or rejection audit event to an immutable snapshot identifier—specifically `draft_id`, monotonic `version_number`, and the content's `sha256` digest—rather than a mutable "current" pointer. If the draft is edited seconds later, reviewers and auditors can still prove which exact bytes were approved, preventing time-of-check-to-time-of-use ambiguity during disputes or regulatory reviews.

## 8. What should be omitted from an authentication event?

**Answer**  
Strictly omit plaintext passwords, password reset tokens, session cookies, raw JWTs, API keys, MFA secrets, and unmasked recovery codes from authentication logs. Storing secrets turns the log store into a high-value credential breach multiplier. Record only non-secret identifiers such as `user_id` (when known), a truncated token ID (`jti`), authentication method, failure category, and hashed IP if retention requires minimization.

## 9. How would you prevent duplicate audit records after a retry?

**Answer**  
Assign a deterministic or caller-supplied `event_id` (for example, derived from the idempotency key plus event type) and enforce a unique constraint or upsert-ignore semantic in the audit sink. Using the transactional outbox pattern ensures the business state change and its audit record commit atomically, eliminating duplicate writes caused by mid-flight network timeouts or consumer redelivery.

```python
import hashlib
import sqlite3

def record_audit_event(conn: sqlite3.Connection, idempotency_key: str, action: str, actor_id: str, outcome: str) -> bool:
    event_id = hashlib.sha256(f"{idempotency_key}:{action}".encode("utf-8")).hexdigest()
    cur = conn.execute(
        """
        INSERT OR IGNORE INTO audit_events (event_id, actor_id, action, outcome)
        VALUES (?, ?, ?, ?)
        """,
        (event_id, actor_id, action, outcome),
    )
    conn.commit()
    return cur.rowcount == 1
```

## 10. How do you handle an audit write failure during a sensitive operation?

**Answer**  
Apply a fail-closed policy for high-risk mutations (role grants, exports, deletions, payment approvals): write the audit event inside the same database transaction or abort the action if persistence fails. For lower-risk reads, buffer briefly to a durable local queue with backpressure alerts rather than silently swallowing errors. Document explicit failure semantics per action sensitivity tier.

## 11. Who should be able to read or modify audit history?

**Answer**  
Audit history must be append-only for application workloads—even administrators and engineers should have zero `UPDATE` or `DELETE` privileges on live logs to preserve non-repudiation. Restrict read access to designated security, compliance, or tenant-admin roles scoped strictly by `tenant_id`. Back long-term storage with WORM object-lock policies or cryptographic hash chaining so tampering is immediately detectable.

## 12. How would you test that logs remain useful after personal information is removed?

**Answer**  
Run automated integration tests on synthetic records containing known PII (emails, names, tokens) and assert two invariants after redaction: zero raw PII patterns survive anywhere in serialized output, while all correlation and forensic fields (`actor_id`, `tenant_id`, `request_id`, `action`, `resource_id`, `outcome`, timestamps) remain intact. Replay representative incident queries to verify investigations still join cleanly across services.
