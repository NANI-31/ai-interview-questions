# Statistics — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does the population of interest differ from the observed sample?

**Answer**  
The **population** is the entire group of individuals, transactions, or events you want to draw conclusions about (e.g., all active subscribers globally). The **sample** is the finite subset you actually observe and measure. Statistical inference uses sample data to estimate unknown population properties—which works reliably only when the sample represents the population without systematic bias.

## 2. What changes if you replace mean with median?

**Answer**  
The **mean** weights every observation by its exact numeric magnitude (`Σ xᵢ ÷ n`), whereas the **median** depends strictly on rank order (the 50th percentile). In skewed distributions or datasets with outliers, replacing mean with median produces a much more stable measure of the typical observation, though it discards tail magnitude—making it less suitable when total volume or extreme cost drives decisions.

## 3. How would you explain the difference between variance and standard deviation?

**Answer**  
**Variance** (`σ²` or `s²`) is the average squared deviation from the mean, which penalizes large errors heavily and is mathematically convenient (variances of independent sums add), yet sits in **squared units** (e.g., dollars²). **Standard deviation** (`σ = √σ²`) takes the square root to restore the **original units** (dollars), making typical spread intuitive to communicate and compare.

## 4. How do standard deviation and standard error differ?

**Answer**  
**Standard deviation (SD)** measures dispersion among individual observations in a dataset (`s`). **Standard error (SE)** measures sampling uncertainty in an estimated statistic—for an independent sample mean, `SE = s ÷ √n`. As sample size `n` grows, SD converges to the true population spread and stays roughly constant, while SE shrinks toward zero at rate `1 ÷ √n`.

## 5. What distinguishes covariance from correlation?

**Answer**  
**Covariance** (`Cov(X, Y) = E[(X − μₓ)(Y − μᵧ)]`) indicates direction of co-movement, yet depends on both variables' units—so rescaling meters to millimeters multiplies covariance by `1,000,000`. **Pearson correlation** normalizes covariance by both standard deviations: `r = Cov(X, Y) ÷ (σₓ · σᵧ)`, yielding a dimensionless number in `[−1, 1]` (provided both standard deviations are strictly positive).

## 6. When would you choose Pearson correlation over Spearman correlation?

**Answer**  
Choose **Pearson** when both variables are continuous, roughly free of extreme outliers, and you care specifically about the strength of a **linear** relationship on the original numeric scale. Choose **Spearman** (Pearson applied to ranks) when the relationship is nonlinear yet **monotonic**, data are ordinal, or heavy outliers/skewness would distort Pearson—note that neither detects non-monotonic patterns like a parabola.

## 7. What makes the average of a sample a statistic rather than a population parameter?

**Answer**  
A **parameter** (e.g., true population mean `μ`) is a fixed, typically unknown constant characterizing the entire population. A **statistic** (e.g., sample mean `x̄`) is computed solely from the observed sample and is therefore a **random variable**—drawing a different sample produces a different `x̄`. Statistical inference quantifies how far `x̄` is likely to sit from `μ`.

## 8. How would you explain the difference between a confidence interval and a prediction interval?

**Answer**  
A **confidence interval (CI)** bounds uncertainty around an unknown **mean parameter** (e.g., expected house price for 2,000 sq ft homes) and shrinks toward zero width as `n → ∞`. A **prediction interval (PI)** bounds where a **single new observation** is likely to fall—it adds irreducible observation noise (`σ²`), so a PI is always strictly wider than a CI and never collapses to zero width.

## 9. How do Type I errors and Type II errors differ?

**Answer**  
A **Type I error (false positive, probability `α`)** rejects a true null hypothesis—for example, shipping a useless UI change thinking it lifted conversion. A **Type II error (false negative, probability `β`)** fails to reject a false null hypothesis—missing a real improvement (`power = 1 − β`). At a fixed sample size, tightening `α` lowers false positives but raises false negatives.

## 10. What distinguishes paired tests from independent tests?

**Answer**  
**Paired tests** (e.g., paired t-test, Wilcoxon signed-rank, McNemar's test) analyze **within-pair differences** when the same subjects or matched units appear in both conditions (before vs. after, Model A vs. Model B on the same test items), stripping out subject-to-subject baseline variance to boost power. **Independent tests** compare two unrelated groups where observations are unmatched.

## 11. How could a result be statistically significant yet too small to matter in practice?

**Answer**  
With a very large sample size `n`, standard error (`s ÷ √n`) becomes tiny, so even a microscopic difference yields a huge test statistic and tiny p-value (`p < 0.001`). Statistical significance only rejects exact zero difference; **practical significance** checks whether the estimated effect size and confidence interval exceed the minimum meaningful business threshold (e.g., a `+0.02%` click-through gain rarely justifies engineering cost).

## 12. Why divide by n minus one in sample variance?

**Answer**  
Bessel's correction (`s² = Σ(xᵢ − x̄)² ÷ (n − 1)`) compensates for estimating the unknown population mean `μ` with the sample mean `x̄`. Deviations around `x̄` are strictly smaller on average than deviations around `μ` (using up **1 degree of freedom**), so dividing by `n` systematically underestimates population variance—especially at small `n`. Dividing by `n − 1` makes `s²` unbiased for independent, identically distributed draws.

## 13. What does the central limit theorem say about sample means?

**Answer**  
For independent, identically distributed observations with finite mean `μ` and finite variance `σ²`, the standardized sample mean `(x̄ − μ) ÷ (σ ÷ √n)` converges in distribution to a standard normal `N(0, 1)` as `n` grows—regardless of the underlying distribution's shape. Heavy skewness or extreme tails simply require larger `n` before the normal approximation works well; infinite-variance distributions (like Cauchy) violate it.

## 14. What does a p-value condition on?

**Answer**  
A p-value conditions on the **null hypothesis `H₀` and all model assumptions being true**—it is `P(data at least as extreme as observed | H₀)`. It is **not** the probability that `H₀` is true (`P(H₀ | data)`), nor the probability that your result occurred “by chance” alone. Confusing those two directions is one of the most pervasive errors in analytics and experimentation.

## 15. What determines statistical power?

**Answer**  
Statistical power (`1 − β`, the chance of detecting a real effect) depends on five levers: larger true **effect size**, larger **sample size (`n`)**, lower **noise/variance (`σ`)**, higher **significance threshold (`α`)**, and stronger **study design** (e.g., pairing, variance reduction like CUPED, or balanced group allocation). Power calculations before launching an experiment prevent wasting traffic on underpowered tests.

## 16. How would you choose a sample size to estimate a proportion?

**Answer**  
For a simple random sample with confidence level `z` (e.g., `1.96` for 95%) and acceptable half-width margin of error `E`:

`n = (z² × p × (1 − p)) ÷ E²`

If prior `p` is unknown, plug in `p = 0.5` because `p(1 − p)` peaks at `0.25`, yielding the conservative maximum sample size (e.g., `±3%` at 95% confidence needs `n ≈ 1,068`). Round up and inflate for expected non-response or finite-population corrections if needed.

## 17. How would you test whether two classifiers differ on the same cases?

**Answer**  
Because both models are evaluated on the exact same test examples, their predictions are **paired**—so independent proportion tests are invalid. Use **McNemar's test** on the 2×2 correctness contingency table, focusing purely on discordant pairs (`b`: Model A right / B wrong; `c`: Model A wrong / B right). When `b + c` is small (< 25), use the exact binomial version instead of the chi-square approximation.

## 18. How do multiple comparisons change false discovery risk?

**Answer**  
Running `m` independent null tests at threshold `α` inflates the family-wise chance of at least one false positive to `1 − (1 − α)ᵐ`—for `m = 20` and `α = 0.05`, that jumps to **64.2%**. Mitigate this by pre-registering a single primary metric, using Bonferroni/Holm correction to control family-wise error rate, or applying Benjamini–Hochberg to control the false discovery rate (FDR).

## 19. How would you bootstrap a median from skewed data?

**Answer**  
Treat the observed sample as an empirical distribution: repeatedly resample `n` observations **with replacement** (e.g., 10,000 times), compute each resample's median, and take the 2.5th and 97.5th percentiles for a 95% confidence interval. Bootstrapping avoids normality assumptions, though it relies on observations being independent and representative of the population.

```python
import numpy as np

def bootstrap_median_ci(data: np.ndarray, n_boot: int = 10_000, alpha: float = 0.05, seed: int = 42):
    rng = np.random.default_rng(seed)
    x = np.asarray(data, dtype=float)
    x = x[~np.isnan(x)]
    idx = rng.integers(0, len(x), size=(n_boot, len(x)))
    medians = np.median(x[idx], axis=1)
    lo, hi = np.percentile(medians, [100 * alpha / 2, 100 * (1 - alpha / 2)])
    return float(np.median(x)), float(lo), float(hi)
```

## 20. When does selection bias survive a large sample size?

**Answer**  
Selection bias **never shrinks with sample size** when the sampling mechanism systematically excludes part of the population—collecting more rows simply gives a hyper-precise estimate of the *wrong* population (the “big data paradox”). Classic examples include survivorship bias (analyzing only retained users), voluntary review bias, or missing-not-at-random survey responses. Fix selection bias through design, weighting, or causal modeling—not extra rows.

## 21. How would you explain a 95% confidence interval to a product manager?

**Answer**  
Say: “If we ran this exact experiment 100 times using the same method, about 95 of the resulting intervals would capture the true lift, and 5 would miss it—so this range shows the plausible values our data supports right now.” Avoid saying “there is a 95% chance the true lift sits inside this specific interval,” which treats a fixed parameter as random under frequentist assumptions.

## 22. Why can correlation persist without causation?

**Answer**  
Three non-causal mechanisms routinely produce strong, persistent correlation even in massive datasets: a **common cause (confounder)** driving both variables (e.g., summer weather boosting both ice cream sales and drownings), **reverse causality** (effect influencing the presumed cause), or **collider/selection bias** induced by filtering on a downstream outcome. Establish causation via randomized experiments or carefully defended natural experiments.
