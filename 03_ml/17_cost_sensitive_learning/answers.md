# Cost-Sensitive Learning — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is a cost matrix?

**Answer**  
A cost matrix `C` is a table mapping each pair of true outcome `y` and predicted action `ŷ` to its financial or operational cost `C[y, ŷ]` (or negative payoff). In binary credit scoring, diagonal entries represent correct decisions (`C_TN`, `C_TP`), while off-diagonal entries encode asymmetric errors (`C_FP`, `C_FN`).

## 2. How does asymmetric loss change a business decision?

**Answer**  
Instead of predicting the most probable class (`p > 0.50`), Bayes-optimal decision theory picks the action minimizing expected cost: predict positive when `p ≥ C_FP ÷ (C_FP + C_FN)` (assuming zero correct-decision cost). For example, if a missed default costs 10× more than a false alarm, the optimal cutoff drops from `0.50` to `1 ÷ 11 ≈ 0.091`.

## 3. How would you assign different costs to false positives and false negatives using the same confusion matrix?

**Answer**  
Multiply each cell count by its corresponding error cost and add any nonzero costs/payoffs for `TP` and `TN`: `Total Cost = FP × cost_fp + FN × cost_fn + TP × cost_tp + TN × cost_tn`. Keep signs consistent (all costs positive, or all profits positive) so you never accidentally mix expenses with revenue.

```python
from sklearn.metrics import confusion_matrix

tn, fp, fn, tp = confusion_matrix(y_true, y_pred, labels=[0, 1]).ravel()
total_cost = fp * cost_fp + fn * cost_fn + tp * cost_tp + tn * cost_tn
print(f"TN={tn}, FP={fp}, FN={fn}, TP={tp} | Total Cost={total_cost:,.2f}")
```

## 4. Which errors matter when default is the positive class?

**Answer**  
A false negative (`y = 1, ŷ = 0`) approves a borrower who defaults, triggering direct principal loss, collection expenses, and capital write-offs. A false positive (`y = 0, ŷ = 1`) rejects a creditworthy applicant, causing opportunity cost from forgone interest/fees and potential customer churn. Typically `C_FN ≫ C_FP`, though exact ratios depend on product margins and recovery rates.

## 5. How would you estimate lost interest from declining a reliable borrower?

**Answer**  
Calculate net present expected profit over the loan's expected life (adjusting for early prepayment): `Forgone Profit = Expected Interest + Fees − Cost of Funds − Servicing Cost − Expected Credit Loss`. Using gross revenue instead of net margin overstates false-positive cost and pushes the cutoff too low, approving unprofitable risk.

## 6. How would you model varying exposure across loans?

**Answer**  
Replace scalar matrix costs with row-level expected loss: `ELᵢ = EADᵢ × LGDᵢ`, where `EADᵢ` is exposure at default and `LGDᵢ` is loss given default (`1 − recovery_rate`), alongside each loan's individual expected margin `Mᵢ`. Summing row-level payoffs lets one \$100,000 commercial default outweigh dozens of \$1,000 microloans, which a flat confusion matrix misses.

## 7. Why might recall improve while estimated profit declines?

**Answer**  
Catching extra defaults usually requires lowering the risk threshold, which simultaneously rejects more good borrowers. If the marginal cohort has low default probability `p`, each avoided default generates `C_FN` savings while triggering `(1 − p) ÷ p` false rejections costing `C_FP` each—once `p < C_FP ÷ (C_FP + C_FN)`, every additional alert destroys net profit.

## 8. How would you incorporate the cost of manual review?

**Answer**  
Model a three-action policy (approve, manual review, decline) instead of forcing binary decisions: assign each referred case a fixed review fee `c_rev` plus the residual expected error cost of the human reviewer's false-approval and false-rejection rates. Compare expected net value of reviewing versus auto-approving/auto-declining to route only uncertain borderline cases to analysts.

## 9. What assumptions separate a holdout profit estimate from realized revenue?

**Answer**  
Offline simulations assume constant interest margins, static recovery rates, accurate funding costs, stable borrower behavior, and no counterfactual drift—for instance, you cannot directly observe repayment for applicants who were historically rejected ("reject inference"). Realized revenue also reflects macro shifts, fraud adaptation, and operational execution delays, so validate with controlled A/B tests or shadow deployments.

## 10. How would you compare two policies under a fixed lending budget?

**Answer**  
Rank eligible applicants identically under each policy by expected risk-adjusted return per dollar lent (not raw default probability alone), fund loans up to the exact same total dollar budget and population, and compare total expected net profit, worst-case loss, and funded volume. Comparing policies at different capital deployments confuses scale effects with model quality.

## 11. For 12 missed defaults costing ₹5,000 each and 30 false alarms costing ₹500 each, what is total error cost?

**Answer**  
Compute `Total Cost = (FN × C_FN) + (FP × C_FP) = (12 × 5,000) + (30 × 500) = 60,000 + 15,000 = ₹75,000`. Even though false alarms occur 2.5× more frequently (`30` vs. `12`), missed defaults drive `80%` of the total error cost (`₹60,000 ÷ ₹75,000`).

## 12. How could you calculate estimated profit for each threshold from a confusion matrix?

**Answer**  
Sweep candidate thresholds across validation probabilities, compute `TN, FP, FN, TP` at each cutoff, and sum each cell times its signed payoff (or sum row-level payoffs directly when exposures vary). Pick the peak threshold on validation and verify it on a separate untouched test set.

```python
import numpy as np
from sklearn.metrics import confusion_matrix

thresholds = np.linspace(0.05, 0.95, 19)
profits = []
for t in thresholds:
    tn, fp, fn, tp = confusion_matrix(y_val, (y_proba >= t).astype(int), labels=[0, 1]).ravel()
    profits.append(tn * payoff_tn + tp * payoff_tp + fp * payoff_fp + fn * payoff_fn)
best_t = thresholds[int(np.argmax(profits))]
print(f"Best threshold={best_t:.2f}, Estimated profit={max(profits):,.2f}")
```

## 13. Why could the most profitable threshold have a lower F1 score?

**Answer**  
F1 is the unweighted harmonic mean of precision and recall (`2 × P × R ÷ (P + R)`), implicitly ignoring both true-negative payoffs and asymmetric error costs. When missed defaults cost 20× more than false alarms—or when loan sizes vary—the profit-maximizing threshold deliberately sacrifices precision (lowering F1) to eliminate high-cost false negatives.
