1. How does a conditional edge select the next node?
2. Which decisions should be expressed as rules rather than model judgments?
3. What should a routing function return for categories REFUND, TECHNICAL and GENERAL?
4. How would you write an `if/elif` function to select a response node from the current category?
5. How would you connect a classification node to multiple possible destinations using `.add_conditional_edges()`?
6. How does the mapping in `add_conditional_edges` relate a returned route label to a node name?
7. How would you normalize a model reply such as `" refund "` before testing the category?
8. What should happen if a route returns an unknown label?
9. How would you route an empty classification to a fallback without raising a missing-key error?
10. How would you prioritize a fraud flag over a high confidence score?
11. How do you specify behavior exactly at a confidence threshold?
12. How would you route a missing score differently from a low score?
13. What can go wrong if the same classifier has an unconditional edge and a conditional edge to separate reply nodes?
14. What state needs to change before a retry follows a different route?
15. How would you test every branch of a triage decision table?
16. How would you identify an unreachable node after adding a new condition?
17. How would you prove that every supported category can reach `END`?
