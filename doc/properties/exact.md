# Properties — exact arithmetic and geometric predicates

`Expansion64` (exact sums of f64), `Predicate64` and `Predicate32` (the orientation of points). Format:
[README](README.md).

Checks are in `tests/src/scalar/exact_suite.axle` (hand-written) and `tests/src/geometry/golden_predicates.axle` (the
reference signs, computed from exact rational arithmetic and committed as data).

**Exactness has a precondition.** The predicates are exact for coordinates whose magnitudes lie in `[2^-200, 2^200]` or
are zero: within it no intermediate product overflows or underflows. Outside it the functions answer a finite value and make
no promise. The property sheets below hold inside the domain.

---

### SCAL-EXPANSION-001 — `twoSum` is exact

- **Statement:** `a + b = hi + lo` exactly, and `hi` is the rounded sum; checked by an expansion that adds `a`, `b`, `-hi`, `-lo` and must be exactly zero.
- **Contract:** Exact.
- **Level:** Derived (Knuth's two-sum) and Tested
- **Check:** `checkTwoSum`.

### SCAL-EXPANSION-002 — `twoProduct` is exact

- **Statement:** `a * b = hi + lo` exactly; `lo` equals the fused multiply-add's own error term bit for bit, an independent route.
- **Contract:** Exact within the stated domain.
- **Level:** Derived (Dekker's two-product with Veltkamp's split) and Tested
- **Check:** `checkTwoProduct`.

### SCAL-EXPANSION-003 — Catastrophic cancellation loses nothing

- **Statement:** `1e30 + 1 - 1e30` is exactly 1 in an expansion and `0` in plain f64.
- **Contract:** Exact.
- **Level:** Derived (Shewchuk's grow-expansion) and Tested
- **Check:** `checkExpansion`.

### SCAL-EXPANSION-004 — A sum and its negation cancel to exactly zero

- **Statement:** Forty random terms of 2^±100 added and then subtracted in reverse: the sign is zero.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkExpansion`.

### SCAL-EXPANSION-005 — The sign is the sign of the largest component

- **Statement:** `1 + 1e-300` is positive with two components; `1 - 1 - 1e-300` is negative and estimates to `-1e-300`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkExpansion`.

### SCAL-EXPANSION-006 — Product terms are added exactly

- **Statement:** `(1 + e)² - 1 - 2e` is exactly `e²` and `(1 + e)³ - 1 - 3e - 3e²` is exactly `e³`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkExpansion`.

### SCAL-EXPANSION-007 — An empty expansion is zero

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkExpansion`.

### GEO-PRED-001 — `orientation2d` is the exact sign of the determinant

- **Statement:** On Shewchuk's long diagonal with the third point nudged by whole floats, on points on a line rounded and moved by up to three floats, on exactly collinear integer points (sign zero) and on well-separated points. Against exact rational arithmetic, f64 and f32.
- **Contract:** Exact.
- **Level:** Derived (Shewchuk, 1997: a filter with a proved error bound, then the exact sum) and Tested against exact arithmetic
- **Check:** `goldenOrient2d64, goldenOrient2d32 (golden_predicates.axle)`.

### GEO-PRED-002 — `orientation3d` is the exact sign of the determinant

- **Statement:** On exactly coplanar integer points, on points near a plane rounded and moved by up to three floats, and on well-separated ones; f64 and f32. Positive when `d` is below the plane of `a`, `b`, `c`.
- **Contract:** Exact.
- **Level:** Tested against exact arithmetic
- **Check:** `goldenOrient3d64, goldenOrient3d32 (golden_predicates.axle)`.

### GEO-PRED-003 — Orientation is antisymmetric under a swap and invariant under a cyclic permutation

- **Statement:** Swapping any two of the points flips the sign; cycling three leaves it.
- **Contract:** Exact: a consequence of the exact value being a determinant.
- **Level:** Tested on every golden row
- **Check:** `goldenOrient2d64, goldenOrient3d64 (golden_predicates.axle)`.

### GEO-PRED-004 — The f32 predicates are the f64 predicates of the widened points

- **Statement:** The widening is exact, so the exactness carries over.
- **Contract:** Exact.
- **Level:** Tested (the f32 golden rows)
- **Check:** `goldenOrient2d32, goldenOrient3d32 (golden_predicates.axle)`.

### GEO-PRED-005 — A plain determinant is not enough, and the exact predicate never disagrees with its exact path

- **Statement:** On Shewchuk's diagonal the library is right on all 289 nudges; on 4000 random nearly collinear triples a plain floating-point determinant disagrees with the exact sign more than 100 times, and `orientation2d` always agrees with `orientation2dViaExactPath`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNaiveFails`.

### GEO-PRED-006 — The filter decides an easy case, and agrees with the exact path

- **Statement:** `orient2d` of the unit right triangle is `1` and so is `orient2dExact`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNaiveFails`.

### GEO-PRED-007 — A NaN is not a side

- **Statement:** `orient2d` with a NaN coordinate is a NaN, neither positive nor negative, and `orientation2d` is zero.
- **Contract:** As ADR 0002.
- **Level:** Tested
- **Check:** `checkNaiveFails`.
