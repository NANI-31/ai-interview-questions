# Behavioral — Interview answers

[Practice the questions](./interview_questions.md)

## 1. Can you describe a time you took initiative without being asked?

**Answer**  
During CreditGuard, simply fitting a classifier would have met the basic goal, yet default recall was only 16.56%. I proactively implemented asymmetric-cost threshold tuning inside a leakage-safe pipeline and deployed the app on Render and Vercel, lifting recall to 50.87% and holdout profit to ₹26.75Cr (+₹1.78Cr). `[Personalize: swap in a team/internship example if available]`

## 2. When did you have to deliver something with incomplete instructions?

**Answer**  
When requirements are incomplete, I first map the core user need, list my assumptions explicitly, and break the work into small reversible steps. I build a working baseline with clear guardrails—similar to setting confidence and refund thresholds in TriageFlow—then gather feedback quickly so gaps are resolved before final delivery. `[Personalize: add the specific assignment, assumption, and outcome]`

## 3. Can you share an example of making a difficult decision with limited information?

**Answer**  
With limited information, I weigh downside risk first and pick the option that keeps future changes affordable. In projects like SQLPilot, restricting SQLite to read-only access and excluding PII samples from the FAISS index reduced severe error risk while letting analytics proceed safely. `[Personalize: describe a specific real decision, options weighed, and result]`

## 4. When did you change your mind because of someone else's perspective?

**Answer**  
I try to separate the idea from my ego and evaluate feedback against concrete evidence or user impact. When someone points out a simpler path or a risk I overlooked, I verify their reasoning, update my plan directly, and thank them for catching it early. `[Personalize: insert a real conversation where someone changed your view and what changed]`

## 5. How have you handled a commitment that became harder than expected?

**Answer**  
When a commitment grows harder than expected, I re-break the remaining work into small steps, cut non-essential polish, and protect core quality first. I also communicate revised timing early rather than hoping to catch up silently, then finish the most critical deliverable reliably. `[Personalize: add a specific coursework/project milestone and how you completed it]`

## 6. What is an example of doing necessary work that received little recognition?

**Answer**  
Quiet reliability work rarely stands out in a demo, yet it prevents failures later. In DocuMind, tasks like SHA-256 deduplication, PyJWT `organizationId` tenant isolation, and token rotation do not look flashy on screen, yet they are essential for safe multi-tenant RAG. I prioritize that foundational work even when it draws less attention.

## 7. When did you notice a problem before anyone reported it?

**Answer**  
I look actively for edge cases and silent failure modes before users hit them. In SQLPilot, excluding PII samples from FAISS metadata indexing prevented sensitive values from leaking into retrieval context before a query could expose them. Similarly, DocuMind's < 0.20 refusal threshold catches unsupported questions upfront. `[Personalize: add a real team/class incident if preferred]`

## 8. Can you describe a time you helped a peer without taking over their task?

**Answer**  
When helping a peer, I prefer walking through their reasoning, asking guiding questions, and checking the next small debugging step together instead of rewriting their code. That keeps ownership with them while unblocking progress and reinforcing understanding on both sides. `[Personalize: share one real peer you helped, the concept, and how they finished it]`

## 9. When did a small change in your habits make a noticeable difference?

**Answer**  
Switching to planning tasks in small steps before opening my editor noticeably improved my consistency and focus. Instead of bouncing between bugs, docs, and UI tweaks, I finish one concrete subtask, verify it, and move to the next. That reduced context switching across both coursework and deployed builds. `[Personalize: add a measurable habit result]`

## 10. How did you respond when a demonstration failed to go according to plan?

**Answer**  
If a demo breaks, I stay calm, acknowledge what happened plainly without excuses, and walk through the intended behavior using backup evidence such as architecture flow, logs, or saved test outputs. Afterward, I isolate the root cause and add a checklist so the issue cannot repeat. `[Personalize: insert a real demo issue and the fix you made]`

## 11. Can you recall a time when you chose a simpler approach after investing in a complex one?

**Answer**  
When complexity stops improving results, I benchmark the simpler alternative honestly and drop sunk effort. In CreditGuard, optimizing the decision threshold around asymmetric costs with a tuned RandomForest delivered strong value—50.87% recall and +₹1.78Cr holdout profit—without unnecessary architectural bloat. `[Personalize: mention a specific complex idea you replaced with a simpler one]`

## 12. When did you need to say no to a request?

**Answer**  
I say no directly and constructively by explaining the constraint, showing the trade-off against current priorities, and offering a realistic alternative—like deferring a lower-priority feature or delivering a smaller version first. Clear boundaries protect quality and keep commitments honest. `[Personalize: add a real request you declined and the alternative agreed upon]`

## 13. How have you earned someone's trust over time?

**Answer**  
I earn trust through small, repeatable signals: delivering what I promised on time, admitting uncertainty instead of guessing, documenting trade-offs clearly, and flagging risks early. Showing exact metrics and limitations—rather than overselling results—helps teammates and reviewers rely on my updates consistently. `[Personalize: name a setting where you earned lasting trust]`

## 14. What is an example of making a decision you could defend even though it was unpopular?

**Answer**  
An unpopular choice is easier to defend when it rests on clear risk, fairness, or measurable impact rather than personal preference. For example, enforcing a < 0.20 refusal rule in DocuMind or read-only SQLite access in SQLPilot can feel restrictive, yet both protect users from unsafe outputs. `[Personalize: add a real group decision you stood behind]`

## 15. When did you receive an outcome that challenged your assumptions about yourself?

**Answer**  
Unexpected results force me to verify my assumptions instead of protecting my first impression. In CreditGuard, seeing only 16.56% default recall challenged the assumption that a standard pipeline was enough; digging deeper reshaped how I evaluate imbalanced models. `[Personalize: add a personal score, review, or result that surprised you and how you adjusted]`
