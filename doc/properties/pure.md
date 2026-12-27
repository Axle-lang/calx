# Properties of the deterministic transcendental functions and quadrature

The properties of `numerics/pure` (`Pure64`, `Pure32` and its eight-lane forms, `SinCosPure`, `Phase64`) and of
`numerics/quadrature` (`GaussRule`). The format is explained in [README](README.md).

Checks are in `tests/src/numerics/golden_pure.axle` (rows computed in 90-digit decimal arithmetic and rounded once; the
method is in the file header) and `tests/src/numerics/pure_suite.axle` (special values exactly; dense
sweeps against the platform's function as a second opinion; lane independence) and `tests/src/numerics/golden_purebits.axle` (the
exact bits of a few dozen inputs per function). Nothing in `numerics/pure` calls the platform, and **every function is
`@float(strict)`** (no fused multiply-add, which a build for `--target-cpu x86-64-v3` otherwise inserts into `a * b + c` and which
changes bits): the results are the same on every machine **and at every build target**. `NUM-PURE-015` keeps it so.

### NUM-PURE-001 — `Pure64::exp2` is within 2 ulp of `2^x`, exact at integers, with the IEEE edges

- **Statement:** Against 330 golden values over the whole range, including the subnormal results and the edges of overflow and
  underflow: at most 1 ulp measured, 2 asserted. `exp2(n) = 2^n` bit for bit for every integer from `-1074` to `1023`;
  `exp2(x >= 1024) = +inf`, `exp2(x < -1075) = +0`, `exp2(±inf)` is `+inf` or `+0`, a NaN gives a NaN.
- **Domain:** every f64.
- **Contract:** 2 ulp; exact at integers.
- **Level:** Empirical and Tested (a polynomial fit with a 3e-19 error, evaluated in f64; the bound is measured).
- **Check:** `goldenExp2`, `checkPxPure64Special`.

### NUM-PURE-002 — `Pure64::exp` is within 2 ulp of `e^x`, exact `1` at zero

- **Statement:** Against 290 golden values: at most 1 ulp measured, 2 asserted; `exp(0) = 1`; `exp(x > 709.78..) = +inf`,
  `exp(x < -745.13..) = +0`; infinities and NaN as IEEE.
- **Domain:** every f64.
- **Contract:** 2 ulp.
- **Level:** Empirical and Tested.
- **Check:** `goldenExp`, `checkPxPure64Special`.

### NUM-PURE-003 — `Pure64::expm1` keeps its digits for a tiny argument

- **Statement:** Within 3 ulp of the golden value (2 measured) from `1e-300` to `700`; `expm1(x) = x` bit for bit for a tiny `x`,
  the sign of a zero kept; `expm1(x < -37.5) = -1`; `expm1(800) = +inf`.
- **Domain:** every f64.
- **Contract:** 3 ulp.
- **Level:** Empirical and Tested. (Just past the interval of the polynomial `exp(x) - 1` loses three bits; the function
  reduces by `n = round(x log2 e)` and adds `2^n - 1` to `2^n (e^r - 1)` instead.)
- **Check:** `goldenExpm1`, `checkPxPure64Special`.

### NUM-PURE-004 — `Pure64::log2` and `ln` are within 2 ulp, and `log2(2^k) = k` exactly

- **Statement:** Against 372 golden values each, from the smallest subnormal to the largest float and within `1e-16` of one:
  at most 1 ulp measured, 2 asserted. `log2(2^k) = k` for every `k` from `-1074` to `1023`, `ln(1) = 0`, `log(±0) = -inf`,
  `log(x < 0)` a NaN, `log(+inf) = +inf`.
- **Domain:** every f64.
- **Contract:** 2 ulp; exact at powers of two.
- **Level:** Empirical and Tested.
- **Check:** `goldenLog2`, `goldenLn`, `checkPxPure64Special`.

### NUM-PURE-005 — `Pure64::log1p` keeps its digits for a tiny argument

- **Statement:** Within 2 ulp of 246 golden values (1 measured); `log1p(x) = x` bit for bit for a tiny `x`, the sign of a zero
  kept; `log1p(-1) = -inf`, `log1p(x < -1)` a NaN; and `expm1(log1p(x))` returns `x` within 6 ulp.
- **Domain:** every f64.
- **Contract:** 2 ulp.
- **Level:** Empirical and Tested.
- **Check:** `goldenLog1p`, `checkPxPure64Special`.

### NUM-PURE-006 — `Pure64::pow` is within 2 ulp over the whole range, with every special value of IEEE 754

- **Statement:** A huge exponent gives the saturated result (the Dekker split of `y` is bypassed above about `1.3e300`): `pow(2, 1e308) = +inf`,
  `pow(1e-300, 1e308) = 0`, `pow(0.5, -1e308) = +inf`, `pow(-2, 1e308) = +inf` (an even exponent), `pow(-1, ±1e308) = 1`. Against 311 golden values, among them `1.0000001^1e7`, `2^1023`, a base near one to an exponent of 1e16, and
  results from `1e-300` to `1e300`: at most 1 ulp measured, 2 asserted, **whatever the size of `y log2 x`** (the logarithm is a
  double-double and the product is exact). The C99 table: `pow(x, ±0) = 1` for any `x`, `pow(1, y) = 1` for any `y`, `pow(-1, ±inf) = 1`,
  signed zero and infinite bases and exponents, a negative base with an integer exponent has the sign of the oddness, with a
  non-integer one it is a NaN; overflow gives `±inf`, underflow `±0`. `pow(2, 10) = 1024` exactly.
- **Domain:** every pair of f64.
- **Contract:** 2 ulp.
- **Level:** Empirical and Tested.
- **Check:** `goldenPow`, `checkPxPure64Pow`.

### NUM-PURE-007 — The pure functions agree with the platform's within a few ulp

- **Statement:** Over 60,000 grid points and 100,000 random draws per function, the f64 functions are within 3 ulp of the platform's
  (itself within 1 ulp), 5 where the platform's own `exp(x) - 1` and `ln(1 + x)` lose digits. Measured: 1 ulp (4 for `log1p` against
  the platform's two-step form).
- **Domain:** the sweeps' ranges.
- **Contract:** 3 ulp against the platform.
- **Level:** Tested (a second opinion: the golden rows are the reference).
- **Check:** `checkPxPure64Sweeps`.

### NUM-PURE-008 — `Pure32::exp2` and `exp` are within 1.6e-7 relative and never call the platform

- **Statement:** Over 120,000 random arguments against the f64 platform value: at most 1 ulp measured, 2 asserted. `exp2(n) = 2^n`
  bit for bit for every integer exponent from `-126` to `127`. `exp2(x >= 128)` and `exp(x >= 88.72284)` are `+inf`; `exp2(x < -126)` and
  `exp(x < -87.33655)` are `+0` (the subnormal results are flushed); a NaN gives a NaN.
- **Domain:** every f32.
- **Contract:** 1.6e-7 relative.
- **Level:** Empirical and Tested.
- **Check:** `checkPxPure32`.

### NUM-PURE-009 — `Pure32::log2` and `ln` are within 3e-7 relative

- **Statement:** At most 3 ulp measured (4 asserted) over 120,000 random draws across the normal range; `log2(2^k) = k` exactly for
  `k` from `-126` to `127`; `log2(0) = -inf`, a negative or a NaN gives a NaN; a subnormal argument is handled by scaling.
- **Domain:** every f32.
- **Contract:** 3e-7 relative.
- **Level:** Empirical and Tested.
- **Check:** `checkPxPure32`.

### NUM-PURE-010 — `Pure32::expm1` and `log1p` keep their digits for a tiny argument

- **Statement:** At most 3 ulp against the f64 platform value over 120,000 random draws, **4 ulp at the knees** (a dense sweep of 4,000 points
  from `0.30` to `0.35` and from `-0.40` to `-0.35`, both signs, finds `expm1` at 4 ulp just above `0.34657` and `log1p` at 3 to 4 near `-0.353`;
  4 is asserted for both); `expm1(x) = x` and `log1p(x) = x`
  bit for bit for `x = 1e-20`; `expm1(-30) = -1`; `log1p(-1) = -inf`, `log1p(x < -1)` a NaN; the sign of a zero is kept.
- **Domain:** every f32.
- **Contract:** 4 ulp.
- **Level:** Empirical and Tested.
- **Check:** `checkPxPure32`.

### NUM-PURE-011 — `Pure32::pow` is within `3e-7 + 2.5e-7 |y log2 x|`, `powAccurate` within one ulp

- **Statement:** For a positive normal base and a finite exponent the f32 formula stays inside the bound (measured: 0.41 of it);
  `powAccurate` (through `Pure64`) is within one f32 ulp; every other pair has the IEEE special value (`pow(0, -1) = +inf`,
  `pow(-2, 3) = -8`, `pow(NaN, 0) = 1`, `pow(-8, 1/3)` a NaN, overflow `+inf`, underflow `0`).
- **Domain:** every pair of f32.
- **Contract:** `3e-7 + 2.5e-7 |y log2 x|` relative.
- **Level:** Empirical and Tested.
- **Check:** `checkPxPure32`.

### NUM-PURE-012 — The eight-lane forms compute every lane, and one lane never changes another

- **Statement:** `exp2X8`, `expX8`, `expNegX8`, `log2X8`, `powX8`, `powInv2_4X8`, `pow2_4X8`, `rsqrtX8`, `sqrtX8`, `sqrt4X8` over arrays of 8,000 values:
  `exp2X8` and `expX8` within 2 ulp (1 measured), `log2X8` within 6 ulp (2 measured, subnormal lanes included), `powX8` within
  `3e-7 + 2.5e-7 |y log2 x|` (measured 0.31 of it), `powInv2_4X8` within 1e-5 and `pow2_4X8` within 3e-6 relative (0.3e-6 and 1.6e-6
  measured), `sqrtX8` within 3e-7 (1.6e-7) and `sqrt4X8` within 5e-7 (2.2e-7) **for every lane including the subnormal ones** (184 lanes over
  the whole subnormal range: the bare magic-number guess was wrong by up to 100 % there, so a subnormal lane is scaled by `2^24` first).
  The special lanes are exact: `+inf` above the range, `0`
  below, a NaN stays a NaN, `log2X8(0) = -inf`, a negative lane is a NaN, `powX8(NaN, 0) = 1`, **`powX8(1, y) = 1` for every `y` including `±inf` and a NaN**
  (it was a NaN there, the scalar `pow` gave `1`), a zero base gives `0` or `+inf`; `sqrtX8(+inf) = +inf` (it was `-inf`), `sqrtX8(±0) = ±0`, a negative, `-inf` or NaN lane a NaN. A vector
  with NaN, infinite and out-of-range lanes gives, in its valid lanes, the **same bits** as a vector with only valid lanes.
- **Domain:** every f32 lane (a negative base of `powX8` is a NaN; `expNegX8` is for lanes `<= 0`).
- **Contract:** as stated.
- **Level:** Empirical and Tested.
- **Check:** `checkPxLanes`, `checkPxLaneIndependence`.

### NUM-PURE-013 — `sincosX8` is within 1.5e-7 absolute for `|x| < 1e5`

- **Statement:** Over a dense grid on `[-100, 100]` and random draws up to `1e5`, the sine and the cosine of eight lanes are within
  1.5e-7 of `Trig64` (measured 9.4e-8 and 1.1e-7), and `sin^2 + cos^2 = 1` within 4e-7 (1.4e-7 measured). `sin(±0) = ±0`,
  `cos(0) = 1`; a lane `|x| >= 2^22` (that is `2^22` itself: the lane `4194304` is a NaN, the largest float below it, `4194303.75`, is a number),
  an infinity or a NaN gives a NaN; `sin(pi/2)` is `1` and `cos(pi/2)` is `0` within 1e-7.
- **Domain:** `|x| < 1e5` for the bound; beyond it the error grows with `|x|` (documented), a NaN from `2^22`.
- **Contract:** 1.5e-7 absolute.
- **Level:** Empirical and Tested.
- **Check:** `checkPxSinCos`.

### NUM-PURE-014 — `Phase64::reduce` hands back a phase the f32 sine can use

- **Statement:** For `omega` in `[0.5, 40]` and `t` up to `1e8` (phases up to `4e9`), `Phase64::reduce(omega, t)` is in `[-pi, pi]` and
  the sine of it is within 3e-7 of the sine of the exact f64 product (measured 1.2e-7); the sine of the f32-rounded product is wrong by
  2 (it is no better than a coin), which is what the function is for. A NaN or an infinity gives a NaN; `reduce(0, t) = 0`.
- **Domain:** `|omega * t| < 1e15` (the error of the f64 product alone, `|p| * 1.1e-16` radian, is already above the f32 resolution of the result from about `1e9`).
- **Contract:** 3e-7 absolute.
- **Level:** Tested.
- **Check:** `checkPxPhase`.

### NUM-QUAD-001 — A Gauss-Legendre rule has symmetric, increasing nodes and positive weights summing to 2

- **Statement:** For `n` in 1, 2, 3, 8, 12, 16, 24, 32, 48, 80: the nodes lie strictly inside `(-1, 1)`, increase, and are symmetric
  about zero (within 1e-15); the weights are positive, symmetric, and sum to 2 within 1e-14.
- **Domain:** `n >= 1`.
- **Contract:** as stated.
- **Level:** Tested.
- **Check:** `checkPxGauss`.

### NUM-QUAD-002 — An `n`-node rule integrates every polynomial of degree `2n - 1` exactly

- **Statement:** `sum(w_i x_i^k)` is `2 / (k + 1)` for even `k` and `0` for odd `k`, for every `k` up to `min(2n - 1, 40)`, within 2e-15
  absolute, for each of the ten sizes.
- **Domain:** as above.
- **Contract:** 2e-15 absolute.
- **Level:** Tested (and Derived: the nodes are the roots of the Legendre polynomial).
- **Check:** `checkPxGauss`.

### NUM-QUAD-003 — `scaledNodes` and `weightedSum` integrate over `[a, b]`

- **Statement:** With 16 nodes, the integral of the sine on `[0, 3]` is `1 - cos 3` and that of the exponential on `[0, 1]` is `e - 1`, both
  within 1e-14; the scaled nodes lie strictly inside the interval.
- **Domain:** finite `a`, `b`.
- **Contract:** 1e-14 absolute for these integrands.
- **Level:** Tested.
- **Check:** `checkPxGauss`.

### NUM-CHAPMAN-001 — `Chapman64::chapman` is within 1e-7 relative above the horizon

- **Statement:** For `X` from 91 to 1e6 and `c = cos chi` in `[0, 1]`: against 190 golden rows (a composite quadrature in double precision) and against a
  400-draw quadrature written in the test with `GaussRule`, at most 7.7e-9 relative (asserted 1e-7); `Ch(X, 1) = 1` within 1e-7; `Ch` decreases as `c` grows;
  `Ch(X, 0) = sqrt(pi X / 2)(1 + 3 / (8 X))` within `2 / X^2`; the switch from the fit (`y < 5`) to Watson's series is continuous within 3e-7.
- **Domain:** `X >= 91`, `c` in `[0, 1]`.
- **Contract:** 1e-7 relative.
- **Level:** Empirical and Tested (a polynomial fit of an integral without singularity, and an asymptotic series with fourteen terms).
- **Check:** `checkChGolden`, `checkChBrute`, `checkChBelow`.

### NUM-CHAPMAN-002 — Below the horizon the function is the reflection of the horizon value, continuous and growing

- **Statement:** For `c < 0`, `Ch(X, chi) = 2 exp(X (1 - sin chi)) Ch(X sin chi, 90 degrees) - Ch(X, 180 degrees - chi)`; against 58 golden rows (computed by the direct integral through the lowest
  point as well) at most 2.7e-9 relative (asserted 1e-7); continuous across `c = 0` within 1e-7; increasing as the ray dips; `+inf` beyond `exp(700)`; a NaN argument gives a NaN.
- **Domain:** `X >= 91`, `c` in `[-1, 0)`.
- **Contract:** 1e-7 relative.
- **Level:** Derived (the reflection formula) and Tested.
- **Check:** `checkChGolden`, `checkChBelow`.

### NUM-CHAPMAN-003 — `opticalDepthExp` is `H exp(-h / H) Ch((R + h) / H, chi)`

- **Statement:** On an Earth-sized planet (`R = 6371`, `H = 8`): straight up from the ground the column is `H` (within 1e-7); at an altitude of `2 H` it is `H exp(-2)`; along the horizon from the ground it is
  `H sqrt(pi X / 2)(1 + 3 / (8 X))` within 1e-6 and between `30 H` and `45 H`.
- **Domain:** `H > 0`, `R > 0`, altitude `>= 0`.
- **Contract:** 1e-7 relative.
- **Level:** Tested.
- **Check:** `checkChOptical`.

### NUM-PURE-015 — Every deterministic function gives the same bits at every build target

- **Statement:** For the 470 results of `golden_purebits.axle` (a few dozen inputs per function of `Pure64`, `Pure32` scalar and eight lanes, `SinCosPure`, `PureTrig32/64`,
  `GaussRule`, `Chapman64`, `Phase64`, the edges of every range included) the bits equal the committed ones, whether the suite is built for the baseline or for
  `--target-cpu x86-64-v3` (the bits were checked equal between the two builds when the file was written). A fused multiply-add that crept into a function
  would change a bit and fail this check at `x86-64-v3`.
- **Domain:** the inputs of the file.
- **Contract:** Exact (bit for bit).
- **Level:** Tested at both targets.
- **Check:** `runGoldenPureBits`.

## Hyperbolic functions (`Hyper32`, `Hyper64`)

Checks are in `tests/src/numerics/hyper_suite.axle`. The functions are `@float(strict)` and call only `Pure32` / `Pure64`: the same bits at every build target.

### NUM-HYPER-001 — `sinh`, `cosh` and `tanh` are within 4 ulp, with the right parity, edges and overflow

- **Statement:** The standard values (`tanh 1`, `sinh 1`, `cosh 1`, `sinh 10`, ...) are met to 2 ulp (f64) and 4 ulp (f32). Over 4,000 arguments in `[-20, 20]` the f64 functions are within 4 ulp of the platform's and
  `cosh^2 - sinh^2 = 1` to `8e-16 cosh^2`; `sinh` and `tanh` are odd and `cosh` even to the bit. `sinh +-0 = +-0`, `tanh(+-0) = +-0`, a NaN gives a NaN, `tanh` saturates to exactly +-1 beyond 19.1
  (f64) and 9.1 (f32), `sinh 710 = 1.1169973830808557e308` to 4 ulp and `sinh 711 = +inf` (f64), `cosh 100 = +inf` (f32); a tiny argument gives itself for `sinh` and `tanh`. Near the overflow the result is
  computed as `e^(a - ln 2)` with `ln 2` split in two parts, so the argument is not rounded (a single rounded `ln 2` was 307 ulp off at 710).
- **Domain:** every f32 and f64.
- **Contract:** 4 ulp.
- **Level:** Tested against known values, identities and the platform.
- **Check:** `checkHyperGolden`, `checkHyperIdentities`, `checkHyperEdges`.

### NUM-HYPER-002 — `tanhX8` is within `3e-7` absolutely and `2e-6` relatively on eight lanes

- **Statement:** Over 8,000 arguments in `[-12, 12]` the absolute difference from `Hyper32::tanh` is below `3e-7`, the relative one below `2e-6` for `|x| >= 0.01`; the lanes `+-30`, `+-inf` give exactly
  `+-1`, a NaN lane stays NaN, zero gives zero, and the arguments either side of the switch to the polynomial (0.149, 0.151) agree with the scalar function to `3e-7`.
- **Domain:** every f32 lane.
- **Contract:** `3e-7` absolute.
- **Level:** Tested.
- **Check:** `checkHyperLanes`.

### NUM-PURE-016 — the saturated decays stay in `[0, 1]`

- **Statement:** `expNegSaturatedX8` and `exp2NegSaturatedX8` equal `expX8` and `exp2X8` bit for bit on lanes below zero, are exactly `1` on a lane at or above zero (`+inf` included) and on a NaN lane, and stay in `[0, 1]` on 4,000 random lanes of `[-140, 5]`.
- **Domain:** every float.
- **Contract:** That of `expX8` / `exp2X8` below zero; exact elsewhere.
- **Level:** Tested
- **Check:** `checkFndLanes` in `tests/src/numerics/foundations_suite.axle`.
