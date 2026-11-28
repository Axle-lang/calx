# Properties — numerics

Argument reduction (`TrigReduce64`), sine, cosine and tangent (`Trig64`, `Trig32`) and the fast reciprocal, inverse
square root, square root and division (`Reciprocal32`, `Reciprocal64`). Format: [README](README.md).

Checks are in `tests/src/numerics/golden_trig.axle` (the exact reference values, computed from a
1500-digit PI and committed as data) and `tests/src/numerics/numerics_suite.axle` (hand-written for both widths, because the two widths of
these functions are different algorithms).

Three things about how the claims here are made. **Accuracy of an accurate form** is checked against reference values
computed in exact rational arithmetic, never against the platform library. **Accuracy of a fast form** is a measured
bound — the sheet says which figure was measured, over what, and the check enforces a bound a little above it; a measured
bound is **Empirical**, not **Proven**. **The domain** of every fast form is stated, and outside it the function
returns the exact answer rather than a wrong one.

---

### NUM-REDUCE-001 — The quadrant is `n mod 4` for the nearest integer `n` to `x / (PI/2)`

- **Statement:** For arguments of every size up to `1.8e308`, against reduction in exact rational arithmetic with a 1500-digit PI; every residue of the exponent modulo the limb width of the 2/PI table is covered.
- **Contract:** Exact.
- **Level:** Tested against exact arithmetic; method Cody-Waite (medium) and Payne-Hanek (huge)
- **Check:** `goldenTrig64, goldenTrig32 (golden_trig.axle)`.

### NUM-REDUCE-002 — The remainder is correct to a relative `1e-21` (medium) and far better (huge)

- **Statement:** `hi + lo` equals `x - n PI/2` within `1e-32 + 1e-21 |r|`. The medium path keeps three 33-bit slices of PI/2, whose first tail has a rounding error of about `6.7e-27 n`; the huge path keeps 128 bits of fraction.
- **Contract:** Relative `1e-21` bound; measured much tighter for huge arguments.
- **Level:** Tested against exact arithmetic
- **Check:** `goldenTrig64, goldenTrig32 (golden_trig.axle)`.

### NUM-REDUCE-003 — A quarter turn or less is not reduced

- **Statement:** `reduce(x)` is `(0, x, 0)` for `|x| <= PI/4`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkReduce64`.

### NUM-REDUCE-004 — No reduction exists for a NaN or an infinity

- **Statement:** The remainder is a NaN.
- **Contract:** As ADR 0002.
- **Level:** Tested
- **Check:** `checkReduce64`.

### NUM-REDUCE-005 — The largest finite angle reduces

- **Statement:** To a finite remainder of at most a quarter turn.
- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkReduce64`.

### NUM-REDUCE-006 — The remainder is within a quarter turn and the tail is below the head's last bit

- **Statement:** For random angles over 2^±60.
- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkReduce64`.

### NUM-REDUCE-007 — The negative angle is the mirror of the positive one

- **Statement:** The quadrant is `(4 - q) mod 4` and the head is negated, bit for bit.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkReduce64`.

### NUM-SIN-002 — `sin` is within 1 ulp of the exact value on every tested argument (a few thousand, 1e-3 to 1.8e308; no proof for the rest of the range)

- **Statement:** Against the sine computed from the exact remainder; arguments up to `1.8e308`, including `1e22` and `6381956970095103 * 2^797`.
- **Contract:** Error 1 ulp.
- **Level:** Tested against exact arithmetic; the kernel is that of fdlibm `k_sin.c`
- **Check:** `goldenTrig64, goldenTrig32 (golden_trig.axle)`.

### NUM-SIN-003 — The sine is odd to the bit

- **Statement:** `sin(-x)` has the bits of `-sin(x)`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-SIN-004 — `sin² + cos² = 1`

- **Statement:** Within `1e-15` over random arguments of 2^±30.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-SIN-005 — The sine and cosine are in `[-1, 1]`

- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-SIN-006 — The sine of zero and of a tiny angle

- **Statement:** `sin(±0) = ±0` keeping the sign; `sin(x) = x` for subnormal `x` and for `1e-9`.
- **Contract:** Exact.
- **Level:** Tested; the sign of `-0.0` was a defect this check found (`x + v * s1` loses it)
- **Check:** `checkTrig64`.

### NUM-SIN-007 — A NaN or an infinity gives a NaN

- **Statement:** `sin`, `cos`, `tan` and `sinCos`.
- **Contract:** As ADR 0002.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-SIN-008 — The standard angles

- **Statement:** `sin(PI/2) = 1` and `cos(PI) = -1` exactly; `sin(PI/4)` is `1/sqrt(2)` within 1 ulp; `tan(PI/4)` is 1 within 2 ulp.
- **Contract:** Error 1-2 ulp.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-SIN-009 — The sine of the f64 nearest PI is the rounding error of that PI

- **Statement:** About `1.22e-16`, positive: the f64 PI is below the true PI.
- **Contract:** Exact in sign; bounded in size.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-COS-001 — `cos` is within 1 ulp of the exact value on every tested argument (as NUM-SIN-002)

- **Statement:** As `NUM-SIN-002`.
- **Contract:** Error 1 ulp.
- **Level:** Tested against exact arithmetic; the kernel is that of fdlibm `k_cos.c`
- **Check:** `goldenTrig64, goldenTrig32 (golden_trig.axle)`.

### NUM-COS-002 — The cosine is even to the bit

- **Statement:** `cos(-x)` has the bits of `cos(x)`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-COS-003 — `cos(0) = 1`

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-TAN-001 — `tan` is within 3 ulp of the exact value

- **Statement:** Against exact arithmetic on the golden arguments of every size (the quotient of two kernels); no proof for the rest.
- **Contract:** Error 3 ulp (measured under 2).
- **Level:** Tested against exact arithmetic
- **Check:** `goldenTrig64, goldenTrig32 (golden_trig.axle)`.

### NUM-TAN-002 — The tangent is the quotient of sine and cosine

- **Statement:** To 4 ulp, away from the poles.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-TAN-003 — The poles of the tangent are large and finite

- **Statement:** `tan` of the f64 nearest PI/2 is finite and above `1e15` in magnitude.
- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-SINCOS-001 — `sinCos` is `sin` and `cos`

- **Statement:** Bit for bit, for random arguments.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrig64`.

### NUM-TRIG32-001 — The f32 sine and cosine are faithful

- **Statement:** Within 1 ulp of f32 of the exact value for every finite argument up to `3.4e38`.
- **Contract:** Error 1 ulp (the f64 result rounded once).
- **Level:** Tested against exact arithmetic
- **Check:** `goldenTrig64, goldenTrig32 (golden_trig.axle)`.

### NUM-TRIG32-002 — The f32 form is the f64 form rounded once

- **Statement:** `Trig32::sin(x) = Trig64::sin(x) as f32`, bit for bit.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrig32`.

### NUM-TRIG32-003 — The f32 sine is odd and the cosine even, to the bit

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrig32`.

### NUM-TRIG32-004 — `Trig32::sinCos` is the pair

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTrig32`.

### NUM-TRIG32-005 — Results are in `[-1, 1]`

- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkTrig32`.

### NUM-TRIG32-006 — Specials, f32

- **Statement:** NaN and infinity give NaN; `sin(0) = 0`; `cos(0) = 1`; `sin(HALF_PI)` within 1 ulp of 1.
- **Contract:** As ADR 0002.
- **Level:** Tested
- **Check:** `checkTrig32`.

### NUM-FASTTRIG-001 — `sinFast` has an absolute error of at most `1e-7` for `|x| <= 6000`

- **Statement:** Against the accurate sine; measured `9.1e-8` over 400000 arguments.
- **Contract:** Absolute `1e-7`.
- **Level:** Empirical (measured over a dense random sample) and Tested
- **Check:** `checkFastTrig32`.

### NUM-FASTTRIG-002 — `cosFast` has an absolute error of at most `1e-7` for `|x| <= 6000`

- **Statement:** Measured `8.9e-8`.
- **Contract:** Absolute `1e-7`.
- **Level:** Empirical and Tested
- **Check:** `checkFastTrig32`.

### NUM-FASTTRIG-003 — The fast forms are within 2 ulp where the result is not near a zero

- **Statement:** Where `|result| >= 0.01`: measured 1.51 (sine) and 1.50 (cosine). Near a zero the relative error is not bounded: an f32 remainder carries about 57 bits of PI.
- **Contract:** Error 2 ulp away from zeros; unbounded relative error near them.
- **Level:** Empirical and Tested
- **Check:** `checkFastTrig32`.

### NUM-FASTTRIG-004 — The fast forms stay within `[-1, 1]` to one ulp

- **Contract:** Exact comparison with `1.0000001`.
- **Level:** Tested
- **Check:** `checkFastTrig32`.

### NUM-FASTTRIG-005 — Outside its domain the fast form is the accurate one

- **Statement:** `sinFast(1e6) = sin(1e6)`, `cosFast(-3e9) = cos(-3e9)`, `sinFast(6001) = sin(6001)`, bit for bit.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFastTrig32`.

### NUM-FASTTRIG-006 — Specials of the fast forms

- **Statement:** NaN and infinity give NaN; `sinFast(0) = 0`; `cosFast(0) = 1`; `sinFast(HALF_PI)` is 1 within `1e-7`.
- **Contract:** As ADR 0002.
- **Level:** Tested
- **Check:** `checkFastTrig32`.

### NUM-RECIPROCAL-001 — `reciprocalApprox` (two Newton steps) is within a relative `6.7e-6`

- **Statement:** Over every exponent from 2^-90 to 2^90 and a grid of mantissas; the generator measured `6.637e-6` for f32 and `6.509e-6` for f64.
- **Contract:** Relative `8e-6` checked.
- **Level:** Empirical (swept) and Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-RECIPROCAL-002 — `reciprocalRefined` is within an f32 ulp and a half (three steps) or an f64 ulp (four steps)

- **Statement:** f32: relative `2.5e-7`; f64: `7e-16`.
- **Contract:** Relative 2.5e-7 / 7e-16 checked.
- **Level:** Empirical and Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-RECIPROCAL-003 — Outside the guess range and for special values the result is the exact IEEE `1 / x`

- **Statement:** Zero, infinity, NaN, subnormals and magnitudes beyond `1e±30` (f32) or `1e±290` (f64), bit for bit.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-RECIPROCAL-004 — The reciprocal of a negative number has the sign and the same magnitude

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-RSQRT-001 — `rsqrtApprox` (one step) is within a relative `1.8e-3`

- **Statement:** Measured `1.776e-3`; checked at `2.1e-3`.
- **Contract:** Relative `2.1e-3` checked.
- **Level:** Empirical and Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-RSQRT-002 — `rsqrtRefined` is within an ulp-scale bound

- **Statement:** f32 (three steps): `2.5e-7`; f64 (four steps): `8e-16`.
- **Contract:** Relative bound checked.
- **Level:** Empirical and Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-RSQRT-003 — `rsqrt` outside its domain is the exact `1 / sqrt(x)`

- **Statement:** Zero gives infinity, a negative number or NaN gives NaN, infinity gives zero.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-SQRT-001 — `sqrtFast` is within a relative `4e-7` (f32) and `1.2e-15` (f64)

- **Contract:** Relative bound checked.
- **Level:** Empirical and Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-SQRT-002 — `sqrtFast` specials

- **Statement:** `sqrtFast(0) = 0`, `sqrtFast(4) = 2` (f32), a negative gives NaN, infinity gives infinity.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-DIV-001 — `divFast` is within a relative `5e-7` (f32) and `1.2e-15` (f64) of `a / b`

- **Contract:** Relative bound checked.
- **Level:** Empirical and Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-DIV-002 — `divFast` by zero is IEEE

- **Statement:** `divFast(1, 0)` is an infinity; `divFast(0, 0)` is a NaN.
- **Contract:** As ADR 0002.
- **Level:** Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-NEWTON-001 — A Newton step squares the relative error

- **Statement:** From the bit-trick guess, the error after one `refineReciprocal` step is at most the square of the guess's error, up to rounding.
- **Contract:** Derived (Newton-Raphson on `1/y - x`) and Tested
- **Level:** Tested
- **Check:** `checkReciprocal32, checkReciprocal64`.

### NUM-EDGE-001 — every sine entry point keeps the sign of a zero

- **Statement:** `sin`, `sinCos` (both widths), `tan` and `sinFast` return `-0` for `-0` and `+0` for `+0`; the cosine of a zero is `1`; for a tiny argument `sinCos(x).sin` equals `sin(x)` to the bit.
- **Domain:** zeros and `|x| < 2^-27`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSignedZeros`.

### NUM-FASTMATH-001 — `exp2Fast` is within 2 ulp of `2^x` and exact at integers

- **Statement:** Relative error at most 1.6e-7 (measured 1.13 ulp); `exp2Fast(n)` is the power of two itself, bit for bit, for every integer `-126 <= n <= 127`; `exp2Fast(0) = 1`. Outside the domain, and for a NaN, the platform's `2^x` bit for bit.
- **Domain:** `-126 <= x < 127.5`; elsewhere the platform.
- **Contract:** Bounded relative error; exact at integers.
- **Level:** Empirical (a dense grid of 250,000 points and 100,000 random draws against the f64 platform function) and Tested (the integers and the fallbacks).
- **Check:** `checkFmExp2`.

### NUM-FASTMATH-002 — `expFast` is within 2 ulp of `e^x` and exact at zero

- **Statement:** Relative error at most 1.6e-7 (measured 1.2 ulp); `expFast(0) = 1`. Outside the domain, and for a NaN, the platform's `exp` bit for bit.
- **Domain:** `-87.3 <= x < 88`; elsewhere the platform.
- **Contract:** Bounded relative error.
- **Level:** Empirical and Tested, as `NUM-FASTMATH-001`.
- **Check:** `checkFmExp`.

### NUM-FASTMATH-003 — `log2Fast` and `logFast` keep a relative error, including near 1

- **Statement:** Within 6 ulp of the f64 result over the whole normal range (measured 3.7 ulp), and near `x = 1`, where the result is near zero, the error is still relative; `log2Fast(1) = 0`, and `log2Fast(2^k) = k` exactly. Zero, a negative, a subnormal, an infinity and a NaN give the platform's answer bit for bit.
- **Domain:** normal positive finite `x`; elsewhere the platform.
- **Contract:** Bounded relative error; exact at powers of two.
- **Level:** Empirical and Tested.
- **Check:** `checkFmLog`.

### NUM-FASTMATH-004 — `powFast` has a relative error of `3e-7 + 2.5e-7 |y log2 x|`

- **Statement:** For positive `x` the relative error is bounded by that expression (the rounding of the exponent `y log2 x` is an error in the exponent); a cosine raised to a shininess up to 256 is inside it. The platform's special cases (`x^0`, a base of 0, a negative base, an overflow, a NaN) are the platform's answer bit for bit.
- **Domain:** `x > 0` finite and `-126 <= y log2 x < 127.5`; elsewhere the platform.
- **Contract:** Bounded relative error that grows with the exponent.
- **Level:** Empirical and Tested.
- **Check:** `checkFmPow`.

### NUM-FASTMATH-005 — `atanFast` and `atan2Fast` are within a few ulp and keep the IEEE zeros and axes

- **Statement:** `atanFast` within 4 ulp of the f64 `atan` (measured 2), odd, `atanFast(-0) = -0`; `atan2Fast` within 6 ulp of `F32::atan2` over all quadrants, with `atan2(±0, +x) = ±0`, `atan2(±0, -x) = ±pi`, the axes, and an infinity or NaN as the platform.
- **Domain:** any f32.
- **Contract:** Bounded error; exact special values.
- **Level:** Empirical and Tested.
- **Check:** `checkFmAtan`.

### NUM-FASTMATH-006 — `acosFast` and `asinFast` have an absolute error under 6e-7

- **Statement:** Absolute error at most 6e-7 over `[-1, 1]` and within 6 ulp (acos) or 8 ulp (asin, away from ±1) where the result is at least 0.01; `acosFast(1) = 0`, `asinFast(±0) = ±0`. Outside `[-1, 1]` and for a NaN, a NaN.
- **Domain:** `-1 <= x <= 1`.
- **Contract:** Bounded error.
- **Level:** Empirical and Tested.
- **Check:** `checkFmAcosAsin`.

### NUM-SRGB-001 — The sRGB transfer function matches its definition

- **Statement:** `toLinear` and `fromLinear` follow IEC 61966-2-1 (a straight segment below the knee, a power above it): within 8 ulp of the f64 definition on a dense grid (the f32 base is rounded before the power, which accounts for the error), `toLinear(0.5) = 0.21404114`, endpoints to 0 and 1, the round trip within 2e-6, no jump at the knee (the step across it for an input step of `1e-6` is `8e-8`, asserted below `2e-7`); the f64 forms to 1e-15 on the round trip (measured 1.7e-16 over 200,000 draws).
- **Domain:** `[0, 1]`; outside it the formula continues.
- **Contract:** Bounded error.
- **Level:** Tested against the published value and the definition.
- **Check:** `checkApSrgb32, checkApSrgb64`.

### NUM-SRGB-002 — The fast sRGB forms are within 1e-6 of the exact ones

- **Statement:** `toLinearFast` and `fromLinearFast` differ from `toLinear` and `fromLinear` by at most 1e-6 absolute on `[0, 1]`, a tenth of an 8-bit step.
- **Domain:** `[0, 1]`.
- **Contract:** Absolute 1e-6.
- **Level:** Empirical (20,001 grid points).
- **Check:** `checkApSrgb32`.

### NUM-SRGB-003 — The decode table and the byte encoding round-trip every code

- **Statement:** `decodeTable` has 256 strictly increasing entries from 0 to 1 and each is `toLinear(i / 255)` to 8 ulp; `encodeByte(table[i]) = i` for every `i`; `encodeByteFast` is within one code of it and differs on at most 8 of the 256; a negative or NaN input is code 0, an input above 1 is 255.
- **Domain:** any f32.
- **Contract:** Exact round trip; bounded fast.
- **Level:** Tested exhaustively over the 256 codes.
- **Check:** `checkApSrgb32, checkApSrgb64`.

### NUM-ROOTS-001 — The discriminant keeps the rounding error of its products

- **Statement:** `Quadratic::discriminant` adds back the exact rounding errors of `b^2` and `4ac` (by `Fma64::fma`), so it is correct near zero where the plain expression has the wrong sign (the compensation is skipped when the subtraction does not cancel, where the plain value is already within a few ulp, and the two forms agree within 8 epsilons over 20,000 random draws): `a = c = 3, b = 6` gives exactly 0, and a row where the plain evaluation loses the value (`2^-54`) is recovered exactly.
- **Domain:** finite coefficients whose products neither overflow nor underflow.
- **Contract:** A few ulp of the true value.
- **Level:** Derived (Kahan's compensation) and Tested on exact rows.
- **Check:** `checkApQuadratic`.

### NUM-ROOTS-002 — `Quadratic::solve` keeps the small root and the special cases

- **Statement:** `(x-1)(x-2)` gives exactly 1 and 2 in increasing order whatever the sign of `a`; `x^2 - 2` gives the two square roots within an ulp; `x^2 + 1e8 x + 1` gives the small root `-1e-8` to 1e-15 relative where the textbook formula is off by more than 1e-8; no real root, a double root, a linear equation, `0 = 0` (`all`), `0 = c` and a NaN coefficient are distinguished.
- **Domain:** finite or NaN coefficients.
- **Contract:** Relative 1e-15 on the roots tested.
- **Level:** Derived (the stable pairing) and Tested.
- **Check:** `checkApQuadratic`.

### NUM-STATS-001 — Compensated summation finds the terms plain addition loses

- **Statement:** `Summation::neumaier` returns 1 for `1e16 + 1 - 1e16` (plain addition returns 0) and `1 + 1e-10` for one followed by a million terms of `1e-16` (plain addition returns 1); the empty sum is 0, a NaN propagates, **an infinity gives that infinity** (`[1, inf, 2]` and `[inf, 1]` give `+inf`, `[-inf, 1, 5]` gives `-inf`, `[inf, -inf]` a NaN; the compensation `inf - inf` used to turn it into a NaN), only the first `n` elements are summed, and `mean` divides by the count.
- **Domain:** any f64 array.
- **Contract:** Error `eps |sum| + n^2 eps^2 sum |x|`.
- **Level:** Derived (Neumaier) and Tested.
- **Check:** `checkApStats`.

### NUM-STATS-002 — Welford statistics survive a large offset, and merge

- **Statement:** `RunningStats` gives mean 10, population variance 22.5 and sample variance 30 for `4, 7, 13, 16`, and the same 30 for those values plus `1e9`, where the textbook `E[x^2] - E[x]^2` is off by more than 1; merging two accumulators equals adding every value to one (to 1e-14 relative); the sample variance of none or one value is a NaN (for none it was `-0`, from `0 / -1`).
- **Domain:** any f64 values.
- **Contract:** Exact on the integer rows; 1e-14 on the merge.
- **Level:** Derived (Welford, Chan) and Tested.
- **Check:** `checkApStats`.

### NUM-PLATFORM-001 — The platform's f32 elementary functions are within a few ulp of the exact value

- **Statement:** `exp`, `ln`, `log2`, `log10`, `pow`, `asin`, `acos`, `atan`, `sinh`, `tanh`, `cbrt`, `sin` and `cos` on f32 (the language's own methods, which calx neither wraps nor reimplements) are within 3 ulp of the f64 value rounded to f32 on 100,000 random draws each; the measurement on 2,000,000 draws was 1 ulp for every function and 2 for `cbrt`. This is a fact about the compiler and runtime under test (Axle 0.23.0), recorded so that a `Fast` function is judged against the right baseline, and not a promise calx makes.
- **Domain:** the ranges of the draws (exponents ±85, logarithm arguments `e^±30`, `[-1, 1]` for the inverse sines, angles to ±100, hyperbolics to ±10, pow bases 0.01 to 10 with exponents ±10).
- **Contract:** bounded error, measured.
- **Level:** Empirical
- **Check:** `checkFmPlatform`.
