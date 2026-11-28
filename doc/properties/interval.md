# Properties — intervals and error tracking

`Intervalf` / `Intervald` (interval arithmetic) and `Trackedf` / `Trackedd` (a value with an absolute error bound), with
their generated f64 twins. Format and checker: [README](README.md).

Checks are in `tests/src/core/interval_suite.axle` (hand-written for both widths, because the two exact references are
not the same code) and `tests/src/core/tracked32_suite.axle` with its generated twin `tracked64_suite.axle`.

What is claimed is **soundness**: the result of an operation contains (an interval) or is within the bound of (a
tracked number) the true result of the operation on any true inputs within the inputs' bounds. Soundness is not
tightness: both types give up a float or a few ulp to rounding so that the guarantee needs no directed-rounding
hardware. The references the tests use are *exact*, never the same float operation, because a float operation
cannot see the rounding the type exists to absorb.

---

### INTV-ENCLOSE-001 — The sum encloses every sum

- **Statement:** For every `a` in the first interval and `b` in the second, `a + b` is in `plus`. Checked against the exact sum: f32 in f64 (exact), f64 by two-sum.
- **Contract:** Sound (enclosure); not tight: each bound is one float wider than necessary.
- **Level:** Derived (a correctly rounded operation is within half an ulp; one float outward encloses it) and Tested against exact arithmetic
- **Check:** `checkEnclosure32, checkEnclosure64`.

### INTV-ENCLOSE-002 — The difference encloses every difference

- **Statement:** As `INTV-ENCLOSE-001` for `a - b`.
- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkEnclosure32, checkEnclosure64`.

### INTV-ENCLOSE-003 — The product encloses every product

- **Statement:** The hull of the four corner products, stepped outward; checked against the exact product (f32 in f64; f64 by the fused multiply-add's exact error term).
- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkEnclosure32, checkEnclosure64`.

### INTV-ENCLOSE-004 — The quotient encloses every quotient

- **Statement:** For a divisor interval away from zero; checked against the exact quotient (the residual of the fused multiply-add gives its sign).
- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkEnclosure32, checkEnclosure64`.

### INTV-ENCLOSE-005 — The square encloses every square, and is never negative

- **Statement:** Including an interval straddling zero, where the corner products would give a negative lower bound.
- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkEnclosure32, checkEnclosure64`.

### INTV-ENCLOSE-006 — The absolute value and the negation enclose theirs

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkEnclosure32, checkEnclosure64`.

### INTV-ENCLOSE-007 — The square root encloses every root

- **Statement:** For a non-negative interval; checked against the exact root (the residual gives its sign).
- **Contract:** Sound; the square root is correctly rounded.
- **Level:** Tested
- **Check:** `checkEnclosure32, checkEnclosure64`.

### INTV-ENCLOSE-008 — `exp` encloses `e^x`

- **Statement:** Widened by two floats on each side, because the platform's `exp` is not guaranteed to be correctly rounded.
- **Contract:** Sound if the platform's error is under one ulp.
- **Level:** Empirical (rests on the platform library) and Tested against the f64 `exp`
- **Check:** `checkEnclosure32`.

### INTV-ENCLOSE-009 — `ln` encloses `ln x`

- **Statement:** As `INTV-ENCLOSE-008`, for a positive interval.
- **Contract:** Sound if the platform's error is under one ulp.
- **Level:** Empirical and Tested
- **Check:** `checkEnclosure32`.

### INTV-ENCLOSE-010 — A chain of operations keeps the enclosure

- **Statement:** `a * b + a - b` (f32) and `a * b + a` (f64): each step widens, and the bound still holds at the end.
- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkEnclosure32, checkEnclosure64`.

### INTV-LAW-001 — The empty interval absorbs

- **Statement:** Every operation with an empty operand answers empty.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-LAW-002 — The empty interval contains and intersects nothing, and is inside everything

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-LAW-003 — The hull

- **Statement:** Empty is the identity of `hull`; the hull of two intervals is the smallest containing both.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-LAW-004 — The intersection

- **Statement:** The numbers common to both, empty when there are none; touching intervals share their common endpoint.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-LAW-005 — Containment is closed and rejects NaN

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-LAW-006 — Zero and the entire line

- **Statement:** `[0, 0]` times anything contains only zero and never a NaN, including times an infinite interval.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-DIV-001 — Division by an interval containing zero

- **Statement:** The entire line; by `[0, 0]`, empty; by a positive interval, bounded.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-SQR-001 — Squares and absolute values across zero

- **Statement:** `[-3, 4]` squared is `[0, 16]` (widened); its absolute value is `[0, 4]`.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-SQRT-001 — The square root drops the negative part

- **Statement:** A wholly negative interval has no square root: empty.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-LN-001 — The logarithm drops the part at or below zero

- **Statement:** A bound at zero gives `-inf` below.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-EXP-001 — An exponential interval is never negative; round trips stay sound

- **Statement:** `exp(ln(a))` contains `a` for the f64 interval.
- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-WIDTH-001 — The width is rounded up

- **Statement:** Never less than the true width; zero for a point and for the empty interval; the midpoint is inside.
- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-TIGHT-001 — Soundness costs a float: a point plus a point is not a point

- **Statement:** `[0.1] + [0.2]` has `lo < hi`, within 3 floats.
- **Contract:** Documented behaviour.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-TIGHT-002 — The widening is exactly one float outward

- **Statement:** `[1] + [1]` is `[nextDown(2), nextUp(2)]`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### INTV-MAKE-001 — `makeChecked` rejects disorder and NaN

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkStructure32, checkStructure64`.

### TRK-SOUND-001 — The tracked sum's bound holds

- **Statement:** If the true values are within their bounds, the true sum is within the sum's bound. The numbers are multiples of 2^-12, so the references are exact.
- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkTrackedSound32`.

### TRK-SOUND-002 — The tracked difference's bound holds

- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkTrackedSound32`.

### TRK-SOUND-003 — The tracked product's bound holds

- **Statement:** `|a| eb + |b| ea + ea eb`, plus rounding, plus the underflow of the smallest subnormal.
- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkTrackedSound32`.

### TRK-SOUND-004 — The tracked quotient's bound holds

- **Statement:** `(ea + |q| eb) / (|b| - eb)`; the reference of a quotient is rounded, so the check allows one epsilon of the result.
- **Contract:** Sound to the reference's own rounding.
- **Level:** Tested
- **Check:** `checkTrackedSound32`.

### TRK-SOUND-005 — The tracked square root's bound holds

- **Statement:** `ea / (sqrt(a) + sqrt(a - ea))`; allows one epsilon for the rounded reference.
- **Contract:** Sound to the reference's own rounding.
- **Level:** Tested
- **Check:** `checkTrackedSound32`.

### TRK-SOUND-006 — Scaling by an exact factor

- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkTrackedSound32`.

### TRK-SOUND-007 — A chain keeps its bound

- **Statement:** `a * b + a - b`.
- **Contract:** Sound.
- **Level:** Tested
- **Check:** `checkTrackedSound32`.

### TRK-SHAPE-001 — The error is never negative

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrackedSound32`.

### TRK-SHAPE-002 — A tracked number's interval contains its value

- **Statement:** And `couldBe(value)` is true.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrackedSound32`.

### TRK-SHAPE-003 — An exact number has error zero

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrackedShape32`.

### TRK-SHAPE-004 — Adding exact numbers still carries the rounding of the addition

- **Statement:** A bound above zero and tiny.
- **Contract:** Documented behaviour.
- **Level:** Tested
- **Check:** `checkTrackedShape32`.

### TRK-SHAPE-005 — The unit roundoff is half the epsilon

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrackedShape32`.

### TRK-SHAPE-006 — A divisor or root bound reaching zero gives an unbounded error

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrackedShape32`.

### TRK-SHAPE-007 — Cancellation shows in the relative error

- **Statement:** `1.0000001 - 1.0` with `1e-7` bounds has a relative error above 1.
- **Contract:** Documented behaviour.
- **Level:** Tested
- **Check:** `checkTrackedShape32`.

### TRK-SHAPE-008 — Errors grow with depth

- **Statement:** A sum of a hundred terms of bound `0.001` has a bound near `0.1`.
- **Contract:** Documented behaviour.
- **Level:** Tested
- **Check:** `checkTrackedShape32`.

### TRK-EDGE-001 — Tracked arithmetic never turns an overflow into a NaN bound

- **Statement:** A product or quotient that overflows has an infinite error (so `couldBe` stays true), never a NaN one (which `couldBe` would read as false for every value); the square root of a value whose bound reaches zero has an infinite error.
- **Domain:** any tracked values.
- **Contract:** Sound: the true value is always within the bound.
- **Level:** Tested
- **Check:** `checkTrackedEdges32, checkTrackedEdges64`.
