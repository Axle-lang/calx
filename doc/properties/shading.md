# Properties — shading, post-processing, statistics, and the eight-lane building blocks

`FastLanes32`, `Brdf32`, `Shading8`, `Sh9`, `Filter32`, `ToneMap32` / `ToneMap8`, `Welford32`, `Ewma` and `ExposureMeter`: what a shading loop, a denoiser, a tone map and an
auto-exposure do per pixel, as a scalar function and on eight lanes of planar `f32x8`. All f32. Format: [README](README.md).

Checks are in `tests/src/numerics/lanes_suite.axle`, `brdf_suite.axle`, `tonemap_suite.axle`, `variance_suite.axle` and `tests/src/simd/shading8_suite.axle`, `sh9_suite.axle`, `filter_suite.axle`.
The references are the textbook expressions evaluated in f64 inside the test (where the cancellations the f32 code removes are harmless), or an analytic result (the addition theorem for the harmonics,
the energy bound of the split-sum table), and every lane form is also compared with its scalar twin. The batch kernels run on both backends at sizes that cover every remainder modulo eight and
the images narrower than a kernel's reach.

---

### NUM-LANES-001 — `rcp` is `1 / x` to `6.6e-6` and keeps the sign

- **Statement:** For 8,000 values of `x` spread over `[1e-20, 1e20]` in both signs, `FastLanes32::rcp(x)` is `1 / x` within a relative `7.2e-6`; the sign of the argument is the sign of the result; `rcp(-2)` is `-0.5` within `5e-6`.
- **Domain:** finite `x` with `1e-30 <= |x| <= 1e30`.
- **Contract:** relative `6.6e-6` (two Newton steps of the bit-trick guess, the figure of `Reciprocal32::reciprocalApprox`).
- **Level:** Empirical and Tested
- **Check:** `checkLanesRcp`.

### NUM-LANES-002 — `rsqrt` is `1 / sqrt(x)` to `1.5e-7`

- **Statement:** For 8,000 values of `x` spread over `[1e-29, 1e29]`, `FastLanes32::rsqrt(x)` is `1 / sqrt(x)` within a relative `2.1e-7`.
- **Domain:** finite `x` with `1e-30 <= x <= 1e30`.
- **Contract:** relative `1.5e-7` (three Newton steps, `ApproxConstants32::RSQRT_ERR_3`), measured within `2.1e-7` with the rounding of the result.
- **Level:** Empirical and Tested
- **Check:** `checkLanesRsqrt`.

### NUM-LANES-003 — `exp2` and `exp` are `2^x` and `e^x`, saturate, and never fall back

- **Statement:** For 8,000 values of `x` in `[-125, 125]` the lane `exp2(x)` is `2^x` within a relative `3e-7` (measured `9e-8`); every integer exponent from `-10` to `10` is exact where tested (`1, 2, 0.5, 1024`); a lane of `-1000`, `-200` or `-126` gives the same `2^-126`, a lane of `1000`, `200` or `126` the same `2^126`, and a NaN lane gives a finite number; `exp(x)` is `e^x` within `3e-7 + 7e-8 |x|` relative.
- **Domain:** any finite lane (it saturates to `[2^-126, 2^126]`).
- **Contract:** relative `1.6e-7` for `exp2` (the polynomial of `FastMath32`); `exp` adds the rounding of `x log2 e` (`6e-8 |x|`).
- **Level:** Empirical and Tested
- **Check:** `checkLanesExp2`.

### NUM-LANES-004 — `log2` is the logarithm to `9e-7`, exact at powers of two, and `-126` for a non-positive lane

- **Statement:** For 8,000 values of `x` spread over `[2^-120, 2^120]`, `FastLanes32::log2(x)` is `log2(x)` within `1e-6` after removing half an ulp of the result (`4.5e-8 |log2 x|`); `log2` of `1, 2, 0.5, 1024, 2^-10` is `0, 1, -1, 10, -10` exactly; a lane that is zero, negative, subnormal or `-0` gives `-126`.
- **Domain:** positive finite lanes (a NaN or an infinity gives a number that means nothing).
- **Contract:** `9e-7` absolute plus half an ulp of the result (measured).
- **Level:** Empirical and Tested
- **Check:** `checkLanesLog2`.

### NUM-LANES-005 — `abs`, `min`, `max`, `clamp`, `floor` and `fract` on lanes are the scalar functions

- **Statement:** On sixteen values (both signs, zeros, fractions, `4194303`), the lane `abs` is `x.abs()` bit for bit (so `-0` becomes `+0`); `min` and `max` are the comparison selects, a NaN lane answering the second argument; `clamp` limits to `[lo, hi]` and a NaN lane answers `lo` (tested at several lane positions); `floor` is `x.floor()` and `fract` is `x - x.floor()` for `|x| < 2^22` on all sixteen values, `4194303` and `-0` included (the sign of a zero compares equal). Kernels whose scalar form propagates a NaN wrap the clamp in `keepNan`.
- **Domain:** `floor` and `fract`: `|x| < 2^22`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLanesBasic`.
