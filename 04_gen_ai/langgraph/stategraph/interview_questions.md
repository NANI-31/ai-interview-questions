1. What is the purpose of a `TypedDict` in a LangGraph application?
2. How would you define a `SupportState` containing a user message, category and response?
3. What is the difference between describing the expected keys with TypedDict and validating an input with Pydantic?
4. How would you initialize `StateGraph(SupportState)` from that schema?
5. What should a simple Python node accept and return?
6. Why might a node return a partial update instead of the whole state?
7. What happens if a node tries to read a category before it has been set?
8. When should a node use `state.get(...)` rather than direct dictionary access?
9. How would you use `.add_node()` to associate a function with a node name?
10. How would you choose the first node with `.set_entry_point()`?
11. How does an edge from `START` compare with explicitly setting an entry point?
12. How would you use `.add_edge()` to connect a reply node to `END`?
13. What does `Annotated[list, operator.add]` mean for updates to a history field?
14. If an accumulated history starts as ["received"] and two nodes return ["classified"] and ["replied"], what should the final history contain?
15. Why might returning the full history from each node duplicate earlier entries?
16. How can an old error flag affect a later successful attempt?
17. How would you test that a node changes only its intended fields?
18. How would you verify that invoking the graph on a second independent ticket starts with a fresh state?
