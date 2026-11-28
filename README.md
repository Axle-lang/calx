<div align="center">

# 📐 calx

### The common math library of the [**Axle**](https://axle-lang.dev) ecosystem — every function says **what it computes, over which domain, with which error**

**Not a pile of formulas.** A math library fails quietly: a normalisation that returns zero for a vector that is merely large, a sine that is right to a decimal and wrong to an ulp, a determinant that underflows, a "fast" function that is slower than the instruction it replaces. calx is written the other way round — the contract is part of the name, the edge cases are tests, the numbers are measured, and what is not done is written down.

<p align="center">
  <a href="https://axle-lang.dev"><img alt="Powered by Axle 0.23" src="https://img.shields.io/badge/powered%20by-Axle%200.23-5B4BE1?style=for-the-badge&labelColor=1b1b2b"></a>
  <a href="LIMITATIONS.md"><img alt="Honest: limitations are listed" src="https://img.shields.io/badge/limitations-listed%2C%20one%20by%20one-FF7A45?style=for-the-badge&labelColor=1b1b2b"></a>
</p>
<p align="center">
  <img alt="Precision: f32 and f64" src="https://img.shields.io/badge/precision-f32%20%C2%B7%20f64-1D6FB8?style=flat-square&labelColor=1b1b2b">
  <img alt="Dependencies: none" src="https://img.shields.io/badge/dependencies-none-2E7D32?style=flat-square&labelColor=1b1b2b">
  <img alt="Unsafe: scalar/bits only" src="https://img.shields.io/badge/unsafe-scalar%2Fbits%20only-9C27B0?style=flat-square&labelColor=1b1b2b">
  <img alt="Properties: one sheet each, tied to a test" src="https://img.shields.io/badge/properties-sheet%20%E2%86%94%20test-1D6FB8?style=flat-square&labelColor=1b1b2b">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-555555?style=flat-square&labelColor=1b1b2b">
</p>

<img src="doc/img/layers.png" width="860" alt="calx layers: simd on top may import scalar, core, geometry and numerics; geometry, interpolation and linalg may import scalar and core; core and numerics may import scalar; scalar imports nothing">

<br>

<sub><a href="#-at-a-glance">At a glance</a> · <a href="#-highlights">Highlights</a> · <a href="#-quick-start">Quick start</a> · <a href="#-whats-in-the-box">What's in the box</a> · <a href="#-the-contract">Contract</a> · <a href="#%EF%B8%8F-architecture">Architecture</a> · <a href="#-performance">Performance</a> · <a href="#-honest-status">Status</a> · <a href="CONVENTIONS.md">Conventions</a> · <a href="LIMITATIONS.md">Limitations</a> · <a href="https://axle-lang.dev">Axle ↗</a></sub>

</div>

---

> **calx** *(n.)* — Latin for the small stone a Roman counted with; *calculus* is its diminutive, and *to calculate* is
> to move pebbles. A stone is a fine thing to count with and a poor thing to trust unless you know exactly how
> it was cut. That is the whole library: arithmetic you can count on, with the cut written on the stone.

> **Status.** Everything below is implemented, built and run with Axle 0.23.0 on Windows. At the time of writing the
> test program makes **417,691 checks**, all passing, against **581 property sheets** that each name their test;
> `tools/check_all.sh` runs the lot. What was *not* done (no AVX-512 or NEON backend, no `exp`/`log`, no sparse
> matrices, no f32 solvers, no formal proofs) and what was measured to be disappointing (the "fast" reciprocal, square root and sine
> lose to the hardware on the machine used) is in [`LIMITATIONS.md`](LIMITATIONS.md) and [`doc/handbook/performance.md`](doc/handbook/performance.md).

## 📊 At a glance

| | |
|---|---|
| **Language** | 100% [Axle](https://axle-lang.dev) — no C, no bindings, no dependency. The only `unsafe` in the library is the float-bits bridge in `scalar/bits` |
| **Scope** | Scalar operations at f32 and f64, vectors, matrices, quaternions, dual quaternions, complex numbers, intervals and error tracking, geometry and robust predicates, interpolation, argument reduction and trigonometry, fast reciprocal and square root, dense linear algebra, and SIMD kernels |
| **Precision** | f32 **and** f64, both first-class: the f64 files are *generated* from the hand-written f32 ones (a generator, checked by `check_all.sh`), and the tests of a generated class are generated the same way — both widths run the same assertions with the tolerance of their own epsilon |
| **Conventions** | Right-handed, column-major, column vectors (`M · v`, and `a.times(b)` applies `b` first), Hamilton quaternions `(x, y, z, w)`, OpenGL clip space with explicit `…Zo` variants for 0…1. Fixed once, in ADRs |
| **The contract** | In the name — `Fast`, `Approx`, `Checked`, `OrZero`, `Exact` — and in every doc comment: `Domain`, `Error`, `Special` (NaN, ±0, ±inf, subnormals), `Property` |
| **Failure** | Never an exception in a hot function: a documented value (`OrZero`), `null` (`Checked`), or a NaN by IEEE rules |
| **Verification** | A property sheet per behaviour (a stable ID, a statement, a domain, a level that says whether it is *derived*, *tested* or *measured*), joined to its test by a checker that fails both ways; golden values computed outside the library in exact rational arithmetic |
| **Known limits** | All of them, with what each would take to lift: [`LIMITATIONS.md`](LIMITATIONS.md) |

## ✨ Highlights

### 🔢 Scalar and numerics

- **A fused multiply-add with one rounding, in software** — `Fma64::fma` (Boldo–Melquiond, round-to-odd) is correctly rounded for every finite input whose result is a normal number or zero, including factors far outside the range an exact two-product keeps (they are scaled by exact powers of two), and it keeps the IEEE sign of a zero. Checked against golden rows from rational arithmetic, cross-checked against an independent correctly rounded implementation.
- **A sine that is right for `1e22`** — `Trig64::sin` reduces its argument by Cody–Waite below 8·10⁵ and by Payne–Hanek with a 2/π table above it, then runs the fdlibm kernels: within 1 ulp on 1,500 test arguments up to `1.8e308`, `sin(-0.0)` is `-0.0`, and an infinity is a NaN.
- **Fast functions that tell you what they cost** — `reciprocalApprox`, `rsqrtRefined`, `sqrtFast`, `divFast`, `sinFast` carry their measured error (the magic constants and the error after each Newton step come from a generator that sweeps *every* f32 mantissa), and the benchmark says plainly that on a modern core the hardware divide beats them.
- **Float bits, in one place** — `nextUp`, `nextDown`, `ulp`, `ulpDistance`, `copySign`, classification: the only `unsafe` in the library, behind a small tested class.

### 🧮 Vectors, matrices, rotations

- **Lengths that do not overflow** — every `length`, `normalized`, `projectedOnto` and `angleTo` divides by the largest component first, so `(3e38, 3e38, 3e38)` and a vector of subnormal-adjacent size still have a direction; the zero, infinite and NaN vectors still have none (`normalizedOrZero` / `normalizedChecked` say which).
- **Inverses that survive a determinant that does not** — `Mat4f::inverse` is cofactors over the determinant, and when that determinant is zero or leaves the range (`diag(1e-19, 1e-19, 1e-19, 1)` has determinant `1e-57`, below an f32) it falls back to Gauss–Jordan with partial pivoting; `inverseChecked` answers `null` for a matrix that has none.
- **Rotations that stay on the sphere** — `Quatf::slerp` computes its angle as `2·atan2(|a−b|, |a+b|)`, exact at small angles where an arccosine is not, and `fromTwoVectors` uses the half-vector form, accurate to `eps / gap` for nearly opposite directions (an earlier threshold was wrong by `gap` itself).
- **Two clip spaces, named** — `perspective` is OpenGL (−1…1); `perspectiveZo` is Vulkan/Direct3D (0…1). A conversion between conventions is a named function, never a flag.

### 📏 Geometry, interpolation, predicates

- **Shapes and queries** — rays, segments, planes, AABBs, OBBs, spheres, capsules, cylinders, triangles, frusta; ray/box (slab), ray/sphere (stable quadratic), ray/triangle (Möller–Trumbore), nearest points (Ericson), SAT, frustum classification.
- **Orientation that is never wrong** — `Predicate64::orient2d` and `orient3d` use a floating-point filter and fall back to exact expansion arithmetic (Shewchuk), so `collinear` and `coplanar` are right on the near-degenerate inputs a naive determinant gets wrong.
- **Intervals and error tracking** — `Intervalf` encloses the true result by widening one float outward (no directed rounding needed); `Trackedf` carries an absolute error bound through `+ − × ÷ √`, and an overflowing result has an *infinite* bound, never a NaN that would exclude every value.
- **Curves and easing** — Hermite, Catmull–Rom, Bézier (de Casteljau, exact at both ends), angle wrapping that stays in `[0, 2π)`, and the easing family.

### 🧱 Linear algebra

- **`solve`, not `inverse`** — `LinearSolve::solve` picks Cholesky, LU, QR or the SVD from the matrix and returns a `Solution` with the residual, the backward error, a Hager condition estimate and the forward-error bound they imply: how many digits you can believe.
- **A full set of decompositions** — LU with partial pivoting, Householder QR, Cholesky, cyclic-Jacobi symmetric eigen, one-sided Jacobi SVD (scale-invariant, and honest about a NaN), conjugate gradient, Jacobi and Gauss–Seidel.
- **Bad input is an answer, not a crash** — mismatched shapes have `…Checked` forms that say `null`; the iterative solvers refuse them with `converged = false`; conjugate gradient reports the *true* `|b − A x|`, not the recurrence's drifting estimate.

### ⚡ SIMD

- **Kernels that say when they win** — `Transform32::points`, `normalize`, `Cull32::spheres`, and `ArrayOps32` (`dot`, `sum`, `axpy`, `clamp`, `countLess`, `sumFinite`) over a structure-of-arrays `Vec3Soa`, each with a scalar twin it is tested against. The report shows where the lanes help (`normalize` 4.3×, `dot` 5.9×) and where the layout alone does (`points`, `cull`).
- **Written against what the compiler really does** — `f32x8.sum()` is a call into the runtime through memory in Axle 0.23.0; the kernels add the lanes by extraction instead, and the emitted IR of `dot` has no call left.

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

The Axle compiler, **0.23.0 or newer**:

```bash
axle --version      # must print 0.23.0 or higher
```

The library itself needs nothing else. The repository's own checks (`tools/check_all.sh`) have extra requirements, listed in [`CONVENTIONS.md`](CONVENTIONS.md) §9.

## 📦 What's in the box

| Layer | What you use |
|---|---|
| **`scalar`** | `Consts32` / `Consts64` (π, τ, e, √2… each rounded exactly, with its error in ulps), `Bits32` / `Bits64`, `F32` / `F64` (`clamp`, `remainder`, `floorMod`, `roundHalfEven`, `smoothstep`, `hypot`, `nearAbs` / `nearRel` / `nearUlp`…), `Fma32` / `Fma64`, `Convert` (saturating, checked, IEEE), `Expansion64` (exact sums and products) |
| **`numerics`** | `TrigReduce64`, `Trig64` and `Trig32` (`sin` `cos` `tan` `sinCos`, `sinFast` `cosFast`), `Reciprocal32` / `Reciprocal64` (`reciprocalApprox`, `rsqrtApprox`, `sqrtFast`, `divFast`, Newton steps), `ApproxConstants32` / `64` with the measured errors |
| **`core`** | `Vec2f` `Vec3f` `Vec4f` (and `d`), `Mat2f` `Mat3f` `Mat4f` (and `d`; `lookAt`, `perspective`, `inverse`, `decomposeTrsChecked`), `Quatf`, `DualQuatf`, `Complexf`, `Intervalf`, `Trackedf` |
| **`geometry`** | `Ray3f` `Segment3f` `Plane3f` `Aabb2f` `Aabb3f` `Obb3f` `Sphere3f` `Capsule3f` `Cylinder3f` `Triangle2f` `Triangle3f` `Frustumf`, `Intersect3f`, `Nearest3f`, `Predicate64`, `Predicate32` |
| **`interpolation`** | `Curve32` / `Curve3f` (Hermite, Catmull–Rom, Bézier), `Angle32` (`wrap`, `wrapPositive`, `delta`, `lerp`, `moveToward`), `Easing32` |
| **`linalg`** | `Matrix`, `VectorOps`, `LuDecomposition`, `QrDecomposition`, `Cholesky`, `SymmetricEigen`, `Svd`, `IterativeSolvers`, `Conditioning`, `LinearSolve` / `Solution` |
| **`simd`** | `Backend` (`Scalar`, `Wide8`), `Vec3Soa`, `ArrayOps32`, `Transform32`, `Cull32` |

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

The policy on the awkward points of the number line is written once, in [ADR 0002](doc/decisions/0002-ieee-policy.md): a NaN propagates, `-0.0` and `+0.0` stay distinct where a result can tell them apart, subnormals are never flushed, `/` and `%` do not trap, and the *accuracy* bounds hold on every target. The *bits* do not: the compiler may fuse `a * b + c`, and only the `@float(strict)` functions (the fused multiply-add, the exact expansions and predicates) fix them.

## 🏛️ Architecture

One crate. The layers are directories under `src/`, a file is one concept, and **a module never reaches upward**:

```
src/<layer>/<area>/<concept>.axle      e.g.  src/scalar/bits/bits32.axle
src/lib.axle                           wiring only: every public name re-exported flat, no logic
```

| Layer | May import |
|---|---|
| `scalar` | nothing |
| `numerics`, `core` | scalar |
| `geometry`, `interpolation`, `linalg` | scalar, core |
| `simd` | scalar, core, geometry, numerics |

The compiler does not enforce a direction between directories of one crate, so [`tools/check_layers.sh`](tools/check_layers.sh) does: it fails on an import outside a layer's row (indented, in a brace group, `pub(crate)`, or written inline), and its `--selftest` plants each violation to prove it still notices. A directory is created by the milestone that fills it, never in advance.

**One source for two widths.** Axle has no generics over a number type and no overloading, so each width is its own file. The f32 file is hand-written and is the source; its f64 twin is generated by renaming whole identifiers (it refuses to finish while any identifier still carries `32`), both are committed, and `check_all.sh` fails if a committed twin is stale. What is genuinely width-specific (`Bits32`/`Bits64`, `Fma32`/`Fma64`) is written by hand in both.

**Constants, tables and golden values are generated, not typed.** Every constant is rounded exactly to each width; the argument-reduction tables, the fast-function coefficients and their measured errors are fitted and swept by generators; and the golden values for `fma`, the trigonometry and the predicates come from exact rational arithmetic — never from calling the function under test.

**The decisions are written down**, numbered, in [`doc/decisions/`](doc/decisions/): what the compiler was measured to do (0000), the math conventions (0001), the IEEE policy (0002), layouts (0003), one crate with layers as directories (0004), f32/f64 twins (0005), linear algebra in f64 without explicit inverses (0006).

## 🔬 Verification

| Check | What it holds |
|---|---|
| generated files | every committed table, constant and f64 twin equals what its generator produces |
| layers | no layer reaches up (a self-test plants each violation) |
| suites | every test entry point is called by `main` — a function nobody calls reports nothing |
| properties | every property sheet has a test and every test a sheet; levels are valid |
| code and documents | paths, `Type::member` references, type names, ADR numbers, generated twins and file headers agree, and every public item has a doc comment |
| `axle fmt --check` | the layout, at 110 columns |
| `axle check` | the grammar, names and ownership — through the `tests` package, since a library has no `main` to check alone |
| `tests/` | the test program: one suite per area, golden tables, deterministic generators; its exit status is the number of failed checks |

```bash
bash tools/check_all.sh            # every check of the repository, in order
bash tools/check_all.sh --no-run   # the static part only
cd tests && axle run --release     # the test program
cd benchmarks && axle run --release
```

A property sheet's **level** is honest. *Proven* is a reviewed proof (none yet); *Derived* names the published result it follows from; *Tested* says the claim was checked on listed cases and random draws and is not proven; *Empirical* gives the measured domain and bound; *Assumed* is a hypothesis. A test is not a proof, and a *Tested* sheet says so.

## ⚡ Performance

[`doc/handbook/performance.md`](doc/handbook/performance.md) is a measured report on one machine (an AMD Ryzen 9 9900X) at the compiler's default baseline and at `x86-64-v3`, with the raw outputs beside it, the protocol, a note on how far to trust a difference, and the review that found the first run's mistakes. In short:

| | Result |
|---|---|
| `reciprocalRefined` · `sqrtFast` · `divFast` · `sinFast` vs the hardware / platform | **slower**: 0.18× · 0.31× · 0.18× · 0.69× at the baseline. They are kept because the specification asks for them and other targets may differ; the default is the exact operation |
| `Transform32::normalize`, wide8 vs the same algorithm in a plain loop | 4.3× at the baseline, 7.1× at `x86-64-v3` |
| `ArrayOps32::dot`, wide8 vs scalar | 5.9× (12.2× at `x86-64-v3`) |
| `Cull32::spheres`, wide8 vs scalar | 0.95× (0.72× at `x86-64-v3`): the structure-of-arrays layout is the gain, not the lanes; both beat the geometry loop by 6× to 10× |
| QR / LU, `n = 100` | 1.7× (was 2.7× before the reflector was applied along rows) |

What the compiler does with the code is in the report too: `-O3` produced IR identical to `-O2`, no bounds check is left in the SIMD, geometry or SVD/QR inner loops, and `f32x8.sum()` turned out to be a runtime call.

## 🧭 Honest status

`axle` is the compiler's word, the tests are the library's, and the review written down in [`CHANGELOG.md`](CHANGELOG.md) is a record of what an outside reader found wrong the first time and what was done about it. Things worth knowing before depending on it:

- **Implemented, run, measured** — everything in the box above, on Windows with Axle 0.23.0. The CI workflow (format, type-check, and the tests on Windows and Linux) has not run (nothing is pushed yet), and the library has not been run on Linux.
- **Not implemented** — AVX-512 and NEON backends and a CPUID probe (Axle picks the instruction set from `--target-cpu`); f64 SIMD kernels; `erf`, gamma, Bessel; `exp` and `log` with error tables; incircle and insphere predicates; sparse matrices and f32 solvers; formal proofs; fuzzing beyond deterministic sweeps and golden tables.
- **Limits of the contract** — `Fma64` falls back to two roundings for a subnormal result; `fromTwoVectors` is accurate to `eps / gap` for nearly opposite directions; the small matrices' closed-form inverse is only guarded against a determinant leaving the range, not against its cofactors doing so; sums of squares in `Sphere3f` containment are not scaled.
- **Timings are noisy** — unchanged code differed by about 10 % between runs on most rows and by up to 2× on a few.
- **No migration** of smalt or ludax onto calx has been done; that is a change to their repositories.

Every one of these, with what it would take to lift it, is in [`LIMITATIONS.md`](LIMITATIONS.md).

## 🗂️ Where things are

| | |
|---|---|
| `src/` | the library: `scalar/` `numerics/` `core/` `geometry/` `interpolation/` `linalg/` `simd/`, and `lib.axle` |
| `tests/` | its own package: the suites, the generated golden tables, the deterministic generators |
| `benchmarks/` | its own package: the measurements behind the performance report |
| `doc/decisions/` | the ADRs |
| `doc/properties/` | the property sheets, one stable ID each, tied to a test |
| `doc/handbook/` | the performance report and its raw outputs |
| `tools/` | the generators and the checkers |
| `CONVENTIONS.md` · `LIMITATIONS.md` · `CHANGELOG.md` | how it is written · what it does not do · what changed and why |

## 📚 Documentation

| | |
|---|---|
| [`CONVENTIONS.md`](CONVENTIONS.md) | Layout, names, the contract in the name, policies fixed once, types, f32 and f64, float literals, comments, tests, tools |
| [`LIMITATIONS.md`](LIMITATIONS.md) | What is not implemented, what was measured and disappointing, the accuracy limits that are part of the contract, what the language forced |
| [`doc/handbook/performance.md`](doc/handbook/performance.md) | The measurements, the protocol, the IR analysis |
| [`doc/decisions/`](doc/decisions/) | The seven ADRs |
| [`doc/properties/README.md`](doc/properties/README.md) | The format and the levels of a property sheet |
| [`CHANGELOG.md`](CHANGELOG.md) | The first complete version and the review of 2026-11-28 |

## 📄 License

MIT.
