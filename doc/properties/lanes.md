# Properties of the wide-lane forms: sixteen f32 lanes, four f64 lanes, the f64 row kernels

The properties of `FastLanes32X16`, `Pure32X16`, `HashX16`, `Noise32X16`, `Pack32X16`, `ArrayOps32X16` (sixteen lanes), of
`ArrayOps64` and `Pure64X4` (four f64 lanes) and of `Blas64` (the `f64x4` row kernels behind `Matrix.timesVector`, `LuDecomposition` and
`Cholesky`). The format is explained in [README](README.md). The shapes themselves, and what each of them supports on Axle 0.23.0, are in
[ADR 0008](../decisions/0008-lane-types.md).

Checks are in `tests/src/numerics/wide16_suite.axle` (each sixteen-lane form against its eight-lane twin and the scalar one, on random and on special
lanes) and `tests/src/numerics/lanes64_suite.axle` (each f64 kernel against its scalar loop at every length from 0 to 40 and against `Pure64` lane by lane).

### LANES-X16-001 — `FastLanes32X16` gives, lane for lane, what `FastLanes32` gives

- **Statement:** For `exp2`, `log2`, `rsqrt`, `rcp` and `floor`, each of the sixteen lanes equals the eight-lane result for the same element (within one ulp; `floor` exactly), over 1,024 random elements.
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

- **Statement:** `rgb8SatX16` and `unpackRgb8X16` equal the eight-lane forms, on 512 random pixels with channels from -0.5 to 1.5 (out-of-range channels saturate).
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

### LANES-F64-006 — An `ArrayOps64` kernel with an array shorter than `n` does nothing

- **Statement:** `scale` writes nothing, `dot`, `sum` and `countLess` answer zero.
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

- **Statement:** For symmetric positive-definite matrices of order 1 to 69: `Matrix::timesVector` agrees with the plain loop to the reassociation bound, and the LU and Cholesky solutions of `A x = A x0` are within `1e-9` of `x0`.
- **Contract:** `1e-9` absolute on well-conditioned systems.
- **Level:** Tested.
- **Check:** `checkL64Solvers`.
