# Similarity Metrics — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does cosine similarity measure?

**Answer**  
Cosine similarity measures the cosine of the angle `θ` between two nonzero vectors, independent of their magnitudes: `cos(θ) = (a · b) ÷ (‖a‖ × ‖b‖) = (Σ aᵢbᵢ) ÷ (√(Σ aᵢ²) × √(Σ bᵢ²))`. Values range from `−1` (opposite direction) through `0` (orthogonal) to `+1` (identical direction). Note that cosine *distance* is commonly defined as `1 − cos(θ)`, where smaller means closer.

## 2. What does a negative cosine similarity mean?

**Answer**  
A negative cosine similarity means the angle between two vectors exceeds `90°` (`cos(θ) < 0`), indicating opposite projections in the embedding space. In practice, trained text embeddings rarely behave like neat logical opposites—two texts can be negative because they belong to unrelated domains, while direct negations ("allow" vs. "forbid") often stay positive.

## 3. What happens to a dot product when one vector doubles in length?

**Answer**  
Because the dot product `a · b = Σ aᵢbᵢ` is linear in each argument, doubling one vector (`2a`) **doubles** the dot product: `(2a) · b = 2(a · b)` (same magnitude, preserving sign). That length sensitivity is why raw dot products can favor longer or higher-norm document vectors unless embeddings are L2-normalized first.

## 4. How would you use `np.dot` and `np.linalg.norm` to compute cosine similarity?

**Answer**  
Validate matching shapes and guard against zero-norm vectors before dividing `np.dot(a, b)` by `np.linalg.norm(a) * np.linalg.norm(b)`. Returning `float` avoids surprising NumPy scalar types downstream.

```python
import numpy as np

def cosine_similarity(a: np.ndarray, b: np.ndarray) -> float:
    a, b = np.asarray(a, dtype=np.float64), np.asarray(b, dtype=np.float64)
    if a.ndim != 1 or b.ndim != 1 or a.shape != b.shape:
        raise ValueError(f"Expected matching 1D vectors, got {a.shape} and {b.shape}")
    denom = np.linalg.norm(a) * np.linalg.norm(b)
    if denom == 0.0:
        raise ValueError("Cosine similarity is undefined for a zero vector.")
    return float(np.dot(a, b) / denom)
```

## 5. What is the cosine similarity of [1,2] and [2,4]?

**Answer**  
The cosine similarity is **`1.0`**. Checking directly: dot product `1×2 + 2×4 = 10`, norms `‖a‖ = √(1² + 2²) = √5` and `‖b‖ = √(2² + 4²) = √20 = 2√5`, so `10 ÷ (√5 × 2√5) = 10 ÷ 10 = 1.0`. Because `[2, 4] = 2 × [1, 2]` is a positive scalar multiple, both vectors point in the exact same direction.

## 6. Why can two texts with very different word counts have similar cosine scores?

**Answer**  
Cosine similarity divides out both vector lengths and compares only angular direction. In bag-of-words vectors, repeating the same sentence ten times scales magnitude by 10 without changing direction; similarly, dense transformer embeddings project short and long descriptions of the same core topic into nearly parallel unit-sphere directions—even though a longer chunk may dilute rare specific details.

## 7. What are the cosine similarity and Euclidean distance for (1,0) and (0,1)?

**Answer**  
Cosine similarity is **`0`** (the vectors are perpendicular, `θ = 90°`: `1×0 + 0×1 = 0`). Euclidean distance is **`√2 ≈ 1.414`**, computed from `√((1 − 0)² + (0 − 1)²) = √(1 + 1) = √2`. Notice that for unit vectors generally, Euclidean distance and cosine similarity satisfy `‖a − b‖₂ = √(2 × (1 − cos(θ)))`.

## 8. How should a similarity function handle a zero vector?

**Answer**  
Cosine similarity is mathematically undefined (`0 ÷ 0`) when either vector has zero norm—so never let it silently produce `NaN`, which breaks sorting and ranking! Either raise an explicit `ValueError` during strict validation or exclude/flag the zero record and return a sentinel (like `0.0` with a warning log) after investigating why an empty or failed embedding occurred.

## 9. When do normalized dot product and cosine produce identical rankings?

**Answer**  
When both document vectors and query vectors are L2-normalized to unit length (`‖a‖ = ‖b‖ = 1`), the denominator equals `1`, making dot product **numerically identical** to cosine similarity. Even if only document vectors are normalized and a single query vector is scaled by a constant `‖q‖ > 0`, within-query ranking order stays identical—though raw score thresholds would shift with `‖q‖`.

## 10. How would you rank a set of FAQ entries if higher similarity indicates a better match?

**Answer**  
Validate equal lengths and non-empty inputs, filter out invalid/NaN scores, pair each score with its original record ID and metadata, sort descending (`reverse=True`), and slice the top `k` entries. Keeping IDs attached during sorting prevents index-mismatch bugs.

```python
import math

def top_k_by_similarity(ids: list[str], scores: list[float], k: int = 3) -> list[tuple[str, float]]:
    if len(ids) != len(scores):
        raise ValueError("ids and scores must have the same length.")
    valid = [(doc_id, float(s)) for doc_id, s in zip(ids, scores) if not math.isnan(s)]
    valid.sort(key=lambda pair: pair[1], reverse=True)
    return valid[:k]
```

## 11. Why can a smaller score represent a better match?

**Answer**  
Many vector stores (such as Chroma's `distances` or FAISS L2 indexes) return **distance** metrics rather than **similarity** metrics: Euclidean distance (`‖a − b‖₂`) and cosine distance (`1 − cos(θ)`) equal `0` for identical vectors and grow larger as items diverge. Always verify a store's metric direction before writing sort orders or relevance cutoff thresholds (`score ≥ t` vs. `dist ≤ t`).

## 12. How would you test score ordering with a tiny hand-built index?

**Answer**  
Index three known 2D vectors against query `[1, 0]`: an identical vector `[1, 0]` (`cos = +1.0`, `L2 = 0`), a perpendicular vector `[0, 1]` (`cos = 0.0`, `L2 = √2`), and an opposite vector `[-1, 0]` (`cos = −1.0`, `L2 = 2`). Assert exact returned ID order `[identical, perpendicular, opposite]` and verify numerical scores match closed-form values within `10⁻⁶`.

## 13. How would you compare keyword overlap and cosine similarity for two ways of asking about a refund?

**Answer**  
Compare Jaccard/token overlap against embedding cosine similarity on a paraphrase pair like `"How do I return my money?"` and `"Refund request procedure"`. Keyword overlap is near `0` (minimal shared tokens), whereas semantic cosine similarity scores high because the embedding model captures shared intent—demonstrating concretely why dense retrieval rescues vocabulary mismatches.
