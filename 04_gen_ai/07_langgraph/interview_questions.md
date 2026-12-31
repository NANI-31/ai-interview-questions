1. What makes a workflow a graph?
2. How do state, nodes and edges interact during execution?
3. Why use LangGraph for a workflow with verification loops?
4. How does a graph differ from a fixed LCEL sequence?
5. How would you sketch the flow of a support request from classification to a final reply?
6. What is the difference between a graph builder and the graph returned by `.compile()`?
7. What do `START` and `END` represent in a workflow?
8. How would you connect a classifier node to a response node with a fixed edge?
9. When does a workflow need a conditional edge?
10. How do node updates reach subsequent steps?
11. How would you add a branch that sends uncertain cases for review?
12. How would you start a workflow with `graph.invoke` and a dictionary containing the user's message?
13. Which keys should you inspect in the final state to verify that the right response was produced?
14. How would you test a refund request, a technical issue and a general inquiry in the same graph?
15. How would you inspect which nodes ran before a failure?
16. How do you prevent an unbounded execution cycle?
17. How would you test a graph without a live model?
18. How do you choose between an ordinary Python function, an LCEL chain and a LangGraph workflow for a ticket classifier?
