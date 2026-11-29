# Changelog

## Unreleased

First complete version, written for Axle 0.23.0 and moved to Axle 0.24.0 (see the first entry). Measured figures are from the reference run of `doc/handbook/performance.md` (baseline \| `x86-64-v3`); the counts of checks and
property sheets are in the README.

### Axle 0.24.0 syntax

- Requires Axle 0.24.0 (`axle = ">=0.24"` in the manifest). `let mut` is `var`; a call that hands a variable to a `mut` parameter writes `mut` before it (`checkWidths(mut r)`); a struct a body changes in part is read out with `copy` (`var a2 = copy a;`).
- A lossy numeric conversion is never implicit, so the few places that relied on it say what they mean (`let third : f32 = 1.0 / 3.0;`, `as f32`, a test helper of the width of its operand). A float literal beside an `f32` takes its width, so the `as f32` on such literals is no longer needed.
- Test and benchmark code reads the random draws into named locals before they enter a larger call.
- The test program passes at the baseline, `x86-64-v3` and `x86-64-v4` (9,227,960 / 9,228,100 / 9,228,100 checks, 0 failures).

### Waves, water and particle fluids; pure formulas

- `Hyper32` / `Hyper64` (`sinh`, `cosh`, `tanh`, deterministic; `tanhX8`: 4.27× | 3.46× the scalar form, which is 0.59× | 0.67× the exponential form; f64 0.82× | 0.61×).
- `Waves32` / `Waves64` (dispersion and its inverse, capillary waves, phase and group speed, Gerstner surface and `gerstner8`: 8.93× | 14.56×; the inverse is 5.74× | 3.64× a 40-step fixed-point iteration), `Spectra64`, `Gamma64`, `Gaussian32` / `64`
  (`boxMullerX8` 5.69× | 10.36×), `HeightField32` / `64` and `FieldRows32` (bit-equal to the scalar form), `Optics32` / `64` (`fresnelUnpolarisedX8` 1.70× | 3.11×).
- `Sph32` / `Sph64` (six kernels with gradients and 2D forms, cohesion, Tait pressure, ideal gas, CFL limits, density-constraint helpers; `poly6X8` 2.46× | 1.76×), `GridFlow32` / `64` (back-tracing of orders 1 to 3, `catmullRom` and `monotoneCubic`, `rusanov` and `hll`, hydrostatic
  depth, Manning friction, red-black SOR: with the optimal factor the residual after 300 sweeps on 129 by 129 cells is 0.054 where factor 1 leaves 32.96), `FluidProps32` / `64`.
- `Barycentric2f` / `2d` (`weights8` 1.64× | 1.36×), `Brdf32::blinnPhong` and `blinnPhongX8` (3.35× | 3.69×; scalar 0.61× | 0.58× the platform `pow`), `Integrator32` / `64` (`semiImplicitX8` 1.53× | 1.10×), `Kinematics3f` / `3d`, `PortalPath2f` / `2d`, `Mat4f::blendWeighted`.
- Raw outputs: `doc/handbook/benchmarks/2026-11-28-formulas-baseline-x86-64-v2.txt`, `2026-11-28-formulas-x86-64-v3.txt`, `2026-11-28-fluids-baseline-x86-64-v2.txt`, `2026-11-28-fluids-x86-64-v3.txt`.
  The monotone cubic is 0.19× | 0.17× Catmull-Rom; `hll` is 0.77× | 0.78× `rusanov`.

### Scalar and exact arithmetic

- Constants rounded exactly to each width, float bits (`nextUp`, `ulp`, classification), `F32`/`F64` (`clamp`, `clampNumber`, `remainder`, `floorMod`, `hypot`, `lerp`, `smoothstep`, `nearAbs`/`nearRel`/`nearUlp`), conversions
  (saturating, checked, exact), and `Fma64`, a software fused multiply-add correctly rounded outside `[2^-250, 2^250]` too and with IEEE zero signs.
- Exact expansions (`twoSum`, `twoProduct`, expansion sums) behind the robust `orient2d` / `orient3d`.
- `IntMath`: `floorDiv` / `floorMod` for 32 and 64 bits (correct for negatives, `floorMod` by -1 is 0), `slotOf`, `chunkSplit`, `floorToInt`, `fract` (never 1.0), Morton keys, an `IRect` that works in 64 bits, exact `div255`, `mulDiv255`, `lerpU8`.
  `slotOf` is 1.30× \| 2.63× the two-division form with a run-time side.

### Elementary functions

- Argument reduction (Cody–Waite, Payne–Hanek), `Trig64` / `Trig32`, `sinFast` / `cosFast`, fast reciprocal and inverse square root with their measured errors (they lose to the hardware: 0.18× to 0.31× at the baseline).
- `FastMath32` (`exp2Fast`, `expFast`, `log2Fast`, `logFast`, `powFast`, `atanFast`, `atan2Fast`, `acosFast`, `asinFast`: minimax polynomials with a measured bound each, platform fallback outside the domain) and `FastArray32` on eight lanes
  (2.35× to 3.58× the platform loop at the baseline, 5.0× to 8.4× at v3). The scalar forms lose to the platform except `atan2Fast` at the baseline (1.40× for `x > 0`, 1.17× with both signs).
- A deterministic family that calls no platform function and is `@float(strict)`, so its results are the same at every build target: `Pure64` (`exp2` `exp` `expm1` `ln` `log2` `log1p` `pow`, 1 to 3 ulp against 90-digit references), `Pure32` and its eight- and
  sixteen-lane forms, `PureTrig32` / `PureTrig64`, `SinCosPure` (`sincosX8`: 11.5× \| 19.7× the platform's `sin` and `cos`), `Phase64::reduce`, `GaussRule`, `Chapman64` (39× an 80-node quadrature). 470 golden bit patterns guard the determinism.
  The scalar forms lose to the platform at the baseline (`pow` 0.34×, `log2` 0.38×).
- `Srgb32` / `Srgb64`, `Quadratic` (compensated discriminant), `Summation` and `RunningStats`, `Welford32`, `Ewma`, `ExposureMeter`.

### Noise, hashing, random numbers, interpolation

- `Noise64` (improved Perlin equal to Ken Perlin's reference, a table shuffled by `java.util.Random`, row kernel, octaves, simplex, value noise, fbm, domain warp), `Noise32` (hashed, scalar and eight lanes: `perlin3X8` 3.3× \| 5.4×), `Hash` (`mix64`, `hash3i`, eight-lane hashes,
  floats strictly below 1), `SplitMix64`, `Xoroshiro128pp`, `Pcg32`, `JavaRandom` (call for call), `Lemire` bounded integers, `Halton`, `R2`, `Sobol2` with Owen scrambling, hemisphere, sphere and disc maps.
- `Trilinear`, `Bilinear`, `CatmullRom`, `Spline1`, smooth steps. `mix` is exact at both ends. The row kernel of Perlin does not pay on a coarse column (0.95× to 0.97×).

### Vectors, matrices, rotations, projections

- Vectors, matrices, quaternions, dual quaternions, complex numbers, intervals and error tracking at both widths; lengths that do not overflow, a fast path for `length` and `normalized`, `inverse` with a Gauss–Jordan fallback.
- `Transformf` / `d` (TRS with `mul`, `inverse`, `lerp`, `toMat4`), `Mat4::timesAffine`, `composeTrs`, `Relative` (f64 to f32 relative to a camera), `Quat::integrate`, `fromEulerYxz` / `toEulerYxz`, `slerpPure` (deterministic; 2.2× to 2.5× slower than the platform's `slerp`),
  `Aabb2` `intersection` / `expandedBy`, `Vec4` unit vectors, `Mat2::toColumnMajor`, checked orthographic projections.
- Projections with depth 0 to 1 and y down (`perspectiveZoFlipY`, `orthographicZoFlipY`), reverse-Z (finite and infinite far), `unprojectPoint`, `Ray3::fromPixel`, `Frustum::corners`, `orthoFitToFrustum` (shadow-map fit anchored in world space), `Light32` / `Light64` (fall-off, spot cone).

### Geometry

- Shapes and queries, nearest points, SAT, frustum classification, robust predicates; `RayBatch32` (ray against box 7.9× \| 15.6×, triangle 11.0× \| 21.5×, on eight lanes), `VoxelWalker32` / `64` (anchor-relative, exact ties, no NaN on a zero direction;
  2.2× to 2.6× slower than a hand-written walk), `PseudoAngle` / `AngleBins`, `AngleBatch32` (`atan2` on lanes 15× \| 36×), `DistanceField` (5.5× \| 6.3×), `Swept3f` / `d` (swept box, move and collide, step up), `Reach32`.
- `Cull32` (spheres, boxes, clip-space outcodes, back faces), `Transform32` (points, directions, normals, clip coordinates), `Vec3Soa` and `Vec3Aosoa8` layouts, `Addressing32` (wrap modes, mip level). Batch kernels refuse an undersized output whole.

### Shading and post-processing on planar lanes

- `FastLanes32`, `Brdf32` (GGX without cancellation, Smith, Schlick, Fresnel), `ToneMap32` / `ToneMap8`, `Sh9`, `Filter32` (spatial filter, blur, Catmull-Rom upscale), `Shading8`, `Pack32` (rounded unorm / snorm, octahedral normals, half floats), `SortKey32`.
  Measured: normalise 3.1× \| 5.9×, SH9 4.3× \| 5.5×, tone map 3.4× \| 11.9×, spatial filter 2.1× \| 3.5×, exposure meter 2.6× \| 12×; the table-driven tone map loses to the formula on lanes (no gather).

### Linear algebra and the FFT

- LU, Householder QR, Cholesky, cyclic-Jacobi eigen, one-sided Jacobi SVD, conjugate gradient, Jacobi and Gauss–Seidel, `LinearSolve` with residual, backward error and a condition estimate (from the factors in hand, including a symmetric positive-definite form),
  `solveTransposed`. Dense and f64 only (ADR 0006).
- `FftPlan` / `Fft32` on planar arrays, one and two dimensions. It loses to the scalar transform at the baseline (0.47× to 0.97×) and wins 1.2× to 1.7× at v3.

### Wider lanes

- ADR 0008 records what each of the vector shapes of Axle 0.23.0 supports (`f32x4`, `f32x16`, `f64x2`, `f64x4`, `f64x8`, `u32x16`, `u64x4` and others; float lanes have no `abs`, `floor`, `sqrt`, float-to-integer conversion or gather).
- `ArrayOps64`, `Pure64X4`, `Blas64` inside `Matrix::timesVector` and the LU and Cholesky factorisations (`dot` 2.86× \| 8.93×, matrix-vector 2.16× \| 4.33×, LU at n = 200 408 \| 309 µs), and sixteen-lane `f32` forms (`FastLanes32X16`, `Pure32X16`, `HashX16`,
  `Noise32X16`, `Pack32X16`, `ArrayOps32X16`): they tie eight lanes at the baseline and at v3 and win 1.0× to 1.9× on AVX-512 targets. `f64x8` gives nothing over `f64x4`.

### Verification, documentation, benchmarks

- A property sheet per behaviour tied to its test, golden values computed in exact rational arithmetic, tests run at the baseline and at `x86-64-v3`, a determinism statement per function, ADRs 0000 to 0008, `CONVENTIONS.md`, `LIMITATIONS.md`,
  the coverage of the specification, and a CI workflow (format, type-check, tests on Windows and Linux).
- Benchmarks with raw outputs for every table of `doc/handbook/performance.md`, and the IR, HIR and assembly analysis at `-O0` to `-O3` (`f32x8.sum()` is a call into the runtime and is replaced by an inlined lane tree; `-O3` buys nothing over `-O2`;
  no bounds check is left in the SIMD, geometry or SVD/QR inner loops).
