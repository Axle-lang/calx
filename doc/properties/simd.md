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

- **Statement:** The two backends give the same bits; each element is `a[i] * k`; the element after the last is untouched (a sentinel).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSimdArrays`.

### SIMD-ARRAY-004 — `axpy` agrees across backends and with `a k + b` to rounding

- **Statement:** At most `4 eps (|a k| + |b|)` apart: a multiply and an add may or may not be fused into one rounding, which is an error relative to the operands, not to a result that may cancel to nearly zero.
- **Contract:** `4 eps (|ak| + |b|)`.
- **Level:** Tested
- **Check:** `checkSimdArrays`.

### SIMD-ARRAY-005 — `clamp` is exact, and keeps a NaN

- **Statement:** The two backends give the same bits, equal to `F32::clamp`; every result is within the bounds; a NaN stays a NaN.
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

- **Statement:** Length within `8e-7` of 1 and each component within `8e-7` of `Vec3f::normalizedOrZero`'s; the two backends agree to the same bound.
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
