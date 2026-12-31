1. What makes a feature a source of target leakage?
2. How does train-test contamination differ from label leakage?
3. Why can a high validation score prompt a data audit?
4. Which timestamps determine whether a feature is available at scoring time?
5. Why does fitting a scaler before splitting contaminate evaluation?
6. How can duplicate borrowers inflate validation performance?
7. How might oversampling before cross-validation affect fold independence?
8. How can hyperparameter tuning leak information from a test set?
9. When might an ID encode a hidden outcome?
10. How would you detect a feature computed from future payments?
11. How would you test that preprocessing fits only on training folds?
12. What should you do if leakage is discovered after reporting results?
13. How would you distinguish leakage from a genuinely strong signal?
14. Why would filling missing values with the full dataset median affect a validation score?
15. How would you spot a loan status field that reveals default?
16. Which data should determine the list of categories for one-hot encoding?
