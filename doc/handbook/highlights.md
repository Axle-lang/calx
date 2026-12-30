# Highlights, function by function

The detailed inventory behind the short tables of the [README](../../README.md), with the measured gain or loss of each family.
The protocol and the full tables are in [`performance.md`](performance.md); what is missing is in [`LIMITATIONS.md`](../../LIMITATIONS.md).

Each line says **what it is**, then **what it costs or gains**. Speed figures are *calx against a plain loop that computes the same thing*, written *baseline | `x86-64-v3`*. A figure below **1×** means calx loses, and the line says so.

## Scalar and numerics

| Feature | What it gives you |
|---|---|
| **Software fused multiply-add** | `Fma64::fma` rounds once (Boldo–Melquiond, round-to-odd) for every finite input whose result is normal or zero, keeps the IEEE sign of a zero, and scales huge or tiny factors by exact powers of two. Checked against rational golden rows and an independent implementation |
| **A sine that is right for `1e22`** | `Trig64::sin` reduces by Cody–Waite below 8·10⁵ and by Payne–Hanek above, then runs the fdlibm kernels: within 1 ulp up to `1.8e308`, `sin(-0.0)` is `-0.0`, an infinity gives a NaN |
| **Fast functions that report their cost** | `reciprocalApprox`, `rsqrtRefined`, `sqrtFast`, `divFast`, `sinFast` carry their measured error. **On a modern core the hardware divide beats them** (0.18× to 0.60×); they exist because the specification asks |
| **Fast `exp` `log` `pow` `atan2` `acos`** | `FastMath32`: minimax polynomials, a measured bound each (a couple of ulp), exact where they should be (`exp2Fast(n) = 2^n`). **Scalar: they lose** to the platform (0.24× to 0.73×; `atan2Fast` wins at the baseline only, 1.40× \| 0.90×). On eight lanes (`FastArray32`) they win **2.4× to 3.6× \| 5.0× to 8.4×** |
| **Colour, roots, statistics** | `Srgb32` / `64` (transfer function, 256-entry decode table, byte encode), `Quadratic` (compensated discriminant: the small root of `x² + 1e8 x + 1` is right to 1e-15), `Summation` and `RunningStats` (compensated sums; Welford with a merge) |
| **Float bits in one place** | `nextUp`, `nextDown`, `ulp`, `ulpDistance`, `copySign`, classification: the only `unsafe` in the library, behind a small tested class |

## Vectors, matrices, rotations

- **Lengths that do not overflow.** `length`, `normalize`, `projectOnto`, `angleTo` divide by the largest component first, so `(3e38, 3e38, 3e38)` still has a direction. Zero, infinite and NaN vectors have none; `normalizeOrZero` and `normalizeChecked` say which.
- **Inverses that survive a bad determinant.** `Mat4f::inverse` uses cofactors, and falls back to Gauss–Jordan with partial pivoting when the determinant is zero or out of range (`diag(1e-19, 1e-19, 1e-19, 1)` has determinant `1e-57`). `inverseChecked` answers `null` for a singular matrix.
- **Rotations that stay on the sphere.** `Quatf::slerp` takes its angle as `2·atan2(|a−b|, |a+b|)`, exact where an arccosine is not. `fromTwoVectors` is accurate to `eps / gap` for nearly opposite directions.
- **Clip spaces, named.** `Projectionf::perspective(ClipSpace::Vulkan, …)`: the projection, the frustum and the pixel ray take the same name, so they agree on depth and on `y`.
- **Lie groups.** `So3` and `Se3`: exp, log, composition, left and right Jacobians, adjoint, geodesic interpolation; checked from angle `1e-300` up to exactly π.

## Geometry, interpolation, predicates

- **Shapes and queries.** Rays, segments, planes, AABBs, OBBs, spheres, capsules, cylinders, triangles, frusta. Ray/box (slab), ray/sphere (stable quadratic), ray/triangle (Möller–Trumbore), nearest points (Ericson), SAT, frustum classification.
- **Orientation that is never wrong.** `orient2d`, `orient3d`, **`incircle` and `insphere`** (f64 and f32) use a floating-point filter, then exact expansion arithmetic (Shewchuk). The filter decides in **4.3 ns** (`incircle`) and **15 ns** (`insphere`); the exact path costs about **2.5 µs** and **10 to 15 µs**.
- **Spatial structures.** `Bvh` (build, refit, packet traversal), `NeighborGrid` (a cell is one multiply and a clamp; neighbours are contiguous rows tested eight at a time), `SweepAndPrune` (insertion sort on coherent frames), and `KdTree`. **The kd-tree wins for nearest and k-nearest** (8-nearest of 1e5 points: 825 ns against 57,443 ns for a loop) **and loses to the grid on radius queries** (722 ns against 298 ns).
- **Navigation.** `AStar` over a CSR graph (reusable workspace, binary heap), `GridGraph`, `PortalPath2f` (string pulling), `Steering`.
- **Intervals and error tracking.** `Intervalf` widens one float outward (two for `exp` and `ln`), no directed rounding. `Trackedf` carries an absolute bound through `+ − × ÷ √`; an overflow gives an *infinite* bound, never a NaN.
- **Curves and easing.** Hermite, Catmull–Rom, Bézier (de Casteljau, exact at both ends), angle wrapping into `(-π, π]` or `[0, 2π)`, the easing family, and `Lut1d32` (table with linear or monotone-cubic reads; sRGB decode **5.5× to 13×** the formula).

## Linear algebra

- **`solve`, not `inverse`.** `LinearSolve::solve` picks Cholesky, LU, QR or SVD from the matrix and returns a `Solution`: residual, backward error, a Hager condition estimate, and the forward-error bound they imply. In short, how many digits you can believe.
- **Full decompositions.** LU with partial pivoting, Householder QR, Cholesky, cyclic-Jacobi symmetric eigen, one-sided Jacobi SVD (scale-invariant, honest about a NaN), conjugate gradient, Jacobi, Gauss–Seidel.
- **Bundle-adjustment solvers.** `BlockSparseSpd` and `BlockCholesky` (block-CSR), `SchurSystem` (reduce the cameras, back-substitute the points). A 300-camera banded system takes **2.9 ms against 122 ms** dense, and 0.6 to 1.0 ms against 7 to 8 ms at 100 cameras. An optimiser keeps one system: `factorDamped` once, `solveFactored` for each right-hand side, no allocation from one linearisation to the next.
- **Small blocks without allocation.** `Small3`, `Small4`, `Small6` (unrolled Cholesky 2.5× the generic one; `mulWide` 5.5× | 6.3× `Matrix::mul`) and `CgWorkspace`, a Jacobi-preconditioned CG that allocates nothing per solve.
- **Bad input is an answer, not a crash.** `…Checked` forms say `null` on mismatched shapes; the iterative solvers return `converged = false`; CG reports the *true* `|b − A x|`, not the drifting recurrence.

## Hashing, bits and data structures

| Feature | What it gives you | Measured |
|---|---|---|
| **`Hash64`, `Fingerprint128`** | FNV-1a (32 and 64 bit, published vectors), a word-at-a-time mix, a 128-bit comparison fingerprint (not cryptographic) | word mix **4.1× \| 4.0×** the byte loop |
| **`Crc32`, `Adler32`** | table and slicing-by-8 forms | slicing-by-8 **4.2× \| 4.2×** |
| **`PackKey`** | 21 bits per axis chunk keys with a bias, exact round trip | |
| **`HashX4`** | `u64x4` hashes bit-identical to `Hash::mix64` and to a common voxel lattice hash | **no gain**: 1.06× \| 1.02×, and `lattice24X4` 0.83× \| 0.79× |
| **`BitSet`, `Popcount`** | words of 64 bits, `count`, `nextSet`, Hamming-256 and a tiled nearest-descriptor matcher | `count` about **30× \| 20×** a bit loop; the lane popcount and the tiled matcher **tie** the scalar code |
| **`I64Map`, `StampSet`, `SlotCache`** | open addressing with backward-shift removal; `clear` in O(1) by generation; an LRU with O(1) find and eviction | `getOr` 1.2 ns at 64 entries (a scan: 12.4 ns); clear **1.7 to 3 ns** against 260 to 340 ns to zero 16,384 cells |
| **`PrefixSum`, `SortKey32`, `SortKey64`** | stable radix sorts on float, `i64` and `f64` keys; scans | `SortKey32` 10× at 1e5 keys; `SortKey64` **7× to 17×** the merge sort at 1e5 to 1e6 keys, **0.9×** at 1e3 |
| **`VoxelMask16`** | visible faces and greedy meshing on 16 × 16 bit-masks | visible faces **2.8 ns against 990 ns** for a cell loop; the greedy pass is slower at v3 than at the baseline |

## SIMD

- **Kernels that say when they win.** `Transform32::points`, `normalize`, `Cull32::spheres`, `ArrayOps32` (`dot`, `sum`, `axpy`, `clamp`, `countLess`, `sumFinite`) over a structure-of-arrays `Vec3Soa`, each with a scalar twin it is tested against. Lanes help `normalize` (4.3× | 6.7×) and `dot` (6.3× | 15.6×); the layout alone helps `points` and `cull`.
- **Packing, sorting, projection.** `Pack32` (rounded 8-bit packing, octahedral normals, half floats), exact `IntMath::div255`, depth 0 to 1 projections with y down (`ClipSpace::Vulkan`, reversed depth, `unproject`, pixel rays, shadow-map fits). Where a kernel lost (the exact box cull on eight lanes), the benchmark says so.
- **Graphics kernels.** `Raster32`, `Shade32`, `Skin32`, `Particles32`, `Rgba8` (and a 16-lane form).
- **Two batch layouts.** `Vec3Soa` (three streams) and `Vec3Aosoa8` (blocks of eight, one stream): equal in cache, the blocked one 1.05× to 1.20× faster from memory, and slower for scalar code. Neither is imposed.
- **Wider lanes, only where they win.**
  - `ArrayOps64` on `f64x4`: `dot` 2.9× to 8.9×, `sumFinite` 6× to 11×, `clamp` 16×.
  - `Pure64X4`: 1.1× to 5.6×. `Blas64` inside `Matrix::mulVec`, LU and Cholesky: 2.2× to 4.3×.
  - Sixteen `f32` lanes **tie eight at the baseline and at v3** (and lose on `sum`), and win 1.0× to 1.9× on AVX-512.
  - `f64x8` gives nothing over `f64x4`. Float lanes have no `abs`, `floor`, `sqrt` or gather (ADR 0008).
- **Written against what the compiler really does.** In Axle 0.24 (not measured again on 0.25) `f32x8.sum()`, `max()` and `fma` are calls into the runtime through memory, so the kernels add lanes by extraction and write `a * b + c`; the IR of `dot` has no call left.

## Deterministic maths, noise, rays and shading

- **Deterministic maths with no platform call.**
  - `Pure64` (`exp2` `exp` `expm1` `ln` `log2` `log1p` `pow`): 1 to 3 ulp against 90-digit references. Also `Pure32` and its eight-lane forms, `PureTrig32` / `64`, `SinCosPure`, `GaussRule`, `Chapman64`.
  - `sincosX8` is **11.5× | 19.7×** the platform's sin and cos; `Chapman64` is 39× an 80-node quadrature.
  - The scalar forms **lose** at the baseline (`pow` 0.34×, `log2` 0.38×); the eight-lane forms win 3.4× to 19.7×.
- **Which bits are promised.**
  - *Accuracy* is the contract everywhere.
  - *Identical bits* at the baseline and at v3 are promised only for the `@float(strict)` functions: `Pure64`, `Pure32`, `sincosX8`, `Phase64::reduce`, `PureTrig32` / `64`, `GaussRule::make`, `Chapman64`, the normalised `Vec` forms. They are guarded by 470 golden bit patterns.
  - `FastMath32`, `FastLanes32` and the other lane kernels agree within tolerance; last bits may differ.
- **Noise, hashing, random numbers.**
  - Improved Perlin (equal to Ken Perlin's reference, table shuffled by `java.util.Random`), simplex, value noise, fbm, in scalar, row and eight-lane forms (`perlin3X8` 3.3× | 5.4×).
  - `Hash`, `JavaRandom` (call for call), Xoroshiro128++, PCG32, Halton, R2, Sobol; `IntMath` (`floorMod`, Morton keys, `slotOf`).
  - It did not pay on a coarse terrain column (0.97× | 0.95×) or for `floorF64ToI32` (no faster than a cast).
- **Rays, voxels, distance fields.**
  - `VoxelStride32` / `64`: the plain walk, **0.79× to 1.11×** the speed of a hand-written one, with the same cells. `VoxelWalker32` / `64` (tie rule as a parameter, no accumulation) runs at 0.37× to 0.61×: it buys robustness, not speed.
  - `RayBatch32`: box 7.9× | 15.6×, triangle 11.0× | 21.5×. `AngleBatch32`: `atan2` 15× | 36×. `DistanceField`: 5.5× | 6.3×.
  - Also `Swept3f` / `d` and `Reach32`.
- **Shading and post-processing.** `FastLanes32`, `Brdf32` (GGX, Smith, Schlick), `ToneMap32` / `8`, `Sh9`, `Filter32`, `Welford32`, `ExposureMeter`.

  | Kernel | Gain |
  |---|---|
  | spatial filter | 2.1× \| 3.5× |
  | exposure meter | 2.6× \| 12× |
  | tone map | 3.4× \| 11.9× |
  | GGX | 1.6× \| 3.1× |
  | SH9 | 4.3× \| 5.5× |
  | normalise | 3.1× \| 5.9× |

- **Transforms and animation.**
  - `Transformf` / `d`, `Quat::integrate`, `fromEulerYxz`, `slerpPure` (deterministic, **2.2× to 2.5× slower** than the platform's), `Relative` (f64 to f32 relative to the camera), finite reverse-Z.
  - `mulAffine` is no faster than `mul` (LLVM already skips the zeros).
- **Waves, water, particle fluids.**
  - `Waves32` / `64`: dispersion and its inverse by Newton, capillary waves, a Gerstner surface with exact normals (`gerstnerX8` 8.9× | 14.6×).
  - `Spectra64` (Pierson–Moskowitz, JONSWAP, Phillips), `Gamma64`, `Gaussian32` / `64`, `HeightField32` / `64`, `Optics32` / `64` (exact Fresnel, Beer–Lambert).
  - `Sph32` / `64` (poly6, spiky, viscosity, Tait pressure, CFL limits), `GridFlow32` / `64` (back-tracing, Rusanov and HLL fluxes, red-black SOR), `FluidProps32` / `64`.
  - `Phasor32` / `64` and `OceanRows32` step an ocean row **12× to 14× | 26× to 28×** (sine-cosine form) and **39× to 47× | 49× to 68×** (phasor form) the per-texel `Trig32` loop.
  - Where it lost: `Hyper32::tanh` 0.59× | 0.67× the exponential form it replaces, the monotone cubic 0.19× | 0.17× Catmull–Rom, `hll` 0.77× | 0.78× `rusanov`.
- **Pure formulas for raster, integration, paths.** `Barycentric2f` / `2d` (top-left rule, perspective-correct weights; 1.6× | 1.4×), `Brdf32::blinnPhong` (3.4× | 3.7× on eight lanes, the scalar form 0.6×), `Integrator32` / `64` (Euler, semi-implicit, Verlet, RK4), `Kinematics3f` / `3d`, `PortalPath2f` / `2d`, `Mat4f::blendWeighted`.
- **The FFT.** `Fft32` / `FftPlan`: planar arrays, forward and inverse, one and two dimensions. **Loses to the scalar transform at the baseline** (0.47× to 0.97×), wins 1.2× to 1.7× at v3. `FftPlan::calibrate` picks the faster of its two forms.

## For engines: motion, contact, light, sound

Added on 2026-12-27; every line is a function of numbers, with its error in the sheet named.

| Area | What it gives you | Sheet |
|---|---|---|
| **Contact** | box, capsule and sphere manifolds with ids that survive a small move; GJK and EPA for boxes, cylinders, cones and hulls, with a proven lower bound; first contact of turning solids; mass properties of a mesh | [`contact`](../properties/contact.md) |
| **Queries** | rays and sweeps against round solids, height fields, a dynamic tree, a box grid, hulls, triangulation, flow fields | [`queries`](../properties/queries.md) |
| **Motion** | springs exact for any time step, swing and twist, two-bone and FABRIK limbs, paths by arc length | [`motion`](../properties/motion.md) |
| **Noise** | gradients, cellular, tiled, curl and ridged forms; the eight-lane forms run 1.4× to 4.1× \| 2.5× to 6.8× the scalar ones | [`noisefields`](../properties/noisefields.md) |
| **Light and colour** | visible-normal sampling, exact sphere and disc irradiance, Rec.2020, P3 and OkLab; image filters 2.4× to 6.5× \| 2.0× to 10× on eight lanes | [`lighting`](../properties/lighting.md) |
| **Water and air** | shallow-water flux 2.7× \| 10.4× on eight lanes, phase functions, participating media, sun and moon | [`media`](../properties/media.md) |
| **Sound** | biquads, a sinc resampler, band-limited waves, gain and distance curves | [`audio`](../properties/audio.md) |
