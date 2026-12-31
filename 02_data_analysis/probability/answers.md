# Probability — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What is a sample space?

**Answer**  
The sample space (denoted `Ω` or `S`) is the complete set of all mutually exclusive, collectively exhaustive outcomes of a random experiment. Every valid event is a subset of `Ω`, and the total probability across `Ω` must equal `1`. For example, tossing two coins yields `Ω = {HH, HT, TH, TT}`; omitting any outcome breaks probability calculations.

## 2. Can two events with positive probabilities be both independent and mutually exclusive?

**Answer**  
No. If `A` and `B` are mutually exclusive, `P(A ∩ B) = 0`. If they are independent, `P(A ∩ B) = P(A) × P(B)`. When `P(A) > 0` and `P(B) > 0`, their product is strictly positive—contradicting `0`. Intuitively, mutually exclusive events are maximally dependent because observing `A` guarantees `B` cannot occur.

## 3. How would you obtain a conditional probability from a joint probability and a nonzero marginal probability?

**Answer**  
Use the definition of conditional probability, restricting the sample space to outcomes where `B` occurs:

`P(A | B) = P(A ∩ B) ÷ P(B)` (requires `P(B) > 0`)

The numerator is the joint probability of both events happening together, and the denominator rescales by the marginal probability of the conditioning event. If `P(B) = 0`, the fraction is undefined; also note that `P(A | B) ≠ P(B | A)` in general (base-rate fallacy).

## 4. How would you explain the difference between permutations and combinations?

**Answer**  
**Permutations** count ordered arrangements—where sequence matters (e.g., finishing 1st, 2nd, 3rd or setting a PIN): `P(n, k) = n! ÷ (n − k)!`. **Combinations** count unordered selections—where only membership matters (e.g., picking a committee or lottery ticket): `C(n, k) = n! ÷ (k! × (n − k)!)`. Because each subset of size `k` has `k!` orderings, `P(n, k) = k! × C(n, k)`.

## 5. How do discrete distributions and continuous distributions differ?

**Answer**  
A **discrete** distribution takes countable values (like coin flips or defect counts) and assigns nonzero probabilities directly via a probability mass function (PMF) summing to `1`: `Σ P(X = x) = 1`. A **continuous** distribution takes values over an interval (like wait time or height) and uses a probability density function (PDF) `f(x)` integrating to `1`, so probability comes from area over an interval `∫ₐᵇ f(x) dx`, not pointwise height.

## 6. What distinguishes binomial models from Poisson models?

**Answer**  
A **binomial** model `Bin(n, p)` counts successes across a fixed number `n` of independent Bernoulli trials with constant success probability `p` (capped at `n`). A **Poisson** model `Pois(λ)` counts events occurring at a constant average rate `λ` over a continuous exposure window (time, area, or volume) with no fixed upper bound. When `n` is large and `p` is tiny with `λ = n × p` moderate, Poisson closely approximates binomial.

## 7. When would you choose expected value over most likely outcome?

**Answer**  
Choose **expected value** (`E[X] = Σ x · P(x)`) whenever you care about long-run average cost, revenue, or repeated decisions—especially when rare, high-impact events skew the distribution. For instance, an insurance claim has a 99% chance of `$0` (the mode) and a 1% chance of `$50,000`, yet pricing must rely on the `$500` expected payout. Conversely, for a single skewed outcome where typical experience matters, consider the median or full risk profile.

## 8. How does Bayes' rule update a prior?

**Answer**  
Bayes' rule turns a prior belief `P(H)` into a posterior probability `P(H | E)` after observing evidence `E`:

`P(H | E) = (P(E | H) × P(H)) ÷ P(E)`

Here `P(E | H)` is the likelihood of the evidence under hypothesis `H`, and `P(E) = P(E | H)P(H) + P(E | ¬H)P(¬H)` normalizes over all hypotheses. A common mistake is ignoring a low prior base rate, which causes high false-positive rates even with an accurate test.

## 9. What is the probability of at least one six in four independent die rolls?

**Answer**  
Use the complement rule (`1 − P(no sixes)`), which avoids summing four separate binomial cases:

`P(at least one 6) = 1 − (5 ÷ 6)⁴ = 1 − (625 ÷ 1,296) = 671 ÷ 1,296 ≈ 0.5177` (about **51.8%**)

This relies on independence across rolls and a fair six-sided die (`P(not 6) = 5 ÷ 6`). Do not add `4 × (1 ÷ 6) = 66.7%`, which double-counts outcomes with multiple sixes.

## 10. What is the chance of drawing two red balls without replacement from three red and two blue balls?

**Answer**  
Multiply the probability of the first red draw by the updated conditional probability of the second red draw after removing one red ball:

`P(R₁ ∩ R₂) = (3 ÷ 5) × (2 ÷ 4) = 6 ÷ 20 = 3 ÷ 10 = 0.30` (**30%**)

Without replacement changes both numerator and denominator on the second draw (`2` red left out of `4` total). With replacement, the chance would instead be `(3 ÷ 5)² = 36%`.

## 11. If two independent systems each fail 2% of the time, how often are both unavailable?

**Answer**  
By independence, multiply their individual failure probabilities:

`P(A fails ∩ B fails) = 0.02 × 0.02 = 0.0004` (**0.04%**, or 4 in 10,000 intervals)

That translates to 99.96% combined availability if either system alone keeps the service up. In real production systems, watch out for correlated failures (shared cloud region, power, or bad deploys), which make simultaneous outages far more frequent than `0.04%`.

## 12. If 1% of tickets are fraud, sensitivity is 90% and the false-positive rate is 5%, what fraction of flagged tickets are fraud?

**Answer**  
Apply Bayes' rule (or a concrete population of 10,000 tickets):
- True fraud tickets: `10,000 × 0.01 = 100` → flagged true positives: `100 × 0.90 = 90`
- Legitimate tickets: `10,000 × 0.99 = 9,900` → flagged false positives: `9,900 × 0.05 = 495`
- Total flagged: `90 + 495 = 585`

Fraction truly fraudulent (precision / PPV): `90 ÷ 585 ≈ 0.1538` (**15.4%**). Because fraud is rare (1% base rate), false alarms outnumber true fraud more than 5-to-1.

## 13. When does the probability of an exact value equal zero?

**Answer**  
For any continuous random variable described by a probability density function `f(x)`, the probability of hitting any exact single point `c` is zero: `P(X = c) = ∫ᶜᶜ f(x) dx = 0`. A point has zero width under the density curve, even when `f(c) > 0` and the point lies inside the support. Note that `P(X = c) = 0` does not mean `c` is impossible—only that probabilities live on intervals.

## 14. How does dependence affect the variance of a sum?

**Answer**  
For any two random variables `X` and `Y`, the variance of their sum includes twice their covariance:

`Var(X + Y) = Var(X) + Var(Y) + 2 · Cov(X, Y)`

When `X` and `Y` are independent (or uncorrelated), `Cov(X, Y) = 0` and variances simply add. Positive covariance amplifies total variance (concentrated portfolio risk), while negative covariance reduces it (hedging/diversification). For a difference `X − Y`, the covariance term flips sign to `−2 · Cov(X, Y)`.

## 15. What is the expected number of fair coin tosses until the first head?

**Answer**  
The number of trials until the first success follows a **geometric distribution** with mean `E[X] = 1 ÷ p`. For a fair coin (`p = 0.5`):

`E[X] = 1 ÷ 0.5 = 2` tosses on average.

Note the two geometric conventions: `1 ÷ p = 2` counts the trial that lands heads, whereas counting only preceding *tails* gives `(1 − p) ÷ p = 1`.

## 16. How would you simulate the probability that two people in a group share a birthday?

**Answer**  
Use Monte Carlo simulation: draw `group_size` random birthdays uniformly from `0..364` across many trials, check whether the number of unique birthdays is strictly smaller than `group_size`, and average the boolean outcomes. Ignoring leap years and seasonality approximates the analytical answer (~50.7% for 23 people).

```python
import numpy as np

def birthday_prob(group_size: int = 23, trials: int = 50_000, seed: int = 42) -> float:
    rng = np.random.default_rng(seed)
    draws = rng.integers(0, 365, size=(trials, group_size))
    # Sort each row and check for any equal adjacent birthdays
    sorted_draws = np.sort(draws, axis=1)
    has_dup = np.any(sorted_draws[:, 1:] == sorted_draws[:, :-1], axis=1)
    return float(has_dup.mean())
```

## 17. Why might independent retry assumptions overstate service availability?

**Answer**  
If you assume each retry fails independently with probability `p`, three retries appear to fail only `p³` of the time. In reality, failures are strongly positively correlated—caused by database outages, bad deployments, network partitions, or overloaded queues—so immediate retries hit the exact same broken state and can even worsen congestion (retry storms). Use exponential backoff with jitter and model correlated downtime instead of multiplying marginal failure rates.
