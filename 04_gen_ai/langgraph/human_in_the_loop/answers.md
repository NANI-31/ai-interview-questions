# Human in the Loop — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Which cases should pause for human review?

**Answer**  
Pause whenever a decision carries meaningful downside risk or lacks reliable evidence: low-confidence classifications, high-impact actions (large refunds, account deletions, external emails), conflicting retrieved sources, missing policy coverage, or exhausted retry loops. Routine, low-risk requests backed by clear policy can proceed automatically while keeping reviewers focused where judgment matters.

## 2. How does reviewing a draft differ from approving an action?

**Answer**  
**Reviewing a draft** evaluates the quality, accuracy, and tone of generated text before a user sees it. **Approving an action** grants explicit authorization for a specific state-changing operation (such as issuing a \$500 refund to order `#42`). Separating the two ensures approving wording never implicitly triggers irreversible side effects.

## 3. What evidence should a reviewer see before deciding?

**Answer**  
Present a compact, structured bundle: the customer's original request, the relevant policy passages or tool outputs retrieved, the proposed draft or action parameters, the exact trigger reason (for example `"missing_policy"` vs `"low_confidence"`), and any unresolved uncertainties or conflicting signals. Forcing reviewers to hunt for raw logs slows queues and raises rubber-stamp errors.

## 4. How would you represent a needs-review flag in a support graph's state?

**Answer**  
Model review state explicitly with a boolean flag, a machine-readable reason, and a distinct delivery status so downstream routing and audits never have to infer review status from free text.

```python
from typing import Literal, Optional, TypedDict

class SupportState(TypedDict, total=False):
    message: str
    draft: str
    needs_review: bool
    review_reason: Optional[str]
    status: Literal["draft", "pending_review", "approved", "sent", "rejected"]
```

## 5. How would you use an ordinary conditional route to end a run with a draft marked for review?

**Answer**  
Route flagged state to a dedicated review-staging node that sets `status="pending_review"` and transitions straight to `END`, bypassing the sender node completely.

```python
def stage_for_review(state: SupportState) -> dict:
    return {
        "needs_review": True,
        "status": "pending_review",
        "review_reason": state.get("review_reason") or "flagged_by_policy",
    }

def route_delivery(state: SupportState) -> str:
    return "stage_review" if state.get("needs_review") else "send_reply"

builder.add_conditional_edges(
    "draft", route_delivery, {"stage_review": "stage_review", "send_reply": "send_reply"}
)
builder.add_edge("stage_review", END)
```

## 6. Which decisions would you keep outside the model when a request involves a refund?

**Answer**  
Keep eligibility rules (return window, item condition), monetary limits, customer/agent authorization, idempotency checks, and actual payment execution strictly in trusted business logic. The model may summarize the customer's request or draft an empathetic explanation *after* the backend decides—never decide whether money moves or invoke payment APIs unchecked.

## 7. What information does a person need to distinguish a missing policy from a low-confidence classification?

**Answer**  
Display **retrieval evidence** (matched policy IDs, passages, and similarity/relevance status) separately from **classification evidence** (predicted category, numeric confidence score, and brief rationale). A blank retrieval section signals a knowledge-base gap needing policy guidance, whereas populated policy docs with a low category score signal an ambiguous customer message.

## 8. How would you prevent a draft from being treated as an approved response?

**Answer**  
Use an explicit lifecycle enum (`"draft"` → `"pending_review"` → `"approved"` → `"sent"`), store drafts separately from approved payloads, and require the sending service to verify an authorized approval token or record tied to the exact draft version before sending. Never rely on a missing `needs_review` flag to imply approval—default to non-sendable.

## 9. How would you test that a flagged ticket is never sent through the automatic response branch?

**Answer**  
Inject a spy/mock `send_fn` into the automatic response node, invoke flagged fixtures (low confidence, fraud flag, missing policy, missing score), and assert that `status == "pending_review"` and `send_fn.call_count == 0`.

```python
from unittest.mock import Mock

def test_flagged_ticket_never_auto_sends():
    send_fn = Mock()
    graph = build_graph(send_fn=send_fn)
    result = graph.invoke({
        "message": "Please refund $900",
        "needs_review": True,
        "review_reason": "high_value_refund",
    })
    assert result["status"] == "pending_review"
    assert send_fn.call_count == 0
```

## 10. How would you process a reviewer correction without losing the original draft?

**Answer**  
Append an immutable revision record instead of overwriting the original draft in place—linking `original_draft`, `edited_draft`, `reviewer_id`, `reason`, and a timestamp. Preserving both versions gives you a reliable audit trail and clean before/after pairs for evaluating model or prompt regressions later.

```python
def record_revision(state: dict, edited_text: str, reviewer_id: str, reason: str) -> dict:
    revision = {
        "original_draft": state["draft"],
        "edited_draft": edited_text,
        "reviewer_id": reviewer_id,
        "reason": reason,
    }
    return {
        "revisions": [revision],  # reducer: operator.add
        "approved_text": edited_text,
        "status": "approved",
    }
```

## 11. How should a pending approval be handled after a policy change?

**Answer**  
Stamp pending approvals with the governing `policy_version` at creation time. Before executing an approved action or resuming an interrupted run, compare that version against the current policy; if the policy changed, invalidate the stale approval, re-run eligibility checks, and request fresh human sign-off rather than acting on outdated terms.

## 12. How would you measure queue delay and disagreement rates?

**Answer**  
Measure **queue delay** as the distribution (median and p95, not just average) of `decision_timestamp − queued_timestamp` so backlog spikes stay visible. Measure **disagreement rate** as `materially_changed_decisions ÷ total_reviewed_cases`, separating substantive factual/policy edits from minor tone tweaks so you track genuine model error.

## 13. How would you use reviewer feedback without assuming every correction is correct?

**Answer**  
Treat reviewer edits as noisy signal rather than ground truth: randomly audit a sample of corrections against written policy, reconcile cases where reviewers disagree with each other (or with the model), update guidelines or prompts systematically, and validate every proposed change on a held-out evaluation set before rolling it out.
