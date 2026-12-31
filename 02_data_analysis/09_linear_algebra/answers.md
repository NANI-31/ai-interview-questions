# Linear Algebra — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How do scalars and vectors represent different kinds of quantities?

**Answer**  
A scalar is a single number representing pure magnitude (e.g., temperature `25 °C` or a learning rate `0.01`). A vector is an ordered list of components representing a point, direction, or multi-feature observation (e.g., `[age, income, score]`). Reordering a vector's entries changes its meaning, so component position matters, unlike standalone scalars.

## 2. How would you explain the difference between dot products and outer products?

**Answer**  
For two vectors `u, v ∈ ℝⁿ`, the **dot product** `uᵀv = Σ uᵢvᵢ` contracts them into a single scalar summarizing alignment and magnitude. The **outer product** `uvᵀ` produces an `n × n` rank-1 matrix containing every pairwise product `uᵢvⱼ`. In practice, dot products compute similarity or weighted sums, while outer products construct rank-1 updates (like covariance terms).

## 3. How do linear independence and orthogonality differ?

**Answer**  
Vectors are **linearly independent** if no vector can be written as a linear combination of the others, meaning they span unique directions. **Orthogonal** vectors satisfy the stricter geometric condition `uᵢᵀuⱼ = 0` for all `i ≠ j` (meeting at right angles). Every set of nonzero orthogonal vectors is linearly independent, but independent vectors need not be orthogonal—for instance, `(1, 0)` and `(1, 1)`.

## 4. What distinguishes matrix rank from matrix dimension?

**Answer**  
Matrix **dimension** (`m × n`) counts total rows and columns, reflecting storage shape. **Rank** counts the number of linearly independent rows—which always equals the number of linearly independent columns—and satisfies `rank(A) ≤ min(m, n)`. A `100 × 10` feature matrix has dimension `100 × 10`, yet if two columns are duplicates or sums of others, its rank drops below `10`.

## 5. How would you interpret the equation `Av = λv` for a nonzero vector v?

**Answer**  
`v` is an **eigenvector** of square matrix `A`, and `λ` is its **eigenvalue**. Applying the transformation `A` keeps `v` on the same line through the origin—it only stretches (`|λ| > 1`), shrinks (`|λ| < 1`), flips direction (`λ < 0`), or collapses `v` to zero (`λ = 0`). The requirement `v ≠ 0` is essential because the zero vector satisfies the equation trivially for every scalar.

## 6. What changes if you replace matrix inversion with pseudoinversion?

**Answer**  
The standard inverse `A⁻¹` exists only for square, full-rank matrices. The Moore–Penrose **pseudoinverse** `A⁺` generalizes inversion to rectangular (over- or under-determined) and singular matrices: when `A` is invertible, `A⁺ = A⁻¹`; otherwise, `x = A⁺b` returns the minimum-L2-norm least-squares solution minimizing `‖Ax − b‖₂`. Still, solve linear systems via QR/SVD rather than forming `A⁺` explicitly for better numerical stability.

## 7. What shape results from multiplying a 3 by 4 matrix by a 4 by 2 matrix?

**Answer**  
Multiplying `(3 × 4) × (4 × 2)` produces a **`3 × 2`** matrix. The inner dimensions (`4` and `4`) must match because each entry `(i, j)` is the dot product of row `i` of the first matrix (length 4) with column `j` of the second matrix (length 4); the outer dimensions (`3` and `2`) set the output shape.

## 8. What geometric information does a dot product convey?

**Answer**  
Geometrically, `u · v = ‖u‖₂ ‖v‖₂ cos(θ)`, where `θ` is the angle between the vectors. It measures directional alignment weighted by both magnitudes: positive means acute angle (similar direction), zero means orthogonal (90°), and negative means obtuse (opposing direction). Dividing by both lengths isolates pure direction—cosine similarity—assuming neither vector is zero.

## 9. What is the L2 norm of (3,4)?

**Answer**  
The Euclidean (L2) norm is `‖v‖₂ = √(Σ vᵢ²)`:

`‖(3, 4)‖₂ = √(3² + 4²) = √(9 + 16) = √25 = 5`

This is the classic 3–4–5 right-triangle hypotenuse, measuring straight-line distance from the origin. Note that squaring eliminates signs, so `(−3, 4)` also has L2 norm `5`.

## 10. When does a square matrix lack an inverse?

**Answer**  
An `n × n` matrix `A` is singular (non-invertible) when `rank(A) < n`—equivalently, when its determinant is zero (`det(A) = 0`), at least one eigenvalue equals `0`, or some row/column is a linear combination of the others. Geometrically, `A` flattens space onto a lower-dimensional subspace, so distinct inputs collide and the mapping cannot be uniquely reversed.

## 11. How does a change of basis affect coordinates?

**Answer**  
The underlying geometric vector stays identical, while its numerical coordinates change to express it as weights of the new basis vectors. If basis matrix `B` transforms new coordinates `x'` back to standard coordinates via `x = Bx'`, then `x' = B⁻¹x`. In PCA, for example, changing to the eigenvector basis leaves every data point unchanged in space while aligning axes with maximum variance.

## 12. How would you project a vector onto a line?

**Answer**  
For a line through the origin spanned by a nonzero direction vector `u`, the orthogonal projection of `v` onto `u` is `projᵤ(v) = ((v · u) ÷ (u · u)) × u`. The residual `v − projᵤ(v)` is guaranteed orthogonal to `u`. Always guard against `u = 0` to avoid division by zero.

```python
import numpy as np

def project_onto_line(v: np.ndarray, u: np.ndarray) -> np.ndarray:
    denom = np.dot(u, u)
    if denom == 0:
        raise ValueError("Direction vector u must be nonzero.")
    return (np.dot(v, u) / denom) * u
```

## 13. Why does feature collinearity make a linear system unstable?

**Answer**  
When feature columns are nearly linearly dependent, the design matrix is close to rank-deficient, so `XᵀX` becomes ill-conditioned. Large, opposing coefficient changes cancel each other out, producing nearly identical predictions while causing estimated weights to swing wildly with tiny data perturbations. Regularization (such as Ridge penalty `λI`) or dropping redundant features stabilizes the solution.

## 14. How does the condition number affect numerical error?

**Answer**  
The condition number `κ(A) = σₘₐₓ ÷ σₘᵢₙ` (ratio of largest to smallest singular value in L2 norm) bounds how strongly relative input or rounding error amplifies in the solution of `Ax = b`: roughly `relative error in x ≤ κ(A) × relative error in b`. If `κ(A) ≈ 10⁸` in float64 precision (~16 digits), you can lose ~8 digits of accuracy even with an exact algorithm.

## 15. How does SVD support low-rank approximation?

**Answer**  
Singular Value Decomposition factors any `m × n` matrix as `A = U Σ Vᵀ`, where `σ₁ ≥ σ₂ ≥ … ≥ σᵣ > 0`. By the Eckart–Young–Mirsky theorem, retaining only the top `k` singular values and vectors (`Aₖ = Uₖ Σₖ Vₖᵀ`) gives the optimal rank-`k` approximation minimizing squared reconstruction error (Frobenius norm). Choosing `k` trades compression/denoising against retained variance (`Σᵢ₌₁ᵏ σᵢ² ÷ Σᵢ σᵢ²`).

## 16. Why might normalizing embeddings change a ranking?

**Answer**  
Under raw dot-product scoring (`q · d = ‖q‖ ‖d‖ cos θ`), a document with a huge L2 norm can outrank a better-aligned shorter vector purely due to length. L2-normalizing embeddings projects them onto the unit hypersphere (`‖d‖ = 1`), turning dot product into cosine similarity driven strictly by angle. This helps when norm reflects irrelevant artifacts (like text length), though it discards informative magnitude signals like confidence or frequency.

## 17. How does a weighted sum of features become a linear prediction?

**Answer**  
A linear model computes the dot product between feature vector `x` and learned weight vector `w`, then adds a scalar bias (intercept) `b`: `ŷ = wᵀx + b = (Σ wᵢxᵢ) + b`. Equivalently, appending a constant `1` to `x` and `b` to `w` folds the intercept into a single dot product. Each weight `wᵢ` represents the predicted change in `ŷ` per unit increase in `xᵢ`, holding all other features fixed.
