1. What is a penalty term in a learning objective?
2. When would you choose L1 penalties over L2 penalties?
3. How do elastic net and ridge regression differ?
4. Why does feature scale matter when coefficients are penalized?
5. Why is the intercept often left unpenalized?
6. What happens as the penalty approaches zero?
7. How can a penalty improve validation error while worsening training loss?
8. What does C control in a regularized logistic model?
9. How would you choose a regularization strength without using test labels?
10. When might strong shrinkage erase a rare but useful signal?
11. How would you use the same train-test split to compare the coefficients of Ridge and Lasso?
12. What does `l1_ratio` change in `ElasticNet`?
13. Which penalties are active at `l1_ratio=0.5`?
14. How would you compare Ridge, Lasso and ElasticNet using the same scaled features?
15. Which coefficient pattern would suggest excessive shrinkage?
16. How would you fit `ElasticNet(alpha=0.1, l1_ratio=0.7)` on scaled training features and compute test MAE?
17. How would you build a grid over `alpha` and `l1_ratio` for an ElasticNet pipeline?
18. If `l1_ratio` stays fixed, how does changing alpha affect both parts of the penalty?
19. Which model would you choose if ElasticNet and Lasso have similar RMSE but different numbers of nonzero coefficients?
