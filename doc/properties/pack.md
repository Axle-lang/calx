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
