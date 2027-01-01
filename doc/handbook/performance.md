# Performance: what was measured, and what it says

**Machine:** AMD Ryzen 9 9900X (12 cores), Windows 11. The clock frequency was not recorded or controlled. **Compiler:**
Axle 0.23.0. **Program:** `benchmarks/`, built in release mode and run twice: at the compiler's default baseline
(`x86-64-v2`, "v2" below) and with `--target-cpu x86-64-v3` (AVX2 and FMA, "v3").

**The reference run.** Every table in "Measurements" is recomputed from two raw files produced by **one program**
(`benchmarks/src/main.axle`, every scenario) on a machine with nothing else running, one build after the other:
`2026-11-28-final-baseline-x86-64-v2.txt` and `2026-11-28-final-x86-64-v3.txt`. A ratio is the file's own `->` line, or the
time of the plain loop divided by the time of the new function. The sections after the tables ("IR, HIR and assembly") hold
what only the compiler's output shows.

**Since that run**, on 2026-12-30, the benchmarks were cut into one function per row. Several plain loops now vectorise that did
not before, so a ratio printed by the current program does not compare with one of these tables. They have not been measured again.

| File | What it is |
|---|---|
| `2026-11-28-final-baseline-x86-64-v2.txt`, `2026-11-28-final-x86-64-v3.txt` | **the reference run**: the whole program, quiet machine, quoted in every table |
| `2026-11-28-baseline-x86-64-v2.txt`, `2026-11-28-x86-64-v3.txt` | an earlier run of the first scenarios |
| `2026-11-28-after-review-baseline-x86-64-v2.txt`, `2026-11-28-after-review-x86-64-v3.txt` | the first scenarios after benchmark fixes (the `Mat4f::inverse` figures in the IR section) |
| `2026-11-28-after-ir-baseline-x86-64-v2.txt`, `2026-11-28-after-ir-x86-64-v3.txt` | the first scenarios after the IR analysis |
| `2026-11-28-fastmath-*`, `2026-11-28-fasttrig-*` | the fast math, sRGB, layout and inverse-trigonometry scenarios |
| `2026-11-28-O2-baseline-x86-64-v2.txt` | the benchmarks rebuilt at `-O 2` |
| `2026-11-28-inverse-attribute-10-runs.txt` | ten interleaved runs of `Mat4f::inverse` with and without `@inline(never)` |
| `2026-11-28-render-host-baseline-x86-64-v2.txt` | the projection and culling scenarios (baseline only) |
| `2026-11-28-rays-*` | the ray, voxel and distance-field scenarios |
| `2026-11-28-anim-before-*`, `-anim-rejected-attempts-*` | the transform scenarios before a change, and two attempts that were slower |
| `2026-11-28-lanes-*`, `-lanes-linalg-*` | the wider-lane work and the whole programme at the baseline, `v3` and `x86-64-v4` (AVX-512) |

**Protocol.** Array and geometry rows: the median of 15 rounds after 3 warm-up rounds, in nanoseconds per operation, with
the spread (median absolute deviation) and best round in the file; the later scenarios use 5 to 11 rounds, stated on each
row. Linear-algebra rows: 201 (n = 50), 41 (n = 100) or 11 (n = 200) timed solves after 1 warm-up. One machine, one build per
column: these say what happened here, not what will happen elsewhere. Explanations marked *(hypothesis)* were not tested.

**How much to trust a difference.** Two runs of unchanged code differed by up to about 10 % on most rows, and by up to 2× on
a few. A difference smaller than that is not a finding. **A whole class of rows is context-sensitive:** the same function
measured inside a larger benchmark program can change by several times because the compiler inlines and vectorises the
surrounding loop differently (see "Two properties of the measurements"). Read the rows of `Mat4f::inverse`, `ray / triangle`
and `ray / sphere` as one measurement of one program, not as the cost of the function.


# Measurements

All times are nanoseconds per element or per call, **v2 \| v3**, from the reference run. "Speed-up" is the time of the plain
loop (or of the platform function) over the time of the calx function: below 1 the calx function lost.

## The fast scalar functions against the hardware

| 1,000,000 f32 | hardware or platform | calx function | speed-up |
|---|---|---|---|
| `1 / x` | 0.11 \| 0.06 | `reciprocalRefined` 0.61 \| 0.23 | 0.19× \| 0.24× |
| `sqrt(x)` | 0.43 \| 0.21 | `sqrtFast` 1.36 \| 0.35 | 0.31× \| 0.60× |
| `a / b` | 0.12 \| 0.09 | `divFast` 0.65 \| 0.25 | 0.18× \| 0.34× |
| `sin(x)`, [-6000, 6000] | 7.05 \| 7.07 | `Trig32::sinFast` 10.20 \| 9.74 | 0.69× \| 0.73× |

`Trig32::sinFast` is 1.33× \| 1.28× faster than the accurate `Trig32::sin` (13.60 \| 12.47 ns, computed through f64). The default is
the exact operation; the fast forms are for a target whose divide or square root is slow, or for a loop where nothing exact is
available. Use them with a benchmark in hand.

## Vector kernels and arrays

| 100,000 elements | plain loop (core types) | scalar kernel | wide8 kernel | wide8 over the plain loop | wide8 over its scalar twin |
|---|---|---|---|---|---|
| `Transform32::points` | 0.55 \| 0.30 | 0.27 \| 0.18 | 0.28 \| 0.20 | 1.96× \| 1.54× | 0.95× \| 0.89× |
| `Transform32::normalize` (exact core loop) | 1.53 \| 1.53 | 2.63 \| 2.24 | 0.53 \| 0.28 | 2.90× \| 5.45× | 4.98× \| 8.01× |
| `Transform32::normalize` (core loop with the same rsqrt) | 2.28 \| 1.89 | | | 4.33× \| 6.74× | |
| `Cull32::spheres` | 4.21 \| 4.08 (`Frustumf::classifySphere`) | 0.63 \| 0.37 | 0.66 \| 0.41 | 6.36× \| 10.02× | 0.95× \| 0.91× |

1,000,000 elements: `ArrayOps32::dot` scalar 0.36 \| 0.72, wide8 0.06 \| 0.05, **6.34× \| 15.58×** (the scalar loop is a serial
add chain; at v3 its multiply-add makes it slower still). `axpy`: 0.80× \| 1.00×. For `points`, `cull` and `axpy` the scalar kernel and
the wide8 kernel are equal within about 12 % and both are far faster than the loop over core types: the separate x, y, z arrays
account for the gain, not the hand-written lanes *(hypothesis: the compiler vectorises the scalar loop)*. `normalize` and `dot` are where the
lanes beat their own scalar twin.

Cost of a call at small lengths (`dot`, ns per call, loop overhead 0.36 ns included):

| n | 1 | 7 | 8 | 9 | 16 | 63 |
|---|---|---|---|---|---|---|
| scalar v2 \| v3 | 0.53 \| 0.45 | 1.25 \| 1.38 | 1.43 \| 1.46 | 1.60 \| 1.63 | 2.85 \| 2.90 | 11.22 \| 16.03 |
| wide8 v2 \| v3 | 0.89 \| 1.26 | 1.25 \| 2.36 | 1.43 \| 1.12 | 1.85 \| 1.58 | 1.74 \| 1.26 | 4.11 \| 3.81 |

Below about 8 elements call the scalar backend. A hot `dot` costs 0.04 \| 0.03 ns per element on 1,024 elements repeated and 0.14 \| 0.15 ns on
16,000,000 streamed: 3.2× \| 5.3× slower per element, so most of the time on a large array is waiting for memory.

## Fast and deterministic transcendental functions

f32, 1,000,000 elements (`FastMath32`, `FastArray32`): the scalar polynomials lose to the platform's vectorised loop; on eight lanes they win.

| | platform | scalar fast | scalar speed-up | eight lanes | lanes over the platform |
|---|---|---|---|---|---|
| `exp` | 1.09 \| 1.11 | 1.97 \| 1.52 | 0.55× \| 0.73× | 0.46 \| 0.19 | 2.35× \| 5.84× |
| `log2` | 1.39 \| 1.38 | 5.78 \| 1.90 | 0.24× \| 0.72× | 0.58 \| 0.27 | 2.40× \| 5.03× |
| `pow` (cosine to the 32nd) | 4.51 \| 4.47 | 7.55 \| 6.47 | 0.60× \| 0.69× | 1.26 \| 0.53 | 3.58× \| 8.40× |
| `atan2`, `x > 0` only (through f64) | 9.72 \| 9.54 | 6.96 \| 10.60 | **1.40× \| 0.90×** | no array kernel | |
| `atan2`, both signs | 12.30 \| 11.95 | 10.55 \| 10.17 | 1.17× \| 1.18× | no array kernel | |
| sRGB encode to a byte | 7.00 \| 5.59 | 11.70 \| 9.30 | 0.60× \| 0.60× | no array kernel | |

Inverse trigonometry and cosine, scalar loops (the compiler vectorises some of them): `atan` 7.84 \| 6.00 platform against 1.57 \| 0.51 fast (5.00× \| 11.86×);
`acos` 9.18 \| 8.04 against 2.00 \| 8.00 (4.59× \| 1.01×); `asin` 9.12 \| 9.58 against 10.63 \| 18.36 (0.86× \| 0.52×); `cos` 6.45 \| 6.29 against
`Trig32::cosFast` 9.30 \| 8.87 (0.69× \| 0.71×). The ratio of a branchy fast function depends on what LLVM does with the loop. The worst
errors of the fast forms (2 to 3 ulp, 4.4e-7 absolute for `acos`) were measured when they were fitted, against the f64 platform function.

Deterministic functions (`Pure64`, `Pure32` and its lane forms, `SinCosPure`, `Chapman64`; no platform call):

| | platform | calx | speed-up |
|---|---|---|---|
| `Pure64::exp2` | 2.77 \| 2.70 | 3.58 \| 2.21 (a 14-term Taylor series with a division per term: 5.30 \| 3.56) | 0.77× \| 1.23× (1.48× \| 1.61× over the Taylor series) |
| `Pure64::exp` | 3.09 \| 1.96 | 4.06 \| 2.12 | 0.76× \| 0.92× |
| `Pure64::log2` | 4.48 \| 4.51 | 11.93 \| 2.38 | 0.38× \| 1.90× |
| `Pure64::pow` | 10.44 \| 8.31 | 30.53 \| 31.07 | 0.34× \| 0.27× |
| `Pure32::exp2X8` | 2.80 \| 2.85 (scalar `Pure32::exp2` 2.98 \| 3.15) | 0.55 \| 0.31 | 5.08× \| 9.17× |
| `Pure32::expNegX8` | 2.54 \| 2.42 | 0.63 \| 0.32 | 4.06× \| 7.50× |
| `Pure32::log2X8` | 3.26 \| 3.22 (measured again: 3.10 \| 1.96) | 0.95 \| 0.49 | 3.43× \| 6.54× (second measurement: 3.27× \| 3.97×) |
| `Pure32::powX8` | 7.04 \| 5.32 | 2.09 \| 1.23 | 3.38× \| 4.31× |
| `Pure32::sqrt4X8` (2027-01-01, Axle 0.26) | 0.42 \| 0.23 | 0.42 \| 0.23 | 0.99× \| 0.99× |
| `Pure32::sqrtX8` (2027-01-01, Axle 0.26; the built-in lane root, and the compiler now vectorises the platform loop too) | 0.21 \| 0.11 | 0.21 \| 0.11 | 1.01× \| 1.00× |
| `SinCosPure::sincosX8` (sine and cosine, one reduction) | 11.92 \| 11.96 | 1.03 \| 0.61 | 11.53× \| 19.66× |
| `Chapman64::chapman` against an 80-node quadrature | 1239 \| 1241 | 31.72 \| 32.47 | 39.06× \| 38.22× |

The accuracy of every deterministic function is a contract (1 to 3 ulp against 90-digit references). **The bits are the same at the baseline and at
`x86-64-v3`** for the functions that are `@float(strict)` (see "Determinism" in `LIMITATIONS.md`); the scalar forms lose to the platform at the baseline
and the eight-lane forms win 3.4× to 19.7×.

## Noise, hashing, random numbers, integers, interpolation

| | plain or scalar | calx | speed-up |
|---|---|---|---|
| `Noise32::perlin3X8` against the scalar hashed form | 15.56 \| 13.52 | 4.79 \| 2.52 | 3.25× \| 5.36× (4.00× \| 5.49× against the f64 table form) |
| `perlin2X8`, `value2X8` | 6.98 \| 3.28, 5.58 \| 2.49 | 2.51 \| 1.31, 1.80 \| 1.00 | 2.79× \| 2.49×, 3.10× \| 2.48× |
| `fbmValue2X8`, 4 octaves | 23.84 \| 21.92 | 7.88 \| 4.59 | 3.03× \| 4.77× |
| 40 octaves at 98,304 positions, `fbmPerlin3X8` (a per-position sum, 62 ms for the column in scalar form, not a coarse-grid form) | 633.95 \| 576.30 | 183.62 \| 102.98 | 3.45× \| 5.60× |
| `Noise64::perlinRow3`, coherent rows of 1,000 | 20.75 \| 17.37 | 7.00 \| 6.92 | 2.97× \| 2.51× |
| `Noise64::octavesRow3`, 40 octaves, rows of 16 | 785.49 \| 729.05 | 810.65 \| 771.18 | 0.97× \| 0.95× (no gain) |
| `Trilinear::fillCell`, f32, cell 8 × 8 × 8 | 0.43 \| 0.33 | 0.31 \| 0.26 | 1.38× \| 1.28× (f64 cell 4 × 8 × 4: 0.46× \| 0.58×) |
| `Hash::hash3X8` against the scalar 32-bit hash | 0.46 \| 0.24 | 0.34 \| 0.18 | 1.37× \| 1.28× |
| `IntMath::slotOf`, side read at run time | 2.18 \| 2.22 (two remainders) | 1.12 \| 1.23 | 1.93× \| 1.81× |
| `IntMath::slotOf`, side a compile-time constant | 0.57 \| 0.55 | 0.43 \| 0.21 | 1.30× \| 2.63× (no division in either form: the conditional add is cheaper by itself) |
| `IntMath::floorF64ToI32` against `floor() as i32` | 0.47 \| 0.54 | 0.65 \| 0.57 | 0.72× \| 0.94× |
| `Xoroshiro128ppX4`, per draw | 0.72 \| 0.64 | 0.52 \| 0.43 | 1.39× \| 1.47× |

Packing, half floats, sort keys, projections, index addressing, a vertex transform:

| | plain loop | calx | speed-up |
|---|---|---|---|
| `Pack32::packRgb8X8` against a truncating loop | 1.81 \| 1.99 | 0.34 \| 0.20 | 5.27× \| 10.13× (the scalar `packRgb8` that rounds: 0.85× \| 0.96×) |
| `Pack32::unpackRgb8X8` against divide by 255.0 | 0.34 \| 0.19 | 0.18 \| 0.16 | 1.92× \| 1.19× (scalar `unpackUnorm8`: 1.31× \| 0.87×) |
| `Pack32` half floats | | 1.63 \| 1.91 (to f16), 0.55 \| 0.28 (from f16) | |
| radix sort of draws by distance, n = 1,000 | 8.15 \| 8.53 | 4.93 \| 5.79 | 1.65× \| 1.47× |
| radix sort of draws by distance, n = 100,000 | 79.55 \| 75.20 | 7.51 \| 7.29 | 10.59× \| 10.32× |
| per-frame host work with `Projectionf::perspective(ClipSpace::Vulkan, …)` instead of the clip-fix product | 59.52 \| 53.63 | 48.35 \| 48.38 | 1.23× \| 1.11× (reverse-Z infinite 43.39 \| 45.48) |
| wrap of an index, size 100, `Addressing32::repeat` | 1.96 \| 1.93 | 1.08 \| 1.31 | 1.81× \| 1.47× |
| wrap of an index, size 256 (power of two: a mask against `%` with a run-time size: a best case) | 1.95 \| 1.90 | 0.10 \| 0.03 | 19.35× \| 55.82× |
| vertex stage: `pointsClip` + `points` + `normals` against three f64 `Mat4` applies | 1.68 \| 1.33 | 1.29 \| 0.75 | 1.30× \| 1.76× |

## Geometry, rays, voxels, distance fields

Queries and batches (200,000 rays against one box or triangle; one ray against 200,000):

| | scalar query | calx | speed-up |
|---|---|---|---|
| `RayBatch32::rayBox`, wide8 | 13.31 \| 12.60 (`Intersect3f::rayAabb`) | 1.69 \| 0.81 | 7.87× \| 15.58× |
| `RayBatch32::rayTriangle`, wide8 | 18.25 \| 18.04 | 1.65 \| 0.84 | 11.04× \| 21.50× |
| one ray against 200,000 boxes, `rayBoxes` | 3.23 \| 1.05 | 1.25 \| 0.66 | 2.59× \| 1.60× |
| one ray against 200,000 triangles, `rayTriangles` | 15.16 \| 14.72 | 2.30 \| 1.06 | 6.60× \| 13.87× |
| `AngleBins::bin` (a pseudo-angle table) against `atan2` | 16.09 \| 17.84 | 9.49 \| 10.35 | 1.70× \| 1.72× |
| `AngleBatch32::angleBins`, wide8 | 16.09 \| 17.84 | 4.06 \| 4.70 | 3.96× \| 3.79× |
| `AngleBatch32::atan2`, wide8, against the platform loop | 16.50 \| 17.10 | 1.12 \| 0.47 | 14.78× \| 36.49× (10.49× \| 39.33× over `atan2Fast`) |
| `DistanceField::chebyshev3`, eight-lane relaxation, a 16³ section, cap 4 | 13.22 \| 16.88 (search cubes) | 2.39 \| 2.67 | 5.53× \| 6.32× (the two-pass chamfer: 0.73× \| 0.99× of the search) |
| `Reach32::spheres`, wide8, 100,000 spheres | 0.96 \| 0.91 | 0.26 \| 0.20 | 3.73× \| 4.67× |
| `Reach32::compactIndices`, wide8 | 0.30 \| 0.27 | 0.11 \| 0.10 | 2.69× \| 2.60× |
| 100,000 boxes: `Cull32::spheres` wide8 over `Frustumf::classifyAabb` | 6.37 \| 2.05 | 0.66 \| 0.54 | 9.65× \| 3.83× (the exact positive-vertex box test on lanes: 0.81× \| 0.98× of its scalar form, 0.62× of the sphere test, but it keeps 3,014 boxes where the sphere test keeps 4,860) |

**The voxel walker is slower than a hand-written walk, by 2.2× to 2.6×** (921,600 rays through a 64-cell cube, ns per ray):

| solid fraction | hand walk | `VoxelWalker32::advance` | walker over the hand walk | `advance` with `skipEmpty` | with skip over the hand walk |
|---|---|---|---|---|---|
| 3 % (cap 4) | 90.84 \| 93.44 | 212.58 \| 208.83 | 0.43× \| 0.45× | 196.44 \| 218.59 | 0.46× \| 0.43× |
| 0.05 % (cap 16) | 153.20 \| 152.86 | 397.76 \| 383.41 | 0.39× \| 0.40× | 152.64 \| 163.45 | 1.00× \| 0.94× |
| 0.003 % (cap 32) | 159.17 \| 161.93 | 406.07 \| 396.69 | 0.39× \| 0.41× | 64.94 \| 63.16 | 2.45× \| 2.56× |

The first cell hit is the same as the hand walk's for every ray at v2 and for all but one at v3 with skipping. The walker buys robustness (tie rule, no NaN
on a zero direction, origin relative to an anchor cell, boundary times recomputed from the origin so nothing drifts), not speed; `skipEmpty` pays only in a nearly empty
volume. `Swept3f::sweepAabbVsAabb` costs 34.48 \| 31.63 ns per call and `moveAndCollide` against 8 boxes 90.82 \| 93.97 ns.

Single-ray and matrix rows (one program, context-sensitive: see below): ray / box 13.99 \| 2.07, ray / sphere 3.88 \| 3.83, ray / triangle 17.71 \| 18.27,
`Mat4f::mul` (a dependent chain: latency per product) 3.92 \| 3.45, `Mat4f::inverse` 13.21 \| 12.27, `Mat4f::inverseAffine` 0.52 \| 0.52.

## Shading and post-processing on planar lanes

640 × 360 filters, 1,000,000-value kernels; ns per pixel or per value:

| | scalar | lanes | speed-up |
|---|---|---|---|
| spatial filter, 8 taps, one round (a division per tap, no square root) | 12.09 \| 10.28 | 5.65 \| 2.98 | 2.14× \| 3.45× |
| binomial blur 5 × 5, three channels | 2.53 \| 2.12 (interleaved) | 0.92 \| 0.72 (planar wide8) | 2.76× \| 2.96× (the planar *scalar* backend is slower than interleaved scalar: 9.25 \| 7.98) |
| Catmull-Rom upscale, one channel | 9.42 \| 5.80 | 4.29 \| 3.14 | 2.19× \| 1.85× |
| tone map, knee shoulder, formula | 2.77 \| 3.29 (platform `exp`) | 0.81 \| 0.28 | 3.40× \| 11.90× (against a scalar 4,096-entry table 1.93 \| 1.42: 2.37× \| 5.15×; the lane table, scalar loads, 1.35× \| 1.11× of the scalar table: it loses to the lane formula) |
| GGX × Smith × Schlick | 2.92 \| 2.76 | 1.80 \| 0.88 | 1.62× \| 3.12× |
| SH9 irradiance per normal | 2.03 \| 1.94 | 0.47 \| 0.35 | 4.32× \| 5.53× |
| exposure meter, sum of `log2` over 58,000 samples | 1.54 \| 3.15 (one serial f64 accumulator), 1.53 \| 2.76 (four) | 0.59 \| 0.26 | 2.60× \| 11.95× over the serial loop, 2.58× \| 10.48× over four accumulators |
| normalise a vector | 2.64 \| 2.79 (`Vec3f::normalizeOrZero`), 4.89 \| 2.86 (`Shading8::unitScalar`) | 0.86 \| 0.47 (`normalize3`) | 3.06× \| 5.93×, 5.68× \| 6.07× |

## Linear algebra, FFT, transforms, quaternions

Linear algebra (µs per solve, f64, dense; v2 \| v3; median):

| n | LU | Cholesky | QR least squares | SVD (one-sided Jacobi) |
|---|---|---|---|---|
| 50 | 12.70 \| 12.00 | 10.80 \| 11.10 | 28.10 \| 29.20 | 790.90 \| 936.60 |
| 100 | 67.60 \| 46.00 | 47.50 \| 38.80 | 175.70 \| 167.00 | 6024.20 \| 7376.80 |
| 200 | 408.40 \| 308.80 | 236.70 \| 194.50 | 1246.00 \| 1193.20 | not run |

LU and Cholesky use the f64x4 row kernels (see the wider-lane section): LU at n = 200 takes 408.4 \| 308.8 µs, against 694.9 \| 645.7 µs with scalar rows (`2026-11-28-after-ir-*.txt`)
(1.70× \| 2.09×), at n = 100 67.6 \| 46.0 against 99.7 \| 94.3. **Cholesky at n = 50 and n = 100 (v2) is slower with the kernels** (10.8 and 47.5 µs against 8.6 and 39.4 µs); the cause was not
investigated *(hypothesis: the row kernel's overhead on short rows)*. QR does not use the kernels: it is 2.6× \| 3.6× LU at n = 100. None of these is a tuned kernel.

FFT, ns per point of one complex transform (planar lanes against a scalar radix-2 with a strided column pass):

| size | scalar | lanes, one stage per pass | lanes, fused stages | one stage over scalar | fused over scalar |
|---|---|---|---|---|---|
| 1-D 4096 | 6.71 \| 9.28 | 6.91 \| 6.64 | 10.77 \| 5.52 | 0.97× \| 1.40× | 0.62× \| 1.68× (fused over one stage: 0.64× \| 1.20×) |
| 2-D 64 × 64 | 15.26 \| 15.04 | 16.80 \| 14.45 | 32.35 \| 12.55 | 0.91× \| 1.04× | 0.47× \| 1.20× |
| 2-D 256 × 256 | 13.80 \| 18.17 | 16.63 \| 15.43 | 25.66 \| 12.89 | 0.83× \| 1.18× | 0.54× \| 1.41× |

**The lane FFT loses at the baseline** (an `f32x8` is two 128-bit registers there, and the fused pass spills) and wins 1.2× to 1.7× at v3.

Transforms and quaternions (ns): `Vec3f::length` 1.17 \| 1.02, `normalize` 1.56 \| 1.42, `normalizeOrZero` 1.47 \| 1.43, `Trig32::sin` 10.94 \| 10.92, `Trig32::cos` 10.88 \| 9.76.
A bone chain: `toMat4` + two `Mat4f::mul` 5.98 \| 5.52, with `mulAffine` 5.89 \| 5.17 (1.01× \| 1.07×), with a `Transformf::mul` chain 6.81 \| 4.90 (0.88× \| 1.13×).
`Quatf::integrate` 10.62 \| 10.08 against `fromAxisAngle` + `mul` + `normalize` 11.73 \| 11.72 (1.10× \| 1.16×); `Quatf::slerp` 24.74 \| 24.03 against `slerpPure` (deterministic) 54.53 \| 54.23: **0.45× \| 0.44×**.
The `Vec3` fast path was measured before and after in the animation run (`length` 2.07 \| 2.04 → 0.86 \| 0.84, `normalize` 2.39 \| 2.36 → 1.42 \| 1.40: 2.4× and 1.7×, loops that accumulate in one add chain); the final loops use independent
accumulators and give the absolute values above.

## Batch layouts

Transform by an affine `Mat4f`, ns per point (v2 \| v3):

| 4,096 points (96 KB: cache) | | 4,000,000 points (48 MB: memory) | |
|---|---|---|---|
| array of `Vec3f`, `transformPoint` | 0.59 \| 0.30 | array of `Vec3f` | 0.78 \| 0.61 |
| `Vec3Soa`, scalar | 0.39 \| 0.16 | `Vec3Soa`, scalar | 0.66 \| 0.60 |
| `Vec3Soa`, wide8 | 0.40 \| 0.21 | `Vec3Soa`, wide8 | 0.69 \| 0.60 |
| `Vec3Aosoa8`, scalar | 1.40 \| 0.59 | `Vec3Aosoa8`, scalar | 1.45 \| 1.03 |
| `Vec3Aosoa8`, wide8 | 0.36 \| 0.13 | `Vec3Aosoa8`, wide8 | 0.68 \| 0.51 |

In cache the blocked wide8 transform is 1.09× \| 1.57× the structure-of-arrays one and 1.63× \| 2.32× the array of `Vec3f`; streamed from memory 1.02× \| 1.17× and 1.15× \| 1.19×. The blocked *scalar* kernel is
3.6× \| 3.7× slower than SoA scalar in cache (the index arithmetic). The blocked layout is a small, size-dependent gain for the vector kernel and a loss for scalar code, and neither layout is imposed
on the public types.

## Wider lanes: `f64x4` and sixteen `f32` lanes

Axle 0.23.0 has `f32x4`, `f32x16`, `f64x2`, `f64x4`, `f64x8`, `u32x16` and other lane types (ADR 0008). Float lanes had no `abs`, `floor` or `sqrt` before 0.26, and have no float-to-integer conversion or gather; integer lanes have shifts and bit operations.

f64 arrays, four lanes (ns per element, v2 \| v3):

| | scalar loop | `f64x4` | speed-up |
|---|---|---|---|
| `dot`, 4,096 cached | 0.36 \| 0.71 | 0.13 \| 0.08 | 2.86× \| 8.93× |
| `sum`, 4,096 cached | 0.35 \| 0.35 | 0.06 \| 0.04 | 6.11× \| 9.79× |
| `axpy`, 4,096 cached | 0.17 \| 0.11 | 0.17 \| 0.12 | 1.04× \| 0.98× (a tie: the compiler vectorises the scalar loop) |
| `dot`, 2,097,152 streamed | 0.40 \| 0.74 | 0.20 \| 0.19 | 1.96× \| 3.89× |
| `sumFinite`, 2,097,152 | 0.91 \| 0.90 | 0.15 \| 0.08 | 6.07× \| 10.66× |
| `clamp`, 2,097,152 | 4.29 \| 4.02 | 0.27 \| 0.24 | 15.62× \| 16.44× |
| matrix-vector 2048 × 2048 (`Blas64::dotAt`) | 0.42 \| 0.71 | 0.19 \| 0.16 | 2.16× \| 4.33× |
| matrix product 256 × 256 (`Blas64::axpyAt`) | 0.13 \| 0.09 | 0.14 \| 0.08 | 0.98× \| 1.15× |
| LU 256 × 256 update row (`Blas64::axpyAt`) | 0.16 \| 0.11 | 0.18 \| 0.12 | 0.89× \| 0.98× |
| `f64x8` over `f64x4`, `dot` cached | 0.12 \| 0.07 (f64x8) | 0.12 \| 0.07 (f64x4) | 0.95× \| 1.03×: no gain, no `f64x8` kernel |

`Pure64X4` over the scalar `Pure64` and over the platform (ns per value): `exp2` 1.55 \| 0.86 (2.21× \| 2.56×; 1.77× \| 3.17× over the platform); `exp` 1.77 \| 0.95 (2.29× \| 2.37×); `log2` 3.77 \| 2.09 (3.12× \| 1.14×;
1.34× \| 2.45×); `ln` 3.29 \| 1.48 (2.85× \| 1.25×); `pow` 7.52 \| 5.42 (4.08× \| 5.63×; 1.45× \| 1.96× over the platform).

Sixteen lanes over eight (`x16` over `x8`, elements per second ratio, v2 \| v3): `exp2` 1.02× \| 1.08×, `log2` 1.10× \| 1.26×, `pow` 1.37× \| 1.11×, `rsqrt` 1.11× \| 1.05×, `perlin3` 1.02× \| 0.84×, `hash3` 1.02× \| 1.11×; cached `dot` 1.10× \| 1.00×,
cached `sum` **0.41× \| 1.09×**, streamed `dot` 1.04× \| 1.09×, streamed `sum` 0.63× \| 0.99×. Sixteen lanes **tie eight at the baseline and at v3** and lose on `sum`. On an AVX-512 target they win (`--target-cpu x86-64-v4`, `2026-11-28-final-x86-64-v4.txt`, the whole programme run on its own): `exp2` 1.94×, `log2` 1.83×, `pow` 1.93×, `rsqrt` 1.68×, `perlin3` 1.82×,
`hash3` 1.13×, cached `dot` 1.48×, cached `sum` 1.45×, streamed `dot` 1.21×, streamed `sum` 0.98×. The generated code uses 512-bit registers only there (a probe of an `exp2` loop: 0 `zmm` instructions at `x86-64-v3`, 85 at `x86-64-v4`).
On the same target `f64x4` over the scalar loop: cached `dot` 9.35× (8.93× at v3), cached `sum` 10.40×, streamed `dot` 5.14× (3.89×), `sumFinite` 15.88× (10.66×), `clamp` 2.03× (16.44×), `axpy` 1.02×; the matrix-vector product through `Blas64::dotAt` 7.97× (4.33× at v3); `f64x8` over `f64x4` 1.01×.


## Two properties of the measurements

- **The grid walker is 2.2× to 2.6× slower than the hand-written walk** (table above). The hand walk keeps its state in registers and the walker recomputes each boundary
  time from the origin, which is what makes it exact over 10⁶ steps. If speed matters more than exactness over very long rays, write the walk by hand.
- **Some rows depend on the benchmark program, not only on the function.** `ray / triangle` (17.71 \| 18.27 ns), `ray / sphere` (3.88 \| 3.83) and `Mat4f::inverse` (13.21 \| 12.27) are one to several times
  their cost in a program with fewer scenarios (3.21 \| 1.71, 2.41 \| 1.98 and 1.45 \| 1.08 ns in `2026-11-28-after-ir-*.txt`); the surrounding loop is inlined and vectorised differently *(hypothesis)*. The cost of one
  ray-triangle test or one inverse is somewhere between the two figures; use the batch kernels' own rows, not these three.

# IR, HIR and assembly

## The first set of functions

The library was compiled at `-O0`, `-O1`, `-O2` and `-O3` (`axle build -O n --emit llvm`, `--emit hir`, `--emit checks`) with
each hot function behind an `@inline(never)` wrapper that returns a sum of every output (so nothing is dead).

- **The levels.** `-O0` runs no optimisation: every helper is a call. `-O1` (the default of `axle build`) runs the HIR
  transforms and LLVM's canonicalisation: helpers are inlined (the HIR turns `Vec3f::zero()`, `unitX()` and `cross` into
  literals) but nothing is vectorised. `-O2` adds LLVM's vectoriser and SLP. **`-O3` produced byte-identical IR to `-O2`** for this set of functions (not for `powScalar`, see below), and the HIR is identical from `-O1` to `-O3`: a `[profile.release] opt-level = 3` buys nothing over 2 here.
- **Bounds checks are not in the hot loops.** `--emit checks` on the SIMD and geometry kernels reports 9 kept checks, all in
  `Gauss32::invert` (the cold fallback) and the Payne-Hanek reduction (a cold path); in `dot`, `axpy`, `Cull32::spheres`, and the
  SVD and QR inner loops every access is either elided (`LoopBoundsHoist`) or covered by one precheck before the loop.
  86 checks remain in loops across the dense linear algebra, almost all in `SymmetricEigen::decompose` (28), the SVD's final
  sorting and copying (26) and QR/LU pivot-column reads (strided accesses the analysis cannot relate to the length).
- **`f32x8.sum()` is a call into the runtime, through memory** (`__axle_simd_reduce_fadd_f32x8(ptr, ptr)`, an external
  function the optimiser cannot inline). Every vector `dot`, `sum` and `sumFinite` paid a call and a store/load for its
  final horizontal sum. They now add the eight lanes as a balanced tree of `extractelement`s, inlined: the emitted `dot` has no
  call at all (60 instructions, `-O2`). Effect: `dot` of 16 elements at v3 fell from 3.24 ns (wide8) to 1.33 ns, and of 63
  from 4.41 to 3.5 ns (v2: 1.84 to 1.70 and 5.17 to 4.29); the call cost is now no worse than the scalar loop from about 8 to 16 elements.
- **`Quatf::slerp` called `sinf` three times and `atan2` once.** For unit quaternions `sin(w) = |a - b| |a + b| / 2`, so one of the
  three `sinf` is gone (two remain, plus the `atan2` through f64).
- **`Mat4f::inverse`'s 16 divisions by the determinant are one `fdiv <16 x float>`** after SLP vectorisation: LLVM does not
  turn them into multiplications by a reciprocal (that would change the result), it only vectorises them.
- **`@inline(never)` on the cold pivoted-elimination fallback of `Mat4f::inverse`: no clear winner.** It removes a `malloc` and a
  panic call from the hot function (289 to 253 instructions at `-O2`; `main` of a micro-benchmark shrinks from 592 to 197
  instructions). Its effect on speed depends on the surrounding code, in both directions, and is not noise: an isolated loop
  of 1,000,000 inversions, 10 interleaved runs of each variant (median of 21 rounds per run, spread under 0.01 ns), gave
  at v2 1.37 ns without the attribute and 1.53 ns with it (12 % slower), and at v3 2.14 ns without and 1.22 ns with it (43 % faster).
  In the full benchmark's `main` the same two variants gave the opposite at v3 (1.07 ns without, `2026-11-28-after-review-x86-64-v3.txt`; the variant with the attribute was slower). The assembly shows
  why: without the attribute LLVM leaves the sixteen divisions by the determinant as ten scalar `divss` in the isolated
  loop, with it as one vector `divps`/`vdivps`; whether the vectoriser takes the divisions depends on how much code was inlined
  around them. No variant wins in every context; the attribute is **not** applied.
- **`Fma64::fma` and `Trig32::sin` are not inlined** (they are large; each is a `fastcc` call), and `sinFast` uses a *saturating*
  float-to-int conversion (`llvm.fptosi.sat`) where a plain one would do for `|x| <= 6000`; the language offers no unsaturated cast.
- **All arithmetic carries the `contract` flag** (`fmul contract float`, …): at v3 the compiler may fuse `a * b + c` anywhere,
  which is why bit patterns are not promised across targets (ADR 0002, "Contraction").

## The fast-math, sRGB, roots, statistics and blocked-layout code

The same method as above (`axle build -O 0..3 --emit hir | llvm | checks | asm`, each function behind an `@inline(never)` wrapper that returns
a sum of its outputs), applied to the fast-math, sRGB, roots, statistics and blocked-layout code.

- **The levels.** At `-O0` every function is a call into its callee. At `-O1` the small ones are inlined, but `powFast` and `atan2Fast` are not (a two-
  instruction wrapper that calls them); at `-O2` all are inlined. **`-O3` is not always identical to `-O2` here**: `FastArray32::powScalar` is 159
  instructions at `-O2` and 660 at `-O3` (the unroller), and `Aosoa32::points` differs by three. **It makes no speed difference**: `benchmarks/axle.toml` builds the benchmarks at `opt-level = 3`,
  and rebuilt at `-O 2` (`2026-11-28-O2-baseline-x86-64-v2.txt`) every row of the two runs agrees to within the usual noise (the largest differences: `dot` wide8 0.07 against 0.06,
  `normalize` scalar 2.62 against 2.34 ns; `powScalar` 1.25 against 1.26 ns). So `-O3` buys nothing measurable and makes `powScalar` four times larger.
- **HIR.** Identical at `-O0` and `-O1` for these functions: the HIR does not inline `Bits32::fromBits` or fold the coefficient constants (they are `global#` loads in the HIR);
  LLVM does both at `-O1` and above, so the emitted IR of `exp2Fast` has **no loads at all**, the coefficients are immediates.
- **What `exp2Fast` becomes** (`-O2`, 29 instructions): two compares with `ult`/`uge` (false for a NaN, so a NaN takes the fallback) and one `or`, a branch to `llvm.exp2` (the
  platform), then `floor`, five multiply-adds of the polynomial, one `fptosi.sat` (the saturating float-to-integer conversion, which the language has no unsaturated form of), a shift and an add that build `2^n`,
  a bit-cast, and two more multiplies. `expFast` is the same with a call to `expf` as the fallback; `log2Fast` is 36 instructions with one division (`s = (m - 1) / (m + 1)`) and two selects (the mantissa shift).
  `atanFast` is 29 instructions with **no branch** (three selects and one division), which is why LLVM can vectorise a loop over it, and why it wins 3.6× to 11×.
- **Bounds checks** (`--emit checks`): in every `FastArray32` and `Aosoa32` kernel the eight-lane loop is prechecked once before it runs; the checks that remain are four per kernel, in
  the lane-by-lane fallback and in the scalar tail (fewer than eight iterations), not in the hot path.
- **Assembly, baseline (`x86-64-v2`)**: the `f32x8` is two 128-bit registers (`xmm`): `mulps`/`addps` pairs, `cmpnltps` for the domain mask, `pslld` for the exponent shift, `divps` and
  `blendvps` in `log2`, `shufps` to splat the matrix coefficients in `Aosoa32::points`. **At `x86-64-v3`** the same code uses 256-bit registers (`ymm`) and fused multiply-adds: `fArrExp` goes from 216 to
  146 instructions (`vfmadd213ps`, `vpslld`, `vpaddd`), `Aosoa32::points` wide from 138 to 72.
- **A pessimisation.** The scalar blocked kernel `Aosoa32::points(Scalar)` at `x86-64-v3` is 844 instructions, of which 144 `vinsertps` and 144 `vextractps`: LLVM's SLP vectoriser packs and unpacks
  the unrolled lanes instead of leaving them scalar (v2: 311 instructions, no packing). It is why the scalar blocked kernel is four times slower than the scalar structure-of-arrays one, which LLVM
  vectorises as a plain loop. The scalar kernel is the test reference, not a path to use.
- **`Quadratic::solve` pays for two software multiply-adds** (`Fma64::fma` is a routine that LLVM does not inline: two calls per solve in the IR).
  The discriminant skips both calls when the subtraction does not cancel (the result at least a quarter of the larger product), where the plain value is already correct to a few ulp, and runs the compensation where the sign could be wrong. The shortcut is tested against the always-compensated form (within 8 epsilons over 20,000 random draws).
- **Left as found.** The scalar fast functions keep `floor` and the saturating `fptosi.sat`; the array kernels avoid both by the magic-number rounding, and the same trick in the scalar functions would save a
  few instructions of 25 and was not tried. `Summation::neumaier` keeps one bounds check inside its loop (the analysis cannot relate `i` to `values.length` through the count `n`).


## Not measured

Long-run thermal and frequency behaviour; comparison with intrinsics, MPFR or an external library (none is installed
here); aligned against unaligned data; a whole application frame (every row is a kernel against a plain loop that computes the same thing); NEON; the cost of the robustness paths outside the rows above (the Gauss-Jordan fallback of the small-matrix
inverses runs only for an out-of-range determinant and was not timed). AVX-512 was run through `--target-cpu x86-64-v4` on a machine shared with
other builds (the `lanes` files); calx has no AVX-512-specific backend.

## Kernels added for the consumer audit (2026-12-05)

Measured by the benchmark scenarios `scenarios_hash`, `scenarios_structs`, `scenarios_linalg3`, `scenarios_spatial` and `scenarios_wavetables`, run in small programs at the baseline and at `x86-64-v3` (single machine, noisy: 5 % to 70 % on some rows). They are built into the full benchmark program (`benchmarks/src/main.axle`) but the full program was not rerun, and no raw output is stored. The figures, with what lost, are in the CHANGELOG section of the same name and in the property sheets `hash64.md`, `structs.md`, `linalg3.md`, `spatial.md` and `waves_tables.md`.

## Functions added on 2026-12-27

Ryzen 9 9900X, Axle 0.25.0, small programs of one scenario each, run one at a time; the figures are medians of the second of two runs, written baseline | `x86-64-v3`. Rows move by 5 % to 30 % between runs. Scenarios: `scenarios_foundations`, `_nullable`, `_media`, `_motion`, `_fields`, `_contact`, `_light`, `_geo`, and the ray walks of `scenarios_rays`.

**Eight lanes against the scalar form**

| Function | Gain |
|---|---|
| `ShallowFace32::fluxX8` | 2.7× \| 10.4× |
| caustic density, Cornette-Shanks, mean decay | 5.0×, 1.6×, 2.8× \| 7.4×, 3.0×, 4.5× |
| lattice value noise, filtered fbm | 1.4×, 1.5× to 2.5× \| 2.5×, 2.5× |
| Perlin with gradient, 2-D and 3-D | 3.6× to 4.1×, 3.2× to 3.5× \| 6.4×, 6.2× to 6.6× |
| Worley 2-D and 3-D | 2.4×, 1.8× to 3.0× \| 4.3×, 4.4× to 5.0× |
| curl 3-D, ridged 3-D | 3.4× to 3.9×, 3.1× to 3.4× \| 6.4× to 6.8×, 4.5× |
| wavelet pass, history clip | 5.5×, 2.7× \| 10.0×, 5.6× |
| mip level, box and Kaiser | 2.4×, 2.5× \| 2.0×, 2.8× |
| OkLab, YCoCg round trips | 4.6×, 6.5× \| 8.0×, 9.2× |
| histogram, visible-normal sampling | 4.4×, 4.1× \| 4.5×, 4.8× |
| `BiquadBank` against eight `BiquadFilter` | 8.0× \| 5.8× (f32 state: noisy at a low corner, see `audio.md`) |
| `atan2CoarseX8` against the platform's `atan2` | 20× \| 57× (scalar `atan2Coarse`: 12× \| 33×) |

A gain above 8 means the scalar form is held back by something else, not that the lanes do more than eight times the work. It was so for the noises: their first figures (up to 23.7×) came from scalar forms that branched on random bits. Those are now selections, and the rows above were measured again on 2026-12-28, two runs, on a busy machine.

**Selections instead of branches** (scalar form, ns, before and after, baseline \| v3): `NoiseGrad32::perlin2` 40 → 10 \| 40 → 9; `NoiseGrad32::perlin3` 58 → 43 \| 54 → 41; `Worley32::worley2` 50 → 19 \| 50 → 19; `worley3` 152 → 71 \| 153 → 85 to 106. `Noise32::perlin2` and `perlin3` gain 5 % to 15 % in `scenarios_noise`; in another loop, where the compiler had kept the branches of `perlin2`, 32 → 7. What such a form costs depends on the loop around it.

**No gain, or a loss**

- Spring row 1.4× | 1.05×, soft limiter row 1.0× | 1.05×: LLVM already vectorises the scalar loop.
- `expNegSaturatedX8` is 0.88× | 0.94× the unguarded form: the price of the guard.
- `Crc32::crcRange` costs the same as copying the range and summing it (0.36 ns a byte in six runs of eight; two early runs showed 1.6×, not reproduced). It saves the allocation. `Adler32::updateRange` is about 2×.
- Optional results: `f32 | null` and `RayHit3f | null` against a flat struct with a `hit` field gave ratios between 0.78× and 1.5× in both directions, most within 5 %, with no consistent winner. The API keeps `T | null`.

**Voxel walk**, 921,600 rays, two runs a target, speed relative to the hand-written walk: `VoxelStride32` 0.80× to 1.06×, `VoxelStride64` 0.79× to 1.11×, `VoxelWalker32` 0.37× to 0.61×. Same first cell for every ray. Where the grid is nearly empty, `skipEmpty` over the distance field is 2.2× to 3.7×.

**FFT**: at the baseline the fused form wins for an odd `log2 n` and takes about twice the time for an even one; at v3 it wins at all eight sizes tested. `calibrate` picked the faster form in the 16 cases.

**One call** (ns): box manifold 226 | 212, EPA on two boxes 1,019 | 857, box-box GJK 223 | 216, box-cylinder GJK 1,248 | 1,199, `TwoBone3f` 22 | 18, `Fabrik3f` 502 | 476, path nearest point 2,516 | 2,793, sphere irradiance 31 | 28, alias draw 7.1 | 6.8 (10× a scan of 256 weights). Among 10,000 boxes: box grid 472 | 75, dynamic tree 2,693 | 2,137, list 28,628 | 19,730.

## Bundle-adjustment solver, 2026-12-30

Ryzen 9 9900X, Axle 0.25.0, before and after the rewrite of `SchurSystem`, written baseline | `x86-64-v3`. The first table is `scenarios_linalg3` (medians, one run); a banded system has almost no fill-in, so it shows the kernels and the kept pattern, not the order.

| Banded system, 6 unknowns per camera | Before | After |
|---|---|---|
| 100 cameras, `solve` | 2.86 ms \| 2.56 ms | 1.00 ms \| 0.63 ms |
| 300 cameras, `solve` | 7.88 ms \| 8.41 ms | 2.94 ms \| 2.82 ms |
| 300 cameras, `factorDamped` alone | - | 2.58 ms \| 1.71 ms |
| 300 cameras, one more right-hand side | - | 0.48 ms \| 0.57 ms |

The second is the camera and point pattern of a photogrammetry run, with random values: 118 cameras, 35,127 points, 108,335 couplings, 2,580 reduced blocks. Best of 12 rounds or more, ranges over repeated runs at the baseline. The factor has 3,573 blocks in camera order and 2,651 in the order the system picks.

| Observed pattern | Before | After |
|---|---|---|
| first `solveDamped` of a system | 40.5 to 43.9 ms | 9.4 to 11.7 ms |
| next `solveDamped` | 23.8 to 27.3 ms | 6.4 to 7.9 ms |
| `factorDamped`, pattern kept | - | 5.0 to 5.5 ms |
| one more right-hand side | - | 1.6 to 2.0 ms |
