# Adaptability — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What changed in your approach when you moved from web development to AI coursework?

**Answer**  
In MERN web development during my Naresh Technologies certification (Apr–Aug 2025), correctness was usually deterministic: an API returned the expected payload or failed. Moving into AI & ML coursework (IIT Patna / Masai, Jun–Dec 2026) shifted my focus to probabilistic evaluation, data leakage, and guardrails—visible in DocuMind's < 0.20 refusal rule and CreditGuard's threshold tuning.

## 2. Can you describe a time you had to abandon a familiar method?

**Answer**  
In CreditGuard, relying on default classification accuracy and standard probability thresholds felt familiar, yet it caught only 16.56% of defaults on 150k records. I stepped back from standard accuracy optimization and switched to a leakage-safe RandomForest pipeline with asymmetric-cost threshold tuning, which raised recall to 50.87% and holdout profit by +₹1.78Cr. `[Personalize: swap in another incident if preferred]`

## 3. How would you start contributing to a project outside your main area?

**Answer**  
First, I read the existing architecture, run the project locally, and map how data flows from input to output before proposing changes. Next, I take a small, low-risk task—like a bug fix, documentation update, or test—to learn team conventions. Planning tasks in small steps lets me deliver useful value early while building domain context safely.

## 4. How do you respond when a plan changes after you have completed much of the work?

**Answer**  
I pause to confirm the new goal and constraints, then audit what I already built without clinging to sunk effort. I separate reusable components—such as data loaders, auth logic, or validation checks—from parts that must change, share the revised trade-offs clearly, and re-sequence the remaining work into small prioritized steps so delivery stays predictable.

## 5. How do you decide which existing work can be reused after a requirement changes?

**Answer**  
I evaluate each piece against the new requirements on three points: correctness, coupling, and maintenance cost. Stable foundations like PyJWT authentication, SHA-256 deduplication, or read-only database wrappers usually carry over cleanly. Anything built strictly around the old assumption gets isolated, rewritten cleanly, or retired so it does not quietly introduce bugs later.

## 6. How would you adapt from studying independently to working within a team schedule?

**Answer**  
Studying independently trained me to break work into small steps and finish tasks reliably, which translates well to sprint commitments. On a team, I would align my daily plan around shared deadlines, surface blockers early instead of wrestling silently, keep progress visible in concise updates, and prioritize unblocking teammates over polishing my own edge cases.

## 7. What would you do if your preferred tool was unavailable?

**Answer**  
I focus on the underlying concept rather than the specific brand or library. For instance, vector retrieval principles stay the same whether using FAISS (as in SQLPilot) or ChromaDB (as in TriageFlow). I would check the approved alternative, review its core documentation and limits, build a quick proof of concept, and adapt the integration cleanly.

## 8. How have you changed the way you study after a difficult topic?

**Answer**  
When a topic feels dense, I stop rereading passively and break it into small, testable building blocks. I verify understanding by implementing a minimal working example, checking failure cases, and explaining the trade-off in plain words—similar to turning RAG concepts into concrete features like MMR (λ = 0.65) and refusal thresholds in DocuMind. `[Personalize: name one specific hard topic]`

## 9. How do you adjust to a manager who prefers more frequent updates?

**Answer**  
I match their cadence proactively without waiting to be chased. I send brief, structured check-ins covering what changed, the next small step, and any risk or decision needed—keeping updates easy to scan in seconds. Regular visibility builds trust quickly and reduces surprise delays on both sides.

## 10. How would you stay productive during an unexpected change of team?

**Answer**  
I stay anchored on the core workflow and documentation rather than getting stalled by unfamiliar surroundings. During the transition, I capture open questions, meet key teammates to understand priorities and coding norms, pick up one clear starter ticket, and keep tracking my tasks in small steps until I regain full momentum.

## 11. How do you recognize when persistence has become resistance to change?

**Answer**  
I watch for repeated effort without new evidence—fixing the same symptom, ignoring feedback, or defending a design mostly because I already spent hours on it. When two iterations fail to move a clear metric or simplify the problem, I step back, compare alternatives objectively, and ask for an outside perspective before investing more time.
