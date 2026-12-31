# K-Means — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What kind of problem does KMeans solve?

**Answer**  
K-Means solves unsupervised clustering by partitioning unlabeled numerical observations into k non-overlapping groups around representative centroids. It assumes clusters are roughly spherical, similarly sized, and separable by Euclidean distance. For example, it works well for segmenting scaled customer spend and frequency, but struggles with elongated crescents or non-numeric categories.

## 2. What does a centroid represent?

**Answer**  
A centroid is the componentwise arithmetic mean of all observations currently assigned to a cluster: `μₖ = (1 / |Cₖ|) × Σ xᵢ` for `xᵢ ∈ Cₖ`. It minimizes squared Euclidean distance to points in that cluster, though it usually does not coincide with any actual data point and shifts strongly toward outliers.

## 3. How do assignment and centroid update steps alternate?

**Answer**  
K-Means alternates two steps (Lloyd's algorithm): assign every point to the nearest centroid by Euclidean distance, then recompute each centroid as the mean of its newly assigned points. It repeats until assignments stop changing, centroids move less than `tol`, or `max_iter` is reached, guaranteeing convergence to a local minimum.

## 4. Which objective does KMeans minimize?

**Answer**  
K-Means minimizes within-cluster sum of squared errors (inertia): `J = Σₖ₌₁ᴷ Σₓ∈Cₖ ‖x − μₖ‖₂²`. Because each assignment step picks the closest centroid and each update sets the cluster mean, `J` never increases across iterations. However, `J` is non-convex, so reaching the global minimum is not guaranteed.

## 5. If 2, 4 and 9 form one cluster, where is its updated centroid?

**Answer**  
The updated centroid is the arithmetic mean: `μ = (2 + 4 + 9) ÷ 3 = 15 ÷ 3 = 5`. Even though 5 is not an observed value, it uniquely minimizes the sum of squared distances `(2 − μ)² + (4 − μ)² + (9 − μ)² = 9 + 1 + 16 = 26`.

## 6. How do you assign a point equidistant from two centroids consistently?

**Answer**  
Apply a deterministic tie-breaking rule, such as picking the cluster with the lowest centroid index (`np.argmin(distances)`). Deterministic tie-breaking keeps repeated runs reproducible given fixed `random_state` and row ordering, though reordering rows or centroids can still flip borderline assignments near cluster boundaries.

## 7. Why can income dominate age in unscaled customer data?

**Answer**  
Euclidean distance squares raw coordinate differences, so a feature spanning thousands (like annual income of ₹200,000–₹2,000,000) contributes millions to squared distance while age differences of 10 years contribute only 100. Standardizing features with `StandardScaler` puts both on equal variance before fitting so age is not ignored.

## 8. What do `n_clusters`, `n_init` and `random_state` control?

**Answer**  
`n_clusters` sets k, the fixed number of centroids to learn. `n_init` sets how many independent centroid initializations K-Means runs before keeping the solution with the lowest `inertia_`. `random_state` seeds the initialization RNG for reproducibility; omitting it lets partitions and cluster IDs drift across runs.

## 9. Why can different initializations give different partitions?

**Answer**  
The K-Means objective is non-convex with multiple local minima, so greedy alternating updates only settle into the nearest basin from the starting centroids. Poor starting positions can merge two real clusters or split one unnecessarily; running multiple restarts (`n_init=10` or `"auto"` with k-means++) reduces this risk.

## 10. What is the purpose of KMeans++ initialization?

**Answer**  
K-Means++ spreads initial centroids apart by picking the first center uniformly at random and choosing each subsequent center with probability proportional to its squared distance `D(x)²` from the nearest already-selected center. This avoids clumping seeds in one dense region, speeds up convergence, and yields much more reliable local optima.

## 11. How does `fit_predict` differ from calling `predict` on new rows?

**Answer**  
`fit_predict(X_train)` learns cluster centroids on `X_train` and returns training assignments in one call, which changes the model state. `predict(X_new)` keeps the fitted `cluster_centers_` frozen and assigns unseen rows to their nearest existing centroid, preventing test data from leaking into centroid definitions.

## 12. How would you attach cluster labels to the original DataFrame?

**Answer**  
Fit scaling and K-Means on the numeric subset, then assign the returned label array back onto `df` while preserving row alignment (never shuffle or drop rows between fitting and assignment).

```python
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

features = ["income", "age"]
X_scaled = StandardScaler().fit_transform(df[features])
kmeans = KMeans(n_clusters=3, n_init=10, random_state=42)
df["cluster"] = kmeans.fit_predict(X_scaled)
```

## 13. How would you interpret `cluster_centers_` after scaling?

**Answer**  
`model.cluster_centers_` stores coordinates in standardized units (standard deviations from each feature's training mean), which are hard to read for stakeholders. Invert the scaler so centers map back to original business units like rupees and years.

```python
import pandas as pd

centers_orig = scaler.inverse_transform(model.cluster_centers_)
centers_df = pd.DataFrame(centers_orig, columns=features)
```

## 14. What does `inertia_` measure?

**Answer**  
`inertia_` is the total within-cluster sum of squared Euclidean distances between every training observation and its assigned centroid: `Σᵢ ‖xᵢ − μ_{c(i)}‖₂²`. Lower inertia means tighter clusters on the training data, but its raw magnitude depends directly on feature scale, number of dimensions, and sample count.

## 15. Why is minimum inertia alone insufficient for choosing k?

**Answer**  
Inertia decreases monotonically as k increases because every added centroid splits an existing region and can only maintain or reduce squared distances. At `k = n` distinct points, inertia hits exactly `0`—useless overfitting. Choose k using diminishing returns (elbow), `silhouette_score`, stability, and business interpretability.

## 16. How would you construct an elbow plot for k from 1 to 10?

**Answer**  
Fit K-Means across `k = 1..10` on the same scaled features with fixed `n_init` and `random_state`, record `inertia_` for each k, and plot inertia versus k. Look for the "elbow" where marginal inertia drops flatten sharply.

```python
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans

ks = range(1, 11)
inertias = [
    KMeans(n_clusters=k, n_init=10, random_state=42).fit(X_scaled).inertia_
    for k in ks
]
plt.plot(ks, inertias, marker="o")
plt.xlabel("k (number of clusters)")
plt.ylabel("Inertia")
plt.show()
```

## 17. Why is a single cluster unsuitable for `silhouette_score`?

**Answer**  
For each point `i`, silhouette score is `s(i) = (b(i) − a(i)) / max(a(i), b(i))`, where `a(i)` is the mean intra-cluster distance and `b(i)` is the mean distance to the nearest *other* cluster. With `k = 1`, no neighboring cluster exists, so `b(i)` is undefined and scikit-learn raises `ValueError`.

## 18. How would you interpret silhouette values close to zero?

**Answer**  
A silhouette score near `0` means `a(i) ≈ b(i)`—the point sits roughly midway between its assigned cluster and the next nearest cluster. Widespread near-zero scores indicate overlapping, poorly separated groups or a suboptimal choice of k, whereas values near `+1` signal tight, well-separated clusters and negative values suggest misassignment.

## 19. What would you do if the elbow and silhouette choices disagree?

**Answer**  
Do not pick blindly by one metric—compare both candidate k values on cluster sizes, business actionability, and partition stability across resampled seeds (e.g., Adjusted Rand Index). For example, silhouette often favors `k = 2` on a broad split when stakeholders actually need 4–5 granular segments shown at a secondary elbow.

## 20. Why can isolated extreme values pull a centroid away from most observations?

**Answer**  
Because K-Means minimizes squared distances, each centroid equals the arithmetic mean, which has a breakdown point of zero. A single extreme outlier contributes quadratically to `J` and drags the centroid away from the bulk of points—or even forms its own singleton cluster. Inspect outliers, clip/log-transform heavy tails, or use K-Medoids/DBSCAN when robustness matters.

## 21. How do you compare two partitions when the cluster numbers are swapped?

**Answer**  
Cluster IDs are arbitrary labels, so swapping `0 ↔ 1` changes nothing about the grouping and raw accuracy fails. Compare label-invariant metrics like Adjusted Rand Index (`adjusted_rand_score`) or Normalized Mutual Information (`normalized_mutual_info_score`), which evaluate pairwise co-membership regardless of numbering.

## 22. How would you explain a cluster profile without treating it as a known class?

**Answer**  
Frame each cluster as a descriptive grouping of observed behavior rather than a verified ground-truth label. Summarize its typical ranges (mean/median income, age, purchase frequency, and size), avoid causal claims, and note that membership can shift when new data arrives or features change.

## 23. How would you write a loop that stores `inertia_` and `silhouette_score` for every k from 2 through 8 on a dataset of 100 distinct points?

**Answer**  
Use the same scaled array `X_scaled` and fixed `random_state` across every k; starting at `k = 2` ensures `silhouette_score` has a neighboring cluster to compare against.

```python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

results = []
for k in range(2, 9):
    model = KMeans(n_clusters=k, n_init=10, random_state=42).fit(X_scaled)
    sil = silhouette_score(X_scaled, model.labels_)
    results.append((k, model.inertia_, sil))
```

## 24. How would you use `fit_predict()` and Pandas grouping to report the mean income and age for each customer cluster?

**Answer**  
Scale the clustering columns before calling `fit_predict`, assign cluster IDs back onto a copy of `df` with the same row order, and aggregate the original unscaled columns for readable profiles.

```python
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

cols = ["income", "age"]
X_scaled = StandardScaler().fit_transform(df[cols])
out = df.copy()
out["cluster"] = KMeans(n_clusters=3, n_init=10, random_state=42).fit_predict(X_scaled)
profile = out.groupby("cluster")[cols].mean()
```

## 25. How would you plot two scaled features with cluster labels and centroids on the same axes?

**Answer**  
Scatter the two scaled columns colored by `model.labels_`, then overlay the matching columns of `model.cluster_centers_` with a large contrasting marker so centroids remain immediately visible.

```python
import matplotlib.pyplot as plt

plt.scatter(X_scaled[:, 0], X_scaled[:, 1], c=model.labels_, cmap="viridis", alpha=0.6)
centers = model.cluster_centers_
plt.scatter(centers[:, 0], centers[:, 1], c="red", marker="X", s=200, edgecolor="black", label="Centroids")
plt.xlabel("Feature 0 (scaled)")
plt.ylabel("Feature 1 (scaled)")
plt.legend()
plt.show()
```
