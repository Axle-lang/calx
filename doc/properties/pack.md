# Properties — packing numbers into bytes, half floats, sort keys and exact byte arithmetic

`Pack32`, `SortKey32`, and `Srgb32::encodeTable4096`: unorm and snorm bytes, octahedral normals, half floats, integer logarithms, the float
sort key and its radix sort. f32 and integers. Format: [README](README.md).

Checks are in `tests/src/numerics/pack_suite.axle`, `tests/src/numerics/applied_suite.axle` and `tests/src/simd/sortkey_suite.axle`. The integer
functions are checked **at every input of their domain** where the domain is small enough (the half float at all 65,536 codes and at the
midpoint of every pair of adjacent halves), and against a formula written out independently in the test where it is not.

### PACK-UNORM-001 — `unorm8` rounds to nearest, saturates, and maps a NaN to zero

- **Statement:** `unorm8(x)` is `round(255 x)` (ties to even) clamped to `0..255`; `0` for a NaN, `-inf` and negatives; `255` for `+inf` and values above 1; every code `k` is recovered from `k / 255`; `0.5` is `128`; `0.999` is `255` (truncation gives `254`). The eight-lane `unorm8X8` equals the scalar lane for lane, on ordinary values and on NaN, infinities and out-of-range values.
- **Domain:** every float.
- **Contract:** Within `0.5` of `255 x` plus the f32 rounding of the product (at most `1.5e-5`), over a dense grid of `[0, 1]`.
- **Level:** Tested
- **Check:** `checkPkUnorm`.

### PACK-SNORM-001 — `snorm8` and `snorm16` round to nearest, saturate symmetrically, and map a NaN to zero

- **Statement:** `snorm8(x)` is `round(127 x)` and `snorm16(x)` is `round(32767 x)`, ties to even, clamped to `[-127, 127]` and `[-32767, 32767]` (the code `-128` is never produced); `0` for a NaN; `snorm(-x) = -snorm(x)` for 20,001 values of `[-1, 1]`. `unpackSnorm8(127) = 1`, `unpackSnorm8(-127) = -1`, and `-128` reads as `-1`.
- **Domain:** every float.
- **Contract:** Within `0.5` of the scaled value plus the f32 rounding of the product (`7.6e-6` at 8 bits, `0.002` at 16).
- **Level:** Tested
- **Check:** `checkPkSnorm`.

### PACK-BYTES-001 — Byte unpacking multiplies by `1/255`, and the packed layouts are fixed

- **Statement:** `unpackUnorm8(k)` is within 1 ulp of `k / 255` and `unorm8` of it is `k`, for all 256 codes. `rgb8Pack` is `0x00RRGGBB` and `unorm8x4Pack` is red in the low byte, alpha in the high byte; four random bytes survive `unorm8x4Pack` and `unpackUnorm8x4` (2,000 draws). On eight lanes `rgb8SatX8` is `rgb8Pack` of each lane and `unpackRgb8X8` is `unpackUnorm8` of each byte, bit for bit, on ordinary and special values.
- **Domain:** every float for packing; `0..255` per byte for unpacking.
- **Contract:** Exact for the layouts and the lane equality; 1 ulp for the unpacked float.
- **Level:** Tested
- **Check:** `checkPkBytes`.

### PACK-OCT-001 — The octahedral normal round-trips within a small angle, and the axes are exact

- **Statement:** `octDecode(octEncode(n, scale), scale)` is `n` exactly for the six axis directions at 16 and at 8 bits; a zero or non-finite input is the code `(0, 0)`, which decodes to `+z`; codes stay inside `[-scale, scale]`; the decoded vector has length 1 to `1e-6`; over 20,000 random unit normals the worst angle is under `1e-4` rad (`0.0057` degrees) at 16 bits (measured `6.4e-5` over 200,000) and under `0.02` rad (`1.1` degrees) at 8 bits (measured `1.7e-2`); non-unit vectors are encoded as their direction, also `(3e38, 3e38, 0)` and `(1e-39, 1e-39, 0)` (the vector is first divided by its largest component).
- **Domain:** any non-zero finite vector.
- **Contract:** Angle `1e-4` rad at 16 bits, `0.02` rad at 8.
- **Level:** Empirical (the angle bounds are measured over random normals, with margin) and Tested
- **Check:** `checkPkOct`.

### PACK-F16-001 — `f16BitsToF32` is exact for all 65,536 halves

- **Statement:** For each of the 63,488 finite halves the float equals the value of its fields (`m 2^-24` for a subnormal, `(1 + m / 1024) 2^(e - 15)` otherwise, with the sign, `-0` included) in f64, and `f32ToF16Bits` of it gives the half back; infinities round-trip; each of the 2,046 NaNs converts to a NaN and back to a quiet NaN of the same sign.
- **Domain:** the low 16 bits of the argument.
- **Contract:** Exact.
- **Level:** Tested exhaustively
- **Check:** `checkPkHalfExact`.

### PACK-F16-002 — `f32ToF16Bits` rounds to the nearest half, ties to even

- **Statement:** The midpoint of every pair of adjacent non-negative halves (all 31,743) converts to the even one, for both signs, and the float just below it to the lower half, just above it to the upper; `65520` is infinity and its predecessor `65504`'s code `0x7BFF`; half the smallest subnormal ties to zero (even) and its successor rounds up; `1e-30` is `0` and `-1e-30` is `-0`; infinities and NaN keep their class; and over 150,000 random floats of every exponent from `2^-26` to `2^16` the result is no further from the input than either neighbouring half, and an exact tie is even.
- **Domain:** every float.
- **Contract:** Correctly rounded.
- **Level:** Tested (exhaustively at the midpoints)
- **Check:** `checkPkHalfRounding`.

### PACK-ILOG2-001 — Integer logarithm and mip count

- **Statement:** `ilog2U32(2^k) = k`, `ilog2U32(2^k - 1) = k - 1` and `ilog2U32(2^k + 1) = k` for every `k` that fits, `ilog2U32(0) = -1`, the same at 64 bits; `mipLevels(1024, 1024) = 11`, `mipLevels(1, 1) = 1`, `mipLevels(256, 16) = 9`, `mipLevels(1920, 1080) = 11`, and `0` for a non-positive side; `Addressing32::ilog2` and `mipLevels` are the same functions at 64 bits (one owner: `ilog2(0) = -1`, `mipLevels(0, 0) = 0`, agreeing with these at every size, `SIMD-ADDRESS-004`).
- **Domain:** every `u32` and `u64`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkPkIlog2`.

### NUM-SRGB-004 — The 4096-entry encode table is within one code of `encodeByte`

- **Statement:** `Srgb32::encodeTable4096()` has 4096 entries, `0` first and `255` last, non-decreasing, and `table[round(4095 l)]` is within one code of `encodeByte(l)` for 100,001 values of `l` in `[0, 1]`.
- **Domain:** `l` in `[0, 1]`.
- **Contract:** One code.
- **Level:** Tested
- **Check:** `checkApSrgbTable`.

### SIMD-SORTKEY-001 — The float key orders like the float

- **Statement:** The keys of an increasing list (both infinities, the smallest subnormals, both zeros) strictly increase; `floatKey(+0.0) - floatKey(-0.0) = 1`; a positive NaN is above `+inf`'s key and a negative one below `-inf`'s; `fromKey(floatKey(x))` is `x` bit for bit for 200,000 random bit patterns (NaNs and subnormals included); for 200,000 random pairs of finite floats `a < b` gives `ka < kb`; `floatKeys` is `floatKey` per element.
- **Domain:** every float.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSkKey`.

### SIMD-SORTKEY-002 — Batch squared distances agree on both backends

- **Statement:** `distancesSquared` on `Scalar` and `Wide8` at every count 0 to 40 equals `dx² + dy² + dz²` computed in f64 to 2 ulp, and writes nothing past the count; an output shorter than the count is refused whole.
- **Domain:** finite coordinates of moderate size.
- **Contract:** 2 ulp.
- **Level:** Tested
- **Check:** `checkSkDistances`.

### SIMD-SORTKEY-003 — The radix sort is the stable sort

- **Statement:** `radixSortIndices` gives exactly the permutation of an independent stable merge sort, for sizes 0, 1, 2, 3, 5, 8, 9, 31, 100, 257, 1000 and 4097 and for eight key patterns each: random floats with negatives (and the result is sorted as floats), seven distinct values (ties, so stability decides), keys that differ only in the low 11 bits, only in the high 10 bits, all equal, ascending, descending, and full-range random; four equal keys come out `0, 1, 2, 3`; nothing past `n` is written, and arrays shorter than `n` are left alone.
- **Domain:** any `n` up to `2^31 - 1`.
- **Contract:** Exact; stable.
- **Level:** Tested
- **Check:** `checkSkRadix`.

## Properties — eight-bit colour arithmetic (`Rgba8`, `Rgba8X16`)

Checks are in `tests/src/numerics/rgba8_suite.axle`. Pixels are `0x00RRGGBB` in the blends; the mip downsample reads `RGBA` words with red in the low byte.

### COLOR-DIV255-001 — `div255` and `modulate` are the rounded division by 255, at every input

- **Statement:** `Rgba8::div255(x) = (x + 127) / 255` (integer division) for every `x` in `0..65025` (all 65,026 inputs); `Rgba8::modulate(a, b) = (a * b + 127) / 255` for every pair of bytes (all 65,536 pairs); `modulate(255, b) = b`, `modulate(0, b) = 0` and `modulate(b, 255) = b` for every byte `b`.
- **Domain:** `0 <= x <= 65025` for `div255` (outside it the result is the formula's, not `x / 255`); bytes for `modulate`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRcDiv255`.

### COLOR-LERP-001 — `lerpU8` is the rounded blend of two bytes and exact at both ends

- **Statement:** `Rgba8::lerpU8(a, b, 0) = a` and `lerpU8(a, b, 255) = b` for all 65,536 pairs of bytes; `lerpU8(a, b, t) = (a * (255 - t) + b * t + 127) / 255` for every `t` in `0..255` with `a` a multiple of 5 and `b` a multiple of 7 (more than 100,000 triples).
- **Domain:** bytes `a`, `b`; `t` in `0..255`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRcLerp`.

### COLOR-MIX-001 — `mixPacked` and `mixPackedThirds` are the rounded per-channel mix, with the guards

- **Statement:** For 4,000 random pixel pairs (high bytes set or not) with `num` in `-8..301` and `den` in `-5..294`, `Rgba8::mixPacked(d, s, num, den)` is `d & 0x00FFFFFF` when `den <= 0` or `num <= 0`, `s & 0x00FFFFFF` when `num >= den`, and otherwise `(d (den - num) + s num + den / 2) / den` on each of the three channels. `mixPackedThirds(d, s, c)` equals `(d (3 - c) + s c + 1) / 3` per channel and equals `mixPacked(d, s, c, 3)` for every pair of bytes `(d, s)` (the pixel `d, d, d` against the channels `255 - s`, `s`, `s ^ 90`) and `c` in `{1, 2}`; `c = 0` gives `d` and `c = 3` gives `s` (on `0x123456`, `0x654321`). Past the denominator where the 32-bit products overflow the result is the proportional one: `mixPacked(0x000000, 0xFFFFFF, 10000000, 20000000) = 0x808080`, `(0x000000, 0xFFFFFF, 500000000, 2000000000) = 0x404040`, `(0x102030, 0xF0E0D0, 1000000000, 2000000000) = 0x808080`, `(0xFFFFFF, 0x000000, 2147483646, 2147483647) = 0x000000` and `(0xFFFFFF, 0x000000, 1, 2147483647) = 0xFFFFFF`.
- **Domain:** every `num` and `den`; pixels `0x00RRGGBB` (the high byte is dropped).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRcMix`.

### COLOR-BLEND-001 — the translucent row blends equal the per-channel rounded formula on both backends

- **Statement:** For every row length `n` from 0 to 40, alpha in `{0, 1, 2, 63, 64, 127, 128, 200, 254, 255, -5, 300}` and both backends (`Scalar`, `Wide8`), `Rgba8::blendRow(dst, src, alpha, n)` and `blendSolidRow(dst, color, alpha, n)` give, in every pixel, the channels `(d (255 - a) + s a + 127) / 255` with `a` the alpha clamped to `0..255` (984 combinations, pixels with stray high bytes, the high byte dropped). `alpha = 0` leaves the destination (high byte dropped) and `alpha = 255` gives the source (high byte dropped). A count larger than an array leaves the destination unchanged (`dst[0]` of a 4-word array stays 77 after `blendRow` with `n = 9` and `blendSolidRow` with `n = 9`).
- **Domain:** any `alpha` (clamped); any `n`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRcBlend`.

### COLOR-BLEND-002 — the sixteen-lane blends are `blendPacked` per pixel

- **Statement:** `Rgba8X16::blendRow(dst, src, alpha, n)` and `blendSolidRow(dst, color, alpha, n)` set `dst[i] = Rgba8::blendPacked(dst[i], src[i] or color, alpha)` for the first `n` pixels (alpha clamped to `0..255`, high byte dropped), sixteen pixels per step and the remainder pixel by pixel; nothing is done when `dst` (or `src`) is shorter than `n`. As written in the source, the results are bit-identical to `blendPacked` and to the eight-lane forms. No test calls `Rgba8X16` yet.
- **Domain:** any `alpha`; any `n`.
- **Contract:** Exact (as documented, not yet checked).
- **Level:** Assumed
- **Check:** none (no test cites this ID yet).

### COLOR-FILL-001 — fills and copies write the first `n` words and nothing else

- **Statement:** For every `n` from 0 to 40 and both backends, `fillI32(out, v, n)` and `fillF32(out, 0.25, n)` set the first `n` entries and leave the entry after them untouched; `copyI32` gives `out[i] = src[i]` for the first `n` and `copyNonZeroI32` gives `src[i]` where it is not zero and the old `out[i]` elsewhere (82 runs). A count larger than the arrays does nothing (`small[0]` stays 5 after `fillI32`, `copyI32` and `copyNonZeroI32` with `n = 100` on a 4-word array).
- **Domain:** any `n`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRcFill`.

### COLOR-MIP-001 — the linear-light 2x2 mip downsample keeps greys, averages in linear light and weights by alpha

- **Statement:** For a 2 by 2 image of one grey level `v`, each of the 256 levels, `box2x2LinearU8Exact` returns the same pixel (alpha 255) and `box2x2LinearU8` (table encode) returns channels within one code of `v` and alpha 255. A black and white diagonal 2 by 2 averages to the byte `Srgb32::encodeByte(0.5)` (above 180), not 128. With `alphaWeighted`, an opaque red beside three transparent blues gives red 255, blue 0 and alpha 64 (the alpha is the rounded mean of the four), while the unweighted red is below 255; a weighted table downsample of an image whose alphas are all zero gives alpha 0. On random images of the shapes 16x16, 5x3, 1x1, 1x4, 7x1, 2x2 and 33x18, weighted and not, the table form is within one code of the exact form on each colour channel and has the same alpha, and the word after the output is not written. A destination that is too small is refused whole (a 1-word destination for an 8x8 source keeps its value).
- **Domain:** `src` of `w * h` words, `dst` of `max(w / 2, 1) * max(h / 2, 1)` words, a 256-entry decode table and a 4096-entry encode table.
- **Contract:** Table form within one code of the `pow` form; exact form exact on greys.
- **Level:** Tested
- **Check:** `checkRcMip`.
