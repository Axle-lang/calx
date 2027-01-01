# Properties of the wide-lane forms: sixteen f32 lanes, four f64 lanes, the f64 row kernels

The properties of `FastLanes32X16`, `Pure32X16`, `HashX16`, `Noise32X16`, `Pack32X16`, `ArrayOps32X16` (sixteen lanes), of
`ArrayOps64` and `Pure64X4` (four f64 lanes) and of `Blas64` (the `f64x4` row kernels behind `Matrix.mulVec`, `LuDecomposition` and
`Cholesky`). The format is explained in [README](README.md). The shapes themselves, and what each of them supports on Axle 0.23.0, are in
[ADR 0008](../decisions/0008-lane-types.md).

Checks are in `tests/src/numerics/wide16_suite.axle` (each sixteen-lane form against its eight-lane twin and the scalar one, on random and on special
lanes) and `tests/src/numerics/lanes64_suite.axle` (each f64 kernel against its scalar loop at every length from 0 to 40 and against `Pure64` lane by lane).

### LANES-X16-001 — `FastLanes32X16` gives, lane for lane, what `FastLanes32` gives

- **Statement:** For `exp2`, `log2`, `rsqrtFast`, `rcpFast` and `floorFast`, each of the sixteen lanes equals the eight-lane result for the same element (within one ulp; `floorFast` exactly), over 1,024 random elements.
- **Contract:** 1 ulp of the eight-lane form; the same error bounds as `NUM-LANES-001` .. `NUM-LANES-004`.
- **Level:** Tested. The sixteen-lane source is the eight-lane source with the widths changed; the one-ulp allowance is for a target on which the compiler fuses a multiply and an add differently at the two widths (none on the default target).
- **Check:** `checkWide16Lanes`.

### LANES-X16-002 — `Pure32X16` gives, lane for lane, what `Pure32` gives

- **Statement:** `exp2X16`, `expX16`, `log2X16`, `lnX16`, `powX16` and `sqrtX16` agree with the eight-lane forms within one ulp on 1,024 random elements each.
- **Contract:** As `NUM-PURE-012`, per lane.
- **Level:** Tested.
- **Check:** `checkWide16Pure`.

### LANES-X16-003 — A special lane gives the same bits at sixteen lanes as at eight

- **Statement:** NaN, `±inf`, `±0`, a negative, a subnormal, a saturating lane in every position of a block: the sixteen-lane answer equals the eight-lane answer bit for bit, for `exp2`, `exp`, `log2` and `sqrt`.
- **Contract:** Exact.
- **Level:** Tested.
- **Check:** `checkWide16Special`.

### LANES-X16-004 — `HashX16` is bit-identical to the scalar hash

- **Statement:** `hash2X16`, `hash3X16` and `lowbias32X16` equal `Hash::hash2i32`, `hash3i32` and `lowbias32` for each of 512 random keys; `unitX16` stays in `[0, 1)` and `signedUnitX16` in `[-1, 1)`.
- **Contract:** Exact.
- **Level:** Tested.
- **Check:** `checkWide16Hash`.

### LANES-X16-005 — `Noise32X16` equals `Noise32` lane for lane

- **Statement:** `perlin2X16`, `perlin3X16`, `value2X16` and `fbmPerlin3X16` agree with the eight-lane forms (within 2 ulp, 4 for the fractal sum) and `perlin3X16` with the scalar `perlin3` (within 4 ulp) over 512 random points.
- **Contract:** As `NOISE-N32-*`.
- **Level:** Tested.
- **Check:** `checkWide16Noise`.

### LANES-X16-006 — `ArrayOps32X16` sums and dots within the reassociation bound

- **Statement:** `dot`, `sum`, `axpy` and `sumFinite` on sixteen lanes agree with the scalar loop to `n * eps * sum(|terms|)` at every length from 0 to 40 (`axpy` exactly up to fusion); an array shorter than `n` gives zero or writes nothing.
- **Contract:** `n * eps * sum(|terms|)`.
- **Level:** Tested.
- **Check:** `checkWide16Arrays`.

### LANES-X16-007 — `Pack32X16` packs and unpacks like `Pack32`

- **Statement:** `packRgb8X16` and `unpackRgb8X16` equal the eight-lane forms, on 512 random pixels with channels from -0.5 to 1.5 (out-of-range channels saturate).
- **Contract:** Exact.
- **Level:** Tested.
- **Check:** `checkWide16Pack`.

### LANES-F64-001 — `ArrayOps64::dot` and `sum` agree with the scalar loop within the reassociation bound

- **Statement:** At every length from 0 to 40 the four-lane `dot` and `sum` differ from the scalar loop by at most `(n + 1) eps sum(|terms|)`.
- **Contract:** `n * eps * sum(|terms|)`.
- **Level:** Tested.
- **Check:** `checkL64Arrays`.

### LANES-F64-002 — `ArrayOps64::scale` and `axpy` agree with the scalar loop

- **Statement:** `scale` exactly, `axpy` within one ulp (a fused multiply-add may differ from the two roundings on a target that fuses), at every length from 0 to 40; the element at `n` is not written.
- **Contract:** Exact / 1 ulp.
- **Level:** Tested.
- **Check:** `checkL64Arrays`.

### LANES-F64-003 — `ArrayOps64::clamp` limits and leaves a NaN alone

- **Statement:** Each output equals the scalar clamp and lies in `[lo, hi]`; a NaN stays a NaN at every position of a block; `±inf` go to the bounds.
- **Contract:** Exact.
- **Level:** Tested.
- **Check:** `checkL64Arrays`, `checkL64Edges`.

### LANES-F64-004 — `ArrayOps64::countLess` counts strictly below the threshold

- **Statement:** The count equals the scalar count at every length from 0 to 40; a NaN is not below anything; `-inf` is.
- **Contract:** Exact.
- **Level:** Tested.
- **Check:** `checkL64Arrays`, `checkL64Edges`.

### LANES-F64-005 — `ArrayOps64::sumFinite` skips NaN and infinities

- **Statement:** With a NaN, `+inf` and `-inf` in any position of 24 elements the finite sum is exactly the sum of the others, on both backends; at every length the vector sum agrees with the scalar one within the reassociation bound.
- **Contract:** Exact for the skipping; `n * eps * sum(|terms|)` for the order.
- **Level:** Tested.
- **Check:** `checkL64Arrays`, `checkL64Edges`.

### LANES-F64-006 — An `ArrayOps64` kernel with an array shorter than `n` writes nothing

- **Statement:** `scale` writes nothing and answers `false`, `dot`, `sum` and `countLess` answer zero.
- **Contract:** Exact.
- **Level:** Tested.
- **Check:** `checkL64Edges`.

### LANES-F64-007 — `Pure64X4::exp2X4` and `expX4` equal `Pure64` lane by lane

- **Statement:** Over 2,048 random arguments each, within one ulp of `Pure64::exp2` and `Pure64::exp` (identical on the default target); `exp2` of an integer lane is the power of two itself; a block with a lane outside the fast domain (NaN, infinity, overflow, underflow, subnormal) returns the scalar answer in every lane, bit for bit.
- **Domain:** every f64 (the fast path covers `|x| < 1000` for `exp2` and `|x| < 700` for `exp`).
- **Contract:** As `NUM-PURE-001` and `NUM-PURE-002`.
- **Level:** Tested.
- **Check:** `checkL64Exp`, `checkL64Special`.

### LANES-F64-008 — `Pure64X4::log2X4` and `lnX4` equal `Pure64` lane by lane

- **Statement:** Over 2,048 random positive normal arguments from `1e-300` to `1e300`, within one ulp of `Pure64::log2` and `Pure64::ln`; `log2(2^k) = k` exactly for every power of two in the normal range; a block with a zero, negative, NaN, infinite or subnormal lane returns the scalar answer in every lane.
- **Contract:** As `NUM-PURE-004`.
- **Level:** Tested.
- **Check:** `checkL64Log`, `checkL64Special`.

### LANES-F64-009 — `Pure64X4::powX4` equals `Pure64::pow` lane by lane

- **Statement:** Over 2,048 random `x` in `[0.001, 100]` and `y` in `[-30, 30]`, within one ulp of `Pure64::pow`; a block with any lane outside the fast domain (non-positive or non-finite `x`, non-finite `y`, a result beyond `2^±1000`) returns the scalar answer in every lane.
- **Contract:** As `NUM-PURE-006`.
- **Level:** Tested.
- **Check:** `checkL64Pow`, `checkL64Special`.

### LANES-F64-010 — `Blas64::axpyAt` adds a multiple of one window to another

- **Statement:** For every length from 0 to 69, with the two windows at different offsets, each element equals the scalar update within one ulp and no element outside the window changes; two rows of one array (as an LU update) work; a window outside its array does nothing.
- **Contract:** 1 ulp per element.
- **Level:** Tested.
- **Check:** `checkL64Blas`.

### LANES-F64-011 — `Blas64::dotAt` is a dot product to the reassociation bound

- **Statement:** For every length from 0 to 69 and offsets into both arrays, the result differs from a running sum by at most `(n + 1) eps sum(|terms|)`; a window outside its array answers zero.
- **Contract:** `n * eps * sum(|terms|)`.
- **Level:** Tested.
- **Check:** `checkL64Blas`.

### LANES-F64-012 — The solvers on the row kernels still solve

- **Statement:** For symmetric positive-definite matrices of order 1 to 69: `Matrix::mulVec` agrees with the plain loop to the reassociation bound, and the LU and Cholesky solutions of `A x = A x0` are within `1e-9` of `x0`.
- **Contract:** `1e-9` absolute on well-conditioned systems.
- **Level:** Tested.
- **Check:** `checkL64Solvers`.

## Properties — exact lane operations, inverse trigonometry rows, sRGB rows, division by constants, large-argument sine

`LaneMath32`, `LaneMath32X16`, `LaneMath64` (the float operations the lane types lack, exact), `FastMath32B` and `FastArray32B` (`acos`, `asin`, `atan` on eight lanes and over arrays),
`SrgbRows32` (sRGB encode and decode of rows), `DivConst` (division by a precomputed multiplier, scalar and lanes), `PureTrigBig64` and `PureTrigBig32` (deterministic sine and cosine up to the
largest finite argument). Format: [README](README.md).

Checks are in `tests/src/numerics/lanemath_suite.axle`, `fastmath_b_suite.axle`, `srgbrows_suite.axle`, `puretrigbig_suite.axle` and `tests/src/scalar/divconst_suite.axle`. Every reference is outside the
function under test: the scalar library or platform function for the lane operations, the f64 platform functions for the inverse trigonometry, `Srgb32::encodeByte` for the bytes, the native `/` for the
quotients, mpmath at 1600 bits (a script that is not part of the repository; its output is committed as data) for the large-argument sine.

---

### NUM-LANEMATH-001 — `abs`, `neg`, `copySign`, `isNan`, `isFinite` on lanes are the scalar operations, bit for bit

- **Statement:** For every float lane (any bit pattern, both zeros, subnormals, infinities, NaN, magnitudes at and above `2^23`), `abs` clears the sign bit, `neg` flips it (so `-0` and `+0` swap, a NaN keeps its payload), `copySign(m, s)` is `Bits32::copySign` (the payload and sign of a NaN included), and `isNan`, `isFinite` give the mask of the scalar predicate. 1,572,864 draws per operation per shape, plus every pair of 26 special values.
- **Domain:** every float.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLm8`, `checkLm16`, `checkLm64`.

### NUM-LANEMATH-002 — `min`, `max`, `clamp`, `clampNumber`, `signum`, `le`, `ge`, `ne` on lanes are the scalar functions

- **Statement:** `min` and `max` are `F32::min` and `F32::max` (IEEE 754-2019 `minimum` and `maximum`: a NaN in either argument gives a NaN, `-0` is below `+0`); `minFast` and `maxFast` answer the second argument where either is a NaN. `clamp` is `F32::clamp` (a NaN in any argument gives a NaN), `clampNumber` is `F32::clampNumber` (a NaN `x` gives `lo`), `signum` is `F32::sign`, and `le`, `ge`, `ne` are the masks of the scalar comparisons (false for a NaN except `ne`). Same draws as above.
- **Domain:** every float; `clamp` with `lo <= hi` or a NaN bound.
- **Contract:** Exact (any NaN stands for a NaN: the payload of a computed NaN is not specified).
- **Level:** Tested
- **Check:** `checkLm8`, `checkLm16`, `checkLm64`.

### NUM-LANEMATH-003 — `floor`, `ceil`, `trunc`, `round`, `roundEven` on lanes are exact for every float

- **Statement:** `floor`, `ceil`, `trunc` are the platform functions, `round` is `F32::roundHalfAway` (ties away from zero; `0.49999997` rounds to `0`), `roundEven` is `F32::roundHalfEven`, for every float: a magnitude of `2^23` (`2^52` for `f64`) and above, an infinity and a NaN come back unchanged, the sign of a zero result follows the argument (`ceil(-0.3)` is `-0`, `floor(-0)` is `-0`). Same draws as above, with the binades around the limit of the rounding trick and every integer and half of up to `2^22` with its neighbours.
- **Domain:** every float.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLm8`, `checkLm16`, `checkLm64`.

### NUM-LANEMATH-004 — `fract` on lanes is `F32::fract`

- **Statement:** `x - floor(x)` held below one: a NaN or infinity gives a NaN, a magnitude of `2^23` and above gives `+0`, a tiny negative `x` gives the float just below one.
- **Domain:** every float.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLm8`, `checkLm16`, `checkLm64`.

### NUM-FASTMATHB-001 — `FastMath32B::sqrtBlock` is the square root

- **Statement:** For `y` from `0` to `1e30` (log-spaced draws over 120 binades and a grid of `[0, 2]`, 800,000 lanes), the result is within 1 ulp of the correctly rounded `sqrt`; it is the hardware root, and 0 ulp is measured. Zero gives exactly zero.
- **Domain:** `0 <= y <= 1e30`.
- **Contract:** Bounded error, 1 ulp.
- **Level:** Empirical
- **Check:** `checkFbSqrt`.

### NUM-FASTMATHB-002 — `FastMath32B::atanBlock` is the scalar `atanFast` on eight lanes

- **Statement:** Over 800,000 lanes (a grid of `[-8, 8]`, and draws over 60 binades): at most 2 ulp from the f64 `atan` (bound asserted 3), an absolute error of at most `1.63e-7` (asserted `2e-7`), and at most 0 ulp from `FastMath32::atanFast` (asserted 1, the compiler's fusing). `±0` keep their sign, `±inf` give `±PI/2`, a NaN gives a NaN; no lane falls back.
- **Domain:** every float.
- **Contract:** Bounded error, `2e-7` absolute.
- **Level:** Empirical
- **Check:** `checkFbAtan`.

### NUM-FASTMATHB-003 — `FastMath32B::acosBlock` has the error of `acosFast`

- **Statement:** Over 1,200,000 lanes of `[-1, 1]` (a grid, random draws, and 400,000 within `2^-24` of `±1` or of `0`): an absolute error of at most `4.34e-7` (the bound of `acosFast` is `6e-7`, asserted), at most 3 ulp from the f64 `acos` where the result is at least `0.01` (asserted 4), at most 2 ulp from `FastMath32::acosFast`. `acos(1)` is exactly `0`.
- **Domain:** `-1 <= x <= 1`.
- **Contract:** Bounded error, `6e-7` absolute.
- **Level:** Empirical
- **Check:** `checkFbAcosAsin`.

### NUM-FASTMATHB-004 — `FastMath32B::asinBlock` has the error of `asinFast`

- **Statement:** Same lanes: an absolute error of at most `2.01e-7` (asserted `6e-7`), at most 3 ulp from the f64 `asin` over all of them (asserted 4), at most 2 ulp from `FastMath32::asinFast`; odd bit for bit over 400,000 draws; `asin(-0)` keeps its sign.
- **Domain:** `-1 <= x <= 1`.
- **Contract:** Bounded error, `6e-7` absolute.
- **Level:** Empirical
- **Check:** `checkFbAcosAsin`.

### SIMD-FASTMATHB-001 — `FastArray32B::acos`, `asin` and `atan` agree with the scalar functions at every length

- **Statement:** For every length 0 to 40 (every remainder modulo 8), with and without lanes outside `[-1, 1]` (1.5, -2, NaN, inf, 1.0000001), at both backends: the `Scalar` backend equals `FastMath32::acosFast` / `asinFast` / `atanFast` bit for bit, `Wide8` is within 4 ulp (a block with an out-of-domain lane goes to the scalar function), a sentinel after the count is untouched, and an array shorter than `n` is refused whole. The three sheets share the check: the ID `SIMD-FASTMATHB-001` is `acos`, `-002` is `asin`, `-003` is `atan`.
- **Domain:** any array.
- **Contract:** As the scalar function, within 4 ulp.
- **Level:** Tested
- **Check:** `checkFbKernels`.

### SIMD-FASTMATHB-002 — `FastArray32B::asin`

- **Statement:** See `SIMD-FASTMATHB-001`.
- **Domain:** any array.
- **Contract:** As the scalar function, within 4 ulp.
- **Level:** Tested
- **Check:** `checkFbKernels`.

### SIMD-FASTMATHB-003 — `FastArray32B::atan`

- **Statement:** See `SIMD-FASTMATHB-001`.
- **Domain:** any array.
- **Contract:** As the scalar function, within 4 ulp.
- **Level:** Tested
- **Check:** `checkFbKernels`.

### NUM-SRGBROWS-001 — `encodeRow` is within one code of `Srgb32::encodeByte`

- **Statement:** Over 3,000,000 draws (uniform, log-spaced small, negative, above one, NaN and infinities) at both backends: the byte differs from `Srgb32::encodeByte` by at most 1, and equals it on 5,901,904 of 6,000,000 elements (98.4 percent). A NaN or a value at or below zero gives `0`, one or above gives `255`. The two backends give the same bytes (the index arithmetic is `@float(strict)`). Decoding a byte and encoding it again is that byte. A table with fewer than 4096 entries or an array shorter than `n` writes nothing.
- **Domain:** every float.
- **Contract:** Bounded error, 1 code.
- **Level:** Empirical
- **Check:** `checkSrEncodeFast`, `checkSrEdges`.

### NUM-SRGBROWS-002 — `encodeRowExact` is `Srgb32::encodeByte`

- **Statement:** Equal on 17,464,807 floats (a stride of 61 bit patterns through all of `[0, 1]`), on the 64 floats below and 96 above each of the 255 byte thresholds, on 3,000,000 draws of every kind and on every `i / 4095`, at both backends. `bounds()` is strictly increasing, each entry reaches its byte and the float below it does not.
- **Domain:** every float.
- **Contract:** Exact (to `encodeByte`; the thresholds are found by bisection on `encodeByte`, so a platform `pow` that is not monotone could break it, none did).
- **Level:** Tested
- **Check:** `checkSrBounds`, `checkSrEncodeExact`.

### NUM-SRGBROWS-003 — `decodeRow` is `Srgb32::decodeTable`

- **Statement:** Every byte through both backends gives the table entry bit for bit, every length 0 to 40 with a sentinel, a short table or array refused; the table is within 8 ulp of `Srgb32::toLinear`.
- **Domain:** any byte row.
- **Contract:** Exact (to the table).
- **Level:** Tested
- **Check:** `checkSrDecode`.

### NUM-SRGBROWS-004 — the RGBA row forms are the channels

- **Statement:** `encodeRgba` packs red, green, blue by the table (equal to `encodeRow`) and alpha as `round(clamp(a) * 255)` (within 1 of the f64 value), `r | g << 8 | b << 16 | a << 24`; `decodeRgba` gives `table[byte]` for the colours and `a / 255` for alpha, bit for bit; every length 0 to 40 at both backends with sentinels; the 256 grey-alpha pixels survive a decode and an encode.
- **Domain:** any pixel row.
- **Contract:** As the channels.
- **Level:** Tested
- **Check:** `checkSrRgba`.

### NUM-DIVCONST-001 — `DivConst::divU32` and `remU32` are `/` and `%`

- **Statement:** Equal to the native operators for every divisor `1..65535` against 64 edge numerators each (multiples of the divisor and their neighbours, the largest multiples below `2^31` and `2^32`, `0`, `MAX`, random), for every power of two and its neighbours up to `2^32`, for `MAX`, `MAX - 1`, `MAX - 2`, for every numerator below `2^18` with the divisors `1..64`, for every `x` in `0..65025` by 255, and for 10,240,000 random pairs with the divisor spread over all 32 binades. `makeU32Checked(0)` is `null`; `makeU32(0)` is the divisor 1.
- **Domain:** `d >= 1`, any `u32` numerator.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkDcU32Small`, `checkDcU32Special`, `checkDcU32Random`, `checkDcEdges`.

### NUM-DIVCONST-002 — `divU32X8`, `remU32X8` and `divRowU32` are the scalar quotient on eight lanes

- **Statement:** The same numerators and divisors as `NUM-DIVCONST-001`, every lane equal to the native quotient and remainder; the row kernel at every length 0 to 40 with a sentinel and a short array refused.
- **Domain:** `d >= 1`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkDcU32Small`, `checkDcU32Random`, `checkDcEdges`.

### NUM-DIVCONST-003 — `DivConst::divI32` and `remI32` are `/` and `%` (truncating), except `MIN / -1`

- **Statement:** Equal to the native operators for every divisor `-65535..-1` and `1..65535` against 64 edge numerators each, for every power of two and its neighbours of both signs, `MIN`, `MIN + 1`, `MAX`, a few primes, every numerator in `[-2^17, 2^17)` with the divisors `-64..64`, and 10,240,000 random pairs. `MIN / -1`, on which the language stops, answers `MIN` (wrapping negation); `MIN / MIN` is 1 and `MAX / MIN` is 0. `makeI32Checked(0)` is `null`.
- **Domain:** `d != 0`, any `i32` numerator.
- **Contract:** Exact, except the one pair `MIN / -1`.
- **Level:** Tested
- **Check:** `checkDcI32Small`, `checkDcI32Special`, `checkDcI32Random`, `checkDcEdges`.

### NUM-DIVCONST-004 — `divI32X8`, `remI32X8` and `divRowI32` are the scalar quotient on eight lanes

- **Statement:** As `NUM-DIVCONST-002`, signed.
- **Domain:** `d != 0`.
- **Contract:** Exact, except `MIN / -1` (answers `MIN`).
- **Level:** Tested
- **Check:** `checkDcI32Small`, `checkDcI32Random`, `checkDcEdges`.

### NUM-PURETRIGBIG-001 — `PureTrigBig64::sin` and `cos` are within 2 ulp up to the largest finite f64

- **Statement:** On 1,054 arguments (500 log-uniform up to `1e308`; the f64 nearest to multiples of PI/2 in 33 binades up to `2^970`, whose remainder is as small as `4.7e-19`, with two neighbours each; powers of two and of ten; the largest finite f64; `6381956970095103 * 2^797`; the points next to the switch at `1e6`): at most **1 ulp** from mpmath (asserted 2), sine and cosine. 165 f32 arguments up to `3.4e38`: at most 0 ulp from the f32 rounding of the true value (asserted 1). Up to `1e6` the bits are `PureTrig64`'s (200,000 draws); `sin^2 + cos^2 - 1` is at most `4.4e-16` over 200,000 arguments up to `2^1000`; within 2 ulp of `Trig64`. An infinity or a NaN gives a NaN; `sin(-0)` is `-0`. **The limit reached is every finite f64** (`1.7976931348623157e308`); `PureTrig64` is unchanged and still answers NaN above `1e6`.
- **Domain:** every finite argument.
- **Contract:** Bounded error, 2 ulp (measured 1).
- **Level:** Empirical
- **Check:** `checkPtbGolden`, `checkPtbGolden32`, `checkPtbIdentities`, `checkPtbEdges`.

### NUM-PURETRIGBIG-002 — `PureTrigBig64` is odd and even bit for bit, and `sincos` is `sin` and `cos`

- **Statement:** `sin(-x)` is `-sin(x)` and `cos(-x)` is `cos(x)` in every bit, and `sincos(x)` returns the two values of `sin(x)` and `cos(x)`, for every golden argument and 200,000 random ones.
- **Domain:** every finite argument.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkPtbGolden`, `checkPtbIdentities`.

### NUM-PURETRIGBIG-003 — the bits do not depend on the build target

- **Statement:** A hash of the bits of the sine and cosine of 100,000 arguments over every binade from `2^20` to the top of the range (built from integer arithmetic only) is the same constant at the baseline and at `x86-64-v3`. The reduction is a copy of `TrigReduce64`'s Payne-Hanek written `@float(strict)`, because the library's own may be fused at `x86-64-v3`: with it the two targets gave different hashes.
- **Domain:** the 100,000 arguments.
- **Contract:** Exact (bit patterns).
- **Level:** Tested
- **Check:** `checkPtbChecksum`.

### NUM-LANEMATH-005 — `clampNanHigh` turns a NaN into the upper bound

- **Statement:** On eight, sixteen and four lanes: `lo` below, `hi` above, `x` between, `hi` for a NaN lane.
- **Domain:** `lo <= hi`, neither a NaN.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFndLanes` in `tests/src/numerics/foundations_suite.axle`.

### SIMD-TAIL-001 — a padded tail gives the bits of the lane kernel

- **Statement:** For rows of 0 to 39 elements a kernel run through `LaneTail32::load` / `store` on the last `n % 8` elements gives each element the bits it has in any other position, and writes nothing at or past `n`; missing lanes read `pad`, an index before or after the array too.
- **Domain:** any row.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLaneTail` in `tests/src/geometry/contracts_suite.axle`.
