# Creativity — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is an original idea you contributed to a project?

**Answer**  
In TriageFlow, rather than letting an automated agent act blindly on every support ticket, I combined a cyclic LangGraph workflow with reversible PII masking, prompt-injection blocking, 1-retry verification, and a MERN Reviewer Inbox triggered when confidence drops below 0.75 or refunds exceed ₹5,000. That kept automation useful while protecting high-risk decisions.

## 2. How do you find ideas when the obvious solution seems too expensive?

**Answer**  
I break the expensive solution down to the exact outcome users actually need, then test simpler levers first. In CreditGuard, instead of reaching for heavy compute, tuning the decision threshold around asymmetric costs with a leakage-safe RandomForest unlocked +₹1.78Cr holdout profit (₹26.75Cr total) cleanly and affordably.

## 3. What creative choice did you make in presenting one of your applications?

**Answer**  
In DocuMind, I surfaced trust directly inside the interface rather than hiding RAG mechanics behind a plain chat box. Showing `[Page N]` citations alongside clear refusal behavior when similarity falls below 0.20 translated technical guardrails into actionable UI cues, making it immediately obvious why an answer could—or should not—be trusted.

## 4. How have your visual hobbies influenced your approach to design?

**Answer**  
I aim for visual clarity and simplicity—keeping interfaces uncluttered so important metrics, warnings, and citations stand out right away. That mindset shapes how I translate complex model metrics and workflow trade-offs into readable UI states. `[Personalize: name your actual visual hobby—e.g., sketching, photography, UI layout—and one specific project choice it influenced]`

## 5. Can you describe a time when a constraint led to a better idea?

**Answer**  
In SQLPilot, keeping sensitive borrower data safe prevented indexing raw PII sample rows into the vector store. That privacy constraint pushed me toward metadata-filtered FAISS over 20 SQLite tables excluding PII samples, paired with read-only SQLite access and Pandas IQR outlier checks—producing a cleaner, safer retrieval design overall.

## 6. How would you explore several approaches before committing to one?

**Answer**  
I start by writing down two or three distinct options—usually a simple baseline, a balanced design, and a more ambitious option—and compare them on accuracy, complexity, safety, and build time. Running small, quick experiments lets evidence narrow the choice before I invest days in full implementation.

## 7. What would you do if your first prototype failed to interest its intended user?

**Answer**  
I would treat the reaction as valuable data rather than defending the prototype. I would ask users which step felt confusing or unnecessary, watch where they stopped interacting, strip out low-value features, and test one focused revision addressing their real daily workflow before building further.

## 8. How do you judge whether a new idea makes a product easier to use?

**Answer**  
I check whether it removes guesswork, reduces manual steps, or makes errors safer to recover from. For example, adding explicit `[Page N]` citations in DocuMind saves users from hunting through PDFs manually, and TriageFlow's Reviewer Inbox clearly separates safe automated replies from cases needing human judgment.

## 9. How would you invite unconventional suggestions from a group?

**Answer**  
I frame the question around the user problem without prescribing a favorite answer, ask everyone to jot down ideas independently before debating, and respond to unusual suggestions with curiosity before critiquing feasibility. Separating idea generation from evaluation helps quieter teammates or bolder ideas surface safely.

## 10. When have you combined ideas from different subjects to solve a problem?

**Answer**  
TriageFlow combined two areas from my training: MERN full-stack engineering (Naresh Technologies, Apr–Aug 2025) and AI workflow orchestration (IIT Patna / Masai, Jun–Dec 2026). Pairing a cyclic LangGraph pipeline and ChromaDB Policy RAG with a structured MERN Reviewer Inbox bridged probabilistic model outputs with practical human review workflows.

## 11. How do you balance experimentation with finishing a project on time?

**Answer**  
I time-box experiments early inside small planned steps and always protect a working baseline first. Once the core flow meets its evaluation criteria and deploys cleanly, I test one well-defined improvement at a time—cutting any experiment that does not show clear gain before the deadline approaches.
