# Dual numbers

`Dual2f`, `Dual2d`, `Dual3f`, `Dual3d`: a value and its gradient carried together. The format and the levels are in [README.md](README.md).

### DUAL-OPS-001 — each operation carries the derivative of its function

- **Statement:** For `squared`, `sqrt`, `sin`, `cos`, `exp`, `ln`, `abs`, `divided`, `times`, `plus`, `minus`, `negated`, `offsetBy`, `scaled`, `mixedWith` and `smoothstepped`, the value is the f64 formula's and the slope agrees with a five-point difference of it. `minWith`, `maxWith`, `clamped` and `abs` pick a side; at a tie or a corner the documented side, and `abs` at zero has slope zero.
- **Domain:** `Dual2d`, arguments in `[0.1, 2.4]`, 400 draws for each of twelve formulas; corner cases in `Dual2f` and `Dual3f`.
- **Contract:** Bounded error: slope within 2e-9 required, 3.9e-11 measured.
- **Level:** Tested
- **Check:** `checkDualOps`, `checkDualCorners` in `tests/src/core/dual_suite.axle`.

### DUAL-GRAD-001 — a gradient through a compound formula

- **Statement:** For `(exp(-xy/4) sin x + sqrt(1 + x^2 + y^2) / (2 + cos y))`, times `(1 + z^2)` in three dimensions, value and slopes agree with the f64 formula and its central differences.
- **Domain:** Coordinates in `[-3, 3]`, 4,000 points for each of the four types.
- **Contract:** Bounded error relative to `1 + abs(value)`, measured: `Dual2f` 5.1e-7, `Dual3f` 3.0e-6; the f64 forms 3.6e-9, which is the error of the reference.
- **Level:** Empirical
- **Check:** `checkDualGrad2d`, `checkDualGrad2f`, `checkDualGrad3d`, `checkDualGrad3f` in `tests/src/core/dual_suite.axle`.

### DUAL-LANES-001 — the eight-lane duals

- **Statement:** `constant`, `chained`, `plus` and `scaled` of `Dual2fX8` and `Dual3fX8` equal the hand-computed values on small integers.
- **Domain:** Integers up to 1,024.
- **Contract:** Exact on that domain.
- **Level:** Tested
- **Check:** `checkDualLanes` in `tests/src/core/dual_suite.axle`.
