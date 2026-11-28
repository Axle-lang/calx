# ADR 0006 — linear algebra is f64 only, and `solve` is the API rather than `inverse`

Status: accepted, 2026-11-28.

## Context

Dense decompositions (LU, QR, Cholesky, SVD, symmetric eigen) accumulate rounding error over `n` steps, and the quantity
that decides whether a result is usable is the condition number, not the working precision. An f32 solve of a
moderately ill-conditioned system has no correct digits left; the same system in f64 does. The consumers of this layer
(fitting, constraint solving, calibration) do not store large matrices in f32, and the f32/f64 twin mechanism of
ADR 0005 would double a layer whose algorithms are iterative and whose tolerances differ per width.

A matrix inverse is rarely what a caller needs. `inverse(A) * b` is slower than a solve, and its residual is
typically larger, because the inverse's own rounding error is amplified by `b`.

## Decision

- `linalg` is **f64 only**: one `Matrix` class (row-major, `f64[]` storage) and no f32 twin. The small fixed-size matrices of
  `core` (`Mat2f` … `Mat4d`) keep their f32/f64 twins and their own closed-form inverses; they do not go through `linalg`.
- The API steers toward `solve`: `LuDecomposition::solve`, `Cholesky::solve`, `QrDecomposition::solveLeastSquares`,
  `Svd` pseudo-inverse for rank-deficient or under-determined systems, and `LinearSolve` to choose among them.
  `LuDecomposition::inverse` exists and returns `null` for a singular matrix, with the guidance in its header comment.
- Failure is a value, never an exception: factorisations report singularity or loss of positive-definiteness
  (`Cholesky::factor` returns `null`), and `Conditioning` provides a condition estimate and a residual so a caller can check a
  result instead of trusting it.

## Consequences

- A caller with f32 data converts to f64 for the solve and back; the conversion is explicit.
- Sparse matrices, blocked or vectorised kernels, and f32 solvers are absent (`LIMITATIONS.md`). The benchmark figures in
  `doc/handbook/performance.md` are for unblocked scalar code.
- If a consumer later needs an f32 solver, it is added as a separate, documented contract with its own tolerances, not by
  generating a twin of this layer.
