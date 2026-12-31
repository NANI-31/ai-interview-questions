1. What role does a cutoff play in binary classification?
2. When is a probability cutoff of 0.5 justified?
3. How do `predict()` and `predict_proba()` differ?
4. What does `predict_proba(X)[:, 1]` select?
5. How would you verify which class column 1 represents?
6. How would you convert predicted probabilities to labels at a threshold of 0.35?
7. How would you sweep thresholds from 0.1 to 0.9 and record precision, recall and F1?
8. Why do the precision and recall arrays have one extra element compared with the thresholds from `precision_recall_curve`?
9. How would you pick a threshold from the curve that meets a minimum precision of 80%?
10. What happens to recall as a positive-class threshold increases?
11. How would you compute a confusion matrix for scores 0.1, 0.5, 0.7 and labels 0, 1, 0 with a cutoff of at least 0.5?
12. How should tied scores at the cutoff be handled?
13. How would you find the highest precision subject to a recall floor?
14. Where should you choose the threshold when model settings are also tuned?
15. What happens when review capacity varies each day?
16. How would you assess whether a profit-maximizing threshold is stable?
17. What should be versioned with the threshold when deploying a classifier?
18. If predicted default probabilities are [0.12, 0.33, 0.49, 0.76] and labels are [0, 1, 0, 1], how do precision and recall compare at thresholds 0.3 and 0.5?
19. How would you create a Pandas table containing threshold, false positives, false negatives and total cost for each candidate cutoff?
20. What would you do if no threshold met both minimum precision and minimum recall requirements?
