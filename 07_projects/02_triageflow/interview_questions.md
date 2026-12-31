1. Which support decisions does TriageFlow automate and which remain with a human?
2. How would you trace a customer request from the React form to the reviewer inbox?
3. Why did you use both Express and FastAPI?
4. What information crosses the boundary between the MERN application and the graph service?
5. Which fields did you include in LangGraph state?
6. Why did you choose a cyclic graph over a fixed chain?
7. How does reversible PII masking work for repeated names in a ticket?
8. At what point may sensitive values be restored and who can see them?
9. What happens if a masked placeholder disappears from a generated draft?
10. What checks take place before ticket content reaches OpenRouter?
11. How do you handle an ordinary customer quoting an instruction from an email?
12. How did you define ticket categories in the LCEL classification step?
13. What does the confidence score represent and how did you choose the cutoff of 0.75?
14. What happens to a nonfraud ticket scored exactly 0.75 with no refund request?
15. How is a refund of exactly ₹5,000 treated compared with ₹5,001?
16. How do you route a high-confidence ticket that also carries a fraud flag?
17. What happens when the amount or currency cannot be determined?
18. How do you resolve a ticket that triggers several escalation rules?
19. Which policy data did you store in ChromaDB?
20. How do you make sure a draft uses the policy applicable to the ticket date?
21. How does MMR affect the mix of policy passages supplied to the generator?
22. What happens if no policy supports the requested refund?
23. How do you check a proposed service deadline against retrieved evidence?
24. What does your verifier inspect before accepting a draft?
25. What feedback changes the second generation attempt after a failed verification?
26. How do you enforce the one-retry limit across a resumed workflow?
27. What happens after both the initial attempt and the retry fail?
28. What does a reviewer see when deciding whether to edit or approve a draft?
29. Where is a reviewer’s JWT checked before a decision takes effect?
30. How do you prevent two reviewers from approving different drafts for one ticket?
31. Under what condition does the inbox switch from MongoDB to in-memory storage?
32. Which records could be lost if the process restarts during fallback?
33. How would you reconcile decisions made during fallback when MongoDB returns?
34. How would you keep two server instances from displaying conflicting inbox states?
35. How would you measure missed escalations separately from unnecessary reviews?
36. What cases would you include in an end-to-end policy compliance test?
37. How would you investigate a ticket that was classified correctly but received the wrong draft?
38. Which component would you change first if review volume doubled?
