# Resume Walkthrough — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How would you walk me through your résumé in chronological order?

**Answer**  
I completed SSC at Viswa Jyothi High School (9.0/10) and Intermediate MPC at Bhashyam Junior College (9.58/10), then B.Tech CSE at Andhra Loyola Institute, Vijayawada (Nov 2021–Apr 2025, 7.4/10). Next came MERN training at Naresh Technologies (Apr–Aug 2025). [Personalize: summarize Sep 2025–May 2026.] From June to December 2026, I completed the IIT Patna/Masai AI and ML program alongside four deployed projects.

## 2. What connects your degree, full-stack training and AI coursework?

**Answer**  
Each stage built a layer of the same goal: delivering complete, dependable AI-enabled applications. My B.Tech CSE gave me core fundamentals, Naresh Technologies taught me to ship full-stack React, Express.js, and MongoDB systems, and the IIT Patna/Masai program added Python, SQL, classical ML, RAG, LangChain, and LangGraph orchestration.

## 3. Why did you choose to highlight these four projects?

**Answer**  
Together, the four projects cover the full range of skills I want to bring to a team. DocuMind highlights multi-tenant RAG and security, TriageFlow demonstrates governed LangGraph workflows with human review, SQLPilot focuses on safe Text-to-SQL analytics, and CreditGuard shows leakage-safe classical ML with cost-sensitive business impact.

## 4. Which project best represents your current abilities and why?

**Answer**  
DocuMind best represents my current abilities because it combines full-stack security, retrieval quality, and structured generation in one system. I built PyJWT auth, organization-scoped RBAC, token rotation, Cloudflare R2 storage with SHA-256 deduplication, and 384-dimensional Atlas Vector Search with MMR (λ = 0.65), reaching 0.9667 Recall@3 and 0.9000 MRR with `[Page N]` citations.

## 5. Which part of your résumé would you most like to demonstrate live?

**Answer**  
I would most like to demonstrate DocuMind or TriageFlow live because you can immediately see the engineering guardrails in action. In TriageFlow, watching PII masking, prompt-injection blocking, ChromaDB policy retrieval, and automatic routing to the MERN Reviewer Inbox for `< 0.75` confidence or `> ₹5,000` refunds makes the architecture concrete.

## 6. Where does your independent work begin beyond the coursework?

**Answer**  
The coursework taught core concepts across React, Node.js, Python, SQL, ML, and LangGraph, while my independent work shows up in how I architected and evaluated the four projects end to end. [Personalize: clarify which parts of DocuMind, TriageFlow, SQLPilot, and CreditGuard were built solo beyond guided assignments or templates.]

## 7. How would you distinguish personal project experience from employment experience?

**Answer**  
I am upfront that my four projects are portfolio systems built without an employer's legacy codebase, production traffic, or on-call pager. At the same time, they reflect real engineering habits—authentication, RBAC, leakage-safe validation, read-only database access, and evaluation metrics—that give me a strong starting point to learn quickly inside a professional team.

## 8. What evidence supports the phrase production engineering in your summary?

**Answer**  
I back that phrase with concrete reliability and security choices rather than just demos: DocuMind enforces multi-tenant RBAC, token rotation, and SHA-256 deduplication; TriageFlow adds reversible PII masking, injection checks, and human escalation; SQLPilot runs read-only SQLite queries without exposing PII samples; and CreditGuard separates leakage-safe training from FastAPI/React deployment.

## 9. How would you describe your personal contribution when other people or tools helped?

**Answer**  
I am transparent about using modern libraries, frameworks, and cloud services—such as LangGraph, FAISS, ChromaDB, MongoDB Atlas, FastAPI, Render, and Vercel—rather than reinventing infrastructure. My personal contribution is the system design, integration, security boundaries, prompt/schema validation with Pydantic v2 and Instructor, evaluation scripts, and debugging that connect those tools reliably. [Personalize: note any collaborator or mentor help if applicable.]

## 10. Which achievement on your résumé required the most persistence?

**Answer**  
Getting CreditGuard's cost-sensitive `RandomForest` pipeline leakage-safe and tuning it with 5-fold `GridSearchCV` across 150k borrowers took steady iteration, lifting recall from 16.56% to 50.87% and achieving ₹26.75Cr holdout profit (+₹1.78Cr). [Personalize: add the specific debugging or tuning hurdle that took the longest for you across any of the four projects.]

## 11. How do you decide which numerical results belong on a résumé?

**Answer**  
I include metrics only when they directly reflect system quality or business value and I can explain how they were computed. That is why I cite 0.9667 Recall@3 and 0.9000 MRR for DocuMind retrieval, `< 0.75` and `> ₹5,000` thresholds in TriageFlow, and CreditGuard's recall lift and holdout profit across 150k borrowers.

## 12. Which claim would you explain more carefully if you were rewriting the résumé today?

**Answer**  
I would frame CreditGuard's ₹26.75Cr holdout profit (+₹1.78Cr) clearly as a simulated cost-sensitive evaluation on the 150k-borrower dataset rather than live banking revenue, and clearly note the exact scope of each project's test set. Being precise about evaluation assumptions builds much more trust than flashy numbers alone.

## 13. How would you respond if a project link failed during the interview?

**Answer**  
I would stay calm, note the issue honestly, and walk through the architecture, key trade-offs, and verified metrics from memory or local notes. I can also share the GitHub repository structure, code snippets, or screenshots right away—and follow up after the call once the live deployment issue is resolved.

## 14. What does your résumé leave out about the way you work with others?

**Answer**  
A résumé mostly lists stacks, metrics, and timelines, so it leaves out how I ask clarifying questions early, accept code review feedback without defensiveness, and keep documentation clear. It also doesn't capture how adaptability, time management, and clear technical communication shape my day-to-day collaboration.

## 15. How would you reorder your résumé for a role focused on customer-facing applications?

**Answer**  
For a customer-facing role, I would lead with my MERN full-stack skills, Naresh Technologies certification, and projects with polished user workflows—starting with DocuMind's citation-backed UI and TriageFlow's Reviewer Inbox, followed by CreditGuard's React-on-Vercel frontend. I would keep backend reliability and AI details crisp while foregrounding usability, auth, and user trust.

## 16. Which entry would you remove first if the résumé had to be shorter?

**Answer**  
If I had to trim space to keep the résumé to one clean page, I would condense or drop my SSC line first, since my Intermediate MPC and B.Tech CSE are more recent and relevant. I would keep my four deployed projects, certifications, and core technical stack intact.
