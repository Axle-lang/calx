# Properties — linear algebra

`Matrix`, `VectorOps`, the decompositions (`LuDecomposition`, `QrDecomposition`, `Cholesky`, `SymmetricEigen`, `Svd`), the
iterative solvers, `Conditioning` and `LinearSolve`. f64 only (doc/decisions/0006). Format: [README](README.md).

Checks are in `tests/src/linalg/linalg_suite.axle`. Three kinds recur: a **residual** check (does the answer solve the problem it was
given), a **known-answer** check (a diagonal, a Hilbert matrix, a rank-one outer product) and a **structural** check (the
factors multiply back, the columns are orthonormal). The tolerances are those of the theory: a backward-stable solve leaves a backward
error of a few multiples of the epsilon times the dimension, and the forward error is whatever the condition number then
allows, so no check asks of an ill-conditioned problem what no algorithm can give.

---

### LA-MATRIX-001 — Size, entry access and transpose

- **Statement:** A `2 × 3` matrix has the entries it was built with; its transpose is `3 × 2` with `(j, i)` where it had `(i, j)`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaMatrix`.

### LA-MATRIX-002 — Products

- **Statement:** Multiplying by the identity is the identity map; `A Aᵀ` and `A x` on known cases.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkLaMatrix`.

### LA-MATRIX-003 — Norms

- **Statement:** 1-norm, infinity-norm and Frobenius norm of a known matrix; the Frobenius norm of entries near `1e200` does not overflow.
- **Contract:** Exact; Frobenius within 2 ulp.
- **Level:** Tested
- **Check:** `checkLaMatrix`.

### LA-MATRIX-004 — Symmetry test

- **Statement:** `isSymmetric` with and without a tolerance; false for a non-square matrix.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaMatrix`.

### LA-MATRIX-005 — Finite, sum, difference, scale, copy

- **Statement:** A copy is independent of the original.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaMatrix`.

### LA-LU-001 — `solve` has a small backward error

- **Statement:** For random square systems, `|b - A x| / (|A||x| + |b|)` is at most `100 n eps`: the backward stability of LU with partial pivoting. A solve whose first pivot is zero needs, and gets, the row swap.
- **Contract:** Backward error `100 n eps`.
- **Level:** Derived (Wilkinson: partial pivoting is backward stable in practice) and Tested
- **Check:** `checkLaLu`.

### LA-LU-002 — The determinant

- **Statement:** Equals the determinant of the transpose to `1e-10`; exact on a `2 × 2`, a triangular, a permutation matrix and a swap (sign `-1`).
- **Contract:** Error 2 ulp on the known cases.
- **Level:** Tested
- **Check:** `checkLaLu`.

### LA-LU-003 — Singular matrices are detected

- **Statement:** An exactly zero pivot marks the factorisation singular; the determinant is zero, `solveChecked` and `inverse` answer `null`, a non-square matrix is singular, and an invertible one has a `solveChecked`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaLu`.

### LA-LU-004 — The inverse multiplies back to the identity

- **Statement:** `A A⁻¹` is the identity within `1000 n eps |A| |A⁻¹|`.
- **Contract:** Conditional on conditioning.
- **Level:** Tested
- **Check:** `checkLaLu`.

### LA-LU-005 — The factorisation leaves its input alone

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaLu`.

### LA-QR-001 — A consistent system is solved, with zero residual

- **Statement:** For tall random systems with `b = A x`, the least-squares solution recovers `x` to `1e-6` and the residual norm is under `1e-7`.
- **Contract:** Conditional on conditioning.
- **Level:** Tested
- **Check:** `checkLaQr`.

### LA-QR-002 — The least-squares residual is orthogonal to the columns

- **Statement:** For an inconsistent system, `Aᵀ (b - A x)` is zero to `1e-8 m`: the defining property of a least-squares fit. `residualNorm` equals the norm of that residual.
- **Contract:** Approximate.
- **Level:** Derived (the normal equations) and Tested
- **Check:** `checkLaQr`.

### LA-QR-003 — `Q` is orthonormal, `R` is upper triangular, `Q R = A`

- **Statement:** Within `100 eps m`; the entries of `R` below the diagonal are exactly zero.
- **Contract:** Backward stable.
- **Level:** Derived (Householder) and Tested
- **Check:** `checkLaQr`.

### LA-QR-004 — Rank from the diagonal of `R`

- **Statement:** A random matrix has full rank; a duplicated column and a zero column reduce it by one. Not guaranteed without column pivoting; `Svd` is the tool for an arbitrary matrix.
- **Contract:** Reliable for a clear gap.
- **Level:** Tested
- **Check:** `checkLaQr`.

### LA-QR-005 — A wide matrix is not factored

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaQr`.

### LA-QR-006 — QR beats the normal equations on an ill-conditioned fit

- **Statement:** On a `24 × 9` Vandermonde matrix, the error of the QR solution is under `1e-4` and at least a hundred times smaller than that of the normal equations by Cholesky (or the Cholesky fails): the normal equations square the condition number.
- **Contract:** Measured; the gap is the point.
- **Level:** Empirical and Tested
- **Check:** `checkLaQr`.

### LA-CHOL-001 — A Cholesky solve has a small backward error; `L Lᵀ = A`

- **Statement:** For random symmetric positive-definite matrices.
- **Contract:** Backward error `100 n eps`.
- **Level:** Tested
- **Check:** `checkLaCholesky`.

### LA-CHOL-002 — The factorisation is the test for positive definiteness

- **Statement:** `null` for an indefinite matrix, a negative or zero one, a non-square one and a NaN; the identity factors.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaCholesky`.

### LA-CHOL-003 — The determinant agrees with LU's; its log is the log

- **Contract:** Relative `1e-10`.
- **Level:** Tested
- **Check:** `checkLaCholesky`.

### LA-CHOL-004 — A known factor

- **Statement:** `[[4, 2], [2, 3]]` has `L = [[2, 0], [1, sqrt(2)]]` and determinant 8.
- **Contract:** Exact / 1 ulp.
- **Level:** Tested
- **Check:** `checkLaCholesky`.

### LA-EIGEN-001 — The decomposition reconstructs the matrix

- **Statement:** `V diag(values) Vᵀ` equals the symmetric input to `1000 n eps |A|`, and the iteration converges.
- **Contract:** Backward stable.
- **Level:** Derived (Jacobi) and Tested
- **Check:** `checkLaEigen`.

### LA-EIGEN-002 — The eigenvectors are orthonormal and satisfy `A v = lambda v`

- **Contract:** Orthonormal to `100 n eps`.
- **Level:** Tested
- **Check:** `checkLaEigen`.

### LA-EIGEN-003 — The eigenvalues are sorted decreasing and sum to the trace

- **Contract:** Exact order; trace to a tolerance.
- **Level:** Tested
- **Check:** `checkLaEigen`.

### LA-EIGEN-004 — Known eigenvalues

- **Statement:** `[[2, 1], [1, 2]]` has 3 and 1; a diagonal matrix returns its diagonal sorted with no sweeps; the identity has all ones.
- **Contract:** Exact / 2 ulp.
- **Level:** Tested
- **Check:** `checkLaEigen`.

### LA-EIGEN-005 — Repeated eigenvalues

- **Statement:** The eigenvalues are right and the eigenvectors still orthonormal.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaEigen`.

### LA-EIGEN-006 — A stiff matrix

- **Statement:** A rotated `diag(1e8, 1)` has largest eigenvalue `1e8` (8 ulp) and smallest `1` to a relative `1e-7` — the limit set by the rounding already in the input's entries.
- **Contract:** Relative to the data.
- **Level:** Tested
- **Check:** `checkLaEigen`.

### LA-EIGEN-007 — A non-square matrix is not decomposed; a NaN does not converge

- **Contract:** Exact.
- **Level:** Tested; a NaN on the diagonal that looked converged was a defect this check found
- **Check:** `checkLaEigen`.

### LA-SVD-001 — The decomposition reconstructs the matrix

- **Statement:** `U diag(s) Vᵀ` equals the input to `1000 m eps |A|`; the singular values are non-negative and decreasing; the iteration converges.
- **Contract:** Backward stable.
- **Level:** Derived (one-sided Jacobi) and Tested
- **Check:** `checkLaSvd`.

### LA-SVD-002 — `V` is orthonormal and `U` is orthonormal on the non-zero singular values (a zero singular value has a zero column in `U`); the squared Frobenius norm is the sum of the squared singular values; the 2-norm is the largest

- **Contract:** Orthonormal to `1000 m eps`.
- **Level:** Tested
- **Check:** `checkLaSvd`.

### LA-SVD-003 — Known condition numbers

- **Statement:** `diag(3, -2, 1)` has singular values 3, 2, 1 and condition 3; the identity 1; the `5 × 5` Hilbert matrix `4.766e5` to a relative `1e-6`.
- **Contract:** Relative `1e-6`.
- **Level:** Tested against the published value
- **Check:** `checkLaSvd`.

### LA-SVD-004 — Rank and singularity

- **Statement:** A rank-one matrix has one non-negligible singular value (14) and an infinite condition number; the identity has full rank; the zero matrix has rank 0 and norm 0.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkLaSvd`.

### LA-SVD-005 — A wide matrix is the transpose's decomposition exchanged

- **Contract:** As LA-SVD-001.
- **Level:** Tested
- **Check:** `checkLaSvd`.

### LA-SVD-006 — The minimum-norm least-squares solution

- **Statement:** A wide system, a rank-deficient one and a tall one: `x = (1/3, 1/3, 2/3)`, `(0.2, 0.4)`, and agreement with QR to `1e-10`.
- **Contract:** 16 ulp / 1e-10.
- **Level:** Derived (the pseudo-inverse) and Tested
- **Check:** `checkLaSvd`.

### LA-ITER-001 — Conjugate gradient solves a symmetric positive-definite system

- **Statement:** To a relative residual `1e-9`, in at most `n + 5` steps; the identity in one; a zero right-hand side in none; a matrix with a direction of zero curvature stops with `converged` false.
- **Contract:** Relative residual `1e-10`.
- **Level:** Derived (Hestenes and Stiefel) and Tested
- **Check:** `checkLaIterative`.

### LA-ITER-002 — Jacobi converges on a diagonally dominant matrix

- **Statement:** And not on a matrix that is not dominant, within the limit; a zero diagonal stops it. `converged` says whether the final residual is within the tolerance, **for every limit of sweeps**: the residual is tested every fourth sweep and after the last one, so with `maxIterations` not a multiple of four a run that has converged reports it (`A = [[4, 1], [1, 3]]`, `b = [1, 2]`, tolerance `0.5`: limits 1 to 12 all say `true`; the cadence of four used to make limits 1 to 3 say `false` with a residual of `0.059` against `1.118`).
- **Contract:** Relative residual `1e-8`.
- **Level:** Tested
- **Check:** `checkLaIterative`.

### LA-ITER-003 — Gauss-Seidel converges on a diagonally dominant matrix, in no more steps than Jacobi

- **Statement:** And agrees with the direct solution.
- **Contract:** Relative residual `1e-8`.
- **Level:** Tested
- **Check:** `checkLaIterative`.

### LA-COND-001 — The backward error is tiny for a solve and not for a corrupted answer

- **Contract:** `100 n eps` / above `1e-4`.
- **Level:** Derived (Rigal and Gaches) and Tested
- **Check:** `checkLaConditioning`.

### LA-COND-002 — The 2-norm condition number

- **Statement:** `diag(1, 1e-6)` has `1e6`; the identity 1; related to the 1-norm estimate within a factor `n`.
- **Contract:** 8 ulp.
- **Level:** Tested
- **Check:** `checkLaConditioning`.

### LA-COND-003 — The 1-norm condition estimate never overestimates, and is within a factor of three

- **Statement:** Against the exact `|A|_1 |A⁻¹|_1`; exact on the identity and a diagonal; infinite for a singular or non-square matrix.
- **Contract:** Estimate between exact/3 and exact.
- **Level:** Derived (Hager 1984, Higham 1988) and Tested
- **Check:** `checkLaConditioning`.

### LA-COND-004 — The forward error is bounded by the condition number times the backward error

- **Statement:** On the `8 × 8` Hilbert system: the measured forward error is at most ten times the bound, and well above `1000 eps` (so the bound is not trivial).
- **Contract:** A bound, not a prediction.
- **Level:** Tested
- **Check:** `checkLaConditioning`.

### LA-COND-005 — `isNearlySingular`

- **Statement:** True for the `14 × 14` Hilbert matrix and a singular one; false for the identity and the `4 × 4` Hilbert matrix.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaConditioning`.

### LA-COND-006 — `isSymmetricPositiveDefinite`

- **Statement:** True for `Bᵀ B + I`; false for an indefinite, a non-symmetric and a non-square matrix.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaConditioning`.

### LA-COND-007 — Residual measures

- **Statement:** Zero for an exact solve; one for the zero vector against a nonzero right-hand side.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaConditioning`.

### LA-SOLVE-001 — The automatic solver picks the method the matrix calls for

- **Statement:** Cholesky for a symmetric positive-definite matrix, LU for a general square one, QR for a tall full-rank one, SVD for a wide, rank-deficient or nearly singular one.
- **Contract:** Exact choice.
- **Level:** Tested
- **Check:** `checkLaSolve`.

### LA-SOLVE-002 — The answers are right

- **Statement:** Each method recovers the known solution to its tolerance.
- **Contract:** As the methods.
- **Level:** Tested
- **Check:** `checkLaSolve`.

### LA-SOLVE-003 — A matrix beyond any direct solver goes to the SVD, and says so

- **Statement:** The `14 × 14` Hilbert matrix (condition `1e18`): method `Svd`, a condition estimate above `1e15`.
- **Contract:** Exact choice.
- **Level:** Tested
- **Check:** `checkLaSolve`.

### LA-SOLVE-004 — The evidence is reported

- **Statement:** Backward error `100 n eps` for the stable paths; the condition estimate and the forward-error bound for a square matrix and infinity otherwise; a rank-deficient answer's residual is zero.
- **Contract:** As the fields.
- **Level:** Tested
- **Check:** `checkLaSolve`.

### LA-EDGE-001 — Norms report a NaN, and a NaN solution has a NaN residual

- **Statement:** `VectorOps::norm2`, `Matrix::normFrobenius`, `norm1`, `normInf` return a NaN when any entry is a NaN; `isSymmetric` is false for a NaN entry; a NaN right-hand side gives a solution whose reported residual is a NaN, not zero.
- **Domain:** any.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaEdges`.

### LA-EDGE-002 — The SVD is scale invariant

- **Statement:** The singular values of `t A` are `t` times those of `A` for `t` from `1e-200` to `1e200`, including the small singular value of a nearly rank-one matrix (the matrix is multiplied by a power of two first).
- **Domain:** finite matrices.
- **Contract:** Relative `1e-12`.
- **Level:** Tested
- **Check:** `checkLaEdges`.

### LA-EDGE-003 — The SVD of a matrix with a NaN or an infinity says it has none

- **Statement:** The singular values are NaN and `converged` is false, for tall, square and wide matrices.
- **Domain:** matrices with a non-finite entry.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaEdges`.

### LA-EDGE-004 — Shapes that disagree are refused

- **Statement:** `timesChecked`, `plusChecked`, `minusChecked`, `timesVectorChecked` answer `null`; `jacobi`, `gaussSeidel` and `conjugateGradient` on a non-square matrix or a wrong-length `b` return zero iterations, a NaN residual and `converged` false.
- **Domain:** any shapes.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaEdges`.

### LA-EDGE-005 — The residual a solver reports is the true residual

- **Statement:** `conjugateGradient` forms `|b - A x|` before believing its recurrence residual, restarts from it when they disagree, and reports it.
- **Domain:** symmetric positive-definite matrices.
- **Contract:** Relative `1e-9` of the true residual.
- **Level:** Tested on 20 random systems.
- **Check:** `checkLaEdges`.

### LA-EDGE-006 — Degenerate sizes, and the evidence is computed once

- **Statement:** The condition estimate of the empty matrix is `1`; `QrDecomposition::factorChecked` is `null` for a wide matrix; `LinearSolve` chooses `Lu` or `Cholesky` as before and reports the same condition estimate as `Conditioning::condition1Estimate`.
- **Domain:** any.
- **Contract:** Exact / relative `1e-9`.
- **Level:** Tested
- **Check:** `checkLaEdges`.
