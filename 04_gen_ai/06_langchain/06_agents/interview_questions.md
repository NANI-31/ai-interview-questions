1. What makes an agent different from a fixed sequence of model calls?
2. What are the roles of an action, an observation and a final answer in a ReAct workflow?
3. When can an agent answer a question without calling a tool?
4. What does the ReAct prompt tell the model about the available tools?
5. How would you retrieve the course's agent prompt using `langsmith.Client().pull_prompt(...)`?
6. What would you inspect in the retrieved prompt before using it with a new tool list?
7. Which inputs does the course example pass to `create_react_agent`?
8. What does `AgentExecutor` do after the agent selects a tool?
9. Why should the executor and agent be configured with a consistent set of tools?
10. How would you call `agent_executor.invoke({"input": question})` and extract the final answer?
11. How would you decide whether an order-status question belongs to an FAQ tool or an order lookup tool?
12. How would you handle a helpdesk request that needs both a policy lookup and a calculation?
13. How would you turn a ChromaDB retrieval function into a tool for agentic RAG?
14. How does agentic RAG differ from a chain that always retrieves documents first?
15. How would you test whether the agent actually used the retrieval tool before stating a refund policy?
16. What would you inspect if a tool returns the right value but the agent's final answer is wrong?
17. What should happen if an agent repeatedly chooses the same unsuccessful action?
18. How would you compare an agent and a fixed RAG pipeline on the same ten requests?
