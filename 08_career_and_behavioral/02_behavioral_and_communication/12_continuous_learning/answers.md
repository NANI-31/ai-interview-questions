# Continuous Learning — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How do you decide what to learn next?

**Answer**  
I prioritize skills that close the gap between what I already know and the real problems I am building next. After my B.Tech CSE (Nov 2021 – Apr 2025), I added full-stack MERN development (Naresh Technologies, Apr–Aug 2025) and then applied AI & ML (IIT Patna / Masai, Jun–Dec 2026) so I could ship end-to-end systems.

## 2. What is something you taught yourself beyond your formal coursework?

**Answer**  
Beyond formal exams, I focused on practical production guardrails for AI systems—such as multi-tenant RAG isolation with PyJWT `organizationId`, token rotation, and SHA-256 deduplication in DocuMind, plus reversible PII masking and prompt-injection blocking in TriageFlow. Learning those details came from building, testing edge cases, and iterating independently. `[Personalize: add one specific self-study source]`

## 3. How do you evaluate whether a learning resource is trustworthy?

**Answer**  
I prefer primary documentation, reproducible code examples, and sources that discuss limitations and failure modes—not just polished demos. Before trusting a guide, I cross-check key claims against official docs and run a small local test to confirm the behavior actually matches what the resource describes.

## 4. What is your process for moving from a tutorial to an independent project?

**Answer**  
I use tutorials only to grasp the core workflow, then close the guide and build a small version around a different dataset or constraint. Changing one real requirement—like adding asymmetric-cost threshold tuning in CreditGuard or metadata filtering in SQLPilot—forces me to make design choices myself and exposes gaps quickly.

## 5. How do you check that you can recall a concept without your notes?

**Answer**  
I test recall by explaining the idea aloud in plain language, outlining the main trade-off, and reconstructing a small example from scratch without looking up snippets. If I hesitate on a step—like why DocuMind uses MMR (λ = 0.65) or a < 0.20 refusal threshold—I know exactly what to revisit.

## 6. How do you choose between exploring a new topic and revising an older one?

**Answer**  
I let upcoming goals and weak spots guide the split. When a project requires a missing capability, I learn just enough new material to build safely. Otherwise, I revise core fundamentals—data structures, SQL, evaluation metrics, or API design—so new tools sit on top of solid foundations instead of shaky shortcuts.

## 7. What do you do when two sources give different explanations?

**Answer**  
I check the publication date, library version, and assumptions behind each explanation first, since many conflicts come from outdated APIs or different contexts. Then I go back to official documentation or write a minimal experiment to verify the real behavior directly rather than guessing which article sounds more confident.

## 8. How do you maintain a learning routine alongside project deadlines?

**Answer**  
I tie learning directly to my project milestones and break both into small daily steps. During heavy deadlines, I keep study sessions short and focused strictly on what unblocks the current deliverable, then schedule deeper exploration right after the milestone ships so neither quality nor steady growth stalls.

## 9. How do you track changes in tools without chasing every release?

**Answer**  
I pay attention to changes that affect reliability, security, or real capabilities I already use—like LangGraph workflow controls, vector store filtering, or evaluation patterns—rather than jumping on every trending library. I review major release notes periodically and adopt updates only when they solve a concrete problem better than my current stack.

## 10. When has explaining a topic to someone else exposed a gap in your understanding?

**Answer**  
Simplifying a technical topic for a non-specialist immediately exposes hand-waving. Whenever I translate concepts like RAG guardrails, recall versus precision, or asymmetric cost trade-offs into plain UI labels or concise summaries, vague spots stand out fast—so I pause, re-verify the math or flow, and sharpen my explanation. `[Personalize: add one real example]`

## 11. How would you build a learning plan for your first month on a new team?

**Answer**  
In week one, I would run the codebase locally, read architecture docs, and map core workflows. In weeks two and three, I would complete small real tickets to learn team conventions, testing, and review expectations. By week four, I would document lingering gaps and agree on one focused growth goal with my manager.

## 12. How do you decide when you know enough to start applying what you learned?

**Answer**  
As soon as I understand the core concept, its main risk, and how to test whether it works, I start building a small version. Waiting to master every edge case delays real feedback. Applying early in safe, small steps—like read-only SQLite access in SQLPilot—teaches far faster than passive reading.
