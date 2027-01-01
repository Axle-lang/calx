# Properties — shading, post-processing, statistics, and the eight-lane building blocks

`FastLanes32`, `Brdf32`, `Shading8`, `Sh9`, `Filter32`, `ToneMap32` / `ToneMap8`, `Welford32`, `Ewma` and `ExposureMeter`: what a shading loop, a denoiser, a tone map and an
auto-exposure do per pixel, as a scalar function and on eight lanes of planar `f32x8`. All f32. Format: [README](README.md).

Checks are in `tests/src/numerics/lanes_suite.axle`, `brdf_suite.axle`, `tonemap_suite.axle`, `variance_suite.axle` and `tests/src/simd/shading8_suite.axle`, `sh9_suite.axle`, `filter_suite.axle`.
The references are the textbook expressions evaluated in f64 inside the test (where the cancellations the f32 code removes are harmless), or an analytic result (the addition theorem for the harmonics,
the energy bound of the split-sum table), and every lane form is also compared with its scalar twin. The batch kernels run on both backends at sizes that cover every remainder modulo eight and
the images narrower than a kernel's reach.

---

### NUM-LANES-001 — `rcp` is `1 / x` to `6.6e-6` and keeps the sign

- **Statement:** For 8,000 values of `x` spread over `[1e-20, 1e20]` in both signs, `FastLanes32::rcpFast(x)` is `1 / x` within a relative `7.2e-6`; the sign of the argument is the sign of the result; `rcp(-2)` is `-0.5` within `5e-6`.
- **Domain:** finite `x` with `1e-30 <= |x| <= 1e30`.
- **Contract:** relative `6.6e-6` (two Newton steps of the bit-trick guess, the figure of `Reciprocal32::reciprocalApprox`).
- **Level:** Empirical and Tested
- **Check:** `checkLanesRcp`.

### NUM-LANES-002 — `rsqrtFast` is `1 / sqrt(x)` to `1.5e-7`

- **Statement:** For 8,000 values of `x` spread over `[1e-29, 1e29]`, `FastLanes32::rsqrtFast(x)` is `1 / sqrt(x)` within a relative `2.1e-7`.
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
- **Domain:** every float for `floor`; `fract`: `|x| < 2^22`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLanesBasic`.

### SHADE-BRDF-001 — The GGX distribution `D` is exact to a few ulp, with no cancellation at the peak

- **Statement:** `Brdf32::distribution(nh, alpha)` is `alpha^2 / (pi ((nh^2 (alpha^2 - 1) + 1)^2))` within a relative `6e-7` for `alpha` in `{0.01, 0.045, 0.1, 0.3, 0.5, 0.7, 1}` at 101 values of `nh` in `[0, 1]`; `distributionFromSin2` with the exact `1 - nh^2` agrees; `alpha <= 0` gives 0, `nh` is clamped to `[-1, 1]`, a NaN gives a NaN. The eight-lane `distributionX8` is within a relative `1.3e-5` for `alpha >= 0.002`.
- **Domain:** `nh` in `[-1, 1]`, `alpha` in `(0, 1]` (lanes: `alpha >= 1e-3`).
- **Contract:** 4 ulp scalar (`1 - nh^2` is formed as `(1 - nh)(1 + nh)`, exact by Sterbenz); `1.3e-5` on lanes (two Newton reciprocals).
- **Level:** Tested
- **Check:** `checkBrdfD`.

### SHADE-BRDF-002 — The height-correlated Smith visibility `V` and the separable `G`

- **Statement:** `Brdf32::visibility(nl, nv, alpha)` is `0.5 / (nl sqrt(nv^2 (1 - a^2) + a^2) + nv sqrt(nl^2 (1 - a^2) + a^2))` within a relative `6e-7` (scalar) and `8e-6` (`visibilityX8`) over 4,000 pairs in `[0.01, 1]` and five `alpha`; `v(1, 1, 1)` is `0.25`; `g(1, 1, alpha)` is 1; `g` is in `(0, 1]` and falls as `alpha` rises; the correlated `4 nl nv V` is at least the separable `G` (height correlation) and at most 1; a grazing pair (`nl = nv = 0`) gives a finite number.
- **Domain:** `nl`, `nv` in `(0, 1]`, `alpha` in `(0, 1]` (lanes: `alpha >= 1e-3`).
- **Contract:** 3 ulp scalar; `8e-6` on lanes (the square roots are `x * rsqrt(x)` and the division a Newton reciprocal).
- **Level:** Tested
- **Check:** `checkBrdfV`.

### SHADE-BRDF-003 — Schlick's Fresnel weight and reflectance are the polynomial, exactly

- **Statement:** `Brdf32::schlick5(c)` is `(1 - c)^5` within a relative `6e-7` over 101 values of `c` (and 0 at `c = 1`); `fresnelSchlick(c, f0)` is `f0 + (1 - f0)(1 - c)^5` within `1e-6`; `fresnelSchlick(1, f0) = f0` and `fresnelSchlick(0, f0) = 1`; the lane forms `schlick5X8` and `fresnelSchlickX8` equal the scalar within 2 ulp.
- **Domain:** `c` in `[0, 1]`, `f0` in `[0, 1]`.
- **Contract:** 4 ulp scalar and lanes.
- **Level:** Tested
- **Check:** `checkBrdfFresnel`.

### SHADE-BRDF-004 — The dielectric Fresnel reflectance is the exact unpolarised formula

- **Statement:** `fresnelDielectric(cos, eta)` is `(rs^2 + rp^2) / 2` within `2e-6` of the f64 formula over `eta` in `{1.33, 1.5, 2.4, 1.1}` and 99 angles, and within `1e-6` **relative** over `eta` in `{1, 1.001, 0.9, 1.5, 2.4, 1.0001, 0.99, 1.33}` and 999 angles each (away from the critical angle: no cancellation as `eta` approaches 1); `4 %` at normal incidence for glass (`eta = 1.5`) within 8 ulp; exactly 0 for `eta = 1` at all 999 angles; 1 at grazing incidence and at total internal reflection (`eta = 0.6667`, `cos = 0.2`); monotonic in the angle; a NaN gives a NaN.
- **Domain:** `cos` in `[0, 1]`, `eta > 0`.
- **Contract:** 8 ulp.
- **Level:** Tested
- **Check:** `checkBrdfFresnel`.

### SHADE-BRDF-005 — Lambert and Burley diffuse

- **Statement:** `lambert()` is `1 / pi` within 1 ulp; `burley(nl, nv, lh, roughness)` is `(1 + (f90 - 1)(1 - nl)^5)(1 + (f90 - 1)(1 - nv)^5) / pi` with `f90 = 0.5 + 2 roughness lh^2` within a relative `2e-6` over 2,000 random draws and never negative; `burley(1, 1, 1, 0) = lambert()` within 4 ulp.
- **Domain:** `nl`, `nv`, `lh`, `roughness` in `[0, 1]`.
- **Contract:** `2e-6` relative.
- **Level:** Tested
- **Check:** `checkBrdfDiffuse`.

### SHADE-BRDF-006 — Specular occlusion from ambient occlusion

- **Statement:** `specularOcclusion(nv, ao, roughness)` is `clamp((nv + ao)^(2^(-16 roughness - 1)) - 1 + ao, 0, 1)` within `2e-6` absolute (scalar) and `1e-5` (`specularOcclusionX8`) over 2,000 draws, always in `[0, 1]`; `ao = 1` gives exactly 1; a closed cavity (`ao = 0`) seen head-on at low roughness gives 0; `nv + ao = 0` gives 0.
- **Domain:** `nv`, `ao`, `roughness` in `[0, 1]`, `nv + ao > 0` (lanes).
- **Contract:** `2e-6` scalar, `1e-5` lanes.
- **Level:** Tested
- **Check:** `checkBrdfSpecOcc`.

### SHADE-BRDF-007 — The split-sum table is deterministic, bounded by energy, and looks up what it holds

- **Statement:** `dfgTable(8, 128)` has `2 * 64` finite entries, no entry below `-1e-4`; the sum `scale + bias` (the albedo of the lobe at `F0 = 1`) never exceeds `1.02`; it differs from the table of 4,096 samples by at most `0.03` (measured `0.024`); a near mirror at a head-on view (`nv = 0.95`, `roughness = 0.07`) has `scale` in `[0.9, 1.02]` and `bias` near 0; the same arguments give the same table; `dfgLookup` at an entry centre returns that entry, clamps outside `[0, 1]`, and a NaN coordinate reads the first entry.
- **Domain:** a table of `2 n n` entries, `n >= 1`, `samples >= 1`.
- **Contract:** the integrator's error, `0.03` between 128 and 4,096 samples at `n = 8`.
- **Level:** Empirical and Tested
- **Check:** `checkBrdfDfg`.

### SHADE-BRDF-008 — The textbook GGX denominator loses digits that the safe form keeps

- **Statement:** At `nh = 1`, `alpha = 0.045` the safe `d` is within `6e-7` of the f64 value while the textbook `distributionNaive` is off by at least `3e-6` (measured `8e-6`); over the grid of `SHADE-BRDF-001` the largest error of `distributionNaive` is at least `3e-5` (it reaches `1e-3` at `alpha = 0.01`, where the denominator `alpha^2` is `1e-4`).
- **Domain:** `nh` near 1, small `alpha`.
- **Contract:** the error of `distributionNaive` is of the order of `6e-8 / alpha^2`; `d` has none of it.
- **Level:** Tested
- **Check:** `checkBrdfD`.

### SHADE-BRDF-009 — The half-vector specular lobe `max(n.h, 0)^s`, plain and energy-normalised, scalar and on eight lanes

- **Statement:** `blinnPhong(1, s) = 1`; it is 0 for `n.h <= 0` whatever the shininess (0 included) and 1 for `n.h > 0` at shininess 0; a NaN `n.h` or a negative or NaN shininess gives NaN. Over 40,000
  draws of `n.h` in `(0.05, 1]` and `s` in `(0.5, 512)` (about 14,000 with a result above `1e-30`) the relative error against the f64 power is at most 0.71 of the bound `3e-7 + 2.5e-7 |s log2 n.h|`.
  `blinnPhongNormalised` is the lobe times `(s + 8) / (8 pi)` (2,000 draws). `blinnPhongX8` equals `blinnPhong` lane by lane for shininess 1, 32, 256 and 4096, a zero, a negative, a NaN and a 1 among the lanes,
  with no lane taking a different path.
- **Domain:** `n.h` in `[-1, 1]`, `s >= 0`.
- **Contract:** the error of `Pure32::pow`; the same bits at every build target (`@float(strict)`).
- **Level:** Tested against the f64 power.
- **Check:** `checkBrdfBlinn`.

### SIMD-SHADING-001 — Dot, cross, normalise and Lambert on lanes equal the scalar vector algebra

- **Statement:** On batches of 1, 7, 8, 9, 16, 17, 40 and 333 vectors (160 rounds each, over 68,000 vectors), `dot` is the f64 dot within `1e-5` and the two backends agree within `2e-6`; `lambertBatch` is `max(n . L, 0)` within `2e-6`; `normalize3` is `normalizeOrZero` within `6e-7`; `cross3` of the basis vectors and of `(2, 0, 0)`, `(0, 3, 0)`, `(0, 0, 4)` equals the scalar bit for bit; `normalize3` of a zero vector, a NaN, `1e-25`, `1e25` and an infinity gives the zero vector; an undersized output or a shorter second batch writes nothing (the output count is set to 0).
- **Domain:** finite vectors; unit normals for `lambertBatch`.
- **Contract:** `6e-7` for the normalisation (three Newton steps), the compiler's fusing for the rest.
- **Level:** Tested
- **Check:** `checkShadingBasic`, `checkShadingSizes`.

### SIMD-SHADING-002 — Reflect and half vector on lanes equal the scalar

- **Statement:** `reflect` of unit vectors about unit normals is `Vec3f::reflect` within `1e-6` (both backends) and keeps the length within `3e-6`; a head-on ray is sent straight back exactly; `halfVectors` is `normalizeOrZero(l + v)` within `1e-6` (backends within `1.2e-6`); opposite directions give the zero vector, and a block containing a pair of `1e25` or `1e-25` goes through `Shading8::unitScalar` and is normalised right.
- **Domain:** unit `incident` and `normal`; finite `light` and `view`.
- **Contract:** `1e-6` absolute.
- **Level:** Tested
- **Check:** `checkShadingReflect`, `checkShadingHalf`.

### SIMD-SHADING-003 — Refract on lanes equals the scalar, with a total-internal-reflection flag

- **Statement:** For five ratios of indices (`0.75`, `0.6667`, `1`, `1.33`, `1.5`), `refract` is `Vec3f::refract` within `1e-5` over 5,000 lanes whose `k` is not within `1e-4` of 0; every lane with `k < 0` (at least 100) is the zero vector; a grazing ray (`eta = 1`, `k` exactly 0) is not total internal reflection: on eight lanes and in the scalar tail it is passed on and `tir = 0`; `refract3` flags a ray at 60 degrees from glass into air as totally reflected (`tir = 1`) and one at 10 degrees as not.
- **Domain:** unit `incident` and `normal`, `eta > 0`.
- **Contract:** `1e-5` absolute (the square root is `k * rsqrt(k)`); lanes within `1e-4` of the critical angle are not compared (the sign of `k` is a rounding question there).
- **Level:** Tested
- **Check:** `checkShadingRefract`.

### SIMD-SHADING-004 — The smooth fall-off on lanes is `Light32::attenuationSmooth` with the range inverse hoisted

- **Statement:** `attenuationSmoothX8(d, 1 / range)` is `Light32::attenuationSmooth(d, range)` within `4e-7` over 10,000 distances and five ranges; 1 at the light, 0 at the range and beyond; `0.25` at half the range within 3 ulp.
- **Domain:** `d >= 0`, `invRange > 0`.
- **Contract:** `4e-7` absolute.
- **Level:** Tested
- **Check:** `checkShadingFalloff`.

### NUM-SH9-001 — The nine harmonics are orthonormal and equal their closed forms

- **Statement:** The Gram matrix of the nine harmonics over 20,000 Fibonacci directions, times `4 pi / N`, is the identity within `0.002`; the nine values at 200 random unit directions are the f64 formulas within `2e-6`; at the pole `Y00 = 0.2820948`, `Y10 = 0.48860252`, `Y20 = 0.63078314` (2 ulp) and `Y11 = 0`; a NaN direction gives NaNs.
- **Domain:** a unit direction.
- **Contract:** `2e-6` absolute; the quadrature error `1 / N` for the Gram matrix.
- **Level:** Tested
- **Check:** `checkSh9Basis`.

### NUM-SH9-002 — The irradiance of a constant sky is `pi L`, and of a delta of light is the addition-theorem value

- **Statement:** A constant sky of radiance `2.5` (`L00 = 2.5 sqrt(4 pi)`) has an irradiance of `2.5 pi` at 400 random normals within `4e-6`; a delta of light of intensity 3 from 20 random directions has an irradiance `I (A0 / 4pi + 3 A1 cos g / 4pi + 5 A2 P2(cos g) / 4pi)` within `1e-5` (scalar and eight-lane `irradiance`); the scalar backend of the batch is the scalar function; a short output, a negative offset or fewer than nine coefficients writes nothing.
- **Domain:** unit normals; `A0 = pi`, `A1 = 2 pi / 3`, `A2 = pi / 4`.
- **Contract:** `1e-5` absolute.
- **Level:** Tested against an analytic result
- **Check:** `checkSh9Irradiance`.

### NUM-SH9-003 — The projection of a sampled sky recovers its coefficients

- **Statement:** Over 4,096 Fibonacci directions with weight `4 pi / N`, a constant radiance 1 gives `L00 = 3.5449` (within `0.002`) and the other eight coefficients below `0.002`; the radiance `1 + z` gives `L00 = 3.5449` and `L10 = 2.0466` (within `0.004`); the scalar and wide backends agree within `2e-5`; on 1,003 random values the two backends agree with the f64 sum term by term within `2e-4`; a short `values` array writes nothing.
- **Domain:** unit directions.
- **Contract:** the quadrature error (`1 / N`) and the backend's summation.
- **Level:** Tested against analytic results
- **Check:** `checkSh9Project`.

### NUM-SH9-004 — The wide accumulation keeps the digits of a large sum

- **Statement:** Over 40,000 directions with radiance near 100 (the sum of the absolute terms exceeds `1e6`), the wide `project9` is the f64 sum within a relative `2e-7` of the sum of the absolute terms, for each of the nine coefficients; a single block of eight directions flushes correctly.
- **Domain:** unit directions.
- **Contract:** `2e-7` relative to `sum |terms|` (the eight-lane f32 partial sums are flushed into f64 every 4,096 samples).
- **Level:** Tested
- **Check:** `checkSh9Accumulation`.

### SIMD-FILTER-001 — The binomial blur equals the clamped f64 average, on both backends, at every width

- **Statement:** For 14 widths (1 to 40) and 4 heights, `blur5Row` and `blur5Column` on both backends are `(a + e + 4 (b + d) + 6 c) / 16` with the coordinate clamped to the image within `3e-7` (and the two backends within `3e-7` of each other); a constant image stays constant within 2 ulp; an impulse spreads as `1 4 6 4 1 / 16` along a row and down a column within 1 ulp; a short array writes nothing.
- **Domain:** `w, h >= 1`.
- **Contract:** `3 ulp` of the f64 average.
- **Level:** Tested
- **Check:** `checkFilterBlur`.

### SIMD-FILTER-002 — The box blur is the clamped f64 mean, and radius zero is the identity

- **Statement:** For 7 widths, 4 heights and radii `0, 1, 2, 5`, `boxBlurRow` and `boxBlurColumn` on both backends are the mean of `2 r + 1` clamped taps within `1e-6`; a radius of zero returns the image exactly; a negative radius or a short array writes nothing.
- **Domain:** `radius >= 0`.
- **Contract:** `(2 r + 1)` ulp of the exact mean.
- **Level:** Tested
- **Check:** `checkFilterBox`.

### SIMD-FILTER-003 — The edge-avoiding weights are `1 / (1 + ks s2 + kc c2 + kd d2)` to the reciprocal's error

- **Statement:** For 7 sizes (1 to 100), `bilateralWeights` is `1 / (1 + 2 s2 + 1.5 c2 + 8 d2)` within a relative `7.2e-6` on both backends and the two agree within `1e-6`; identical neighbours weigh 1 (within `7.2e-6`); a colour difference of `1000` weighs `1e-3`; a short array writes nothing; `Reciprocal32::reciprocalApprox` is the same two-step reciprocal.
- **Domain:** the squared inputs `>= 0` and the factors `>= 0` (the denominator is in `[1, 1e30]`).
- **Contract:** relative `6.6e-6` (the Newton reciprocal).
- **Level:** Tested
- **Check:** `checkFilterBilateral`.

### SIMD-FILTER-004 — Catmull-Rom weights sum to one and reproduce a ramp; the upscaled row equals the direct sixteen-tap sum

- **Statement:** Over 400 positions `t` in `[0, 1)`, the four weights sum to 1 within `3e-7`, reproduce a linear ramp (`-w0 + w2 + 2 w3 = t`) within `3e-7`, and the lane weights equal the scalar's within `3e-7`; at `t = 0` the weights are `(0, 1, 0, 0)` and at `t = 1` `(0, 0, 1, 0)`; for 7 widths and four jittered start and step values the `Wide8` (separable) upscaled row equals the `Scalar` (sixteen-tap) row within `4e-6`, across the borders; a linear image is reproduced within `2e-5` at two texels from every border; a constant image is constant (4 ulp), borders included; a scratch row that is too short writes nothing.
- **Domain:** `t` in `[0, 1]`; `scratch.length >= w`.
- **Contract:** `4e-6` between the two summation orders; `2e-5` for the ramp.
- **Level:** Tested
- **Check:** `checkFilterCatmull`.

### SIMD-FILTER-005 — Planar and interleaved conversion round-trips exactly

- **Statement:** `deinterleave3` puts `rgbrgb…` into three planes exactly and `interleave3` restores it bit for bit (37 pixels); a plane or output that is too short writes nothing.
- **Domain:** `n >= 1`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFilterInterleave`.

### SHADE-TONE-001 — The knee-and-exponential shoulder is a monotonic, continuous tone map with limit one

- **Statement:** For five knees (`0`, `0.3`, `0.5`, `0.6`, `0.9`) over 2,001 values of `[0, 40]`, `kneeShoulder` is the exact curve within `4e-7`, never decreases, is the identity at and below the knee, is 0 at 0, is at most 1 for any input (`100` gives 1 within 1 ulp, `1e6` is at most 1), has the slope `1 - h / (2 (1 - k)) = 0.99875` just above the knee within `3e-4`, a knee of `1` or more is the identity, and a NaN gives a NaN.
- **Domain:** `m >= 0`, `knee` in `[0, 1)`.
- **Contract:** 3 ulp of the exact curve.
- **Level:** Tested
- **Check:** `checkToneShoulder`.

### SHADE-TONE-002 — The shoulder on lanes, and on the largest channel, keeps hue

- **Statement:** On 4,003 values the lane shoulder `kneeShoulderX8` (through `kneeShoulderRow`) is the exact curve within `4e-7` and the scalar within `4e-7`, with `0` and the knee unchanged and `200` at most 1; on 1,001 colours `kneeMaxChannel` maps the largest channel through the curve (within `1.2e-6`) and scales the colour so the ratios between channels are kept (`1.2e-7`, measured `5.4e-8`: two f32 roundings of `r s` and `g s`); a black pixel stays black; the lane colour form equals the scalar within a relative `2e-5` (the Newton reciprocal); a colour below the knee is unchanged; a short plane writes nothing.
- **Domain:** channels `>= 0`.
- **Contract:** `4e-7` absolute for the shoulder, `2e-5` relative for the lane scale.
- **Level:** Tested
- **Check:** `checkToneShoulder`, `checkToneMaxChannel`.

### SHADE-TONE-003 — The tabulated shoulder is within its interpolation error

- **Statement:** `kneeTable(4096, 40, 0.6)` has 4,097 entries, `0` first and `1` last (1 ulp); `kneeApplyTable` (and `kneeApplyTableRow` on both backends) is the exact curve within `3.5e-5` (the bound `max |T''| step^2 / 8 = 2.5 * (40 / 4096)^2 / 8 = 3.1e-5`), the two backends agree within `1e-6`; a value above the range reads the last entry, a negative or NaN one the first; a short table or plane writes nothing.
- **Domain:** a table made by `kneeTable(tn, maxValue, …)`, `tn >= 1`.
- **Contract:** `max |T''| step^2 / 8`.
- **Level:** Tested
- **Check:** `checkToneTable`.

### SHADE-TONE-004 — The ACES fits are the published arithmetic

- **Statement:** The Narkowicz fit is `x (2.51 x + 0.03) / (x (2.43 x + 0.59) + 0.14)` clamped to `[0, 1]` within `4e-7` over 4,000 values of `[0, 12]` (scalar) and `1e-5` (lanes), never decreasing, 0 at 0 and 1 at `1000`; the Hill fit (input matrix, rational RRT and ODT, output matrix, clamp) is the f64 evaluation of the same arithmetic within `1e-5` (scalar) and `2e-5` (lanes) over 2,003 colours in `[0, 8]`, always within `[0, 1]`, black maps to at most `1e-3`; the lane colour form equals the scalar within `2e-5`; a NaN channel makes the whole colour NaN at every position of a row of nine, on both backends (the lane clamp would answer 0).
- **Domain:** channels `>= 0`.
- **Contract:** 8 ulp scalar; `2e-5` lanes (the Newton reciprocal).
- **Level:** Tested
- **Check:** `checkToneAces`.

### SHADE-TONE-005 — Reinhard, luminance and exposure

- **Statement:** `reinhard(1) = 0.5` and `reinhard(0) = 0` exactly; `reinhardExtended(4, 4) = 1` within 2 ulp, never above 1; the lane `reinhardX8` is within `1e-5` relative; `luminance(1, 1, 1) = 1` within 2 ulp, `luminance(1, 0, 0) = 0.2126`; `luminanceX8` and `luminanceRow` equal the scalar within 2 ulp / `1e-6`; the exposure of a scene whose mean log2 luminance is `log2(0.18)` is 1 (8 ulp), and one stop brighter halves it.
- **Domain:** `x >= 0`, `white > 0`.
- **Contract:** 2 ulp scalar, `1e-5` relative lanes.
- **Level:** Tested
- **Check:** `checkToneReinhard`.

### SHADE-TONE-006 — The sRGB encode on lanes is within `6e-7` of `Srgb32::fromLinear`

- **Statement:** Over 4,000 values of `[0, 1]`, `srgbEncodeX8` is `Srgb32::fromLinear` within `6e-7`; `0` stays `0`, `1` stays `1` (8 ulp), the linear segment `12.92 l` is exact (`0.001` gives `0.01292`), a value above 1 is clamped to 1 and a negative one to 0; `0.5` encodes to `0.73535698` within `6e-7`; `srgbEncodeRow` on both backends agree within `6e-7`; a NaN input is a NaN output at every position of a row of nine (lanes and tail alike); a short output writes nothing.
- **Domain:** any finite lane (clamped to `[0, 1]`).
- **Contract:** `6e-7` absolute (measured; the polynomials' `3e-7` through the power `1 / 2.4`).
- **Level:** Empirical and Tested
- **Check:** `checkToneSrgb`.

### NUM-VAR-001 — Welford's variance in f32 does not cancel where `E[x^2] - E[x]^2` does

- **Statement:** On 20,000 values `10000 + u`, `|u| <= 1`, the f32 Welford variance is within a relative `2e-3` of the two-pass f64 variance of the same values, while the naive running `E[x^2] - E[x]^2` in f32 is wrong by at least 100 % (the answer is noise of the size of an ulp of `1e8`); around zero Welford is within `5e-5`; one value has variance 0, none a NaN, `1` and `3` have variance `1`, sample variance `2` and mean `2`, the sample variance of none or one value is a NaN (for none it was `-0`); a NaN poisons the mean; merging three parts (Chan) gives the whole within `3e-3` (mean within `0.01`), merging an empty accumulator changes nothing and merging into an empty one copies.
- **Domain:** finite values.
- **Contract:** relative `2e-3` at a luminance of 10,000 with a spread of one (the error is second order in the f32 error of the mean).
- **Level:** Empirical and Tested
- **Check:** `checkVarianceWelford`, `checkVarianceMerge`.

### NUM-VAR-002 — The exponential moving variance is West's recurrence and does not cancel

- **Statement:** For blend factors `0.1`, `0.02` and `0.5` on 5,000 values `10000 + u`, `Ewma::update` gives the variance of the same recurrence in f64 within `1e-2` relative, where the naive form from the exponential means of `x` and `x^2` is wrong by at least 100 %; with factor 1 the variance is exactly 0; `updateRow` equals `update` per element; a short array writes nothing.
- **Domain:** `alpha` in `(0, 1]`.
- **Contract:** relative `1e-2` at a luminance of 10,000 (the f32 mean has an ulp of `1e-3`, which is a few parts in `1e-3` of a deviation of one).
- **Level:** Empirical and Tested
- **Check:** `checkVarianceEwma`.

### NUM-VAR-003 — The scalar log2 sum of the exposure meter

- **Statement:** `ExposureMeter::sumLog2` over `n` values (sizes 0 to 58,000) is the f64 sum of `log2` within `1.2e-6` per term (an array shorter than `n`, or `n <= 0`, gives 0, as the lane form does); a value at or below the smallest normal float counts as `-126` (40 zeros give `-5040`).
- **Domain:** `values.length >= n`.
- **Contract:** `3e-7` per term plus half an ulp of each logarithm.
- **Level:** Tested
- **Check:** `checkVarianceMeter`.

### NUM-VAR-004 — The eight-lane log2 sum equals the scalar one and the f64 sum

- **Statement:** `ExposureMeter::sumLog2X8` over `n` values (sizes 0, 1, 7, 31, 32, 33, 100, 1,000, 58,000) is the f64 sum within `1.2e-6` per term and the scalar `sumLog2` within `1.2e-6` per term; 40 zeros give `-5040`; an empty array or one shorter than `n` gives 0; 64 powers of two give the exact sum of their exponents.
- **Domain:** `n >= 0`, `values.length >= n`.
- **Contract:** about `1e-6` per term (the polynomial's `3e-7`, half an ulp of each logarithm, and f32 partial sums of at most 2,048 terms).
- **Level:** Empirical and Tested
- **Check:** `checkVarianceMeter`.
