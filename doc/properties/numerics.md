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

## Properties — root finders, cubic, erf, Bessel functions, directed rounding

`RootResult`, `Bisection64`, `Brent64`, `Newton64`, `Halley64` and `Cubic` (`src/numerics/roots/`), `Erf64` and `Bessel64` (`src/numerics/special/`),
`Directed64` and `IntervalDirected64` (`src/core/interval/directed64.axle`). Format: [README](README.md).

Checks are in `tests/src/numerics/roots_suite.axle`, `golden_roots.axle`, `erf_suite.axle`, `bessel_suite.axle` and `tests/src/core/directed64_suite.axle`.
Every reference value was computed outside the library: Python `mpmath` 1.4 at 40 to 50 digits for `erf`, `erfc`, their inverses and the Bessel functions
(each rounded once to `f64`), `fractions` for the cubics' roots and discriminant signs and for the directed roundings. The golden rows in the suites are
regular subsamples of the sets the bounds were measured on; the measured maxima are in the doc comments of the functions, and each bound checked is the
measured maximum plus one ulp (or a stated margin). Measured identically at the baseline target and at `x86-64-v3`, the largest figure being the one kept.

---

### NUM-ROOTS-003 — `RootResult` says whether the solver stopped on a root

- **Statement:** `converged` is true only when the solver stopped on its tolerance or on an exact zero of `f`; a bracket with no sign change, a NaN endpoint value or an exhausted iteration budget gives `converged == false`, with `x` the best iterate and `fx` its value. `iterations` counts the evaluations of `f` after the endpoints.
- **Domain:** any function, bracket and budget.
- **Contract:** Exact (a flag, not a numeric bound).
- **Level:** Tested
- **Check:** `checkRootsBracketFailures`, `checkRootsIterations`.

### NUM-ROOTS-004 — `Bisection64::solve` halves a sign-changing bracket until it is `xtol` wide

- **Statement:** On a bracket where `f(lo)` and `f(hi)` have opposite signs (or one is zero) it returns a point within the tolerance of a root (with `xtol = 0`, to the last ulp: roots to `1e-15` relative on the transcendental and polynomial cases); with no sign change it returns `converged == false` without evaluating further.
- **Domain:** finite `lo < hi` (swapped ends are accepted), `xtol >= 0`, `maxIter >= 0`.
- **Contract:** Bounded error: the bracket width at exit is at most `max(xtol, 2 ulp)`.
- **Level:** Tested
- **Check:** `checkRootsTranscendental`, `checkRootsBracketFailures`, `checkRootsMultiple`, `checkRootsWilkinson`.

### NUM-ROOTS-005 — `Brent64::solve` finds the root of a bracket in far fewer evaluations than bisection

- **Statement:** The zeroin method keeps a sign-changing bracket and falls back to bisection when interpolation is slow, so it converges on every bracket bisection does, to the same tolerance, and needs fewer evaluations on smooth functions (measured on `cos x = c x`: 5.96 on average against 48.78). A triple root `(x - 1)^3` bracketed by a sign change and the simple root of `(x - 1)^2 (x - 2)` are found to `1e-15` relative, and Wilkinson's polynomials are solved to the sensitivity the conditioning allows.
- **Domain:** as `NUM-ROOTS-004`.
- **Contract:** Bounded error as `NUM-ROOTS-004`; the iteration count is bounded by `maxIter`.
- **Level:** Tested
- **Check:** `checkRootsTranscendental`, `checkRootsMultiple`, `checkRootsWilkinson`, `checkRootsIterations`.

### NUM-ROOTS-006 — `Newton64::solve` is Newton's method guarded by a bracket

- **Statement:** From a start `x0` inside `[lo, hi]` it takes Newton steps while they stay in the bracket and the residual decreases; a step out of the bracket, a zero or non-finite derivative, or a step that is too slow is replaced by a bisection step of the sign-changing bracket. A step already under the tolerance is taken whatever the last one was, so an iterate stuck at half an ulp stops instead of being thrown across the bracket (`x^3 = 1.7` from 1.5 takes 6 iterations). Simple roots to `2e-15` relative; a zero derivative at the start is passed when a bracket exists, and is reported (`converged == false`, the best point) when it does not.
- **Domain:** `lo <= x0 <= hi`, `f(lo) f(hi) <= 0` for the guarded behaviour; without a sign change the guards are the bracket alone and `converged` may be false.
- **Contract:** Bounded error as `NUM-ROOTS-004`.
- **Level:** Tested
- **Check:** `checkRootsNewtonGuards`, `checkRootsIterations`.

### NUM-ROOTS-007 — `Halley64::solve` is the third-order step under the same guards

- **Statement:** The Halley step `x - 2 f f' / (2 f'^2 - f f'')` with the guards of `NUM-ROOTS-006`; the same results as Newton to `1e-15` relative, in fewer iterations (`x^3 = c`: 3.81 on average against 5.48), but not necessarily fewer nanoseconds (measured 0.93 times Newton's speed).
- **Domain:** as `NUM-ROOTS-006`, with `f''` supplied.
- **Contract:** Bounded error as `NUM-ROOTS-004`.
- **Level:** Tested
- **Check:** `checkRootsNewtonGuards`, `checkRootsIterations`.

### NUM-ROOTS-008 — `Cubic::discriminantSign` is exact

- **Statement:** The sign of `18abcd - 4b^3 d + b^2 c^2 - 4ac^3 - 27a^2 d^2` is the sign of the exact value for every finite `f64` coefficient: a float filter decides the clear cases and an expansion of five exact products the rest. Equal to the sign computed with rational arithmetic on 300 near-degenerate rows and 8 exact `D = 0` rows (a double root built from integers).
- **Domain:** finite coefficients (any magnitude short of overflow of the products; the expansion is exact).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `runGoldenRoots`, `checkRootsCubic`.

### NUM-ROOTS-009 — `Cubic::solve` returns the real roots to about `1.5e-15` relative

- **Statement:** The number of real roots follows `NUM-ROOTS-008` (3, or 2 with a double root, or 1); the roots are sorted; the largest is polished and the others come from the backward-deflated quadratic. Against 300 reference cubics (`mpmath`): at most `1.44e-15` relative on three-root cubics and `2.4e-16` on one-root cubics, checked at `4.0e-15`; a tiny leading coefficient (`a = 1e-300`) and `a = 0` (a quadratic) are handled.
- **Domain:** finite coefficients; a zero cubic returns no roots.
- **Contract:** Bounded error as stated, for a well-conditioned root; a root of multiplicity 2 or 3 is accurate to the square or cube root of the rounding error, as conditioning demands.
- **Level:** Tested
- **Check:** `runGoldenRoots`, `checkRootsCubic`.

### NUM-ERF-001 — `Erf64::erf` is within 2 ulp

- **Statement:** At most 2 ulp (relative `3.7e-16`) from the correctly rounded value over 13,013 points (random, a grid of step 0.01, and the ends of the pieces); `|erf(x)| <= 1`; odd; `erf(+-inf) = +-1`; a NaN gives a NaN; a subnormal `x` gives `x * 1.128...`.
- **Domain:** every `f64`.
- **Contract:** Bounded error, 2 ulp (measured, checked at 3).
- **Level:** Empirical
- **Check:** `checkErfGolden`, `checkErfIdentities`, `checkErfSpecials`.

### NUM-ERF-002 — `Erf64::erfc` keeps its relative accuracy in the tail

- **Statement:** At most 3 ulp (relative `4.3e-16`) for a normal result and 1 ulp for a subnormal one, for `x` in `[-6, 27.3]`, so `erfc(10) = 2.088...e-45` where `1 - erf(10)` is 0 and `erfc(26) = 5.663192408856143e-296`; `erfc(x) + erf(x) = 1` to 2 ulp; `erfc(x) = 0` beyond about 27.3; `erfc(-x) = 2 - erfc(x)`.
- **Domain:** every `f64`.
- **Contract:** Bounded error, 3 ulp (measured, checked at 4).
- **Level:** Empirical
- **Check:** `checkErfGolden`, `checkErfIdentities`, `checkErfSpecials`.

### NUM-ERF-003 — `Erf64::erfInv` and `erfcInv` invert them to 2 ulp

- **Statement:** `erfInv` at most 2 ulp (relative `3.7e-16`) over 8,499 points from `1e-300` to `1 - 1e-15.5`; `erfcInv` at most 2 ulp (relative `4.4e-16`) over 6,499 points from `1e-300` to `2 - 1e-16`; `erfInv(erf(x))` returns `x` to `1e-14` relative where `erf` is not saturated; `erfInv(+-1) = +-inf`, outside `[-1, 1]` a NaN. The round trip `erfcInv(erfc(x))` is not claimed where `erfc(x)` is subnormal (above `x` of about 26.5), because the value has lost its digits.
- **Domain:** `[-1, 1]` for `erfInv`, `[0, 2]` for `erfcInv`.
- **Contract:** Bounded error, 2 ulp (measured, checked at 3).
- **Level:** Empirical
- **Check:** `checkErfInverseGolden`, `checkErfcInverseGolden`, `checkErfIdentities`, `checkErfSpecials`.

### NUM-BESSEL-001 — `Bessel64::j0` and `j1` are within 4 to 6 ulp, and absolutely accurate near a zero

- **Statement:** Below `x = 20` at most 3 ulp (relative `6.4e-16`), the zeros being factored out so the relative error holds across them; from 20 up, where `|J| >= 0.05 sqrt(2/(pi x))`, at most 4 ulp (`J0`) and 5 ulp (`J1`, 6 at `x86-64-v3`); near a zero beyond 20 the absolute error is at most `2e-17 sqrt(2/(pi x))`. Even `J0`, odd `J1`; `J0(0) = 1`, `J1(+-0.0) = +-0.0`, `J(+-inf) = 0`; derivative `J0' = -J1` to `1e-9` by a central difference.
- **Domain:** every `f64`.
- **Contract:** Bounded error as stated (measured over 6,540 points each, up to `x = 1e5`, with the first 40 zeros at offsets down to `1e-9`).
- **Level:** Empirical
- **Check:** `checkBesselOscillating`, `checkBesselIdentities`, `checkBesselSpecials`.

### NUM-BESSEL-002 — `Bessel64::y0` and `y1` are within 4 to 6 ulp, with the logarithmic singularity at 0

- **Statement:** As `NUM-BESSEL-001`: at most 3 ulp below 20 and 4 ulp (`Y0`) or 5 ulp (`Y1`) from 20 up away from zeros; near a zero beyond 20 the absolute error is at most `2.7e-17 sqrt(2/(pi x))`; the Wronskian `J1 Y0 - J0 Y1 = 2/(pi x)` holds to `1e-14` relative; `Y(0) = -inf`, a negative argument or a NaN gives a NaN, `Y(+inf) = 0`; near 0, `Y0 ~ (2/pi)(ln(x/2) + gamma)` and `x Y1 ~ -2/pi`.
- **Domain:** `x > 0` (otherwise as stated).
- **Contract:** Bounded error as stated.
- **Level:** Empirical
- **Check:** `checkBesselOscillating`, `checkBesselIdentities`, `checkBesselSpecials`.

### NUM-BESSEL-003 — `Bessel64::i0`, `i1`, `k0` and `k1` are within 3 to 7 ulp over their whole range

- **Statement:** At most 3 ulp below 20; from 20 up `I0` 6, `I1` 5, `K0` 4, `K1` 7 ulp (relative `9e-16` at most); `I0(700)` is finite and `I0(800) = inf`; `K0(720)` is subnormal and positive, `K0(800) = 0`; `K(0) = inf`, a negative argument or a NaN gives a NaN; `I` even (`I0`) or odd (`I1`); the Wronskian `I0 K1 + I1 K0 = 1/x` to `2e-15` relative; derivative relations `I0' = I1`, `K0' = -K1` by central differences.
- **Domain:** every `f64` for `I`, `x >= 0` for `K`.
- **Contract:** Bounded error as stated (5,513 points up to 714 for `I`, 5,512 up to 745 for `K`).
- **Level:** Empirical
- **Check:** `checkBesselExponential`, `checkBesselIdentities`, `checkBesselSpecials`.

### CORE-DIR-001 — `Directed64` rounds exactly toward minus or plus infinity

- **Statement:** For `+`, `-`, `*`, `/` and `sqrt`, `xxxDown(a, b)` is the largest `f64` not above the exact result and `xxxUp(a, b)` the smallest not below it: equal to the exact rational computation on 20,100 random rows (add 5,000, sub 2,500, mul 5,000, div 5,000, sqrt 2,600) and about 2,100 pathological ones (529 each for add, sub and mul, 483 for div, 19 for sqrt: signed zeros, subnormals, overflow to `MAX` or `inf`, underflow, infinities, NaNs); `Down == Up == a op b` when the result is exact; an overflow rounds to `MAX` toward zero and to the infinity away from it.
- **Domain:** every `f64`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkDirectedRows`, `checkDirectedSpecials`.

### CORE-DIR-002 — `IntervalDirected64` operations enclose the exact result and are at most 1 ulp wide when exact

- **Statement:** `plus`, `minus`, `times`, `divided` and `sqrt` return `[lo, hi]` with `lo <= exact <= hi`, `lo` and `hi` being the directed roundings of the extreme corners; the width of an operation on two points is at most 1 ulp when inexact and 0 when exact; on 5,000 random interval operations each result lies inside `Intervald`'s and is narrower in at least 60% of the cases (measured 67%). `times` and `divided` evaluate only the corners that tie for the extreme nearest-rounded value, and equal the four-corner evaluation on 6,000 tie-prone cases. Division by an interval containing 0 gives the entire line, `[0,0]` as a divisor the empty interval, `contains` is closed.
- **Domain:** any pair of intervals (`lo <= hi`, or empty).
- **Contract:** Exact enclosure, optimal to the directed rounding of each bound.
- **Level:** Tested
- **Check:** `checkDirectedIntervals`, `checkDirectedRandomIntervals`, `checkDirectedHullTies`.

## Properties — phasors, tables, 64-bit radix sort, spectral ocean rows

`Phasor32` / `Phasor64`, `Lut1d32`, `SortKey64` / `SortWork64`, `OceanRows32`. Format: [README](README.md).

Checks are in `tests/src/numerics/phasor_suite.axle`, `tests/src/interpolation/lut1d_suite.axle`, `tests/src/simd/sortkey64_suite.axle` and
`tests/src/simd/oceanrows_suite.axle`. Every bound below is a **measured maximum** (the program that measured it is the check, or the benchmark
`benchmarks/src/scenarios_wavetables.axle`) plus a margin of a few percent; the reference is always an independent computation (`Trig64` in f64, the exact
function in f64, a stable merge sort of the values that never reads a key). The suites pass at `x86-64-v2` and `x86-64-v3`.

---

### NUM-PHASOR-001 — A phasor keeps its phase and its magnitude over 1,000,000 steps

- **Statement:** `Phasor32` (renormalise every 64 steps, re-anchor every 256), advanced 1,000,000 steps at step angles 1e-4, 1e-3, 1e-2, -0.2, 0.5, 1, 3 and 6 rad, is within `1e-5` of `e^{i phi}` (`Trig64`) and within `1e-5` of magnitude 1, checked every 10,000 steps. Measured, checked every 100 steps: worst distance **4.9e-6**, worst `| |z| - 1 |` **2.9e-6**. `Phasor64` (1024 / 4096), step angles 1e-4 to 0.1: worst distance **2.6e-12**, magnitude **6e-14** (bound `1e-11`, `1e-12`). The same oscillators with both periods off drift: the f32 one is more than `1e-3` off (measured 2.2e-2 at 1e-3 rad per step after 1,000,000 steps), the f64 one more than `1e-12`.
- **Why the periods:** the step `(cos d, sin d)` rounded to f32 is a wrong frequency (error of `cos d` is 3e-8, of the angle `3e-8 / sin d` per step, systematic), so renormalising alone leaves up to 1.5e-2 of phase error after 1,000,000 steps (measured, renormalisation every 64, no anchor: 4e-5 at 1e-3 rad per step, 3.8e-3 at 0.1, 1.5e-2 at 0.5); the exact re-anchoring is what bounds it. Measured f32 worst distance (10,000-step checkpoints, the same eight angles) with renormalisation every 64 and anchoring every 64 / 256 / 1024 / 4096 steps: 2.4e-6 / 4.1e-6 / 1.5e-5 / 6.5e-5.
- **Domain:** any finite step angle; the phase is `phase0 + n * step` in double-double.
- **Contract:** bounded error, as stated.
- **Level:** Empirical
- **Check:** `checkPhScalar32`, `checkPhScalar64`.

### NUM-PHASOR-002 — The exact phase of step `n`

- **Statement:** `exactAt(n)` is `Trig64::sinCos(phase0 + n * step)` to `1e-13` for `n` up to 14,000 (the direct product is exact enough there) and uses the double-double product `n * step`, reduced modulo `2 pi` in two pieces, beyond; a zero step keeps the phase; `Phasor64` with a step of `pi/2` returns to its start after 4 steps within `1e-15`.
- **Contract:** bounded error.
- **Level:** Tested
- **Check:** `checkPhScalar64`.

### NUM-PHASOR-003 — The batch step is the scalar step, and the field stays accurate

- **Statement:** `stepRows` advances `[0, n)` by `(re cosD - im sinD, re sinD + im cosD)`; `stepTable` gives `cosD`, `sinD` of `omega dt` to `1e-7` (f32) / `1e-13` (f64 after one step and one re-anchoring); `anchorRows` gives `e^{i omega t}` to `4e-7` (f32, `|omega t|` up to 105) / `1e-13` (f64). Counts 0 to 20 (f32) and 0 to 10 (f64) cover every remainder of 8 and 4, no element past the count is written, and an array shorter than the count is refused whole. A field of 37 texels (tail of 5), 1,000,000 frames, `renormRows` every 64 and `anchorRows` every 256 frames, pulsations 0.2 to 25, `dt = 1/60`: worst distance **5.8e-6** and worst `| |z|^2 - 1 |` **5.4e-6** (bounds `1e-5`); with no anchoring and no renormalisation the field is more than `1e-3` off after 200,000 frames (measured 6.1e-3).
- **Contract:** bounded error.
- **Level:** Empirical
- **Check:** `checkPhRows32`, `checkPhRowsBounds`.

### NUM-PHASOR-004 — Renormalisation

- **Statement:** `renormRows` multiplies by `(3 - |z|^2) / 2`: a phasor of magnitude 1.001 comes back to `| |z|^2 - 1 | <= 4e-6` (second order); a field renormalised every 64 frames and never re-anchored keeps `| |z|^2 - 1 | <= 1e-5` over 200,000 frames (measured 5.3e-6) and still loses more than `1e-4` of phase (measured 3.4e-3). Arrays shorter than the count are refused.
- **Contract:** bounded error.
- **Level:** Empirical
- **Check:** `checkPhRows32`, `checkPhRowsBounds`.

---

### INTERP-LUT-001 — Construction, knots, invalid tables

- **Statement:** `fromValues` (uniform) and `fromPoints` (strictly increasing knots) build a table of `n = count - 1` segments; at every knot `linear` and `cubic` return the knot value to `1e-6`; a linear function is reproduced by both to `4e-6`; an uneven table whose knots are evenly spaced answers like the uniform one to `2e-6`; fewer than two values, `x1 <= x0`, knots not strictly increasing, mismatched lengths and a non-positive scale give an invalid table (`isValid` false) that answers NaN; two knots give a single segment whose cubic is the straight line.
- **Contract:** bounded error.
- **Level:** Tested
- **Check:** `checkLutKnots`, `checkLutUneven`.

### INTERP-LUT-002 — Linear interpolation error

- **Statement:** `exp(-x / 8)` on `[0, 40]`, 200,001 points: the measured worst absolute error of `linear` is **7.34e-4 / 4.72e-5 / 2.30e-7** for 64 / 256 / 4096 segments (analytic bound `h^2 / 8 max|f''|` = 7.6e-4 / 4.8e-5 at the first two; the f32 floor, 2.3e-7, at 4096). sRGB decode on `[0, 1]`: **9.2e-5 / 5.8e-6 / 7.6e-8** (64 / 256 / 4096). `sqrt` on an uneven grid of 32 segments is within 0.032 (the first segment, where the slope is infinite). Bounds in the check are these figures rounded up.
- **Contract:** bounded error.
- **Level:** Empirical
- **Check:** `checkLutExpError`, `checkLutSrgb`, `checkLutUneven`.

### INTERP-LUT-003 — Monotone cubic: error and shape

- **Statement:** same exponential: worst absolute error of `cubic` **1.97e-5 / 3.4e-7 / 8.1e-8** for 64 / 256 / 4096 segments; sRGB decode **2.6e-6 / 1.2e-6 / 6.4e-8**; sRGB encode (infinite slope at 0) **1.1e-2 / 1.6e-3 / 3.5e-6** (only the 4096-segment table is checked, against `4e-6`). The curve is continuous across knots (one-sided values 0.001 apart agree to 0.02), non-increasing on non-increasing data (80,000 points, tolerance 1e-6), stays between the end values of its segment, and does not overshoot a step or a peak of the data (the end slope is zero where the secants change sign, Fritsch-Butland weights otherwise).
- **Contract:** bounded error; monotone where the knots are.
- **Level:** Empirical
- **Check:** `checkLutExpError`, `checkLutSrgb`, `checkLutShape`.

### INTERP-LUT-004 — The lane rows are the scalar lookup

- **Statement:** `linearRows` and `cubicRows` equal `linearRowsScalar` / `cubicRowsScalar` to `2e-6` on three tables (exponential 256, sRGB 64, an exponential on `[-3, 5]` with 17 segments), for every count 0 to 41, with the table's ends, values beyond them and a NaN planted among random arguments; a NaN input is a NaN output on every path; nothing past the count is written; a wrapped table agrees to `3e-5` over `[-30, 30]`; an uneven table takes the scalar lookup (bit-equal); a short output is refused whole.
- **Contract:** bounded error.
- **Level:** Tested
- **Check:** `checkLutRows`.

### INTERP-LUT-005 — Edges

- **Statement:** `Clamp` holds the end values (including at `+-3e30`); a NaN gives a NaN; `Wrap` treats the table as one period (the last value is replaced by the first): a 256-segment sine table is within `2.5e-5 + 1e-7 |x|` of `sin` on `[-60, 60]` (measured worst excess 2.2e-5) and `f(x) = f(x + period)` to `3e-5`.
- **Contract:** bounded error.
- **Level:** Tested
- **Check:** `checkLutEdges`.

---

### SIMD-SORTKEY64-001 — The 64-bit keys order like the numbers

- **Statement:** the keys of an increasing list (both infinities, the smallest subnormals, both zeros) strictly increase; `floatKey(+0.0) - floatKey(-0.0) = 1`; **every NaN** (2,000 random payloads of both signs) has the key `2^64 - 1`, above `+inf`'s; `fromFloatKey(floatKey(x))` is `x` bit for bit for 200,000 random non-NaN bit patterns; for 200,000 random pairs `a < b` gives `ka < kb`; `intKey` is strictly increasing across `i64::MIN` .. `i64::MAX` and round-trips 100,000 random values; `floatKeys` / `intKeys` are the key per element and refuse a short output.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkSk64Keys`.

### SIMD-SORTKEY64-002 — The radix sort is the stable sort

- **Statement:** `sortF64Indices` gives exactly the permutation of an independent stable merge sort that compares the values (`<`; `-0.0` before `+0.0`; every NaN last, NaNs in input order), for sizes 0, 1, 2, 3, 5, 47, 48, 49, 100, 257, 1000, 4097 and 70,000 and eight patterns each (random across 120 binades, seven distinct values, keys differing only in their low 16 bits, all equal, ascending, descending, a mixture of infinities / both zeros / NaNs of both signs / subnormals, random bit patterns); `sortI64Indices` the same on seven patterns including `i64::MIN`, `i64::MAX` and a narrow band (skipped passes); every digit width from 4 (clamped to 8) to 19 (clamped to 16) gives the same permutation; the default width (`defaultBits`: 8 below 2,048 keys, 12 to 499,999, 16 from 500,000) is checked up to 600,000 keys; `-0.0` and `+0.0` ties keep input order within their sign; nothing past `n` is written; an array shorter than `n`, `n = 0` and `n < 0` leave the output alone.
- **Domain:** `n` up to `2^31 - 1`.
- **Contract:** exact; stable.
- **Level:** Tested
- **Check:** `checkSk64Float`, `checkSk64Int`, `checkSk64Bits`, `checkSk64Bounds`.

### SIMD-SORTKEY64-003 — The exclusive scan

- **Statement:** `exclusiveScan(a, from, count)` replaces each element by the sum of those before it in the range and returns the total; a sub-range leaves the rest alone; an empty range returns 0; a range outside the array does nothing and returns 0; on 100,000 elements the last prefix plus the last element is the total.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkSk64Scan`.

### SIMD-SORTKEY64-004 — The workspace allocates on growth only

- **Statement:** a fresh `SortWork64` has `allocations = 0`; the first sort of 10,000 keys allocates (at least the scratch arrays, the counters and the key array); 50 further sorts of other sizes up to 10,000 add no allocation; a sort of 30,000 grows it, and repeating it or sorting 20,000 adds none; one workspace used at 16 and then 11 bits gives the same permutation.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkSk64Workspace`.

---

### SIMD-OCEAN-001 — The mirrored spectrum

- **Statement:** `mirrorConj` gives `b(k) = conj(h0(-k))` with `-k` at `((side - row) mod side, (side - col) mod side)`; applying it twice returns the spectrum; a side that is not a power of two, or an array too small, is refused.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkOcMirror`.

### SIMD-OCEAN-002 — The sine-cosine kernels

- **Statement:** against the f64 formula `h = h0(k) e^{i w t} + conj(h0(-k)) e^{-i w t}` (`Trig64`) on a 32 x 32 random spectrum, `w` in [0.05, 20], `t` in {0, 0.37, 1, 12.5, 49}: `heightRowsSinCos` (given the oracle the same f32 phase) is within **1.4e-7** of the amplitude `|a| + |b|` (bound 3e-7); `heightRowsReduced` within **2.1e-7** (bound 3.5e-7); at `t = 1e5` s (`w t` up to 2e6 rad) `heightRowsReduced` is within **3.8e-7** absolute while `heightRowsSinCos` is off by **0.2** (the f32 product `w t` has an error `|w t| * 6e-8`). Counts 0 to 20 at an offset of 5 agree with the oracle within `1e-5`; nothing outside the range is written; short arrays, a negative start and a range past the end are refused.
- **Contract:** bounded error.
- **Level:** Empirical
- **Check:** `checkOcKernels`, `checkOcBounds`.

### SIMD-OCEAN-003 — The phasor kernel

- **Statement:** `heightRowsPhasor` advances only its own range and forms `h = a z + b conj(z)`; over 20,000 frames at 60 Hz with `renormRows` every 64 and `anchorRows` every 256, checked every 1,000 frames, it is within **5.3e-6** of the amplitude of the oracle (bound `1e-5`); counts 0 to 20 at an offset agree with the oracle within `1e-5` and phasors outside the range are unchanged.
- **Contract:** bounded error.
- **Level:** Empirical
- **Check:** `checkOcPhasor`, `checkOcBounds`.

---

## Measured speed

`benchmarks/src/scenarios_wavetables.axle`, medians of 11 rounds, nanoseconds per element, one development machine; two runs at `x86-64-v2` (the default
baseline), one at `x86-64-v3`. Unstable by about 10 % between runs (the sRGB and the 1,000-key rows by more); read the ratios as ranges.

| Row | v2 | v3 |
|---|---|---|
| Ocean step, `Trig32::cos`/`sin` per texel (the consumer's loop) | 18.8 to 23.4 ns | 17.7 to 21.9 ns |
| `heightRowsSinCos` over that loop | 12.3x to 13.6x | 26x to 28x |
| `heightRowsReduced` over that loop | 4.7x to 5.2x | 4.9x to 5.7x |
| `heightRowsPhasor` (renorm 64, anchor 256 amortised) over that loop | 39x to 47x | 49x to 68x |
| `heightRowsPhasor` over `heightRowsSinCos` (64^2, 256^2, 512^2) | 3.1x to 3.6x | 1.7x to 2.6x |
| `Phasor32::stepRows` alone vs `cos`+`sin` per texel | 0.2 vs 20 ns (108x) | 0.12 vs 18 ns (152x) |
| `Phasor32::anchorRows` (once per 256 frames) | 4.0 ns/texel | 3.6 ns/texel |
| Table `exp(-h/8)`, lane linear over scalar linear | 3.5x to 4.5x | 2.5x to 5.3x |
| Table lane linear over platform `exp` (2.5 ns) | 2.6x to 4.0x | 2.7x to 4.4x |
| Table lane cubic over scalar cubic | 1.1x to 1.65x | 1.4x to 1.45x |
| Table lane cubic over platform `exp` | 1.0x to 1.1x (a tie) | 1.0x to 1.2x (a tie) |
| sRGB decode: 256-segment lane table over `Srgb32::toLinear` | 5.5x to 8.0x | 13.3x |
| Uneven 256 segments: binary search over a linear scan | 1.9x | 1.8x |
| f64 key sort, default width, vs merge sort of indices, 1,000 keys | 0.94x (loses) | 0.89x (loses) |
| same, 100,000 keys | 7.9x | 8.6x |
| same, 1,000,000 keys | 7.0x | 6.9x |
| i64 keys in a narrow band, 1,000 / 100,000 / 1,000,000 keys | 1.45x / 13.7x / 16.8x | 1.5x / 16.4x / 16.7x |

The merge sort is the `mergeIndices` of `kinetic_sort.axle`, copied into the benchmark. The digit-width sweep behind `defaultBits` (prepared keys, median ns per key) was 8 / 11 / 12 / 16 bits at 300 keys 11.8 / 17.6 / 24.8 / 209; at 3,000 keys 13.9 / 13.0 / 12.0 / 30.8; at 100,000 keys 13.5 / 12.7 / 11.3 / 11.6; at 1,000,000 keys 16.1 / 17.7 / 17.7 / 14.7.

### NUM-PURETRIG-004 — `acosClamped` and `asinClamped` never leave their range

- **Statement:** Equal bit for bit to `acos` and `asin` inside `[-1, 1]` (2,000 draws); `0` / `PI` and `±PI/2` beyond the ends, infinities included; `0` for a NaN.
- **Domain:** every float.
- **Contract:** That of `acos` / `asin`.
- **Level:** Tested
- **Check:** `checkFndDomain` in `tests/src/numerics/foundations_suite.axle`.

### NUM-FASTMATH-007 — `atan2Coarse` is within 1.2e-5 radian

- **Statement:** Over 160,000 directions evenly spaced on the turn and 40,000 random points of magnitude `e^-30` to `e^30`, the largest absolute error against the f64 `atan2` is **1.168e-5** radian for the scalar and the eight-lane form (same figure at `x86-64-v2` and `x86-64-v3`); `asinCoarse` on 20,001 points of `[-1, 1]`: **1.160e-5**. The origin gives `0`. It is the polynomial of Abramowitz and Stegun 4.4.47; the sign of a zero is not kept.
- **Domain:** finite arguments whose ratio does not overflow.
- **Contract:** Absolute error at most 1.2e-5 radian (measured maximum plus a margin of 3 %).
- **Level:** Empirical
- **Check:** `checkFndCoarse` in `tests/src/numerics/foundations_suite.axle`.

### NUM-FFT-004 — `transform` gives the same bits whichever form the plan runs

- **Statement:** For `n` from 1 to 2048 and for `fused` false, true and chosen by `calibrate`, `Fft32::transform` equals `forwardRadix2` bit for bit; `make` sets `fused` for an odd `log2 n`; `calibrate` leaves an invalid plan alone. The *choice* depends on the machine and is not checked.
- **Domain:** powers of two up to `2^24` (tested to 2048).
- **Contract:** Exact (same bits as either form).
- **Level:** Tested
- **Check:** `checkFftCalibrate` in `tests/src/geometry/contracts_suite.axle`.
