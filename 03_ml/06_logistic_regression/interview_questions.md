1. Why is logistic regression used for classification?
2. How does a sigmoid transform a linear score?
3. What probability corresponds to a linear score of zero?
4. How do odds differ from probability?
5. What does a positive coefficient imply about the positive class?
6. What are the roles of `C` and `max_iter` in `LogisticRegression`?
7. Why might feature scaling help convergence?
8. How do you fit a classifier to numeric and encoded categorical inputs?
9. What shape does `predict_proba` return for five rows and two classes?
10. How would you interpret predicted probabilities [0.3,0.7] for classes [0,1]?
11. When could a probability of 0.42 be classified as positive?
12. What changes when you reduce C while leaving the data fixed?
13. What would you check before increasing `max_iter` after a convergence warning?
14. How would you inspect coefficients for transformed text features?
15. Why might a linear decision boundary miss an interaction between features?
16. How would you compare logistic regression and a tree on the same stratified folds?
17. How would you tell whether a poor default recall comes from the model or the cutoff?
18. How would you evaluate a document classifier with more than two categories?
19. How would you fit `LogisticRegression(C=0.5, max_iter=1000)` and extract positive-class scores for a binary target encoded as 0 and 1?
20. What would you inspect if every predicted label were zero but predicted probabilities varied considerably?
21. How would you compare the precision and recall of two C values without changing the split or threshold?
