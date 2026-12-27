<div align="center">

# 📐 calx

### The common math library of the [**Axle**](https://axle-lang.dev) ecosystem — every function says **what it computes, over which domain, with which error**

**Not a pile of formulas.** A math library fails quietly:

- a normalisation that returns zero for a vector that is merely large,
- a sine that is right to a decimal and wrong to an ulp,
- a determinant that underflows,
- a "fast" function that is slower than the instruction it replaces.

calx is written the other way round: **the contract is part of the name, the edge cases are tests, the numbers are measured, and what is not done is written down.**

<p align="center">
  <a href="https://axle-lang.dev"><img alt="Powered by Axle 0.24" src="https://img.shields.io/badge/powered%20by-Axle%200.24-5B4BE1?style=for-the-badge&labelColor=1b1b2b"></a>
  <a href="LIMITATIONS.md"><img alt="Honest: limitations are listed" src="https://img.shields.io/badge/limitations-listed%2C%20one%20by%20one-FF7A45?style=for-the-badge&labelColor=1b1b2b"></a>
</p>
<p align="center">
  <img alt="Precision: f32 and f64" src="https://img.shields.io/badge/precision-f32%20%C2%B7%20f64-1D6FB8?style=flat-square&labelColor=1b1b2b">
  <img alt="Dependencies: none" src="https://img.shields.io/badge/dependencies-none-2E7D32?style=flat-square&labelColor=1b1b2b">
  <img alt="Unsafe: scalar/bits only" src="https://img.shields.io/badge/unsafe-scalar%2Fbits%20only-9C27B0?style=flat-square&labelColor=1b1b2b">
  <img alt="Properties: one sheet each, tied to a test" src="https://img.shields.io/badge/properties-sheet%20%E2%86%94%20test-1D6FB8?style=flat-square&labelColor=1b1b2b">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-555555?style=flat-square&labelColor=1b1b2b">
</p>

<img src="doc/img/layers.png" width="860" alt="calx layers, first design (seven layers): simd on top may import scalar, core, geometry and numerics; geometry, interpolation and linalg may import scalar and core; core and numerics may import scalar; scalar imports nothing. The table in the Architecture section is the current one: simd is split in three">

<br>

<sub><a href="#-at-a-glance">At a glance</a> · <a href="#-highlights">Highlights</a> · <a href="#-quick-start">Quick start</a> · <a href="#-whats-in-the-box">What's in the box</a> · <a href="#-the-contract">Contract</a> · <a href="#%EF%B8%8F-architecture">Architecture</a> · <a href="#-performance">Performance</a> · <a href="#-honest-status">Status</a> · <a href="CONVENTIONS.md">Conventions</a> · <a href="LIMITATIONS.md">Limitations</a> · <a href="https://axle-lang.dev">Axle ↗</a></sub>

</div>

---

> **calx** *(n.)* — Latin for the small stone a Roman counted with; *calculus* is its diminutive, and *to calculate* is
> to move pebbles. A stone is a fine thing to count with and a poor thing to trust unless you know exactly how
> it was cut. That is the whole library: arithmetic you can count on, with the cut written on the stone.

> **Status.** Everything below is implemented, built and run with Axle 0.25.0 on Windows (2026-12-27).
>
> | Target | Checks | Failures |
> |---|---|---|
> | default | **24,651,703** | **0** |
> | `--target-cpu x86-64-v3` | **24,654,225** | **0** |
> | `--target-cpu x86-64-v4` | **24,654,225** | **0** |
>
> They run against **1,298 property IDs** that each name their test.
>
> - **Not done:** no AVX-512-specific or NEON backend, no f32 QR/SVD/eigen, no ILU preconditioner, no formal proofs.
> - **Measured to be disappointing:** the "fast" reciprocal, square root and sine lose to the hardware on the machine used.
>
> Both are detailed in [`LIMITATIONS.md`](LIMITATIONS.md) and [`doc/handbook/performance.md`](doc/handbook/performance.md).

## 📊 At a glance

| | |
|---|---|
| **Language** | 100% [Axle](https://axle-lang.dev) — no C, no bindings, no dependency. The only `unsafe` in the library is the float-bits bridge in `scalar/bits` |
| **Scope** | Scalar operations at f32 and f64, vectors, matrices, quaternions, dual quaternions, complex numbers, intervals and error tracking, geometry and robust predicates, interpolation, argument reduction and trigonometry, fast reciprocal and square root, dense linear algebra, and SIMD kernels |
| **Precision** | f32 **and** f64, both first-class: every f64 file is the f32 one with the f64 names (both committed, kept in step by hand), and the test of an f32 class has a twin for f64 — both widths run the same assertions with the tolerance of their own epsilon |
| **Conventions** | Right-handed, column-major, column vectors (`M · v`, and `a.times(b)` applies `b` first), Hamilton quaternions `(x, y, z, w)`, OpenGL clip space with explicit `…Zo` variants for 0…1. Fixed once, in ADRs |
| **The contract** | In the name — `Fast`, `Approx`, `Checked`, `OrZero`, `Exact` — and in every doc comment: `Domain`, `Error`, `Special` (NaN, ±0, ±inf, subnormals), `Property` |
| **Failure** | Never an exception in a hot function: a documented value (`OrZero`), `null` (`Checked`), or a NaN by IEEE rules |
| **Verification** | A property sheet per behaviour (a stable ID, a statement, a domain, a level that says whether it is *derived*, *tested* or *measured*), joined to its test; golden values computed outside the library in exact rational arithmetic |
| **Known limits** | All of them, with what each would take to lift: [`LIMITATIONS.md`](LIMITATIONS.md) |

## ✨ Highlights

Each line says **what it is**, then **what it costs or gains**. Speed figures are *calx against a plain loop that computes the same thing*, written *baseline | `x86-64-v3`*. A figure below **1×** means calx loses, and the line says so.

> **Jump to:** [Scalar and numerics](#-scalar-and-numerics) · [Vectors and rotations](#-vectors-matrices-rotations) · [Geometry](#-geometry-interpolation-predicates) · [Linear algebra](#-linear-algebra) · [Hashing and data structures](#-hashing-bits-and-data-structures) · [SIMD](#-simd) · [Deterministic maths, noise, rays, shading](#-deterministic-maths-noise-rays-and-shading)

### 🔢 Scalar and numerics

| Feature | What it gives you |
|---|---|
| **Software fused multiply-add** | `Fma64::fma` rounds once (Boldo–Melquiond, round-to-odd) for every finite input whose result is normal or zero, keeps the IEEE sign of a zero, and scales huge or tiny factors by exact powers of two. Checked against rational golden rows and an independent implementation |
| **A sine that is right for `1e22`** | `Trig64::sin` reduces by Cody–Waite below 8·10⁵ and by Payne–Hanek above, then runs the fdlibm kernels: within 1 ulp up to `1.8e308`, `sin(-0.0)` is `-0.0`, an infinity gives a NaN |
| **Fast functions that report their cost** | `reciprocalApprox`, `rsqrtRefined`, `sqrtFast`, `divFast`, `sinFast` carry their measured error. **On a modern core the hardware divide beats them** (0.18× to 0.60×); they exist because the specification asks |
| **Fast `exp` `log` `pow` `atan2` `acos`** | `FastMath32`: minimax polynomials, a measured bound each (a couple of ulp), exact where they should be (`exp2Fast(n) = 2^n`). **Scalar: they lose** to the platform (0.24× to 0.73×; `atan2Fast` wins at the baseline only, 1.40× \| 0.90×). On eight lanes (`FastArray32`) they win **2.4× to 3.6× \| 5.0× to 8.4×** |
| **Colour, roots, statistics** | `Srgb32` / `64` (transfer function, 256-entry decode table, byte encode), `Quadratic` (compensated discriminant: the small root of `x² + 1e8 x + 1` is right to 1e-15), `Summation` and `RunningStats` (compensated sums; Welford with a merge) |
| **Float bits in one place** | `nextUp`, `nextDown`, `ulp`, `ulpDistance`, `copySign`, classification: the only `unsafe` in the library, behind a small tested class |

### 🧮 Vectors, matrices, rotations

- **Lengths that do not overflow.** `length`, `normalized`, `projectedOnto`, `angleTo` divide by the largest component first, so `(3e38, 3e38, 3e38)` still has a direction. Zero, infinite and NaN vectors have none; `normalizedOrZero` and `normalizedChecked` say which.
- **Inverses that survive a bad determinant.** `Mat4f::inverse` uses cofactors, and falls back to Gauss–Jordan with partial pivoting when the determinant is zero or out of range (`diag(1e-19, 1e-19, 1e-19, 1)` has determinant `1e-57`). `inverseChecked` answers `null` for a singular matrix.
- **Rotations that stay on the sphere.** `Quatf::slerp` takes its angle as `2·atan2(|a−b|, |a+b|)`, exact where an arccosine is not. `fromTwoVectors` is accurate to `eps / gap` for nearly opposite directions.
- **Two clip spaces, named.** `perspective` is OpenGL (−1…1), `perspectiveZo` is Vulkan / Direct3D (0…1). A change of convention is a named function, never a flag.
- **Lie groups.** `So3` and `Se3`: exp, log, composition, left and right Jacobians, adjoint, geodesic interpolation; checked from angle `1e-300` up to exactly π.

### 📏 Geometry, interpolation, predicates

- **Shapes and queries.** Rays, segments, planes, AABBs, OBBs, spheres, capsules, cylinders, triangles, frusta. Ray/box (slab), ray/sphere (stable quadratic), ray/triangle (Möller–Trumbore), nearest points (Ericson), SAT, frustum classification.
- **Orientation that is never wrong.** `orient2d`, `orient3d`, **`incircle` and `insphere`** (f64 and f32) use a floating-point filter, then exact expansion arithmetic (Shewchuk). The filter decides in **4.3 ns** (`incircle`) and **15 ns** (`insphere`); the exact path costs about **2.5 µs** and **10 to 15 µs**.
- **Spatial structures.** `Bvh` (build, refit, packet traversal), `NeighborGrid` (a cell is one multiply and a clamp; neighbours are contiguous rows tested eight at a time), `SweepAndPrune` (insertion sort on coherent frames), and `KdTree`. **The kd-tree wins for nearest and k-nearest** (8-nearest of 1e5 points: 825 ns against 57,443 ns for a loop) **and loses to the grid on radius queries** (722 ns against 298 ns).
- **Navigation.** `AStar` over a CSR graph (reusable workspace, binary heap), `GridGraph`, `Funnel` (string pulling), `Steering`.
- **Intervals and error tracking.** `Intervalf` widens one float outward (two for `exp` and `ln`), no directed rounding. `Trackedf` carries an absolute bound through `+ − × ÷ √`; an overflow gives an *infinite* bound, never a NaN.
- **Curves and easing.** Hermite, Catmull–Rom, Bézier (de Casteljau, exact at both ends), angle wrapping into `(-π, π]` or `[0, 2π)`, the easing family, and `Lut1d32` (table with linear or monotone-cubic reads; sRGB decode **5.5× to 13×** the formula).

### 🧱 Linear algebra

- **`solve`, not `inverse`.** `LinearSolve::solve` picks Cholesky, LU, QR or SVD from the matrix and returns a `Solution`: residual, backward error, a Hager condition estimate, and the forward-error bound they imply. In short, how many digits you can believe.
- **Full decompositions.** LU with partial pivoting, Householder QR, Cholesky, cyclic-Jacobi symmetric eigen, one-sided Jacobi SVD (scale-invariant, honest about a NaN), conjugate gradient, Jacobi, Gauss–Seidel.
- **Bundle-adjustment solvers.** `BlockSparseSpd` and `BlockCholesky` (block-CSR), `SchurSystem` (reduce the cameras, back-substitute the points). A 300-camera banded system takes **8 ms against 117 ms** dense (14× to 15×; 2.5× to 2.8× at 100 cameras).
- **Small blocks without allocation.** `Small3`, `Small4`, `Small6` (unrolled Cholesky 2.5× the generic one; `mulWide` 5.5× | 6.3× `Matrix::times`) and `CgWorkspace`, a Jacobi-preconditioned CG that allocates nothing per solve.
- **Bad input is an answer, not a crash.** `…Checked` forms say `null` on mismatched shapes; the iterative solvers return `converged = false`; CG reports the *true* `|b − A x|`, not the drifting recurrence.

### 🔑 Hashing, bits and data structures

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

### ⚡ SIMD

- **Kernels that say when they win.** `Transform32::points`, `normalize`, `Cull32::spheres`, `ArrayOps32` (`dot`, `sum`, `axpy`, `clamp`, `countLess`, `sumFinite`) over a structure-of-arrays `Vec3Soa`, each with a scalar twin it is tested against. Lanes help `normalize` (4.3× | 6.7×) and `dot` (6.3× | 15.6×); the layout alone helps `points` and `cull`.
- **Packing, sorting, projection.** `Pack32` (rounded 8-bit packing, octahedral normals, half floats), exact `IntMath::div255`, depth 0 to 1 projections with y down (`perspectiveZoFlipY`, reverse-Z, `unproject`, pixel rays, shadow-map fits). Where a kernel lost (the exact box cull on eight lanes), the benchmark says so.
- **Graphics kernels.** `Raster32`, `Shade32`, `Skin32`, `Particles32`, `Rgba8` (and a 16-lane form).
- **Two batch layouts.** `Vec3Soa` (three streams) and `Vec3Aosoa8` (blocks of eight, one stream): equal in cache, the blocked one 1.05× to 1.20× faster from memory, and slower for scalar code. Neither is imposed.
- **Wider lanes, only where they win.**
  - `ArrayOps64` on `f64x4`: `dot` 2.9× to 8.9×, `sumFinite` 6× to 11×, `clamp` 16×.
  - `Pure64X4`: 1.1× to 5.6×. `Blas64` inside `Matrix::timesVector`, LU and Cholesky: 2.2× to 4.3×.
  - Sixteen `f32` lanes **tie eight at the baseline and at v3** (and lose on `sum`), and win 1.0× to 1.9× on AVX-512.
  - `f64x8` gives nothing over `f64x4`. Float lanes have no `abs`, `floor`, `sqrt` or gather (ADR 0008).
- **Written against what the compiler really does.** In Axle 0.24 `f32x8.sum()`, `max()` and `fma` are calls into the runtime through memory, so the kernels add lanes by extraction and write `a * b + c`; the IR of `dot` has no call left.

### 🧰 Deterministic maths, noise, rays and shading

- **Deterministic maths with no platform call.**
  - `Pure64` (`exp2` `exp` `expm1` `ln` `log2` `log1p` `pow`): 1 to 3 ulp against 90-digit references. Also `Pure32` and its eight-lane forms, `PureTrig32` / `64`, `SinCosPure`, `GaussRule`, `Chapman64`.
  - `sincosX8` is **11.5× | 19.7×** the platform's sin and cos; `Chapman64` is 39× an 80-node quadrature.
  - The scalar forms **lose** at the baseline (`pow` 0.34×, `log2` 0.38×); the eight-lane forms win 3.4× to 19.7×.
- **Which bits are promised.**
  - *Accuracy* is the contract everywhere.
  - *Identical bits* at the baseline and at v3 are promised only for the `@float(strict)` functions: `Pure64`, `Pure32`, `sincosX8`, `Phase64::reduce`, `PureTrig`, `GaussRule::make`, `Chapman64`, the normalised `Vec` forms. They are guarded by 470 golden bit patterns.
  - `FastMath32`, `FastLanes32` and the other lane kernels agree within tolerance; last bits may differ.
- **Noise, hashing, random numbers.**
  - Improved Perlin (equal to Ken Perlin's reference, table shuffled by `java.util.Random`), simplex, value noise, fbm, in scalar, row and eight-lane forms (`perlin3X8` 3.3× | 5.4×).
  - `Hash`, `JavaRandom` (call for call), Xoroshiro128++, PCG32, Halton, R2, Sobol; `IntMath` (`floorMod`, Morton keys, `slotOf`).
  - It did not pay on a coarse terrain column (0.97× | 0.95×) or for `floorToInt` (no faster than a cast).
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
  - `timesAffine` is no faster than `times` (LLVM already skips the zeros).
- **Waves, water, particle fluids.**
  - `Waves32` / `64`: dispersion and its inverse by Newton, capillary waves, a Gerstner surface with exact normals (`gerstner8` 8.9× | 14.6×).
  - `Spectra64` (Pierson–Moskowitz, JONSWAP, Phillips), `Gamma64`, `Gaussian32` / `64`, `HeightField32` / `64`, `Optics32` / `64` (exact Fresnel, Beer–Lambert).
  - `Sph32` / `64` (poly6, spiky, viscosity, Tait pressure, CFL limits), `GridFlow32` / `64` (back-tracing, Rusanov and HLL fluxes, red-black SOR), `FluidProps32` / `64`.
  - `Phasor32` / `64` and `OceanRows32` step an ocean row **12× to 14× | 26× to 28×** (sine-cosine form) and **39× to 47× | 49× to 68×** (phasor form) the per-texel `Trig32` loop.
  - Where it lost: `Hyper32::tanh` 0.59× | 0.67× the exponential form it replaces, the monotone cubic 0.19× | 0.17× Catmull–Rom, `hll` 0.77× | 0.78× `rusanov`.
- **Pure formulas for raster, integration, paths.** `Barycentric2f` / `2d` (top-left rule, perspective-correct weights; 1.6× | 1.4×), `Brdf32::blinnPhong` (3.4× | 3.7× on eight lanes, the scalar form 0.6×), `Integrator32` / `64` (Euler, semi-implicit, Verlet, RK4), `Kinematics3f` / `3d`, `PortalPath2f` / `2d`, `Mat4f::blendWeighted`.
- **The FFT.** `Fft32` / `FftPlan`: planar arrays, forward and inverse, one and two dimensions. **Loses to the scalar transform at the baseline** (0.47× to 0.97×), wins 1.2× to 1.7× at v3.

### 🧩 For engines: motion, contact, light, sound

Added on 2026-12-27; every line is a function of numbers, with its error in the sheet named.

| Area | What it gives you | Sheet |
|---|---|---|
| **Contact** | box, capsule and sphere manifolds with ids that survive a small move; GJK and EPA for boxes, cylinders, cones and hulls, with a proven lower bound; first contact of turning solids; mass properties of a mesh | [`contact`](doc/properties/contact.md) |
| **Queries** | rays and sweeps against round solids, height fields, a dynamic tree, a box grid, hulls, triangulation, flow fields | [`queries`](doc/properties/queries.md) |
| **Motion** | springs exact for any time step, swing and twist, two-bone and FABRIK limbs, paths by arc length | [`motion`](doc/properties/motion.md) |
| **Noise** | gradients, cellular, tiled, curl and ridged forms; the eight-lane forms run 1.4× to 4.1× \| 2.5× to 6.8× the scalar ones | [`noisefields`](doc/properties/noisefields.md) |
| **Light and colour** | visible-normal sampling, exact sphere and disc irradiance, Rec.2020, P3 and OkLab; image filters 2.4× to 6.5× \| 2.0× to 10× on eight lanes | [`lighting`](doc/properties/lighting.md) |
| **Water and air** | shallow-water flux 2.7× \| 10.4× on eight lanes, phase functions, participating media, sun and moon | [`media`](doc/properties/media.md) |
| **Sound** | biquads, a sinc resampler, band-limited waves, gain and distance curves | [`audio`](doc/properties/audio.md) |

## 🚀 Quick start

```toml
# your-program/axle.toml
[package]
name = "your-program"

[dependencies]
calx = { path = "../calx" }
```

```rs
use calx::{
    Aabb3f, Fma64, Intersect3f, Intervalf, LinearSolve, Mat4f, Matrix, Predicate64, Quatf, Ray3f, SolverKind, Trig64,
    Vec2d, Vec3f
};

fn main() : i32 {
    // Vectors, quaternions, matrices: right-handed, column-major, `a.times(b)` applies `b` first.
    let turn = Quatf::fromAxisAngle(Vec3f::unitY(), 1.5707964);
    let m = Mat4f::fromTrs(Vec3f::make(1.0, 2.0, 3.0), turn, Vec3f::splat(2.0));
    let p = m.transformPoint(Vec3f::unitX());                 // (1, 2, 1): a quarter turn about Y, scaled by 2

    // A ray against a box: a distance, or `null` for a miss.
    let box = Aabb3f::make(Vec3f::make(-1.0, -1.0, -1.0), Vec3f::make(1.0, 1.0, 1.0));
    let hit = Intersect3f::rayAabb(Ray3f::make(Vec3f::make(0.0, 0.0, 5.0), Vec3f::make(0.0, 0.0, -1.0)), box);

    // Robust geometry: the sign of a determinant that a naive formula gets wrong.
    let side = Predicate64::orientation2d(Vec2d::make(0.0, 0.0), Vec2d::make(1.0, 1.0), Vec2d::make(2.0, 2.0));

    // Numerics with a stated contract: one rounding, and a sine reduced exactly.
    let tail = Fma64::fma(1.0000000000000002, 1.0000000000000002, -1.0000000000000004);   // 2^-104, exactly
    let s = Trig64::sin(1.0e22);                                                          // -0.8522008497671888

    // A solve that reports its evidence instead of just an answer.
    let rows : f64[] = [4.0, 1.0, 1.0, 3.0];
    let rhs : f64[] = [1.0, 2.0];
    let sol = LinearSolve::solve(Matrix::fromRowMajor(2, 2, rows), rhs);   // Cholesky; sol.residualNorm, sol.conditionEstimate

    // An interval that is certain to contain the true result.
    let wide = Intervalf::make(0.1, 0.2).plus(Intervalf::make(0.2, 0.3));

    println("${p.x} ${p.y} ${p.z} hit=${hit != null} orient=${side} tail=${tail} sin=${s}");
    println("x=${sol.x[0]},${sol.x[1]} cholesky=${sol.method == SolverKind::Cholesky} residual=${sol.residualNorm} [${wide.lo}, ${wide.hi}]");
    return 0;
}
```

That program was built and run as written. It prints `1.0000001192092896 2 1.0000001192092896 hit=true orient=0 …`: the first and last coordinates are `1 + 2⁻²³` because π/2 is not representable in f32.

Every public name is re-exported flat from the crate root, so `use calx::Vec3f;` is all a consumer writes.

### Prerequisite

The Axle compiler, **0.24.0 or newer**:

```bash
axle --version      # must print 0.24.0 or higher
```

The library itself needs nothing else. Nothing else is needed to build or test it.

## 📦 What's in the box

| Layer | What you use |
|---|---|
| **`scalar`** | `Consts32` / `Consts64` (π, τ, e, √2… each rounded exactly, with its error in ulps), `Bits32` / `Bits64`, `F32` / `F64` (`clamp`, `remainder`, `floorMod`, `roundHalfEven`, `smoothstep`, `hypot`, `nearAbs` / `nearRel` / `nearUlp`…), `Fma32` / `Fma64`, `Convert` (saturating, checked, IEEE), `Expansion64` (exact sums and products), **`IntMath`** / `IRect` (`floorDiv`, `floorMod`, `slotOf`, Morton keys, exact byte arithmetic) |
| **`numerics`** | *see the table below* |
| **`core`** | `Vec2f` `Vec3f` `Vec4f` (and `d`), `Mat2f` `Mat3f` `Mat4f` (and `d`; `lookAt`, `perspective`, `inverse`, `decomposeTrsChecked`), `Quatf`, `DualQuatf`, `Complexf`, `Intervalf`, `Trackedf`, `Transformf` / `d`, `Relative`, `Kinematics3f` / `3d`, `Mat4f::blendWeighted` |
| **`geometry`** | `Barycentric2f` / `2d`, `PortalPath2f` / `2d`, `Ray3f` `Segment3f` `Plane3f` `Aabb2f` `Aabb3f` `Obb3f` `Sphere3f` `Capsule3f` `Cylinder3f` `Triangle2f` `Triangle3f` `Frustumf`, `Intersect3f`, `Nearest3f`, `Predicate64`, `Predicate32`, `VoxelWalker32` / `64`, `RayBatch32`, `PseudoAngle` / `AngleBins`, `DistanceField`, `Swept3f` / `d` |
| **`interpolation`** | `Curve32` / `Curve3f` (Hermite, Catmull–Rom, Bézier), `Angle32` (`wrap`, `wrapPositive`, `delta`, `lerp`, `moveToward`), `Easing32` |
| **`linalg`** | `Matrix`, `VectorOps`, `LuDecomposition`, `QrDecomposition`, `Cholesky`, `SymmetricEigen`, `Svd`, `IterativeSolvers`, `Conditioning`, `LinearSolve` / `Solution`, **`Blas64`** (`f64x4` row kernels) |
| **`simd`** | `Backend` (`Scalar`, `Wide8`), `Vec3Soa`, **`Vec3Aosoa8`**, `ArrayOps32`, `Transform32`, `Cull32`, **`Aosoa32`**, **`FastArray32`** (`exp2` `exp` `log2` `powScalar` on eight lanes), `Shading8`, `Sh9`, `Filter32`, `ToneMap8`, `FieldRows32`, `Reach32`, `AngleBatch32`, `SortKey32`, **`ArrayOps64`** (`f64x4`), `ArrayOps32X16` |

**What `numerics` holds**, by area:

| Area | What you use |
|---|---|
| Trigonometry and reduction | `TrigReduce64`, `Trig64` and `Trig32` (`sin` `cos` `tan` `sinCos`, `sinFast` `cosFast`) |
| Fast approximations | `Reciprocal32` / `Reciprocal64` (`reciprocalApprox`, `rsqrtApprox`, `sqrtFast`, `divFast`, Newton steps), `ApproxConstants32` / `64` with the measured errors, **`FastMath32`** (`exp2Fast` `expFast` `log2Fast` `logFast` `powFast` `atanFast` `atan2Fast` `acosFast` `asinFast`), `FastLanes32` |
| Colour, roots, statistics | **`Srgb32`** / **`Srgb64`**, **`Quadratic`** / `Roots2`, **`Summation`** / `RunningStats`, `Welford32` / `Ewma` / `ExposureMeter` |
| Deterministic functions | **`Pure64`** / **`Pure32`** / **`PureTrig32`** / `PureTrig64` / **`SinCosPure`** / `Phase64`, `GaussRule`, `Chapman64` |
| Noise and random numbers | **`Noise64`** / **`Noise32`**, `Hash`, `SplitMix64` `Xoroshiro128pp` `Pcg32` `JavaRandom`, `Halton` `R2` `Sobol2` |
| Interpolation and packing | `Trilinear`, `CatmullRom`, `Spline1`, **`Pack32`**, `Addressing32` |
| Shading and light | `Brdf32`, `ToneMap32`, `Light32` / `Light64` |
| Hyperbolic | **`Hyper32`** / `Hyper64` (`sinh` `cosh` `tanh`) |
| Waves and fluids | **`Waves32`** / `Waves64` (dispersion, Gerstner surface), `Spectra64` / `Gamma64`, `Gaussian32` / `Gaussian64`, `HeightField32` / `64`, **`Optics32`** / `Optics64`, **`Sph32`** / `Sph64`, **`GridFlow32`** / `GridFlow64`, `FluidProps32` / `64`, `Integrator32` / `64` |
| FFT | `Fft32` / `FftPlan` |
| Wide lanes | **`Pure64X4`**, `Pure32X16`, `FastLanes32X16`, `HashX16`, `Noise32X16`, `Pack32X16` |


Everything above exists at both widths where it makes sense (the `linalg` layer is f64 only — [ADR 0006](doc/decisions/0006-linalg-f64-only-no-explicit-inverse.md)). A name that ends in `f` or `d`, or `32` or `64`, says which.

## 📜 The contract

A function whose precision differs from the obvious reading says so in its name. **An approximation is never named as if it were exact.**

| Suffix | Means |
|---|---|
| *(none)* | the documented standard precision; the doc says how much |
| `Exact` | a single rounding, or no rounding: the mathematical result, or `null` |
| `Fast`, `Approx` | an approximation with a published error bound |
| `Checked` | answers `T \| null` when the result is not meaningful |
| `OrZero` | answers a defined value (zero) in the degenerate case |
| `Saturating` | clamps into the target's range |
| `Rn` | *reserved* for a guaranteed correctly rounded result; none uses it yet |

And every numeric function's doc comment carries, as it applies:

```
Domain:   the inputs it is defined for
Error:    absolute / relative / ulp bound, and how it was established
Special:  what it does with NaN, ±0, ±inf, subnormals
Property: the ID of its sheet in doc/properties/
```

The policy on the awkward points of the number line is written once, in [ADR 0002](doc/decisions/0002-ieee-policy.md):

- a NaN propagates;
- `-0.0` and `+0.0` stay distinct where a result can tell them apart;
- subnormals are never flushed;
- `/` and `%` do not trap;
- the *accuracy* bounds hold on every target.

The *bits* do not: the compiler may fuse `a * b + c`, and only the `@float(strict)` functions (the fused multiply-add, the exact expansions, and the deterministic family: `Pure64`, `Pure32`, `PureTrig`, `SinCosPure`, `Chapman64`, the `Noise64` Perlin functions) fix them.

## 🏛️ Architecture

One crate. The layers are directories under `src/`, a file is one concept, and **a unit imports only a unit of a lower level**:

```
src/<layer>/<area>/<concept>.axle      e.g.  src/scalar/bits/bits32.axle
src/lib.axle                           wiring only: every public name re-exported flat, no logic
```

| Level | Unit | May import |
|---|---|---|
| 0 | `scalar` | nothing |
| 1 | `core` | scalar |
| 1 | `simd/backend` (`Backend`) | nothing |
| 2 | `numerics` | scalar, core, simd/backend |
| 2 | `simd/layout` (`Vec3Soa`, `Vec3Aosoa8`) | scalar, core |
| 3 | `geometry` | scalar, core, numerics, simd/backend, simd/layout |
| 3 | `interpolation`, `linalg` | scalar, core |
| 4 | `simd/kernel` | every unit above |

The table is checked over every import of `src/`: none goes upward or sideways. The compiler does not enforce a direction between directories of one crate, so it is a convention (a `grep 'use crate::'` per layer reproduces the check). A directory is created when something fills it, never in advance.

**One source for two widths.** Axle has no generics over a number type and no overloading, so each width is its own file. The f32 file is the reference; its f64 twin is the same text with the width's names; both are committed and **kept in step by hand**, a header line in each saying so. What is genuinely width-specific (`Bits32`/`Bits64`, `Fma32`/`Fma64`) is written by hand in both.

**Constants, tables and golden values are computed, not typed by feel.** Every constant is rounded exactly to each width; the argument-reduction tables, the fast-function coefficients and their measured errors were fitted and swept offline (the data and the method are in each file's header); and the golden values for `fma`, the trigonometry and the predicates come from exact rational arithmetic — never from calling the function under test.

**The decisions are written down**, numbered, in [`doc/decisions/`](doc/decisions/): what the compiler was measured to do (0000), the math conventions (0001), the IEEE policy (0002), layouts (0003), one crate with layers as directories (0004), f32/f64 twins (0005), linear algebra in f64 without explicit inverses (0006), fast functions that are measured and batch layouts chosen by measurement (0007), the lane types the compiler offers (0008).

## 🔬 Verification

| Check | What it holds |
|---|---|
| `axle fmt --check` | the layout, at 110 columns |
| `axle check` | the grammar, names and ownership — through the `tests` package, since a library has no `main` to check alone |
| `tests/` | the test program: one suite per area, golden tables, deterministic generators; its exit status is the number of failed checks |

```bash
cd tests && axle run --release     # the test program
cd benchmarks && axle run --release
```

A property sheet's **level** is honest. *Proven* is a reviewed proof (none yet); *Derived* names the published result it follows from; *Tested* says the claim was checked on listed cases and random draws and is not proven; *Empirical* gives the measured domain and bound; *Assumed* is a hypothesis. A test is not a proof, and a *Tested* sheet says so.

## ⚡ Performance

[`doc/handbook/performance.md`](doc/handbook/performance.md) is a measured report on one machine (an AMD Ryzen 9 9900X) at the compiler's default baseline and at `x86-64-v3`, with the raw outputs beside it, the protocol, and a note on how far to trust a difference. In short:

| | Result |
|---|---|
| `reciprocalRefined` · `sqrtFast` · `divFast` · `sinFast` vs the hardware / platform | **slower**: 0.19× · 0.31× · 0.18× · 0.69× at the baseline. They are kept because the specification asks for them and other targets may differ; the default is the exact operation |
| `Transform32::normalize`, wide8 vs the same algorithm in a plain loop | 4.3× at the baseline, 6.7× at `x86-64-v3` |
| `ArrayOps32::dot`, wide8 vs scalar | 6.3× (15.6× at `x86-64-v3`) |
| `Cull32::spheres`, wide8 vs scalar | 0.95× (0.91× at `x86-64-v3`): the structure-of-arrays layout is the gain, not the lanes; both beat the geometry loop by 6.4× to 10× |
| LU, `n = 200` (µs) | 408 at the baseline, 309 at `x86-64-v3` (it was 695 and 646 before the `f64x4` row kernels); QR is 2.6× to 3.6× LU at `n = 100` |
| `VoxelWalker32::advance` vs a hand-written walk | **0.4×**: 2.2× to 2.6× slower |

The tables of the report come from one program run on a quiet machine, baseline then `x86-64-v3`. What the compiler does with the code is in the report too: `-O3` changed nothing measurable against `-O2` (and made `powScalar` four times larger), no bounds check is left in the SIMD, geometry or SVD/QR inner loops, and `f32x8.sum()` turned out to be a runtime call.

## 🧭 Honest status

Things worth knowing before depending on the library:

- **Implemented, run, measured:** everything in the box above, on Windows with Axle 0.24.0. The library has been run on Windows only; the CI workflow (format, type-check, and the tests on Windows and Linux) is in the repository.
- **Not implemented**
  - AVX-512 and NEON backends and a CPUID probe (Axle picks the instruction set from `--target-cpu`).
  - f64 kernels beyond the `f64x4` array, `Pure64` and `Blas64` ones (`f64x8` was measured and gives nothing; there is no `f64` vector `sqrt`, `floor` or gather in Axle 0.23.0).
  - Bessel of higher order and the other special functions.
  - f64 `exp`/`log`/`pow`/trigonometric *fast* functions (the accurate deterministic ones exist: `Pure64`, `PureTrig64`; so do the f64 reciprocal, square root and divide).
  - f32 QR/SVD/eigen and ILU preconditioners; formal proofs; fuzzing beyond deterministic sweeps and golden tables.
- **Limits of the contract**
  - `Fma64` falls back to two roundings for a subnormal result.
  - `fromTwoVectors` is accurate to `eps / gap` for nearly opposite directions.
  - The small matrices' closed-form inverse is only guarded against a determinant leaving the range, not against its cofactors doing so.
  - Sums of squares in `Sphere3f` containment are not scaled.
- **Timings are noisy** — unchanged code differed by about 10 % between runs on most rows and by up to 2× on a few.

Every one of these, with what it would take to lift it, is in [`LIMITATIONS.md`](LIMITATIONS.md).

## 🗂️ Where things are

| | |
|---|---|
| `src/` | the library: `scalar/` `numerics/` `core/` `geometry/` `interpolation/` `linalg/` `simd/`, and `lib.axle` |
| `tests/` | its own package: the suites, the golden tables, the deterministic generators |
| `benchmarks/` | its own package: the measurements behind the performance report |
| `doc/decisions/` | the ADRs |
| `doc/properties/` | the property sheets, one stable ID each, tied to a test |
| `doc/handbook/` | the performance report with its raw outputs, and the coverage of the specification |
| `CONVENTIONS.md` · `LIMITATIONS.md` · `CHANGELOG.md` | how it is written · what it does not do · what changed and why |

## 📚 Documentation

| | |
|---|---|
| [`CONVENTIONS.md`](CONVENTIONS.md) | Layout, names, the contract in the name, policies fixed once, types, f32 and f64, float literals, comments, tests, tools |
| [`LIMITATIONS.md`](LIMITATIONS.md) | What is not implemented, what was measured and disappointing, the accuracy limits that are part of the contract, what the language forced |
| [`doc/handbook/performance.md`](doc/handbook/performance.md) | The measurements, the protocol, the IR analysis |
| [`doc/handbook/coverage.md`](doc/handbook/coverage.md) | The specification section by section (done, partial, not done and why) |
| [`doc/decisions/`](doc/decisions/) | The nine ADRs |
| [`doc/properties/README.md`](doc/properties/README.md) | The format and the levels of a property sheet |
| [`CHANGELOG.md`](CHANGELOG.md) | What each version added |

## 📄 License

MIT.
