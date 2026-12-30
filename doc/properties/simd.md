# Properties — SIMD kernels

`Backend`, `Vec3Soa`, `ArrayOps32`, `Transform32`, `Cull32`. f32. Format: [README](README.md).

Checks are in `tests/src/simd/simd_suite.axle`. The property of a vector kernel is **agreement with its scalar twin** (the
differential test): the vector path is an optimisation of the scalar one and must compute the same thing. For
element-wise kernels that means the same bits up to the compiler's fusing of a multiply and an add; for reductions, the
same value up to the bound that every summation order obeys, since the vector path adds in a different order. The
scalar path is in turn checked against an *independent reference* in the `core` and `geometry` layers, so that the two
backends agreeing is not agreement on a wrong answer. Every length from 0 to 40 is run, covering every remainder
modulo 8, and a sentinel after the last element of each output proves nothing is written past the count.

What is **not** here: AVX2, AVX-512 and NEON backends, and runtime CPU detection. Axle's vector types are portable
shapes and its compiler chooses the instructions; see `src/simd/backend/backend.axle` and LIMITATIONS.md.

---

### SIMD-BACKEND-001 — The backends and their lane counts

- **Statement:** `Scalar` consumes 1 element per step, `Wide8` 8; the recommended backend is `Wide8`; names are `scalar` and `wide8`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSimdBackend`.

### SIMD-LAYOUT-001 — A structure-of-arrays batch holds its vectors

- **Statement:** `fromVectors` copies; `count` and `capacity` are the length; `get` returns the vector.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSimdLayout`.

### SIMD-LAYOUT-002 — `set` and `toVectors` round-trip

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSimdLayout`.

### SIMD-LAYOUT-003 — An empty batch

- **Statement:** Count zero and no vectors.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSimdLayout`.

### SIMD-ARRAY-001 — `dot` agrees across backends to the bound of any summation order

- **Statement:** At every length 0 to 40: the two backends are within `2 n eps sum|a b|`; the scalar one is within that bound of an f64 reference.
- **Contract:** `n eps sum|ab|`.
- **Level:** Derived (the standard bound for summation in any order) and Tested
- **Check:** `checkSimdArrays`.

### SIMD-ARRAY-002 — `sum` agrees across backends to the bound of any summation order

- **Statement:** Within `2 n eps sum|a|`; the vector sum reassociates, so bit-for-bit equality is not promised.
- **Contract:** `n eps sum|a|`.
- **Level:** Tested
- **Check:** `checkSimdArrays`.

### SIMD-ARRAY-003 — `scale` is exact and touches nothing past the count

- **Statement:** The two backends give the same bits; each element is `a[i] * k`; the element after the last is untouched (a sentinel); an array shorter than the count writes nothing.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSimdArrays`.

### SIMD-ARRAY-004 — `axpy` agrees across backends and with `a k + b` to rounding

- **Statement:** At most `4 eps (|a k| + |b|)` apart: a multiply and an add may or may not be fused into one rounding, which is an error relative to the operands, not to a result that may cancel to nearly zero. An array shorter than the count writes nothing.
- **Contract:** `4 eps (|ak| + |b|)`.
- **Level:** Tested
- **Check:** `checkSimdArrays`.

### SIMD-ARRAY-005 — `clamp` is exact, and keeps a NaN

- **Statement:** The two backends give the same bits, equal to `F32::clamp`; every result is within the bounds; a NaN stays a NaN; an array shorter than the count writes nothing.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSimdArrays`.

### SIMD-ARRAY-006 — `countLess` counts the elements below a threshold

- **Statement:** Equal on the two backends and equal to a brute-force count; a NaN is below nothing.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSimdArrays`.

### SIMD-ARRAY-007 — `sumFinite` skips what is not a number

- **Statement:** NaN, +inf and -inf are treated as zero by the validity mask; agrees with the sum of the rest to a tolerance, at every length 0 to 200 (so the 32-wide loop with its four accumulators runs up to six times and the accumulators are combined after it).
- **Contract:** `n eps` scale.
- **Level:** Tested
- **Check:** `checkSimdArrays`.

### SIMD-TRANSFORM-001 — `points` applies the affine map, on both backends

- **Statement:** At every length 0 to 40, against `Mat4f::transformPoint` of each element: within 2 ulp; the element after the last is untouched.
- **Contract:** 2 ulp (fusing of a multiply and an add).
- **Level:** Tested against the core layer
- **Check:** `checkSimdTransform`.

### SIMD-TRANSFORM-002 — `pointsDivided` projects, on both backends

- **Statement:** Against `Mat4f::transformPointDivided`, to a relative `1e-5`.
- **Contract:** Relative `1e-5`.
- **Level:** Tested
- **Check:** `checkSimdTransform`.

### SIMD-TRANSFORM-003 — `directions` ignores the translation

- **Statement:** Against `Mat4f::transformDirection`: within 2 ulp.
- **Contract:** 2 ulp.
- **Level:** Tested
- **Check:** `checkSimdTransform`.

### SIMD-TRANSFORM-004 — `normalize` gives unit vectors in the direction of the exact normalisation

- **Statement:** Length within `8e-7` of 1 and each component within `8e-7` of `Vec3f::normalizeOrZero`'s; the two backends agree to the same bound.
- **Contract:** `8e-7` absolute (the fast inverse square root's `1.5e-7` plus roundings).
- **Level:** Empirical (the bound is that of `Reciprocal32::rsqrtRefined`) and Tested
- **Check:** `checkSimdNormalize`.

### SIMD-TRANSFORM-005 — `normalize` of special vectors

- **Statement:** A zero vector, NaN and infinity give the zero vector; a vector of `1e-25` (whose square underflows) and one of `1e25` (whose square overflows) are normalised correctly, by the robust path.
- **Contract:** Exact for the zero cases; 4 ulp for the extreme ones.
- **Level:** Tested; the underflow of the tiny vector was a defect this check found (a squared length of zero was read as a zero vector)
- **Check:** `checkSimdNormalize`.

### SIMD-CULL-001 — The two backends cull the same spheres

- **Statement:** At sizes 0, 1, 5, 7, 8, 9, 15, 16, 17, 23, 31, 40 and 333, the `visible` arrays are identical and nothing past the count is written.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSimdCull`.

### SIMD-CULL-002 — A sphere is visible exactly when the frustum does not classify it `Outside`

- **Statement:** Per sphere, against `Frustumf::classifySphere`.
- **Contract:** Exact.
- **Level:** Tested against the geometry layer
- **Check:** `checkSimdCull`.

### SIMD-CULL-003 — The test is not trivial

- **Statement:** Of 400 spheres, some are visible and some culled, so agreement is not agreement on a constant.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSimdCull`.

### SIMD-AOSOA-001 — The blocked layout stores and returns what it was given

- **Statement:** `Vec3Aosoa8::fromVectors` then `toVectors` is the identity at every length 0 to 17 and 100; the floats are where the layout says (lane `i % 8` of block `i / 8`, y eight floats on, z sixteen); the padding of the last block is zero; `capacity` is a multiple of eight and `blocks()` is `ceil(count / 8)`.
- **Domain:** any length.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAoLayout`.

### SIMD-AOSOA-002 — The blocked transform agrees with the structure-of-arrays transform

- **Statement:** `Aosoa32::points` on both backends equals `Transform32::points` on the same points to 2e-4 (the sum of the three component differences; terms of size about 100), at every length 0 to 40, 255, 1000 and 4097, and the output count is the input's; the two backends equal each other to 1e-4: bit for bit at the baseline, a few ulp at `x86-64-v3` where the vector path is fused (233 of 1,000 points differ in the last bit there).
- **Domain:** any length.
- **Contract:** A few ulp of the largest term.
- **Level:** Tested
- **Check:** `checkAoTransform`.

### SIMD-FASTMATH-001 — The array exp, exp2 and log2 kernels agree with the scalar functions

- **Statement:** `FastArray32::exp2`, `exp` and `log2` on eight lanes are within 2 ulp of `FastMath32` at every length 0 to 40, 255, 1000 and 10007; a block with a lane outside the domain (a NaN, an infinity, **a subnormal anywhere up to the largest one, `bits 0x7FFFFF` and the 1000 below it** (the block formula read those with a wrong exponent and was 80 ulp off), a non-positive `log2` argument, an overflow) is the scalar function bit for bit; only the first `n` outputs are written, and an array shorter than `n` is refused whole (nothing written).
- **Domain:** any f32 array.
- **Contract:** Within 2 ulp of the scalar.
- **Level:** Tested
- **Check:** `checkFmArrays`, `checkFmArraysEdges`.

### SIMD-FASTMATH-002 — `FastArray32::powScalar` has the error bound of `powFast`

- **Statement:** For one exponent and an array of bases the relative error is inside `3e-7 + 2.5e-7 |y log2 x|` (a shininess of 24 on cosines in `[0.05, 1]`), and a block with a lane outside the domain (a subnormal base included) is `powFast` bit for bit; arrays shorter than `n` are refused whole.
- **Domain:** positive finite bases and a finite exponent; elsewhere the scalar.
- **Contract:** As `NUM-FASTMATH-004`.
- **Level:** Tested
- **Check:** `checkFmArrays`.

### SIMD-SIZE-001 — A batch kernel refuses an undersized output whole

- **Statement:** `Transform32::points`, `pointsDivided`, `directions`, `normalize` and `Aosoa32::points`, given an output with less room than the input needs, write nothing and set the output `count` to 0; `Cull32::spheres`, given a `radii` or a `visible` shorter than the batch, writes nothing. On both backends.
- **Contract:** Exact (no partial write).
- **Level:** Tested
- **Check:** `checkSimdSizes`, `checkAoSizes`.

## Properties — kernels of a fast block-transform image encoder

Colour conversion, chroma downsampling, the 8x8 integer and float DCT, 16-bit quantisation with the zig-zag fused, optimal Huffman tables, the lane half of a block coder
with a symbol counter and restart bands, and image metrics (squared error, PSNR, SSIM). Format: [README](README.md).

Checks are in `tests/src/simd/ycc8_suite.axle`, `chroma8_suite.axle`, `dct8_suite.axle`, `quant16_suite.axle`, `huffgen_suite.axle`, `entropyscan_suite.axle` and
`imagemetrics32_suite.axle`. Every integer kernel is compared with a scalar oracle **copied into the test** from the block-transform image encoder programme (a test cannot import a programme): the reference source's
fixed-point conversion, the reference source's averaging with its dithered bias, the reference source's the reference routine, the reference source's `compute_reciprocal` and quantiser, the reference routine
and the baseline Huffman code of the reference source. The squared-error and SSIM reference values were computed outside the library, by numpy in `float64`.
The suite passes at the default target (v2) and at `--target-cpu x86-64-v3`.

---

### BLK-YCC-001 — the lane colour conversion equals the reference source on every colour

- **Statement:** For the full cube of 16,777,216 colours, `Ycc8::convert` writes the same `Y`, `Cb` and `Cr` as the scalar fixed-point formulas (`Y = (19595 R + 38470 G + 7471 B + 32768) >> 16`, `Cb`, `Cr` with the `ONE_HALF - 1` chroma offset), in the plain and the level-shifted (`- 128`) forms, on both backends; black, white and the chroma extremes give the values of the reference source. The lane form splits every coefficient above 32767 (`38470 = 22086 + 16384`, the chroma `32768` negated) so that `dotPairs` (`pmaddwd`) is exact; a `mulHigh` form was measured and is *not* exact (14.8% of the colours differ), so it is not used.
- **Domain:** every `R, G, B` in `0 ..= 255`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkYccAllColours`, `checkYccScalarFormulas`.

### BLK-YCC-002 — every pixel layout, width, padding and edge gives the scalar answer

- **Statement:** For packed `RGB`, `BGR`, four-byte `RGBX` and `BGRX` (the fourth byte ignored) and for grey, windows of widths 1 to 69 (every remainder of 16), heights 1, 3 and 9, four output paddings (`outWidth` from `width` to beyond it), both backends: the planes are equal to the scalar conversion, the columns beyond `width` repeat the last converted column (the edge-replication rule) and a row beyond the image repeats the last row. A 768 x 512 image cut by MCU rows is equal to the whole. A window that does not lie inside its arrays, or zero rows, writes nothing.
- **Domain:** `width, height >= 1`, `0 <= firstRow`, `rows >= 0`, `outWidth >= width`, arrays that hold the window.
- **Contract:** Exact; refusals write nothing.
- **Level:** Tested
- **Check:** `checkYccWindows`, `checkYccGray`, `checkYccRefusal`.

### BLK-YCC-003 — the level-shifted `i16` planes are the plain planes minus 128

- **Statement:** `convertShifted` (every `PixelLayout`) and `grayShifted` write `i16` planes equal to the plain `u8` conversion minus 128 (the form the DCT takes), for the windows of BLK-YCC-002; for grey the chroma planes are 0.
- **Domain:** as BLK-YCC-002.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkYccWindows`, `checkYccGray`.

### BLK-CHROMA-001 — `h2v1` equals the reference source including its alternating bias

- **Statement:** The 2:1 horizontal downsampling `(a + b + bias) >> 1` with the bias alternating 0, 1, 0, 1 along the row, the right edge replicated when the source width is odd: equal to the scalar form for widths 1 to 139, source strides beyond the width, padded and unpadded outputs, both backends; all 65,536 byte pairs; flat planes of every level stay flat; the gap of a wider destination stride is not written; a window outside its arrays writes nothing.
- **Domain:** `srcWidth, srcRows >= 1`, `outWidth >= (srcWidth + 1) / 2`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkChromaWindows`, `checkChromaFlat`, `checkChromaExtremes`, `checkChromaRefusal`.

### BLK-CHROMA-002 — `h2v2` equals the reference source with its 1, 2 bias and edge rows

- **Statement:** The 2x2 average `(a + b + c + d + bias) >> 2` with the bias alternating 1, 2, the right edge and a missing bottom row replicated: equal to the scalar form for widths 1 to 139 and every height class, both backends; a full-white plane stays 255 (no overflow of the `u16` lane).
- **Domain:** as BLK-CHROMA-001, `outRows >= (srcRows + 1) / 2`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkChromaWindows`, `checkChromaExtremes`.

### BLK-DCT-001 — the one-block integer DCT is the reference routine, bit for bit

- **Statement:** `Dct8::islowPlane` (block read from a `u8` plane with the level shift), `Dct8::islow` (from `i16` samples) and `Dct8::islowScalar` give the 64 coefficients of the reference routine (13-bit constants, the pass-1 scaling by `2^2`, the final descale) over 2,800 random blocks, flat blocks and extremes (all -128 gives DC -8192, all 127 gives 8128, flat blocks have no AC), on both backends; the lane form runs both passes in `i16` (the sum of 8 first-pass values reaches exactly 32768, which is why the constants are split into pair products below 32768). A block that does not lie inside its arrays writes nothing.
- **Domain:** samples `-128 ..= 127` (a `u8` plane is shifted by 128), `stride >= 8`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkDctBlocks`, `checkDctShortInput`, `checkDctRefusal`.

### BLK-DCT-002 — the 16-block structure-of-arrays DCT is the same transform

- **Statement:** `Dct8::stripLoad16` places the samples of 16 horizontally neighbouring blocks of a `u8` plane (level shift included) as 64 `i32x16` rows, and `Dct8::islowBatch16` transforms the 16 blocks in place: every lane equals the one-block oracle.
- **Domain:** a strip of 128 x 8 samples inside the plane; the batch is 1,024 `i32`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkDctStrip`.

### BLK-DCT-003 — the float AAN transform quantises like the integer one away from rounding boundaries

- **Statement:** `Dct8::aanPlane` (the AAN factorisation with the scale factors folded into the quantisation reciprocals `1 / (8 q s_u s_v)`, rounding by the magic number `1.5 * 2^23`) gives the same quantised coefficient as the exact quotient of the `f64` DCT whenever that quotient is not within 0.004 of a rounding boundary; 406 of 76,800 quotients in the sample are that near. It is **not** bit-exact with `islow` (its error is below 0.002 of a quantum on the sample, but not zero), and it rounds ties to even where the reference routine's float path rounds them up.
- **Domain:** `u8` plane samples; a table of 64 entries in `1 ..= 255`.
- **Contract:** Within tolerance (see BLK-DCT-004).
- **Level:** Tested
- **Check:** `checkDctAan`.

### BLK-DCT-004 — the unrounded AAN quotient is close to the real one

- **Statement:** The AAN coefficient times its reciprocal (the quotient `coefficient / quantiser step`, before the rounding) is within 0.02 of the same quotient from the `f64` DCT on random blocks and quantiser tables (worst measured 0.0018 of a quantum). `Dct8::aanScaled` gives the transform unquantised in the AAN scale (divide by `aanScale(v) * aanScale(u)`).
- **Domain:** `u8` plane samples; a table of 64 entries in `1 ..= 255`.
- **Contract:** Within 0.02 of a quantum (measured worst 0.0018).
- **Level:** Tested
- **Check:** `checkDctAan`.

### BLK-QUANT-001 — 16-bit quantisation equals the 32-bit product-and-shift for every coefficient and every divisor

- **Statement:** For every table entry 1 to 255 and **every** 16-bit coefficient (255 x 65,536 = 16.7 million quotients), `Quant16::quantizeBlock` (`|x|`, `+ correction`, `mulHigh` by the reciprocal, `mulHigh` by `2^(32 - r)`, sign restored, as the reference routine's AVX2 quantiser does) equals `((|x| + c) * fq) >> r` on 32 bits with the sign restored (the programme's `quantizeWith`, with `compute_reciprocal`'s `fq`, `c` and `r`), on both backends; the Annex K tables scaled for qualities 1 to 100 (luminance and chrominance) on 1,600 random blocks of the DCT's range, the whole `i16` range and the extremes; the reciprocal, correction, shift and scale tables equal the programme's for every entry; an entry outside `1 ..= 255` is clamped and a short table reads as ones.
- **Domain:** coefficients `-32768 ..= 32767`, table entries `1 ..= 255`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkQtExhaustive`, `checkQtTables`.

### BLK-QUANT-002 — the fused zig-zag writes the scan order, contiguous

- **Statement:** `Quant16::quantizeZigzag` writes `dst[k]` equal to the quantised `src[zigzag(k)]` for `k` in 0 to 63 (two-source `i16x32` shuffles of the four quantised rows), the scan order being a permutation; `quantizeBlocks` does the same for consecutive blocks; five tables x 300 blocks, both backends. Calls whose arrays do not hold the blocks, or a negative offset, write nothing.
- **Domain:** natural-order input blocks, 64 elements each.
- **Contract:** Exact; refusals write nothing.
- **Level:** Tested
- **Check:** `checkQtZigzag`, `checkQtRefusal`.

### BLK-HUFF-001 — the optimal Huffman table is the reference routine's, with the same BITS and VALS

- **Statement:** `HuffGen::optimal` (a binary heap on the key *(frequency, larger index first)*, the code sizes by the `others` chains, the K.3 limit to 16 bits, the removal of the reserved code point from the longest length, the symbols ordered by merge length) gives the same `BITS` and `VALS` as a transcription of the reference routine's loop (two linear scans per merge) on 6,000 random tables of six shapes (dense, sparse, Zipf, BLK-like AC with EOB and ZRL heavy, all-equal ties, powers of two), on geometric and Fibonacci frequencies of 2 to 45 symbols (merge depths above 16, which exercise K.3), and on the edges (one symbol, two, symbols 0 and 255, all 256 equal). No symbol, a negative frequency or fewer than 257 entries gives `null`; a table that would need a code deeper than 32 bits is refused as the reference routine does.
- **Domain:** non-negative frequencies summing below 10^9, at least 257 entries, at least one non-zero.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkHgTables`, `checkHgFibonacci`, `checkHgEdges`.

### BLK-HUFF-002 — the four-table histogram counts exactly

- **Statement:** `HuffGen::histogram` adds the occurrences of each byte value to the counts (symbol `i` into table `i & 3`, the four added at the end): equal to a plain count for every length from 0 to 69, accumulating onto existing counts and leaving entry 256 alone; a buffer of one repeated symbol and a skewed buffer of 100,003 bytes; an oversize or negative count, or a table shorter than 256, adds nothing.
- **Domain:** `0 <= n <= symbols.length`, `freq.length >= 256`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkHgHistogram`.

### BLK-HUFF-003 — the canonical codes are Annex C's and form a prefix code

- **Statement:** `HuffGen::canonical` gives, for the spec of every table of BLK-HUFF-001, the codes and sizes of a by-hand Annex C derivation; the Kraft sum of the coded symbols is below 1 (no code is all ones); a spec whose counts overflow the code space (three one-bit codes) is refused with `null`.
- **Domain:** a spec that is a prefix code.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkHgTables`, `checkHgEdges`.

### BLK-SCAN-001 — the lane half of a block coder agrees with the per-coefficient one

- **Statement:** `EntropyScan::lanes` returns the bitmap of the non-zero AC coefficients (`movemask` of an equality on two `i16x32`) and fills the scratch with each coefficient's class (`16 - leadingZeros(|c|)`, 0 for the DC) and value bits (`c` or `c - 1`): equal to `lanesScalar` and to a hand count on 600 blocks of six shapes (empty, sparse, dense, last coefficient only, class extremes, half-dense); a class above 10 (a magnitude of 1024 or more, -32768 included, class 16) is flagged `tooWide`; a short block or scratch gives nothing.
- **Domain:** 64 `i16` in scan order, a scratch of 128.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkEsLanes`.

### BLK-SCAN-002 — the symbol counter equals the per-coefficient count, and refuses what a baseline table cannot code

- **Statement:** `EntropyCounter` (four banks by the order of the symbol in the block, added by `acFrequencies`) counts the same DC classes and AC symbols (`run << 4 | class`, `0xF0` per 16 zeros, `0x00` for the end of block) as the per-coefficient oracle (the per-block counting rule) on 1,500 blocks of three components with the DC predictor kept per component; `begin` zeroes the counts and predictors; a block with a DC difference of more than 11 bits or an AC class above 10 counts nothing and adds one to `violations`; a table index outside 0 and 1 gives an empty array; the counts make an optimal table.
- **Domain:** blocks inside the array, component 0 to 2.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkEsCounter`.

### BLK-SCAN-003 — a restart band decodes to the blocks it was made from

- **Statement:** `RestartBands::encodeBand` codes a run of blocks as one independent interval (DC predictors at zero, `FF` stuffed with `00`, the last byte padded with ones); a reference baseline Huffman decoder written in the test (bit by bit, unstuffing, checking that the padding is all ones and that the interval is consumed exactly) decodes the bands of 1 to 8 splits of 240 mixed blocks to exactly the coefficients coded; stuffed bytes occur in the sample. An output that is too small, blocks beyond the array, a block that cannot be coded (class 11) or a symbol without a code give `-1`.
- **Domain:** blocks inside the arrays; tables that code every symbol that occurs.
- **Contract:** Exact (lossless round trip).
- **Level:** Tested
- **Check:** `checkEsBands`.

### BLK-SCAN-004 — restart plans cover the rows once and bands join with the right markers

- **Statement:** `RestartBands::plan` covers every MCU row once, all bands the same height except the last, the interval `mcuCols * rowsPerBand` at most 65,535 (a 20,000-MCU row is cut into 3-row bands), at most the wanted number of bands, for 1 to 39 columns, 1 to 59 rows and 0 to 13 wanted bands (over 30,000 cases); no columns gives the empty plan. `RestartBands::assemble` writes band 0, `FF D0`, band 1, `FF D1` ... with the marker number wrapping modulo 8 (the 9th is `D0` again), none after the last, and the joined bytes equal the bands'; a short output or a bad length gives `-1`.
- **Domain:** `mcuCols, mcuRows >= 1`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkEsPlan`, `checkEsBands`.

### BLK-METRIC-001 — the squared error is exact and the PSNR is its logarithm

- **Statement:** `ImageMetrics32::sse` is the exact integer sum of squared differences for every length from 0 to 299 on random bytes and on 393,237 bytes of 0 against 255 (which flushes the 32-bit lane accumulators every 8192 steps), both backends; equal to numpy on 18 image pairs; `mse = sse / n`; `psnr = 10 log10(65025 / mse)` equals numpy's to 1e-9 dB, infinity for identical planes, 0 dB for black against white. An empty or oversize count gives a NaN (`sse`: -1).
- **Domain:** `0 <= n <= ` the array lengths.
- **Contract:** Exact (`sse`), within `1e-9` dB (`psnr`).
- **Level:** Tested
- **Check:** `checkImReference`, `checkImSse`, `checkImRefusal`.

### BLK-METRIC-002 — the uniform 8x8 SSIM equals the reference to 1e-5

- **Statement:** The mean over all valid 8x8 windows of the SSIM with population variance and covariance and `C1 = (0.01 * 255)^2`, `C2 = (0.03 * 255)^2`: the lane form is within `1e-5` of numpy's value on 18 image pairs (9 sizes from 8 x 8 to 100 x 33, two distortions each; measured worst 3.6e-8) and the `f64` definition (the `Scalar` backend) within `1e-12`; identical planes give 1. A window that does not fit (`w` or `h` below 8) or an array shorter than `w * h` gives a NaN.
- **Domain:** `w, h >= 8`.
- **Contract:** Within `1e-5` absolute.
- **Level:** Tested
- **Check:** `checkImReference`, `checkImRefusal`.

### BLK-METRIC-003 — the gaussian 11x11 SSIM equals the reference to 1e-5

- **Statement:** The same with the normalised gaussian window of sigma 1.5, separable (rows into a ring of the last 11, then columns): the lane form within `1e-5` of numpy's value on the pairs at least 11 wide and high (measured worst 5.5e-8); the `f64` definition within `1e-6`; identical planes give 1; `w` or `h` below 11 gives a NaN.
- **Domain:** `w, h >= 11`.
- **Contract:** Within `1e-5` absolute.
- **Level:** Tested
- **Check:** `checkImReference`, `checkImRefusal`.

## Properties — particle, rasteriser, shading and skinning kernels

Checks are in `tests/src/simd/particles_suite.axle`, `raster_suite.axle` and `shade_suite.axle`. Where two backends are compared bit for bit, the comparison is at the default build target, where no multiply-add is fused.

### SIMD-PART-001 — `integrate` is the same arithmetic on both backends and the closed form at rest

- **Statement:** After four steps on random arrays of lengths 0, 1, 5, 7, 8, 9, 15, 16, 17, 23, 31, 33, 40, 1000 and 4097 (acceleration `(0.5, -9.81, 0.25)`, `dt = 0.016`, drag 0.3), all six arrays of `Scalar` and `Wide8` are equal in every element, and the slot after the `n` is untouched. From rest, with no drag, acceleration `(0, -10, 4)`, `dt = 0.5` and 10 particles, on both backends: `vy = -5`, `py = -2.5`, `pz = 1` and `px = 0` exactly. With drag 1 and `dt = 0.5` a velocity of 8 becomes 4; with `drag * dt >= 1` (drag 1, `dt = 2`) the velocities are exactly 0. Arrays shorter than `n` are left alone.
- **Domain:** finite state; any `n`.
- **Contract:** Exact (equal bits between backends; the closed-form values exact).
- **Level:** Tested
- **Check:** `checkPtIntegrate`.

### SIMD-PART-002 — `bounceAxis` and `collideBox` mirror a particle back inside and agree across backends

- **Statement:** On both backends with a floor at 0 (upper bound `3.4e38`) and restitution 0.5: position -0.5 moving at -4 becomes position 0.25 moving at 2; a particle inside is untouched; position -1 moving at +6 becomes 0.5 moving at 3 (the speed is scaled once); a particle exactly on the plane is untouched; with the box `[0, 10]`, position 10.5 moving at 4 becomes 9.75 moving at -2; a NaN position keeps its velocity. In the box `[0, 1]`, restitution 1: position -3 moving at -2 ends at 1 moving at 2, position -0.25 ends at 0.25; restitution 0.5: position 5 moving at 2 ends at 0 moving at -1 (the mirrored position is clamped onto the wall it crossed). `collideBox` on 203 particles per backend with positions in `[-100, 100]` and the box `[-10, 10]^3`, restitution 1, leaves every particle inside the box. With restitution 0.6 and positions in `[-12, 12]`, for lengths 1, 8, 13, 40 and 1000, `Scalar` and `Wide8` agree in all six arrays and every particle ends inside. With fewer velocities than positions the call answers false and writes no axis.
- **Domain:** `lo <= hi`; any positions (the deep ones are the test above).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkPtBounce`, `checkPtRefusals`.

### SIMD-PART-003 — `ageAndFade` and `expired` agree across backends and give the opacity ramp

- **Statement:** For lengths 0, 3, 8, 9, 16, 21, 40 and 1001, `ageAndFade` gives the same `age` and `alpha` on both backends in every element and every `alpha` is in `[0, 1]`; `expired` returns the same count on both backends, equal to the number of `age >= life`, and both lists are those indices in increasing order. By hand with `dt = 1`: age 1 and life 4 gives opacity 0.5; age 3 and life 4 gives 0; age 9 and life 4 gives 0; life 0 or life -1 gives 0; age -1 and life 2 gives 1; age 0 and life 2 gives 0.5. With `dt = 0.5` on 11 particles, a NaN age (in a block of eight and in the tail) and a NaN life give opacity 0 on both backends, the others 0.5.
- **Domain:** any ages and lives (a life that is not positive or a NaN gives opacity 0).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkPtAge`.

### SIMD-PART-004 — `wobble` is bounded, reproducible and independent of the grouping

- **Statement:** For lengths 0, 1, 7, 8, 9, 16, 31, 40 and 1000 (frame 17, seed 4242, amplitude 2), `Scalar` and `Wide8` give the same three arrays in every element and every component is in `[-2, 2)`. The first 20 `x` jitters of a 64-particle `Wide8` call equal those of a 20-particle `Scalar` call (frame 3, seed 99, amplitude 1). Changing the frame from 3 to 4 changes more than 60 of the 64 `x` values. Over 20,000 particles (frame 1, seed 7, amplitude 1) the mean of `x` is within 0.02 of 0 and its mean square within 0.02 of `1/3`.
- **Domain:** any `n`; any frame and seed.
- **Contract:** Exact between backends; the moments within 0.02.
- **Level:** Tested
- **Check:** `checkPtWobble`.

### SIMD-RASTER-001 — `edgeSetup` and `triangleBounds`: area, orientation, invalid triangles and the bounding rectangle

- **Statement:** The triangles `(0, 0), (8, 0), (0, 8)` and `(0, 0), (0, 8), (8, 0)` are both valid with area 64, `flip` false for the first and true for the second, and `invArea * area = 1` exactly. A collinear triangle, a repeated point, a NaN vertex and an infinite vertex give `valid = false`. For the triangle `(1, 1), (9, 2), (3, 11)`, at the vertex `(1, 1)` the first edge value `a0 + b0 + c0` is exactly the area and the other two are exactly 0. Over 400 random snapped triangles with coordinates in `[-20, 90]` and a 64 by 64 target, every pixel whose centre the exact integer test covers (more than 10,000) lies inside the rectangle of `triangleBounds`. A triangle off the target and one with a NaN vertex give an empty rectangle (`maxX < minX`); the triangle `(10.25, 20.5), (14.75, 20.5), (10.25, 30)` has bounds `x` 10 to 14 and `y` 20 to 29.
- **Domain:** vertices on any value for the invalid cases; snapped to a sixteenth of a pixel for the bounds test.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRasterSetup`.

### SIMD-RASTER-002 — `coverageRow` equals an exact integer coverage test

- **Statement:** For 1,500 random snapped triangles with coordinates in `[0, 60]` and every row 0 to 63 of a 61-pixel span, the coverage of every pixel on `Scalar` and on `Wide8` equals an integer reference (vertices in sixteenths of a pixel, edge values in `i64`, a centre on an edge kept when the edge's inward normal points toward `+x`, or along `+y` with no x component); the returned count equals the reference count; the three weights are equal bit for bit between the backends. 300 triangles placed at `(3000, 2000)` with that origin give the same coverage and the same count as at the origin (more than 20,000 covered pixels). For a covered pixel of a test triangle the weights are non-negative and sum to 1 within `1e-5` (more than 200 pixels). An invalid setup, an array shorter than the count (100 over 64) and an empty row return 0 and write nothing.
- **Domain:** snapped vertices (a sixteenth of a pixel).
- **Contract:** Exact coverage; weights equal between backends.
- **Level:** Tested
- **Check:** `checkRasterCoverage`.

### SIMD-RASTER-003 — the perspective interpolation is within `2e-5` relative of the exact quotient

- **Statement:** For sizes 1, 7, 8, 9, 16, 17, 40 and 61, 40 random draws each (barycentric weights, inverse depths in `[0.2, 5]`, attributes in `[0.1, 100]`), `perspectiveDepthRow` then `perspectiveInterpolateRow` on `Scalar` and on `Wide8` are within a relative `2e-5` of the f64 value `sum(w_i iw_i a_i) / sum(w_i iw_i)` (more than 5,000 pixels) and within a relative `1e-5` of each other. With inverse depths of `1e-35` the reciprocal is `1e35` within a relative `1e-6`; with inverse depths of -2 (denominator -2) it is -0.5 within `1e-5`. An output array shorter than the row is not written.
- **Domain:** a positive denominator in `[1e-30, 1e30]` for the stated error (the two out-of-range cases are as above).
- **Contract:** Relative error below `2e-5` against f64 (measured over the draws).
- **Level:** Tested
- **Check:** `checkRasterInterp`.

### SIMD-RASTER-004 — `triangleLod` is the analytic mip level of a planar triangle

- **Statement:** For a triangle on which `u` and `v` are linear in the screen coordinates with no perspective (derivatives `du/dx = 0.002`, `du/dy = 0.0005`, `dv/dx = -0.0003`, `dv/dy = 0.004`, a 256 by 128 texture), `triangleLod` is within 0.001 of `0.5 log2(max(Lx, Ly))` with `Lx = (du/dx 256)^2 + (dv/dx 128)^2` and `Ly` likewise. A texture twice as large gives one level more (within `1e-4`). The same triangle with its setup origin moved to `(100, 50)` gives the same level (within `1e-4`). A degenerate triangle gives a level below `-1e30`. Scaling every inverse depth by 0.25 leaves the level unchanged within `1e-4`, and both are finite.
- **Domain:** a valid setup; no perspective for the closed-form comparison.
- **Contract:** 0.001 absolute in levels.
- **Level:** Tested
- **Check:** `checkRasterLod`.

### SIMD-RASTER-005 — triangles that share an edge draw each pixel on it once

- **Statement:** For 3,000 pairs of triangles sharing an edge (vertices on the half-pixel grid in `[0, 60]`, the two other vertices on opposite sides of the shared edge, which has non-zero length), rasterised with `Wide8` on a 64 by 64 target, no pixel is covered by both (0 doubled pixels), and every pixel centre lying exactly on the open shared segment (more than 1,000 of them) is covered by exactly one of the two (0 gaps).
- **Domain:** vertices on the half-pixel grid.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRasterSharedEdges`.

### SIMD-RASTER-006 — `coverTriangle` returns the covered pixels as a compact list, the same on both backends

- **Statement:** For 1,200 random snapped triangles with coordinates in `[-10, 70]` and a 64 by 64 target (more than 100,000 covered pixels in all), `coverTriangle` on `Scalar` and `Wide8` returns the count of the exact integer reference, lists the covered pixels in row-major order with the right `x` and `y`, and gives the three weights bit for bit equal between the backends. Writing stays within the area of the rectangle plus eight elements (the element at index `area + 8` of the `Wide8` arrays is untouched). Arrays of 10 entries, an invalid setup and an empty rectangle return 0.
- **Domain:** valid setups; arrays of at least the rectangle's area plus eight.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRasterCover`.

### SIMD-SHADE-001 — `blinnPhong` is within `1e-6` (diffuse) and `2e-3` (specular) of the exact formula

- **Statement:** For batches of 1, 7, 8, 9, 16, 17, 40 and 333 fragments, 25 draws each (non-unit normals in `[-1, 1]^3`, positions in `[-20, 20]^3`, an eye in `[-30, 30]^3`, a unit light direction, shininess in `[1, 256]`), on `Scalar` and on `Wide8`, the diffuse term is within `1e-6` of `max(n . L, 0)` and the specular term within `2e-3` of `max(n . h, 0)^shininess` computed in f64 with the platform's `pow`; the two backends' specular terms are within `1e-4` of each other. The draws hold more than 10,000 fragments, more than 5,000 lit, more than 100 with a specular term above 0.05.
- **Domain:** shininess in `[1, 256]`; a unit `toLight`.
- **Contract:** Diffuse `1e-6` absolute; specular `2e-3` absolute.
- **Level:** Tested
- **Check:** `checkShadeAccuracy`.

### SIMD-SHADE-002 — `blinnPhong` handles zero, NaN, huge, tiny and back-facing normals and short outputs

- **Statement:** With the light along `+z`, the eye at `(0, 0, 10)`, the fragment at the origin and shininess 32, on both backends: a normal `(0, 0, 1)` gives diffuse 1 (within `1e-6`) and specular 1 (within `2e-3`); a zero normal, a normal `(0, 0, -1)` and a NaN normal give exactly 0 and 0; a normal of length `1e20` and one of length `1e-25` give diffuse 1 (within `1e-6`) and specular 1 (within `2e-3`). With `withSpecular` false the specular array is filled with zeros (a 5.0 entry becomes 0) and the diffuse term is unchanged. A diffuse output shorter than the batch is not written. With the eye at `(1e20, 0, 1e20)` and no specular term, the diffuse terms are still 1 (within `1e-6`) for the aligned lanes and 0 for the back-facing one, and the specular array is zeros.
- **Domain:** any normal; a unit `toLight`; any eye for the diffuse term.
- **Contract:** Exact zeros as stated, otherwise `1e-6` (diffuse) and `2e-3` (specular).
- **Level:** Tested
- **Check:** `checkShadeSpecial`.

### SIMD-SKIN-001 — `Skin32::blendPoints` is the weighted sum of the four bone transforms of each point

- **Statement:** `blendPoints` sets `output[v] = sum_k w_k (palette[i_k] * input[v])` over the four bones of each vertex, on `Scalar` and `Wide8`, without normalising the weights. Checked against the sum in f64 on 20 random palettes of six bones and 45 vertices: two blocks of eight that share their bones, then vertices that mix them. When the output or the weights hold fewer vertices than `input.count` it answers false and writes nothing.
- **Domain:** bone indices inside the palette (outside it the program stops on the bounds check).
- **Contract:** within `3e-6` for coordinates and translations up to 2. The vector path adds the four bones in a different order, so the two backends are not bit-identical.
- **Level:** Tested
- **Check:** `checkSkinBlend`, `checkSkinRefusals`.

### SIMD-SKIN-002 — `Skin32::blendNormals` is the same blend of the linear part

- **Statement:** `blendNormals` is `blendPoints` with the translation of each palette matrix left out; the result is not normalised. Checked and refused as `SIMD-SKIN-001`.
- **Domain:** as `SIMD-SKIN-001`.
- **Contract:** within `3e-6` for coordinates up to 2.
- **Level:** Tested
- **Check:** `checkSkinBlend`, `checkSkinRefusals`.
