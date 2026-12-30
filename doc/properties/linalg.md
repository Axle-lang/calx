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

- **Statement:** `factor` answers `null` for a matrix with an exactly zero pivot and for a non-square one, and a factorisation for an invertible one. `determinantOf` answers zero for the first and a NaN for the second.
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

- **Statement:** `factor` answers `null` when there are fewer rows than columns.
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

- **Statement:** The condition estimate of the empty matrix is `1`; `QrDecomposition::factor` is `null` for a wide matrix; `LinearSolve` chooses `Lu` or `Cholesky` as before and reports the same condition estimate as `Conditioning::condition1Estimate`.
- **Domain:** any.
- **Contract:** Exact / relative `1e-9`.
- **Level:** Tested
- **Check:** `checkLaEdges`.

## Properties — rectangular fixed-size matrices

`Mat3x2f`, `Mat2x3f`, `Mat3x4f`, `Mat4x3f` and their `f64` twins `Mat3x2d`, `Mat2x3d`, `Mat3x4d`, `Mat4x3d` (`src/core/matrix/mat3x2f.axle` and the seven others), in the style of `Mat3f`: named fields `mRC` (row then column), column-major. The name says rows then columns (`Mat3x2f` has three rows and two columns).
Format: [README](README.md). The twin policy is ADR 0005: the `f32` files are the reference, the `f64` files the same text with the other width's names, kept in step by hand, and the two suites are twins with tolerances from their own width's epsilon.

Checks are in `tests/src/core/matrixrect32_suite.axle` and `matrixrect64_suite.axle`. Each type is built from a row-major table of entries rounded to its width, so the dense `Matrix` of `linalg` (f64) and the typed matrix start from the same numbers, and every operation is compared with the dense one.
The tolerance is `16 eps (1 + 4 k)` for a sum of `k` products of entries below 2 in magnitude, with `eps` the epsilon of the width under test.

What is **not** here: an inverse or a determinant (a rectangular matrix has none; `Matrix` covers pseudo-inverses and least squares); the product with a square matrix on the **left** (`Mat3f` times a `Mat3x2f`), which would be a method of a file this change leaves alone; and
`transposed` / the mixed products on the types `Mat3x2` and `Mat3x4`. Two files that import each other do not compile in Axle 0.24.0 (the field lookup of the first fails with E0016), so each pair has one direction: `Mat2x3f` imports `Mat3x2f` and offers
`transposed` (to `Mat3x2f`), `transposeOf` (from it), `times(Mat3x2f)` and the static `multiply(a, b)` for `Mat3x2f * Mat2x3f`; `Mat4x3f` imports `Mat3x4f` likewise.

---

### MAT-RECT-001 — Layout: entries, rows, columns, constructors and text

- **Statement:** the entry at row `r`, column `c` of the row-major table is the field `mRC`; `row(i)` and `column(j)` return exactly those entries (and the zero vector out of range); `fromColumns(columns)` and `fromRows(rows)` rebuild the matrix; `toColumnMajor(out, at)` writes the columns one after the other at the offset and touches nothing else; a struct literal with no fields is `identityLike()`; `toString()` is `Name[[row 0], [row 1], ...]`; `fromLeftColumns` and `fromTopRows` take the leading columns or rows of a square matrix.
- **Domain:** any values.
- **Contract:** Exact (the same bits).
- **Level:** Tested (60 random matrices per type and width, the hand cases).
- **Check:** `checkmr32Layout32`, `…23`, `…34`, `…43` and `checkmr64Layout32`, `…23`, `…34`, `…43`, `checkmr32Misc`, `checkmr64Misc`.

### MAT-RECT-002 — `timesVector`, `scaled`, `maxAbs`, `isFinite`, `nearAbs`, `identityLike`, and the affine forms

- **Statement:** `timesVector(v)` is the dense matrix-vector product within the tolerance; `scaled(k)` is the entry-by-entry product with `k`; `identityLike()` maps `v` to `v` padded with zeros (or truncated); `zero()` maps everything to zero; `maxAbs` is the largest magnitude and NaN with a NaN entry; `isFinite` is false with a NaN or an infinity; `nearAbs` is the entrywise tolerance test, false for a NaN. For `Mat3x4f`: `transformPoint(p)` is `M · (p, 1)`, `transformDirection(v)` is `M · (v, 0)`, `toMat4()` is the same map with the bottom row `(0, 0, 0, 1)` and `fromTopRows` undoes it.
- **Domain:** finite entries below 2 in magnitude for the tolerance; any value for the exact ones.
- **Contract:** Bounded error: `16 eps (1 + 4 k)` against the f64 dense result for the products, exact for the others.
- **Level:** Tested
- **Check:** `checkmr32Products32`, `…23`, `…34`, `…43` and the `checkmr64Products…` twins, `checkmr32Misc`, `checkmr64Misc`.

### MAT-RECT-003 — Products agree with the dense product

- **Statement:** every `times` the type has (a rectangular matrix times a square one of the inner size, and the mixed rectangular products) and the static `multiply` equal the dense `Matrix::times` of the same tables within the tolerance, and the result has the shape of the type: rows of the left factor, columns of the right.
- **Domain:** finite entries below 2 in magnitude.
- **Contract:** Bounded error (`16 eps (1 + 4 k)`, `k` the inner size).
- **Level:** Tested
- **Check:** `checkmr32Products32`, `…23`, `…34`, `…43` and the `checkmr64Products…` twins.

### MAT-RECT-004 — Transposes

- **Statement:** `transposed()` equals the dense transpose exactly, `transposeOf(transposed(m))` gives `m` back, for the two types that have them.
- **Domain:** any values.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkmr32Products32`, `…23`, `…34`, `…43` and the `checkmr64Products…` twins.

## Properties — linear algebra, level 3

Small fixed-size blocks and the reusable conjugate-gradient workspace (`Small3`, `Small4`, `Small6`, `CgWorkspace`), the block-sparse
Cholesky factorisation and the bundle-adjustment Schur complement (`BlockSparseSpd`, `BlockCholesky`, `SchurSystem`), and the Lie groups
`So3` and `Se3`. f64 only (doc/decisions/0006). Format: [README](README.md).

Checks are in `tests/src/linalg/linalg3_suite.axle`. The oracle is the dense code of `linalg.md` (`Matrix`, `Cholesky`) wherever the dense
matrix can be built, and the residual `|A x - b|` computed from the sparse blocks where it cannot. Every float comparison is to a tolerance (the
suite passes at the default baseline and at `x86-64-v3`, where a fused multiply-add changes the last bits).

---

### LA-SMALL-001 — Block products agree with `Matrix`

- **Statement:** `Small3::mul`, `mulTransposeA`, `mulTransposeB`, `mulVector`, `mulTransposeVector`, `addIn`, `subIn` and `Small6::mul`, `mulWide`, `mulTransposeA`, `mulTransposeB`, `mulVector`, `addIn`, on blocks at an offset of a flat array, equal the products of `Matrix`.
- **Domain:** random blocks with entries in `[-1, 1)`.
- **Contract:** Bounded error: `1e-14` (3x3) and `1e-13` (6x6) in every entry.
- **Level:** Tested
- **Check:** `checkL3Small3`, `checkL3Small6`.

### LA-SMALL-002 — 3x3 inverse by cofactors

- **Statement:** `Small3::inverse` of a block with a non-zero finite determinant is its inverse (`A A⁻¹ = I` to `1e-12 / min(1, |det|)`), may write over its input, and answers false and writes nothing for a zero or NaN determinant; known diagonal inverse exact.
- **Contract:** Bounded error as stated; `false` iff the determinant is zero or non-finite.
- **Level:** Tested
- **Check:** `checkL3Small3`.

### LA-SMALL-003 — Unrolled 6x6 Cholesky and solve

- **Statement:** `Small6::cholesky` leaves in the lower triangle the factor `Cholesky::factor` computes (within `1e-13`), touches nothing else, answers false and leaves the block unchanged for a non-positive or NaN pivot; `choleskySolve` solves `A x = b` in place (within `1e-12` of `Cholesky::solve`, residual `1e-12`).
- **Domain:** random SPD blocks `Bᵀ B + I`, at an offset of a larger array.
- **Contract:** Bounded error as stated.
- **Level:** Tested
- **Check:** `checkL3Small6`.

### LA-SMALL-004 — Symmetric rank-one updates

- **Statement:** `Small6::outerAdd` adds `w v vᵀ` to the lower triangle only; `Small4::outerAddPacked` and `outerAddFull` add `w p pᵀ` of a plane `p`, so that `Small4::errorPacked` of one plane is `w (n·x + d)²` and of two planes the sum; the full block stays exactly symmetric and equals the packed terms.
- **Contract:** Bounded error `1e-12` (`1e-15` for entry equality).
- **Level:** Tested
- **Check:** `checkL3Small6`, `checkL3Small4`.

### LA-SMALL-005 — `CgWorkspace`: preconditioned CG with a reusable workspace

- **Statement:** For a symmetric positive-definite `A`, `solve` returns true with `|b - A x| <= tolerance |b|` (the true residual, measured independently) and `x` within `1e-8` of the dense solution, for several systems in one workspace; the stop is relative (a system scaled by `1e8` takes the same number of iterations); a warm start from the solution takes zero iterations; a zero right-hand side gives zero; a non-positive diagonal or negative curvature, a wrong size, and an exhausted iteration cap give false.
- **Contract:** Conditional on conditioning; no allocation per solve (by construction: every vector is made in the constructor).
- **Level:** Tested
- **Check:** `checkL3Cg`.

### LA-SPARSE-001 — Block-sparse Cholesky

- **Statement:** For a block-sparse SPD matrix (block sizes 1, 3, 4, 6, 7; random pattern), `factor(order)` followed by `solve` gives the solution of the dense `Cholesky` of `toDense()` (within `1e-10`) for the natural, a random and the reversed order, with `|A x - b| <= 1e-11 |b|` from the sparse blocks and the same log-determinant; a block added twice is summed, a block above the diagonal is added transposed; after `finalize` an addition accumulates in place or answers false outside the pattern; `clearValues` keeps the pattern; a non-positive-definite matrix, an unfinalized one and a bad order give `null`; on an arrow system, eliminating the points first gives fewer blocks in `L` than eliminating the cameras first, with the same solution.
- **Contract:** Bounded error as stated.
- **Level:** Tested
- **Check:** `checkL3BlockSparse`, `checkL3BlockOrders`.

### LA-SPARSE-002 — `SchurSystem` agrees with the dense system

- **Statement:** For random bundle systems (6 and 7 unknowns per camera, 3x3 point blocks, sparse couplings built from observation Jacobians so the system is positive definite), `solve` equals the solution of the whole dense system `toDense()` by the dense `Cholesky` (within `1e-9` relative) and equals `solveDense`; with damping `lambda` it equals the dense solution of the matrix with its diagonal scaled by `1 + lambda`; duplicate couplings sum exactly; a point with no block, and a system that is not positive definite, give `null`; adding a coupling after a solve is taken into account; re-solving gives the same answer.
- **Contract:** Bounded error as stated.
- **Level:** Tested
- **Check:** `checkL3SchurSmall`, `checkL3SchurEdges`.

### LA-SPARSE-003 — Residual of the Schur solution

- **Statement:** The solution `[xc; xp]` of `SchurSystem::solve` has `|A x - b| <= 1e-11 |b|` computed from the sparse blocks, and the same value as the product of the dense matrix.
- **Contract:** Backward error of a few `eps` times the order.
- **Level:** Tested
- **Check:** `checkL3SchurSmall`, `checkL3SchurScale`.

### LA-SPARSE-004 — Scale: 200 cameras, 5000 points

- **Statement:** On a banded system of 200 cameras, 5000 points and 20000 couplings, the sparse solve equals the dense-reduced solve (within `1e-8` relative), the residual from the sparse blocks is below `1e-10 |b|`, and the reduced matrix stores under a fifth and its factor under a quarter of the `C (C + 1) / 2` blocks of a dense triangle; the same holds for 7 unknowns per camera.
- **Contract:** Bounded error as stated; the memory is `O(non-zero blocks)`.
- **Level:** Tested
- **Check:** `checkL3SchurScale`.

### LA-SPARSE-005 — Reusing the pattern of a block factor

- **Statement:** For block sizes 1 to 7 and a random order, `BlockCholesky::analyze` followed by `refactor` gives, for other values of the same pattern, the blocks of `BlockSparseSpd::factor` bit for bit, and `solveInto` the bits of `solve`; values that are not positive definite, and a matrix of another size, make `refactor` answer false; a good matrix is accepted again after a refusal. Without a factor (before `refactor`, or after one that answered false) `solveInto` answers false and `solve` and `logDeterminant` give NaN.
- **Contract:** Same bits as a factorisation from scratch, within one build target. `refactor` and `solveInto` allocate nothing. The caller guarantees the pattern: only the sizes and the number of blocks are checked.
- **Level:** Tested
- **Check:** `checkL3Refactor`.

### LA-SPARSE-006 — Reusing a `SchurSystem`

- **Statement:** For 6, 7 and 3 unknowns per camera, `factorDamped(lambda)` then `solveFor` on two right-hand sides gives the bits of two `solveDamped` calls, and `solveInto` those of `solveFor`; `solveDense` leaves the factor alone. After `clearValues`, new diagonal blocks and `setCoupling` on every coupling, the solution equals the dense one (within `1e-12` relative). `solveFor` answers `null`, never a solution of older values, before a factorisation, after any block is added or set, after `clearValues`, after a failed `factorDamped`, and for a right-hand side of the wrong length. On 80 cameras in a chain and in a loop, numbered at random, the order the system picks gives under three quarters of the factor blocks of the natural order (237 against 524, 390 against 554) and no fill-in at all on the chain; `useOrder` accepts a permutation, gives the same solution within `1e-11`, and refuses anything else without losing the previous order.
- **Contract:** Bounded error as stated; the picked order never has more factor blocks than the order of the camera numbers. After the first `factorDamped`, `clearValues`, `setCoupling`, `factorDamped` and `solveInto` allocate nothing until a coupling is added or an order set.
- **Level:** Tested. The absence of allocation was read in the LLVM IR, not tested.
- **Check:** `checkL3SchurReuse`, `checkL3SchurStates`, `checkL3SchurOrders`.

### LA-LIE-001 — `exp` and `log` of SO(3)

- **Statement:** `log(exp(w)) = w` (within `1e-14 (1 + |w|)`) for angles `0`, `1e-300`, `1e-12`, `1e-9`, `1e-8`, `5e-7`, `1e-5`, `1e-3`, `0.0099`, `0.011`, `0.2`, `1`, `2`, `3`, `3.1`, `PI - 1e-6`, `PI - 1e-9`, `PI - 1e-12` about random axes, with the relative length preserved for angles below `1e-6` (Taylor branch); at exactly `PI` the log has length `PI` and `exp` of it is the same rotation; `exp(log(R)) = R` for random rotations and for the negated quaternion; zero and `1e-200` exponentiate without a NaN; `exp` agrees with `Quatf::fromRotationVector` to `4e-7 + 2e-7 |w|` in every component; the angle of a quarter turn is `PI/2`.
- **Contract:** Bounded error as stated; a quaternion off unit length still logs correctly (scale-invariant).
- **Level:** Tested
- **Check:** `checkL3So3`.

### LA-LIE-002 — Jacobians of SO(3)

- **Statement:** `J_l J_l⁻¹ = J_r J_r⁻¹ = I` (within `5e-12`) at angles from `0` to `5.5` including both sides of the Taylor threshold `0.2` and exactly `PI`; `J_r(w) = J_l(-w) = J_l(w)ᵀ`; `J_l(w) w = w`; `exp(w + d) = exp(J_l d) exp(w) = exp(w) exp(J_r d)` to second order in `d = 1e-6`; known values at `PI/2`; the inverse is finite at `PI` (cotangent form).
- **Contract:** Bounded error as stated.
- **Level:** Tested
- **Check:** `checkL3So3Jacobians`.

### LA-LIE-003 — Geodesic interpolation and mean

- **Statement:** `slerp(a, b, 0) = a`, `slerp(a, b, 1) = b`, the distances along the geodesic are `t d` and `(1 - t) d`, two half steps make a whole one, and the result equals the rotation of `Quatd::slerp`; the mean of rotations `c exp(e_i)` with `sum e_i = 0` is `c`; the mean of one or of identical rotations is that rotation, of none is the identity, of two is their geodesic midpoint.
- **Contract:** Bounded error `1e-10`.
- **Level:** Tested
- **Check:** `checkL3So3Interpolation`.

### LA-LIE-004 — SO(3) group laws

- **Statement:** `compose` is associative, has `identity` as unit and `inverse` as inverse, equals the matrix product, and `act` equals the matrix action and preserves length; the matrix and quaternion conversions round-trip.
- **Contract:** Bounded error `1e-12`.
- **Level:** Tested
- **Check:** `checkL3So3`.

### LA-LIE-005 — `exp` and `log` of SE(3); group laws

- **Statement:** `log(exp(w, v)) = (w, v)` for rotation angles `0`, `1e-12`, `1e-8`, `1e-4`, `0.15`, `0.25`, `1`, `2.5`, `PI - 1e-8`; a pure translation twist exponentiates to the translation, a pure rotation fixes the origin; `exp(log(T)) = T`; `compose` is associative, `inverse` and `identity` behave, `act` of a product is the composition of actions.
- **Contract:** Bounded error `1e-11`.
- **Level:** Tested
- **Check:** `checkL3Se3`.

### LA-LIE-006 — Adjoint of SE(3)

- **Statement:** `T exp(ξ) T⁻¹ = exp(Ad_T ξ)`, with `Ad_T` applied by `adjointApply` and by the 6x6 matrix of `adjoint` (the two agree, upper-right block zero), and `Ad_{ab} = Ad_a Ad_b`.
- **Contract:** Bounded error `1e-10`.
- **Level:** Tested
- **Check:** `checkL3Se3`.

## Properties — sparse linear algebra and f32 dense solvers

The general sparse matrix (`Csr64`), the fill-reducing orders (`MinDegree`, `Rcm`, `SparseGraph`), the sparse Cholesky factorisation and the two
sparse iterative solvers (`SparseCholesky`, `SparseCg`, `SparseBicgstab`), the block ordering (`BlockOrdering`), and the f32 dense solvers (`Blas32`,
`Matrix32`, `Cholesky32`, `LuDecomposition32`, `CgWorkspace32`). Format: [README](README.md).

Checks are in `tests/src/linalg/sparse_suite.axle` (`LA-CSR-*`, `LA-ORDER-*`, `LA-SPCHOL-*`, `LA-SPCG-*`, `LA-SPBICG-*`, `LA-BLKORD-*`) and
`tests/src/linalg/dense32_suite.axle` (`LA-F32-*`). The oracle is the dense code of `linalg.md` (`Matrix`, `Cholesky`, `LuDecomposition`, `CgWorkspace`,
`Conditioning`) wherever the dense matrix can be built (to about 500 unknowns), and a residual measured with the scalar product of `Csr64` (a different
kernel from the one the solvers use) where it cannot (a 40 x 40 grid, a 3-D grid). Every float comparison is to a tolerance: the suite passes at the
default baseline and at `x86-64-v3`, where a fused multiply-add changes the last bits.

Measured on the run that wrote these sheets (the checks make the claims; the figures say how far inside them the code was): the largest relative residual
`|b - A x| / |b|` of the sparse Cholesky was **7e-15** (2-D grids of 100 to 1600 unknowns, a 3-D grid of 1728, four orders) and **8.5e-16** on random sparse
SPD matrices of 20 to 300 unknowns (difference to the dense `Cholesky` solution 2e-16 relative); of `SparseCg` at tolerance 1e-10, **7.4e-11**; of
`SparseBicgstab`, **9.8e-11**; over six refactorisations on one analysis, **5e-16**.

---

### LA-CSR-001 — `Csr64` construction

- **Statement:** `fromTriplets` of `(i, j, v)` in any order gives a matrix whose rows have strictly ascending columns, `rowPtr` monotone and ending at the entry count, and whose value at a position is **exactly** the sum of the triplets of that position added in input order (equal to the dense accumulation, difference 0); a position whose sum is zero stays in the pattern. An index outside `rows x cols`, a `count` beyond an array or a negative one answers `null`; empty matrices and empty rows are well formed. `fromDense(a, t)` keeps the entries with `|a_ij| > t` (and NaN), `toDense` is its inverse, `copy` is independent, `get` answers the entry or zero (outside the matrix too), `diagonal` and `find` agree with it, `transposed` (the CSR of `Aᵀ`, the CSC form of `A`) equals the dense transpose and is an involution, `isSymmetric(t)` is false for a non-square matrix.
- **Domain:** random triplets with repeated positions (30 shapes up to 12 x 12), grid Laplacians, the edge cases listed.
- **Contract:** exact (no rounding other than the sum of repeats, in a fixed order).
- **Level:** Tested
- **Check:** `checkSpCsrBuild`.

### LA-CSR-002 — `Csr64` matrix-vector product

- **Statement:** `timesVectorInto`, `timesVectorAdd` (`y += alpha A x`), `timesVectorScalarInto` (a running sum), `timesVector` and `timesTransposeVectorInto` equal the dense products within `4 cols eps sum(|a_ij x_j|)` (`eps = 2^-53`); `timesTransposeVectorInto` equals the product with `transposed()` within `1e-12`; an array that is too short answers `false` and **writes nothing**; a longer `y` keeps its extra entries; a row of eight entries or more uses `f64x4` and a shorter one a running sum. No call allocates (`timesVector` aside, which returns a new array).
- **Domain:** five shapes from 1 x 1 to 101 x 77 at densities 5 % to 90 % (rows of every length around the lane width), a 6 x 6 grid Laplacian.
- **Contract:** bounded error as stated; the lane and the scalar kernels are not bit-identical.
- **Level:** Tested. **Measured speed (not a claim of the check):** against the running sum, the lane kernel is 1.08x to 1.18x at the baseline on rows of 10 to 99 entries (on the 5-per-row grid 1.0x to 1.3x: the scalar medians were disturbed by the machine in one run), and **1.57x to 2.2x at `x86-64-v3` for rows of 50 to 99**; on rows of 5 to 20 at v3 it ties (0.97x to 1.07x; one run's 0.65x median had equal best rounds). Against the dense `Matrix::timesVector` at n = 1000 / 2000: 10 entries per row (1 %) **19x to 32x** faster, 50 per row (5 %) **6.0x to 8.8x**, 20 per row 29x to 56x, 99 per row 8x to 14x (the dense product allocates its result, which is part of its cost).
- **Check:** `checkSpCsrProducts`.

### LA-ORDER-001 — fill-reducing orders are permutations

- **Statement:** `MinDegree::orderGraph` and `Rcm::orderGraph` answer a permutation of `0..n` for every graph tried: a 2-D grid, random graphs, the empty graph, isolated nodes, a disconnected graph, a star with 31 nodes; they are deterministic (the same graph gives the same order twice); `order(a)` answers `null` for a non-square matrix; `SparseGraph::fromEdges` ignores self loops and repeated edges, answers `null` for a node out of range, and `isPermutation` refuses a repeat, a wrong length and an out-of-range node. `Rcm` brings a randomly numbered 12 x 12 grid from a bandwidth of 142 to **12** (the check requires at most 30).
- **Contract:** exact (combinatorial).
- **Level:** Tested
- **Check:** `checkSpOrderings`.

### LA-ORDER-002 — the fill count

- **Statement:** `SparseGraph::fillCount(order)` counts the entries below the diagonal of the Cholesky factor by a symbolic elimination that shares no code with the factorisation: a path eliminated end to end has `n - 1`, a 31-node star eliminated hub first has 465 (a full triangle) and hub last (the `MinDegree` order) 30; it answers `-1` for a non-permutation. For the 2-D grids of 10 x 10, 20 x 20 and 40 x 40 in the natural, `MinDegree`, `Rcm` and a random order, `fillCount + n` equals `SparseCholesky::nnzL`; for a random SPD matrix in the natural order `nnzL` equals the number of non-zeros of the dense factor; the lower triangle alone and the full matrix give the same analysis.
- **Contract:** exact.
- **Level:** Tested. **Measured fill, 40 x 40 grid, entries of `L` (diagonal included):** natural 64039, `Rcm` 45020, **`MinDegree` 21717**, random order 188210; 12 x 12 x 12 grid: natural 231419, `MinDegree` 76473. An arrow matrix of order 40 with the hub first has 820, with `MinDegree` 79 (no fill).
- **Check:** `checkSpOrderings`, `checkSpCholeskyGrids`, `checkSpCholeskyRandom`, `checkSpCholeskyEdges`.

### LA-SPCHOL-001 — `SparseCholesky` solves

- **Statement:** `SparseCholesky::factor(a, order)` followed by `solve` gives `x` with `|b - A x| <= 1e-10 |b|` (measured with the scalar product, the best value **7e-15**) for the 2-D Laplacians of 10 x 10, 20 x 20 and 40 x 40, the 3-D Laplacians of 8^3 and 12^3, and random sparse SPD matrices of order 20, 60, 150 and 300, in the natural, `MinDegree`, `Rcm` and a random order; `x` equals the dense `Cholesky` solution within `1e-10 (1 + |x|)` (10 x 10, 20 x 20, random ones) and the log-determinant equals the dense one; in the natural order the factor equals the dense factor entry for entry (within `1e-10`); a matrix stored as its lower triangle only gives the identical factor; `solveInto` leaves `b` alone, equals `solve` bit for bit and accepts a longer output; an order of zero and of one unknown work.
- **Contract:** backward error of a few `eps` times the order, as the dense solver; the forward error is the condition number's.
- **Level:** Tested
- **Check:** `checkSpCholeskyGrids`, `checkSpCholeskyRandom`, `checkSpCholeskyEdges`.

### LA-SPCHOL-002 — symbolic analysis and fill

- **Statement:** `analyze(a, order)` answers `null` for a non-square matrix, an order of the wrong length, a repeated or out-of-range node; otherwise the pattern of `L` is exact (`nnzL`, `fillIn() = nnzL - lowerEntries`), the elimination tree has `parent[j] > j` and the last column a root, and `factorFlops` (the sum of the squares of the column counts) and `fillIn` are smaller for `MinDegree` than for the natural order on a 25 x 25 grid. On the 40 x 40 grid `MinDegree` gives fewer entries than the natural order, and fewer than a third of those of a random order; `Rcm` fewer than half of a random order's; on the 3-D grids `MinDegree` beats the natural order; on an arrow matrix it removes all fill.
- **Contract:** exact (combinatorial).
- **Level:** Tested
- **Check:** `checkSpCholeskyGrids`, `checkSpCholeskyEdges`, `checkSpCholeskyRandom`.

### LA-SPCHOL-003 — refactorisation with the same pattern

- **Statement:** after one `analyze`, `factorize(m)` for six matrices of the pattern with other values (heavier diagonals, random symmetric couplings) succeeds each time, solves each to `|b - A x| <= 1e-10 |b|` (best **5e-16**), and gives bit for bit the factor `factor(m, order)` computes anew; `factorize` allocates nothing. It answers `false` and leaves `isFactored` false for a matrix of another size, another `rowPtr` or another `colIdx`, for an indefinite matrix, for a NaN and for a diagonal that is too weak (`solveInto` then answers `false`); the same analysis factors a good matrix again afterwards. Before the first `factorize`, `solveInto` answers `false`.
- **Contract:** exact refusal; the numeric result as `LA-SPCHOL-001`.
- **Level:** Tested
- **Check:** `checkSpCholeskyRefactor`.

### LA-SPCG-001 — `SparseCg`

- **Statement:** For a symmetric positive-definite `A` (2-D grids of 144 and 900 unknowns, a 3-D grid of 512, random sparse SPD of 150 and 400), `solve` returns true with the true residual `|b - A x| <= 1e-10 |b|` (measured with the scalar kernel, within 1 % of the tolerance; best-case maximum **7.4e-11**), the reported `residualNorm` equals the independently measured one, `x` is within `1e-8` of the dense Cholesky solution, and the number of iterations equals that of the dense `CgWorkspace` on the same system to within 2 (measured: equal); several systems in one workspace; a warm start from the solution takes zero iterations; the stop is relative (a system scaled by 1e8 takes the same number of iterations to within one); a zero right-hand side gives zero; a wrong size, a non-positive or zero diagonal, a negative curvature (an indefinite matrix), and an exhausted iteration cap give false. No allocation per solve (every vector is made in the constructor).
- **Contract:** conditional on conditioning; iteration count as the dense solver.
- **Level:** Tested
- **Check:** `checkSpCg`.

### LA-SPBICG-001 — `SparseBicgstab`

- **Statement:** For non-symmetric sparse systems (random diagonally dominant of 200 and 500 unknowns with independent values in the two triangles, convection-diffusion grids of 196 and 400 unknowns with an upwind term of 0.8 and 2.5) and for a symmetric one, `solve` returns true with `|b - A x| <= 1e-10 |b|` (maximum measured **9.8e-11**; 10 to 35 iterations), the reported residual is the true one, `x` is within `1e-8` of the dense `LuDecomposition` solution, the workspace is reusable and a warm start from the solution takes zero iterations; a zero right-hand side gives zero; wrong sizes, a zero diagonal and an exhausted cap give false. A breakdown or a drifted recurrence restarts from the true residual, at most four times.
- **Contract:** conditional on the matrix (no convergence guarantee for BiCGSTAB); the answer is never reported converged unless the true residual says so.
- **Level:** Tested
- **Check:** `checkSpBicgstab`.

### LA-BLKORD-001 — block ordering

- **Statement:** For a band system of 80 cameras of 6 unknowns coupled with the next 4 cameras, numbered at random, `BlockOrdering::orderOf` (minimum degree on the graph of the blocks, which has the expected 310 edges) is a permutation; `BlockSparseSpd::factor` with it gives **390 blocks** in `L` against **1066** in the natural order (the check requires at most 60 %), and no more than 1.3 times the 390 of the same system numbered along its band; the count `BlockOrdering::factorBlocks` computes from the graph alone (a symbolic elimination that shares no code with `factor`) equals the `blockCount()` of the factor for both orders; the two orders give the same solution (within `1e-9`), the residual taken from the sparse blocks is `<= 1e-10 |b|`, and the log-determinants agree. Before `finalize` there is no graph and no order (`null`). `covisibilityGraph` joins every pair of cameras that see a common point (3 cameras of one point: 3 edges) and refuses a camera or a point out of range; `factorBlocks` answers `-1` for a non-permutation.
- **Contract:** exact count; the solution as `LA-SPARSE-001`.
- **Level:** Tested. `BlockSparseSpd::factor` takes the order, so it is wired in; `SchurSystem` orders its reduced matrix by `MinDegree` itself (LA-SPARSE-006).
- **Check:** `checkSpBlockOrdering`.

### LA-F32-001 — `Blas32` and `Matrix32`

- **Statement:** `Blas32::dotAt` is within `2 n eps sum(|a_j b_j|)` (`eps = 2^-24`) of the exact sum of the f32 products, on windows at offsets, for lengths 0, 1, 7, 8, 9, 31, 32, 33, 100 and 257; `axpyAt` is within an f32 rounding of `y + alpha x` on its window and leaves the rest alone; a window outside its array does nothing (`axpyAt`) or answers zero (`dotAt`). `Matrix32::fromMatrix` rounds each entry to nearest, `toMatrix` is exact; the product with a vector on eight lanes and by a running sum are both within `2 n eps sum(|terms|)` of the f64 product of the same data (measured at 1.4 % of that bound for n = 37); an array too short answers false; the matrix product agrees with the f64 one to `4 n eps`.
- **Contract:** bounded error as stated.
- **Level:** Tested. **Measured speed:** at n = 256 the eight-lane product is 4.7x to 6.1x (baseline) and 10.5x to 10.8x (v3) the f32 running sum, and 1.8x to 2.1x (baseline), 1.9x (v3) the four-lane f64 `Matrix::timesVector`.
- **Check:** `checkD32Blas`, `checkD32Matrix`.

### LA-F32-002 — `Cholesky32`: error against the condition number

- **Statement:** For symmetric positive-definite matrices of order 5, 20, 50 and 120 with condition numbers (`Conditioning::condition2` of the f32 data, widened) from 1.6 to 1250, `factor` succeeds (while the condition number is below 1e5), and `solve` agrees with the f64 `Cholesky` solve **of the same data** with relative error `<= 25 eps kappa + 5e-7`, `eps = 2^-24`; the largest measured ratio of the error to `eps kappa` was **1.5** (6e-8 at kappa 1.6, 4e-7 at 69, 1e-5 at 1010). The residual `|b - A x| / |b|` is `<= 20 n eps` whatever the conditioning (backward stability), the factor agrees entrywise with the f64 factor, the log-determinant to 1e-3, and a 2 x 2 matrix is factored to 1-2 ulp; a non-positive-definite, non-square or NaN matrix answers `null`.
- **Limits (documented, not hidden):** an f32 solve has about `7 - log10(kappa)` correct digits. At `kappa = 1e6` it has none to one; above about `1e7` the matrix is singular to working precision. The 8 x 8 Hilbert matrix (`kappa` 1.5e9) is solved with relative error 0.62. A caller who needs more refines in f64 (`Matrix32::toMatrix`) or uses `Cholesky`. The `1e-5` of the task statement is reached at `kappa` of about 100 to 1000.
- **Contract:** conditional on conditioning, as stated.
- **Level:** Tested
- **Check:** `checkD32Cholesky`.

### LA-F32-003 — `LuDecomposition32`

- **Statement:** For general matrices of order 4, 12, 40 and 100, plain and with rows scaled apart (condition numbers 10 to 3600), the solve agrees with the f64 `LuDecomposition` solve of the same data to relative `25 eps kappa + 5e-7`; the largest measured ratio to `eps kappa` was **0.47** (3.8e-6 at kappa 138, 2.2e-5 at 3587); the residual is `<= 100 n eps kappa^(1/4)`; the permutation sign equals the f64 one and the determinant agrees to 1e-3 relative for orders up to 12. `factor` answers `null` for a matrix with an exactly zero pivot (`determinantOf` is zero) and for a non-square one, and a matrix that needs a row swap (`[[0, 1], [1, 0]]`) is solved exactly. The 8 x 8 Hilbert matrix is solved with relative error 0.62 (kappa 1.5e9): the same limit as `LA-F32-002`.
- **Contract:** conditional on conditioning, as stated; the growth factor of partial pivoting is not bounded.
- **Level:** Tested. **Measured speed against the f64 original:** `Cholesky32::factor` 1.15x to 1.8x (n = 100 to 200), `LuDecomposition32::factor` 1.2x to 1.7x.
- **Check:** `checkD32Lu`.

### LA-F32-004 — `CgWorkspace32`

- **Statement:** For SPD matrices of order 10, 50 and 150 with condition numbers up to 100, `solve` at tolerance `1e-5` returns true, the residual measured in f64 on the widened data is `<= 3 tol + 100 n eps` (measured: at most **9.8e-6**), the solution is within `10 tol kappa + 1e-5` of the f64 Cholesky solution, a warm start from the solution takes zero iterations; the same iteration counts as the f64 workspace (21 at n = 256). A tolerance of `1e-11`, which f32 cannot reach, answers false after iterating (it neither claims convergence nor loops forever); wrong sizes and a non-positive diagonal answer false with zero iterations; a zero right-hand side is solved.
- **Limits:** the true residual cannot go below about `2^-24 |A| |x|`; choose `tolerance >= 50 * 2^-24 * kappa` or solve in f64.
- **Contract:** conditional on conditioning and tolerance, as stated.
- **Level:** Tested. **Measured speed:** at n = 256, 1.7x to 1.8x the f64 workspace at 1e-5 (21 iterations each).
- **Check:** `checkD32Cg`.
