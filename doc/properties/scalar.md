# Properties — scalar layer

The properties of the `scalar` layer: the encoding, the operations beside the language's own, the constants and
the software fused multiply-add. The format is explained in [README](README.md); the check that every sheet has
a test and every test a sheet is a rule of the repository (`CONVENTIONS.md`).

Each sheet states what is claimed, over which inputs, how exactly, how sure we are, and where it is checked.
A test is not a proof: the **Level** says which of the two a sheet has.

Checks are in `tests/src/scalar/scalar32_suite.axle` and its hand-kept twin `scalar64_suite.axle` unless another
file is named, so every property below is checked in both widths.

---

## Encoding (`Bits32` / `Bits64`)

### SCAL-BITS-001 — The encoding round-trips

- **Statement:** `fromBits(toBits(x))` has the same bits as `x`.
- **Domain:** every float, including `-0.0`, subnormals, infinities and NaNs.
- **Contract:** exact, bit for bit.
- **Level:** Tested. The reinterpretation is a store and a load of the same slot; the test is the evidence that
  the compiler lowers it as one.
- **Check:** `checkBits32`, `checkBits64`.

### SCAL-BITS-002 — `isNegative` reads the sign bit

- **Statement:** `isNegative(x)` is true exactly when the sign bit of `x` is set, so it is true for `-0.0`.
- **Contract:** exact.
- **Level:** Tested.
- **Check:** `checkBits32`, `checkBits64`.

### SCAL-BITS-003 — `isSubnormal` is the nonzero values below the smallest normal

- **Statement:** true for `MIN_SUBNORMAL`, false for `MIN_NORMAL`, for zero and for one.
- **Contract:** exact.
- **Level:** Tested.
- **Check:** `checkBits32`, `checkBits64`.

### SCAL-BITS-004 — `copySign` takes the sign from the sign bit

- **Statement:** `copySign(m, s)` has the magnitude of `m` and the sign bit of `s`; `copySign(1, -0.0)` is `-1`.
- **Contract:** exact.
- **Level:** Tested.
- **Check:** `checkBits32`, `checkBits64`.

### SCAL-BITS-005 — `nextUp` and `nextDown` step to the adjacent float

- **Statement:** `nextUp(x)` is the least float greater than `x`; `nextDown(nextUp(x)) = x`; `nextUp(1) - 1` is
  `EPSILON`; both zeros step to `MIN_SUBNORMAL`; `nextUp(-MIN_SUBNORMAL)` is `-0.0`; `nextUp(MAX)` and
  `nextUp(+inf)` are `+inf`; `nextUp(-inf)` is `-MAX`; a NaN is returned unchanged.
- **Contract:** exact, as IEEE 754 `nextUp`.
- **Level:** Derived from the encoding (adjacent floats of one sign have adjacent encodings); Tested at the
  boundaries listed and on random values over 120 binades.
- **Check:** `checkBits32`, `checkBits64`.

### SCAL-BITS-006 — `ulp` is the gap above `|x|`

- **Statement:** `ulp(1) = EPSILON`; `ulp(-x) = ulp(x)`; `ulp(0) = MIN_SUBNORMAL`; `ulp(+inf)` is `+inf`; a NaN
  gives a NaN; at `MAX` the gap below is used.
- **Contract:** exact.
- **Level:** Tested.
- **Check:** `checkBits32`, `checkBits64`.

### SCAL-BITS-007 — `ulpDistance` counts the floats between

- **Statement:** adjacent floats are 1 apart, the two zeros are 0 apart, `±MIN_SUBNORMAL` are 2 apart, and
  five steps of `nextUp` are 5. A NaN is farther from everything than any finite pair.
- **Contract:** exact count; saturates instead of wrapping.
- **Level:** Tested.
- **Check:** `checkBits32`, `checkBits64`.

---

## Clamp, min, max, sign

### SCAL-CLAMP-001 — `clamp` and `saturate` limit a value to a range

- **Statement:** `clamp(x, lo, hi)` is `lo` below the range, `hi` above it, `x` inside it; `saturate` is
  `clamp(x, 0, 1)`.
- **Domain:** `lo <= hi`.
- **Contract:** exact.
- **Level:** Tested.
- **Check:** `checkClampMinMax32`, `checkClampMinMax64`.

### SCAL-CLAMP-002 — `clamp` keeps a NaN

- **Statement:** a NaN `x` is returned as a NaN, never turned into a bound; a NaN *bound* gives a NaN too (`SCAL-EDGE-002`).
- **Level:** Tested.
- **Check:** `checkClampMinMax32`, `checkClampMinMax64`.

### SCAL-MINMAX-001 — `min` and `max` pick the smaller and the larger

- **Statement:** for ordinary values, `min(a, b)` is the smaller and `max(a, b)` the larger.
- **Level:** Tested.
- **Check:** `checkClampMinMax32`, `checkClampMinMax64`.

### SCAL-MINMAX-002 — `min` and `max` propagate a NaN

- **Statement:** a NaN in either argument gives a NaN. The language's own `min` returns the other argument.
- **Contract:** IEEE 754-2019 `minimum` and `maximum`.
- **Level:** Tested.
- **Check:** `checkClampMinMax32`, `checkClampMinMax64`.

### SCAL-MINMAX-003 — `-0.0` is below `+0.0`

- **Statement:** `min(+0, -0)` and `min(-0, +0)` are `-0`; `max` of either order is `+0`.
- **Level:** Tested.
- **Check:** `checkClampMinMax32`, `checkClampMinMax64`.

### SCAL-SIGN-001 — `sign` is -1, 0 or 1

- **Statement:** `sign(x)` is `1`, `-1` or the zero itself (keeping its sign); a NaN gives a NaN. `signI32(x)` is
  the same sign as an integer: `1`, `-1`, and `0` for a zero or a NaN.
- **Level:** Tested.
- **Check:** `checkClampMinMax32`, `checkClampMinMax64`.

---

## Fract, floored modulo, IEEE remainder

### SCAL-FRACT-001 — `fract` is `x - floor(x)`

- **Statement:** `fract(1.25) = 0.25`, `fract(-1.25) = 0.75`, `fract(3) = 0`.
- **Contract:** exact for these; `x - floor(x)` is exact for every finite `x`.
- **Level:** Derived (the subtraction of a float and its floor is exact) and Tested.
- **Check:** `checkFract32`, `checkFract64`.

### SCAL-FRACT-002 — `fract` of a non-finite value is a NaN

- **Level:** Tested.
- **Check:** `checkFract32`, `checkFract64`.

### SCAL-FRACT-003 — `fract` lies in `[0, 1)`

- **Statement:** `0 <= fract(x) < 1` for finite `x`, including a tiny negative `x` for which `x - floor(x)`
  would round to exactly one; that case returns the float just below one.
- **Level:** Tested, with the tiny-negative case as a named counterexample to the naive form.
- **Check:** `checkFract32`, `checkFract64`.

### SCAL-MOD-001 — `floorMod` has the sign of the divisor

- **Statement:** `floorMod(x, y) = x - y * floor(x / y)`, computed without rounding a quotient; the result has
  the sign of `y`.
- **Contract:** exact apart from the final addition when the signs differ.
- **Level:** Tested.
- **Check:** `checkMod32`, `checkMod64`.

### SCAL-MOD-002 — `floorMod` special values

- **Statement:** a zero divisor, an infinite dividend or a NaN gives a NaN.
- **Level:** Tested.
- **Check:** `checkMod32`, `checkMod64`.

### SCAL-REM-001 — `remainder` is the IEEE remainder

- **Statement:** `remainder(x, y) = x - n * y` with `n` the integer nearest `x / y`, ties to even:
  `remainder(5, 3) = -1`, `remainder(7, 2) = -1`, `remainder(5, 2) = 1`; a zero result keeps `x`'s sign.
- **Contract:** exact.
- **Level:** Derived from the fdlibm algorithm (reduce modulo `2y`, then adjust against `y / 2`); Tested.
- **Check:** `checkMod32`, `checkMod64`.

### SCAL-REM-002 — `remainder` special values

- **Statement:** a zero `y`, an infinite or NaN `x`, or a NaN `y` gives a NaN; an infinite `y` gives `x`.
- **Level:** Tested.
- **Check:** `checkMod32`, `checkMod64`.

### SCAL-REM-003 — `remainder` lies within half the divisor and leaves a whole multiple

- **Statement:** `|remainder(x, y)| <= |y| / 2` and `(x - remainder(x, y)) / y` is an integer, over random
  inputs.
- **Level:** Tested.
- **Check:** `checkMod32`, `checkMod64`.

---

## Rounding

### SCAL-ROUND-001 — `roundHalfAway` rounds to nearest, ties away from zero

- **Statement:** `2.5 -> 3`, `-2.5 -> -3`, `1.4 -> 1`; the float just below one half rounds to zero (a
  floor-after-adding-a-half implementation gets this wrong); a zero result keeps the sign; values from
  `INTEGER_LIMIT` up, infinities and NaNs are returned unchanged.
- **Contract:** exact.
- **Level:** Tested, with the below-a-half value as a named counterexample to the naive form.
- **Check:** `checkRounding32`, `checkRounding64`.

### SCAL-ROUND-002 — `roundHalfEven` rounds to nearest, ties to even

- **Statement:** `2.5 -> 2`, `3.5 -> 4`, `-2.5 -> -2`, `0.5 -> 0`, `-0.5 -> -0`; as `roundHalfAway` elsewhere.
- **Contract:** exact; the rounding IEEE 754 uses by default.
- **Level:** Tested.
- **Check:** `checkRounding32`, `checkRounding64`.

### SCAL-ROUND-003 — Rounding moves a value by at most a half, and the two agree off a tie

- **Level:** Tested on random values.
- **Check:** `checkRounding32`, `checkRounding64`.

---

## Interpolation

### SCAL-LERP-001 — `lerp` is exact at both ends

- **Statement:** `lerp(a, b, 0) = a` and `lerp(a, b, 1) = b` bit for bit, for finite `a` and `b`.
- **Level:** Derived (`a * 1 + b * 0` and `a * 0 + b * 1` are exact) and Tested.
- **Check:** `checkLerp32`, `checkLerp64`.

### SCAL-LERP-002 — `lerp` stays within its endpoints

- **Statement:** for `t` in `[0, 1]` the result lies in `[min(a, b), max(a, b)]` up to four ulps of the span.
- **Contract:** approximate; no tighter claim is made.
- **Level:** Tested.
- **Check:** `checkLerp32`, `checkLerp64`.

### SCAL-LERP-003 — `lerpFast` agrees with `lerp` to the endpoints' rounding

- **Statement:** `|lerpFast - lerp| <= 4 * EPSILON * (|a| + |b|)`. The bound is relative to the endpoints, not
  to the result: a lerp that cancels to near zero differs by many ulps of the result.
- **Level:** Tested.
- **Check:** `checkLerp32`, `checkLerp64`.

### SCAL-LERP-004 — `inverseLerp` undoes `lerp`; a zero-width range gives zero

- **Level:** Tested.
- **Check:** `checkLerp32`, `checkLerp64`.

### SCAL-SMOOTH-001 — `smoothstep` runs from 0 to 1 and is `0.5` at the middle

- **Statement:** `0` below the first edge, `1` above the second, `0.5` midway; equal edges give a step; a NaN
  gives a NaN.
- **Level:** Tested.
- **Check:** `checkLerp32`, `checkLerp64`.

### SCAL-SMOOTH-002 — `smootherstep` likewise

- **Level:** Tested.
- **Check:** `checkLerp32`, `checkLerp64`.

---

## Hypot, comparisons, conversions of angle

### SCAL-HYPOT-001 — `hypot` is `sqrt(a² + b²)` to 2 ulp

- **Contract:** error at most 2 ulp against the value computed in the wider format.
- **Level:** Tested (random draws; 3-4-5 exact).
- **Check:** `checkHypot32`, `checkHypot64`.

### SCAL-HYPOT-002 — `hypot` neither overflows nor underflows

- **Statement:** `hypot(MAX / 2, MAX / 2)` is finite and `MAX / 2 * sqrt(2)` to 2 ulp; the same at
  `MIN_NORMAL`.
- **Level:** Tested.
- **Check:** `checkHypot32`, `checkHypot64`.

### SCAL-HYPOT-003 — `hypot` special values

- **Statement:** an infinite argument gives `+inf` even beside a NaN; otherwise a NaN gives a NaN.
- **Contract:** as IEEE 754 `hypot`.
- **Level:** Tested.
- **Check:** `checkHypot32`, `checkHypot64`.

### SCAL-NEAR-001 — `nearAbs` compares a difference with a tolerance

- **Statement:** true when `|a - b| <= tolerance`; false for a NaN.
- **Level:** Tested.
- **Check:** `checkNear32`, `checkNear64`.

### SCAL-NEAR-002 — `nearRel` compares a difference with a fraction of the larger magnitude

- **Level:** Tested.
- **Check:** `checkNear32`, `checkNear64`.

### SCAL-NEAR-003 — `nearUlp` compares a count of floats between

- **Statement:** true when at most `maxUlps` floats lie between; `+0` and `-0` are 0 apart; false for a NaN.
- **Level:** Tested.
- **Check:** `checkNear32`, `checkNear64`.

### SCAL-CONV-001 — Degrees and radians convert and round-trip

- **Statement:** `toDegrees(PI) = 180`; `toRadians(180)` is `PI` to 1 ulp; `toDegrees(toRadians(d))` is `d` to
  2 ulp.
- **Level:** Tested.
- **Check:** `checkNear32`, `checkNear64`.

### SCAL-MULADD-001 — `mulAdd` is `a * b + c`, with one or two roundings

- **Statement:** for values whose product and sum are exact, `mulAdd` is exact; in general it may be fused
  or not and must not be compared bit for bit across builds.
- **Level:** Tested for the exact case; the non-determinism is by design (ADR 0002).
- **Check:** `checkNear32`, `checkNear64`.

---

## Constants

### SCAL-CONST-001 — Multiples of π are exact multiples of the π constant

- **Statement:** `TAU = 2 PI`, `HALF_PI = PI / 2`, `QUARTER_PI = PI / 4`, bit for bit: scaling by a power of two
  is exact, and the rounded π scaled is the rounded scaled π.
- **Level:** Tested.
- **Check:** `checkConstants32`, `checkConstants64`.

### SCAL-CONST-002 — Reciprocal pairs multiply to one, square roots square to their argument

- **Statement:** `DEG_TO_RAD * RAD_TO_DEG`, `INV_PI * PI`, `SQRT2 * SQRT2 = 2`, `FRAC_1_SQRT2 * SQRT2` are within
  2 ulp of their exact values.
- **Level:** Tested.
- **Check:** `checkConstants32`, `checkConstants64`.

### SCAL-CONST-003 — The machine constants are what their names say

- **Statement:** `nextUp(1) - 1 = EPSILON`; half of `MIN_SUBNORMAL` rounds to zero; `MIN_SUBNORMAL` is subnormal;
  `MIN_NORMAL` is the float above the largest subnormal; `nextUp(MAX)` is infinite.
- **Level:** Tested.
- **Check:** `checkConstants32`, `checkConstants64`.

### SCAL-CONST-004 — `E` and `LN2` agree with the runtime

- **Statement:** `E = exp(1)` and `LN2 = ln(2)` to 1 ulp.
- **Level:** Tested against the platform math library, so the check is as good as that library; the constants
  themselves are correctly rounded by construction (rounded exactly from a 70-digit table).
- **Check:** `checkConstants32`, `checkConstants64`.

---

## Fused multiply-add (`Fma32` / `Fma64`)

Checked in `tests/src/scalar/fma_suite.axle` and `golden_fma.axle`.

### SCAL-FMA-001 — `Fma64::fma` is the correctly rounded `a * b + c`

- **Statement:** the result is the exact value of `a * b + c` rounded once to nearest even.
- **Domain:** every finite `a`, `b`, `c`; a *subnormal* result is the ordinary expression `a * b + c` (two roundings). Factors outside `[2^-250, 2^250]` are scaled by exact powers of two (`SCAL-FMA-008`).
- **Contract:** exact.
- **Level:** Derived. The method is Boldo and Melquiond, "Emulation of FMA and correctly rounded sums: proved
  algorithms using rounding to odd" (IEEE Trans. Computers 57(4), 2008); inside `[2^-250, 2^250]` every intermediate
  is exact, and outside it the factors are first scaled into that range. Tested against exact rational arithmetic on 200+ rows (random, cancelling, tie and adversarial) and
  against Python's `math.fma`.
- **Check:** `checkFma64`, `goldenFma64`.
- **Counter-example to the naive form:** `(1 + e)² − (1 + 2e)` is `e²`; multiply-then-add returns `0`.

### SCAL-FMA-002 — `Fma32::fma` is the correctly rounded `a * b + c`

- **Statement:** as `SCAL-FMA-001`, for f32, with no domain restriction.
- **Level:** Derived (an f32 product is exact in f64; round-to-odd then round-to-nearest is a single rounding for
  a format with at least `2p + 2` bits, and 53 >= 50); Tested against exact rational arithmetic.
- **Check:** `checkFma32`.

### SCAL-FMA-003 — Special values follow IEEE

- **Statement:** a NaN or infinity in any argument gives what IEEE arithmetic gives; overflow gives an infinity.
- **Level:** Tested.
- **Check:** `checkFma32`, `checkFma64`.

### SCAL-FMA-004 — A fused result is within an ulp-scale of the two-rounding form

- **Statement:** `|fma(a, b, c) − (a * b + c)| <= EPSILON * (|a * b| + |c|)`.
- **Level:** Tested on random wide-range inputs.
- **Check:** `checkFma32`, `checkFma64`.

### SCAL-FMA-005 — `Fma64::fma(2, 3, 4)` is `10`

- **Level:** Tested.
- **Check:** `checkFma64`.

### SCAL-FMA-006 — `sumOdd` is the sum rounded to odd

- **Statement:** an exact sum is unchanged; an inexact one has its last bit set and is within one ulp of the
  nearest sum.
- **Check:** `checkFma64`.
- **Level:** Derived from the definition of rounding to odd; Tested.

### SCAL-EDGE-001 — `remainder` is exact when `2|y|` overflows

- **Statement:** For finite `y` of any magnitude, including `|y| > MAX / 2`, `remainder(x, y)` is `x - n y` with `n` the integer nearest `x / y`, ties to even, and the result is exact. The tie `|x| = |y| / 2` returns `x`.
- **Domain:** finite `x`, finite nonzero `y`.
- **Contract:** Exact.
- **Level:** Tested on the corners where the doubled divisor overflows (just past, at, and just below the tie; `x = y`; signed zeros); the sweep in the normal range is `SCAL-REM-001`.
- **Check:** `checkEdges32`, `checkEdges64`.

### SCAL-EDGE-002 — `clamp` returns a NaN for a NaN bound

- **Statement:** `clamp(x, lo, hi)` is a NaN when any of its three arguments is a NaN.
- **Domain:** any.
- **Contract:** Exact (a NaN is not turned into a plausible number).
- **Level:** Tested
- **Check:** `checkEdges32`, `checkEdges64`.

### SCAL-EDGE-003 — `smoothstep` and `smootherstep` keep a NaN through the degenerate step

- **Statement:** With `edge0 == edge1` and a NaN `x`, both return a NaN; otherwise a step at the edge.
- **Domain:** any.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkEdges32`, `checkEdges64`.

### SCAL-EDGE-004 — `nearAbs` and `nearRel` on infinities

- **Statement:** Equal infinities are near under either; an infinity is never near a different value; a NaN is never near anything.
- **Domain:** any.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkEdges32`, `checkEdges64`.

### SCAL-EDGE-005 — `floorMod` is half open

- **Statement:** `floorMod(x, y)` lies in `[0, y)` for positive `y` and `(y, 0]` for negative `y`; a tiny negative `x` whose exact result would round to `y` gives the float just inside `y`.
- **Domain:** finite `x`, finite nonzero `y`.
- **Contract:** Exact apart from the held endpoint.
- **Level:** Tested
- **Check:** `checkEdges32`, `checkEdges64`.

### SCAL-FMA-007 — `Fma64::fma` zero signs

- **Statement:** A product that underflows to zero beside a zero addend has the sign of the exact (tiny, nonzero) product; an exact zero product follows the sum rules of `p + c`; an exact cancellation is `+0`.
- **Domain:** finite arguments.
- **Contract:** IEEE 754 signs of zero.
- **Level:** Tested
- **Check:** `checkFmaEdges64`.

### SCAL-FMA-008 — `Fma64::fma` is correctly rounded outside `[2^-250, 2^250]`

- **Statement:** For factors of any magnitude the result is the correctly rounded `a b + c` whenever it is a normal number or exactly zero, including a product that overflows or underflows alone; a subnormal result is the two-rounding `a * b + c`.
- **Domain:** finite arguments.
- **Contract:** One rounding, to nearest even.
- **Level:** Tested against exact rational arithmetic on 360 wide-exponent golden rows (random, cancelling, near-cancelling and tie cases) and on the corner cases in `checkFmaEdges64`; the argument that the scaling is exact is in the header of `fmaScaled`.
- **Check:** `checkFmaEdges64`, `goldenFma64`.

### SCAL-DOMAIN-001 — `sqrtOrZero` never answers a NaN

- **Statement:** `F32::sqrtOrZero(x)` and `F64::sqrtOrZero(x)` are the hardware square root for `x > 0` and `+0` for a negative, `-0`, `+0` or NaN `x`; `+inf` gives `+inf`.
- **Domain:** every float.
- **Contract:** Exact (the correctly rounded root, or the stated zero).
- **Level:** Tested
- **Check:** `checkFndDomain` in `tests/src/numerics/foundations_suite.axle`.

### SCAL-REMAP-001 — `remap` is the affine map between two ranges

- **Statement:** `remap(x, a0, a1, b0, b1)` is exactly `b0` at `a0` and `b1` at `a1`; between them it is within `8 EPSILON max(|b0|, |b1|)` of the value computed in f64 (2,000 random cases, `a0 = 0`). A zero-width source range gives `b0`; outside the range it extrapolates.
- **Domain:** finite arguments; the bound is claimed for a source range that starts at zero (otherwise the rounding of `x - a0` adds its own term).
- **Contract:** Bounded error.
- **Level:** Tested
- **Check:** `checkFndRemap` in `tests/src/numerics/foundations_suite.axle`.
