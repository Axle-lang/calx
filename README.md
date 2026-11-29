<div align="center">

# 📐 calx

### The common math library of the [**Axle**](https://axle-lang.dev) ecosystem — every function says **what it computes, over which domain, with which error**

**Not a pile of formulas.** A math library fails quietly: a normalisation that returns zero for a vector that is merely large, a sine that is right to a decimal and wrong to an ulp, a determinant that underflows, a "fast" function that is slower than the instruction it replaces. calx is written the other way round — the contract is part of the name, the edge cases are tests, the numbers are measured, and what is not done is written down.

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

> **Status.** Everything below is implemented, built and run with Axle 0.24.0 on Windows. At the time of writing the
> test program makes **9,227,960 checks** at the default target and **9,228,100** with `--target-cpu x86-64-v3`, **0 failures at both**, against **858 property sheets** that each name their test. What was *not* done (no AVX-512-specific or NEON backend, no sparse
> matrices, no f32 solvers, no formal proofs) and what was measured to be disappointing (the "fast" reciprocal, square root and sine
> lose to the hardware on the machine used) is in [`LIMITATIONS.md`](LIMITATIONS.md) and [`doc/handbook/performance.md`](doc/handbook/performance.md).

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

### 🔢 Scalar and numerics

- **A fused multiply-add with one rounding, in software** — `Fma64::fma` (Boldo–Melquiond, round-to-odd) is correctly rounded for every finite input whose result is a normal number or zero, including factors far outside the range an exact two-product keeps (they are scaled by exact powers of two), and it keeps the IEEE sign of a zero. Checked against golden rows from rational arithmetic, cross-checked against an independent correctly rounded implementation.
- **A sine that is right for `1e22`** — `Trig64::sin` reduces its argument by Cody–Waite below 8·10⁵ and by Payne–Hanek with a 2/π table above it, then runs the fdlibm kernels: within 1 ulp on the golden table and on dense sweeps, up to `1.8e308`, `sin(-0.0)` is `-0.0`, and an infinity is a NaN.
- **Fast functions that tell you what they cost** — `reciprocalApprox`, `rsqrtRefined`, `sqrtFast`, `divFast`, `sinFast` carry their measured error (the magic constants and the error after each Newton step were found by sweeping the mantissas), and the benchmark says plainly that on a modern core the hardware divide beats them.
- **Fast `exp`, `log`, `pow`, `atan2`, `acos`** — `FastMath32` is a set of minimax polynomials with a *measured* bound each (a couple of ulp), exact where they should be (`exp2Fast(n) = 2^n`, `log2Fast(2^k) = k`), and a platform fallback outside their domain. On this machine they **lose** to the platform's scalar loop; on eight lanes (`FastArray32`) they win by 2.4× to 3.6× at the baseline and 5.0× to 8.4× at `x86-64-v3`. The platform's own f32 functions were measured too: within 1 ulp. `atan2Fast` beats the platform at the baseline only (1.40× on inputs with `x > 0`, 0.90× at `x86-64-v3`; with both signs 1.17× and 1.18×).
- **Colour, roots and statistics** — `Srgb32` / `Srgb64` (the transfer function, the 256-entry decode table, a byte encode), `Quadratic` (real roots with a compensated discriminant, so the small root of `x² + 1e8 x + 1` is right to 1e-15), `Summation` and `RunningStats` (compensated sums; Welford, with a merge, so a variance with a large offset is not garbage).
- **Float bits, in one place** — `nextUp`, `nextDown`, `ulp`, `ulpDistance`, `copySign`, classification: the only `unsafe` in the library, behind a small tested class.

### 🧮 Vectors, matrices, rotations

- **Lengths that do not overflow** — every `length`, `normalized`, `projectedOnto` and `angleTo` divides by the largest component first, so `(3e38, 3e38, 3e38)` and a vector of subnormal-adjacent size still have a direction; the zero, infinite and NaN vectors still have none (`normalizedOrZero` / `normalizedChecked` say which).
- **Inverses that survive a determinant that does not** — `Mat4f::inverse` is cofactors over the determinant, and when that determinant is zero or leaves the range (`diag(1e-19, 1e-19, 1e-19, 1)` has determinant `1e-57`, below an f32) it falls back to Gauss–Jordan with partial pivoting; `inverseChecked` answers `null` for a matrix that has none.
- **Rotations that stay on the sphere** — `Quatf::slerp` computes its angle as `2·atan2(|a−b|, |a+b|)`, exact at small angles where an arccosine is not, and `fromTwoVectors` uses the half-vector form, accurate to `eps / gap` for nearly opposite directions.
- **Two clip spaces, named** — `perspective` is OpenGL (−1…1); `perspectiveZo` is Vulkan/Direct3D (0…1). A conversion between conventions is a named function, never a flag.

### 📏 Geometry, interpolation, predicates

- **Shapes and queries** — rays, segments, planes, AABBs, OBBs, spheres, capsules, cylinders, triangles, frusta; ray/box (slab), ray/sphere (stable quadratic), ray/triangle (Möller–Trumbore), nearest points (Ericson), SAT, frustum classification.
- **Orientation that is never wrong** — `Predicate64::orient2d` and `orient3d` use a floating-point filter and fall back to exact expansion arithmetic (Shewchuk), so `collinear` and `coplanar` are right on the near-degenerate inputs a naive determinant gets wrong.
- **Intervals and error tracking** — `Intervalf` encloses the true result by widening one float outward (two for `exp` and `ln`) (no directed rounding needed); `Trackedf` carries an absolute error bound through `+ − × ÷ √`, and an overflowing result has an *infinite* bound, never a NaN that would exclude every value.
- **Curves and easing** — Hermite, Catmull–Rom, Bézier (de Casteljau, exact at both ends), angle wrapping into `(-π, π]` (or `[0, 2π)` with `wrapPositive`), and the easing family.

### 🧱 Linear algebra

- **`solve`, not `inverse`** — `LinearSolve::solve` picks Cholesky, LU, QR or the SVD from the matrix and returns a `Solution` with the residual, the backward error, a Hager condition estimate and the forward-error bound they imply: how many digits you can believe.
- **A full set of decompositions** — LU with partial pivoting, Householder QR, Cholesky, cyclic-Jacobi symmetric eigen, one-sided Jacobi SVD (scale-invariant, and honest about a NaN), conjugate gradient, Jacobi and Gauss–Seidel.
- **Bad input is an answer, not a crash** — mismatched shapes have `…Checked` forms that say `null`; the iterative solvers refuse them with `converged = false`; conjugate gradient reports the *true* `|b − A x|`, not the recurrence's drifting estimate.

### ⚡ SIMD

- **Kernels that say when they win** — `Transform32::points`, `normalize`, `Cull32::spheres`, and `ArrayOps32` (`dot`, `sum`, `axpy`, `clamp`, `countLess`, `sumFinite`) over a structure-of-arrays `Vec3Soa`, each with a scalar twin it is tested against. The report shows where the lanes help (`normalize` 4.3× at the baseline and 6.7× at `x86-64-v3`, `dot` 6.3× and 15.6×) and where the layout alone does (`points`, `cull`).
- **Packing, sorting and projection kernels, measured against plain loops** — `Pack32` (rounded 8-bit packing, octahedral normals, half floats), `SortKey32` (a radix sort of float keys, 10× at 100,000 keys), exact `IntMath::div255`, projections with depth 0 to 1 and y down (`perspectiveZoFlipY`, reverse-Z, `unproject`, pixel rays, shadow-map fits). Where a kernel lost (the exact box cull on eight lanes) the report says so.
- **Two batch layouts, measured** — `Vec3Soa` (three streams) and `Vec3Aosoa8` (blocks of eight, one stream): equal in cache, the blocked one 1.05× to 1.20× faster streamed from memory, and slower for scalar code. Neither is imposed; the benchmark is there to be rerun on your workload.
- **Wider lanes, measured** — Axle 0.23.0 has `f64x4`, `f32x16` and other lane shapes (ADR 0008 lists what each supports; none has `abs`, `floor`, `sqrt` or a gather on floats). calx uses them where they win: `ArrayOps64` (`f64x4`: `dot` 2.9× to 8.9× cached, `sumFinite` 6× to 11×, `clamp` 16×), `Pure64X4` (`exp2` `exp` `log2` `ln` `pow`, 1.1× to 5.6× the scalar `Pure64`), `Blas64` inside `Matrix::timesVector`, the LU and the Cholesky factorisations (matrix-vector 2.2× to 4.3×). Sixteen `f32` lanes (`Pure32X16`, `HashX16`, `Noise32X16`, `Pack32X16`, `ArrayOps32X16`, `FastLanes32X16`) **tie eight lanes at the baseline and at `x86-64-v3`** (and lose on `sum`) and win 1.0× to 1.9× only on AVX-512 targets; `f64x8` gives nothing over `f64x4`.
- **Written against what the compiler really does** — `f32x8.sum()` is a call into the runtime through memory in Axle 0.23.0; the kernels add the lanes by extraction instead, and the emitted IR of `dot` has no call left.

### 🧰 Deterministic maths, noise, rays and shading

- **Deterministic maths with no platform call** — `Pure64` (`exp2` `exp` `expm1` `ln` `log2` `log1p` `pow`, 1 to 3 ulp against 90-digit references), `Pure32` and its eight-lane forms, `PureTrig32` / `PureTrig64`, `SinCosPure` (`sincosX8`: 11.5× the platform's sin and cos at the baseline, 19.7× at `x86-64-v3`), `GaussRule`, `Chapman64` (39× an 80-node quadrature). The scalar forms **lose** to the platform at the baseline (`pow` 0.34×, `log2` 0.38×); the eight-lane forms win 3.4× to 19.7×. The *accuracy* is a contract; the *bits* are the same on every build target for the functions that are `@float(strict)`: `Pure64`, `Pure32` (scalar, eight and sixteen lanes), `SinCosPure::sincosX8` / `sinX8` / `cosX8`, `Phase64::reduce`, `PureTrig32` / `64`, `GaussRule::make`, `Chapman64` and the normalised forms of `Vec2` / `Vec3` / `Vec4` give identical bits at the baseline and at `x86-64-v3` (470 golden bit patterns in the suite guard it). `SinCosPure::sincosReduced64`, `FastMath32`, `FastLanes32` and the other lane kernels are not strict: they agree within their stated tolerances and their last bits may differ between targets.
- **Noise, hashing, random numbers, exact integers** — improved Perlin (equal to Ken Perlin's reference code, with a table shuffled by `java.util.Random`), simplex, value noise, fbm, in scalar, row and eight-lane forms (`perlin3X8` 3.3× at the baseline, 5.4× at v3), `Hash`, `JavaRandom` (`java.util.Random` call for call), Xoroshiro128++, PCG32, Halton, R2, Sobol, `IntMath` (`floorMod`, Morton keys, `slotOf`). Where it did not pay: the row kernel on a coarse terrain column (0.97× and 0.95×), `floorToInt` (no faster than a cast; it adds the NaN and saturation answers).
- **Rays, voxels, distance fields, collision** — `VoxelWalker32` / `64` (anchor-relative, no NaN on a zero direction, a tie rule as a parameter; **2.2× to 2.6× slower** than a hand-written walk: it buys robustness, not speed), `RayBatch32` (ray against box 7.9× / 15.6×, against triangle 11.0× / 21.5×), `AngleBatch32` (`atan2` on lanes 15× / 36×), `DistanceField` (5.5× / 6.3×), `Swept3f` / `d`, `Reach32`.
- **Shading and post-processing on planar lanes** — `FastLanes32`, `Brdf32` (GGX, Smith, Schlick), `ToneMap32` / `ToneMap8`, `Sh9`, `Filter32` (spatial filter, blur, Catmull-Rom upscale), `Welford32`, `ExposureMeter`. Ratios over plain scalar loops (baseline / `x86-64-v3`): spatial filter 2.1× / 3.5×, exposure meter 2.6× / 12×, tone map 3.4× / 11.9×, GGX 1.6× / 3.1×, SH9 4.3× / 5.5×, normalise 3.1× / 5.9×.
- **Transforms, animation, physics** — `Transformf` / `d`, `Quat::integrate`, `fromEulerYxz`, `slerpPure` (deterministic, **2.2× to 2.5× slower** than the platform's slerp), `Relative` (f64 to f32 relative to the camera), finite reverse-Z, a fast path in `Vec3f::length` and `normalized` (1.17 and 1.56 ns per call in the reference run). `timesAffine` is no faster than `times` (1.01× and 1.07×): LLVM already skips the zeros.
- **Closed forms for waves, water and particle fluids** — `Waves32` / `Waves64` (the dispersion relation `omega^2 = g k tanh(k h)` and its inverse by Newton's method, capillary-gravity waves, phase and group speed, a Gerstner surface with the exact normal and a steepness that cannot fold it; `gerstner8` is 8.9× | 14.6× the point-by-point surface), `Spectra64` (Pierson–Moskowitz, JONSWAP, Phillips, directional spreading) with `Gamma64` and `Gaussian32` / `64` (Box–Muller on eight lanes 5.7× | 10.4×), `HeightField32` / `64` (slopes, divergence, curl, Jacobian), `Optics32` / `64` (Snell, total internal reflection, exact Fresnel, Beer–Lambert; eight lanes 1.7× | 3.1×), `Sph32` / `64` (poly6, spiky, viscosity, cubic spline and Wendland kernels with their gradients, Tait pressure, CFL limits, position-based density constraint), `GridFlow32` / `64` (back-tracing, a monotone cubic, Rusanov and HLL shallow-water fluxes, red-black over-relaxation), `FluidProps32` / `64` (drag, terminal velocity, water density, viscosity, sound speed and surface tension against published tables). Where it lost: `Hyper32::tanh` is 0.59× | 0.67× the exponential form it replaces (it keeps its accuracy near 0), the monotone cubic is 0.19× | 0.17× Catmull-Rom (it never overshoots), `hll` is 0.77× | 0.78× `rusanov`.
- **Pure formulas for rasterisation, shading, integration and paths** — `Barycentric2f` / `2d` (edge function with a top-left rule, perspective-correct weights, eight lanes 1.6× | 1.4×), `Brdf32::blinnPhong` (3.4× | 3.7× on eight lanes; the scalar form is 0.61× | 0.58× the platform `pow`), `Integrator32` / `64` (Euler, semi-implicit, Verlet, staged RK4; eight lanes 1.5× | 1.1×), `Kinematics3f` / `3d`, `PortalPath2f` / `2d` (the shortest path through a corridor of portals) and `Mat4f::blendWeighted`.
- **The FFT** — `Fft32` / `FftPlan` on planar arrays, forward and inverse, one and two dimensions (**loses to the scalar transform at the baseline**, 0.47× to 0.97×; wins 1.2× to 1.7× at `x86-64-v3`).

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

That program was built and run as written (it prints `1.0000001192092896 2 1.0000001192092896 hit=true orient=0 …`; the first and last
coordinates are `1 + 2⁻²³` because π/2 is not representable in f32). Every public name is re-exported flat from the crate root, so `use calx::Vec3f;` is all a consumer writes.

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
| **`numerics`** | `TrigReduce64`, `Trig64` and `Trig32` (`sin` `cos` `tan` `sinCos`, `sinFast` `cosFast`), `Reciprocal32` / `Reciprocal64` (`reciprocalApprox`, `rsqrtApprox`, `sqrtFast`, `divFast`, Newton steps), `ApproxConstants32` / `64` with the measured errors, **`FastMath32`** (`exp2Fast` `expFast` `log2Fast` `logFast` `powFast` `atanFast` `atan2Fast` `acosFast` `asinFast`), **`Srgb32`** / **`Srgb64`**, **`Quadratic`** / `Roots2`, **`Summation`** / `RunningStats`, **`Pure64`** / **`Pure32`** / **`PureTrig32`** / `PureTrig64` / **`SinCosPure`** / `Phase64` (deterministic functions), `GaussRule`, `Chapman64`, **`Noise64`** / **`Noise32`**, `Hash`, `SplitMix64` `Xoroshiro128pp` `Pcg32` `JavaRandom`, `Halton` `R2` `Sobol2`, `Trilinear`, `CatmullRom`, `Spline1`, **`Pack32`**, `FastLanes32`, `Brdf32`, `ToneMap32`, `Welford32` / `Ewma` / `ExposureMeter`, `Light32` / `Light64`, **`Hyper32`** / `Hyper64` (`sinh` `cosh` `tanh`), **`Waves32`** / `Waves64` (dispersion, Gerstner surface), `Spectra64` / `Gamma64`, `Gaussian32` / `Gaussian64`, `HeightField32` / `64`, **`Optics32`** / `Optics64`, **`Sph32`** / `Sph64`, **`GridFlow32`** / `GridFlow64`, `FluidProps32` / `64`, `Integrator32` / `64`, `Fft32` / `FftPlan`, `Addressing32`, **`Pure64X4`**, `Pure32X16`, `FastLanes32X16`, `HashX16`, `Noise32X16`, `Pack32X16` |
| **`core`** | `Vec2f` `Vec3f` `Vec4f` (and `d`), `Mat2f` `Mat3f` `Mat4f` (and `d`; `lookAt`, `perspective`, `inverse`, `decomposeTrsChecked`), `Quatf`, `DualQuatf`, `Complexf`, `Intervalf`, `Trackedf`, `Transformf` / `d`, `Relative`, `Kinematics3f` / `3d`, `Mat4f::blendWeighted` |
| **`geometry`** | `Barycentric2f` / `2d`, `PortalPath2f` / `2d`, `Ray3f` `Segment3f` `Plane3f` `Aabb2f` `Aabb3f` `Obb3f` `Sphere3f` `Capsule3f` `Cylinder3f` `Triangle2f` `Triangle3f` `Frustumf`, `Intersect3f`, `Nearest3f`, `Predicate64`, `Predicate32`, `VoxelWalker32` / `64`, `RayBatch32`, `PseudoAngle` / `AngleBins`, `DistanceField`, `Swept3f` / `d` |
| **`interpolation`** | `Curve32` / `Curve3f` (Hermite, Catmull–Rom, Bézier), `Angle32` (`wrap`, `wrapPositive`, `delta`, `lerp`, `moveToward`), `Easing32` |
| **`linalg`** | `Matrix`, `VectorOps`, `LuDecomposition`, `QrDecomposition`, `Cholesky`, `SymmetricEigen`, `Svd`, `IterativeSolvers`, `Conditioning`, `LinearSolve` / `Solution`, **`Blas64`** (`f64x4` row kernels) |
| **`simd`** | `Backend` (`Scalar`, `Wide8`), `Vec3Soa`, **`Vec3Aosoa8`**, `ArrayOps32`, `Transform32`, `Cull32`, **`Aosoa32`**, **`FastArray32`** (`exp2` `exp` `log2` `powScalar` on eight lanes), `Shading8`, `Sh9`, `Filter32`, `ToneMap8`, `FieldRows32`, `Reach32`, `AngleBatch32`, `SortKey32`, **`ArrayOps64`** (`f64x4`), `ArrayOps32X16` |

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

The policy on the awkward points of the number line is written once, in [ADR 0002](doc/decisions/0002-ieee-policy.md): a NaN propagates, `-0.0` and `+0.0` stay distinct where a result can tell them apart, subnormals are never flushed, `/` and `%` do not trap, and the *accuracy* bounds hold on every target. The *bits* do not: the compiler may fuse `a * b + c`, and only the `@float(strict)` functions (the fused multiply-add, the exact expansions, and the deterministic family: `Pure64`, `Pure32`, `PureTrig`, `SinCosPure`, `Chapman64`, the `Noise64` Perlin functions) fix them.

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

The table is checked over every import of `src/`: none goes upward or sideways.

The compiler does not enforce a direction between directories of one crate, so the table above is a convention (a `grep 'use crate::'` per layer reproduces the check). A directory is created when something fills it, never in advance.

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

- **Implemented, run, measured** — everything in the box above, on Windows with Axle 0.24.0. The library has been run on Windows only; the CI workflow (format, type-check, and the tests on Windows and Linux) is in the repository.
- **Not implemented** — AVX-512 and NEON backends and a CPUID probe (Axle picks the instruction set from `--target-cpu`); f64 kernels beyond the `f64x4` array, `Pure64` and `Blas64` ones (`f64x8` was measured and gives nothing; there is no `f64` vector `sqrt`, `floor` or gather in Axle 0.23.0); `erf`, gamma, Bessel; f64 `exp`/`log`/`pow`/trigonometric *fast* functions (the accurate deterministic ones exist: `Pure64`, `PureTrig64`; so do the f64 reciprocal, square root and divide); incircle and insphere predicates; sparse matrices and f32 solvers; formal proofs; fuzzing beyond deterministic sweeps and golden tables.
- **Limits of the contract** — `Fma64` falls back to two roundings for a subnormal result; `fromTwoVectors` is accurate to `eps / gap` for nearly opposite directions; the small matrices' closed-form inverse is only guarded against a determinant leaving the range, not against its cofactors doing so; sums of squares in `Sphere3f` containment are not scaled.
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
