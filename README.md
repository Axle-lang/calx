<div align="center">

# 📐 calx

### The math library of the [**Axle**](https://axle-lang.dev) ecosystem

Vectors, geometry, linear algebra, noise, physics and SIMD kernels, where every function says<br>
**what it computes, over which domain, and with which error.**

<p>
  <a href="https://axle-lang.dev"><img alt="Tested with Axle 0.25" src="https://img.shields.io/badge/axle-0.25-5B4BE1?style=flat-square&labelColor=1b1b2b"></a>
  <img alt="Precision: f32 and f64" src="https://img.shields.io/badge/precision-f32%20%C2%B7%20f64-1D6FB8?style=flat-square&labelColor=1b1b2b">
  <img alt="Dependencies: none" src="https://img.shields.io/badge/dependencies-none-2E7D32?style=flat-square&labelColor=1b1b2b">
  <a href="LIMITATIONS.md"><img alt="Limitations: listed" src="https://img.shields.io/badge/limitations-listed-FF7A45?style=flat-square&labelColor=1b1b2b"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-555555?style=flat-square&labelColor=1b1b2b"></a>
</p>

[Quick start](#quick-start) · [What's inside](#whats-inside) · [Contract](#the-contract) · [Performance](#performance) · [Limits](#limits) · [Architecture](#architecture) · [Tests](#tests) · [Documentation](#documentation)

</div>

---

## Why calx

A math library fails quietly: a normalisation that returns zero for a vector that is merely large, a determinant that
underflows, a "fast" function slower than the instruction it replaces. calx is built against that:

- **The precision is in the name.** An approximation is never named as if it were exact ([the contract](#the-contract)).
- **The edge cases are tested.** NaN, ±0, infinities, degenerate shapes and singular matrices have a documented answer.
- **The numbers are measured,** including the cases where calx loses ([performance](#performance)).
- **It is pure Axle.** No C, no bindings, no dependency; the only `unsafe` is the float-bits bridge in `scalar/bits`.

> *Calx* is Latin for the small stone a Roman counted with; *calculus* is its diminutive.

## Quick start

Needs **Axle 0.25 or newer**. The tests pass with 0.25.0 on Windows and Linux.

```toml
# your-program/axle.toml
[package]
name = "your-program"

[dependencies]
calx = { path = "../calx" }
```

```rs
use calx::{Aabb3f, Intersect3f, LinearSolve, Mat4f, Matrix, Quatf, Ray3f, Trig64, Vec3f};

fn main() : i32 {
    // Scale by 2, turn a quarter about Y, then translate.
    let turn = Quatf::fromAxisAngle(Vec3f::unitY(), 1.5707964);
    let m = Mat4f::fromTrs(Vec3f::make(1.0, 2.0, 3.0), turn, Vec3f::splat(2.0));
    let p = m.transformPoint(Vec3f::unitX());
    println("point ${p.x} ${p.y} ${p.z}");

    // A ray against a box: a hit, or `null` for a miss.
    let box = Aabb3f::make(Vec3f::splat(-1.0), Vec3f::splat(1.0));
    let ray = Ray3f::make(Vec3f::make(0.0, 0.0, 5.0), Vec3f::make(0.0, 0.0, -1.0));
    println("hit ${Intersect3f::rayAabb(ray, box) != null}");

    // A sine that is still right for a huge angle.
    println("sin ${Trig64::sin(1.0e22)}");

    // A solve that comes with its evidence.
    let rows : f64[] = [4.0, 1.0, 1.0, 3.0];
    let rhs : f64[] = [1.0, 2.0];
    let sol = LinearSolve::solve(Matrix::fromRowMajor(2, 2, rows), rhs);
    println("x ${sol.x[0]} ${sol.x[1]} residual ${sol.residualNorm}");
    return 0;
}
```

```text
point 1.0000001192092896 2 1.0000001192092896
hit true
sin -0.8522008497671888
x 0.09090909090909091 0.6363636363636364 residual 0
```

The point is `(1, 2, 1)` up to one f32 rounding, because π/2 is not representable. Every public name is exported from the
crate root: `use calx::Vec3f;` is all you write.

**Conventions.** Right-handed, column-major, column vectors: `a.mul(b)` applies `b` first. Quaternions are
`(x, y, z, w)`. Projections name their
clip space: `Projectionf::perspective(ClipSpace::Vulkan, fovY, aspect, near, far)`.

## What's inside

A name ending in `f` or `32` is f32, in `d` or `64` is f64. Most of the library exists in both; the exceptions are in
[`LIMITATIONS.md`](LIMITATIONS.md). Each area links to its property sheets, which give domains and errors.

### Foundations

| Area | Main names | Sheets |
|---|---|---|
| **Scalars and exact arithmetic** | `F32` `F64` `Bits32` `Consts64` `Convert` `Fma64` `Expansion64` `IntMath` | [scalar](doc/properties/scalar.md), [exact](doc/properties/exact.md) |
| **Vectors, matrices, rotations** | `Vec3f` `Vec3i` `Mat4f` `Quatf` `DualQuatf` `Transformf` `So3` `Se3` | [vector](doc/properties/vector.md), [transform](doc/properties/transform.md), [projection](doc/properties/projection.md) |
| **Derivatives and error bounds** | `Dual2f` `Dual3f` `Intervalf` `Trackedf` | [dual](doc/properties/dual.md), [interval](doc/properties/interval.md) |
| **Trigonometry, `exp`, `log`, roots** | `Trig64` `Pure64` (same bits on every tested target) `FastMath32` `Erf64` `Bessel64` `Brent64` | [numerics](doc/properties/numerics.md), [pure](doc/properties/pure.md) |
| **Linear algebra** | `LinearSolve` `Matrix` `LuDecomposition` `QrDecomposition` `Cholesky` `Svd` `SymmetricEigen` `Csr64` `SparseCholesky` `SchurSystem` | [linalg](doc/properties/linalg.md) |
| **Hashes, bits, collections** | `Hash64` `XxHash` `Crc32` `BitSet` `BitReader` `PackedInts` `I64Map` `UnionFind` `TopoOrder` | [hash64](doc/properties/hash64.md), [structs](doc/properties/structs.md) |
| **FFT** | `Fft32` `Rfft32` `Fft3d32` `Bluestein32` | [fft](doc/properties/fft.md) |

### Geometry and motion

| Area | Main names | Sheets |
|---|---|---|
| **Shapes and queries** | `Ray3f` `Aabb3f` `Obb3f` `Sphere3f` `Capsule3f` `Frustumf` `Intersect3f` `Nearest3f` `RayRound3f` `RoundSweep3f` | [geometry](doc/properties/geometry.md), [queries](doc/properties/queries.md) |
| **Exact predicates, hulls, polygons** | `Predicate64` `Incircle64` `ConvexHull3d` `Triangulate2f` `PolyClip3f` | [geometry](doc/properties/geometry.md), [queries](doc/properties/queries.md) |
| **Spatial indexes** | `Bvh` `KdTree` `NeighborGrid` `HashGrid3` `DynamicTree` `BoxGrid` | [spatial](doc/properties/spatial.md), [queries](doc/properties/queries.md) |
| **Voxels, fields, navigation** | `VoxelStride32` `VoxelWalker32` `HeightPyramid` `DistanceField` `AStar` `FlowField` `PortalPath2f` | [rays](doc/properties/rays.md), [spatial](doc/properties/spatial.md) |
| **Contact and dynamics** (f64) | `Contact3d` `ConvexQuery3d` `Toi64` `MassProps3d` `ConstraintRow64` | [contact](doc/properties/contact.md) |
| **Motion** | `Spring32` `SwingTwistf` `TwoBone3f` `Fabrik3f` `CubicPath3f` `Easing32` `Integrator32` | [motion](doc/properties/motion.md), [interpolation](doc/properties/interpolation.md) |

### Signals, light and simulation

| Area | Main names | Sheets |
|---|---|---|
| **Random numbers and sampling** | `Pcg32` `Xoroshiro128pp` `Sobol2` `AliasTable` `PoissonDisc` `BlueNoise` | [noise](doc/properties/noise.md), [sampling2](doc/properties/sampling2.md) |
| **Noise** | `Noise32` `NoiseGrad32` `Worley32` `TileNoise32` `Fractal32` `CurlNoise32` | [noise](doc/properties/noise.md), [noisefields](doc/properties/noisefields.md) |
| **Light, colour, images** | `Brdf32` `Vndf32` `AreaLight32` `Sh9` `ColorSpace32` `ToneMap32` `Wavelet32` `MipChain32` | [shading](doc/properties/shading.md), [lighting](doc/properties/lighting.md) |
| **Water, air, sky** | `Waves32` `Sph32` `GridFlow32` `ShallowFace32` `Medium32` `Scattering32` `Ephemeris64` | [fluids](doc/properties/fluids.md), [media](doc/properties/media.md) |
| **Sound** | `Biquad` `SincResampler` `PolyBlep` `AudioGain32` | [audio](doc/properties/audio.md) |
| **SIMD kernels** | `ArrayOps32` `FastArray32` `Transform32` `RayBatch32` `Raster32` `Skin32` `SortKey64` | [simd](doc/properties/simd.md), [lanes](doc/properties/lanes.md) |

The complete list of names is [`src/lib.axle`](src/lib.axle). The detail of each family, with its measured gains, is in
[`highlights.md`](doc/handbook/highlights.md).

## The contract

| Suffix | Means |
|---|---|
| *(none)* | the documented standard precision |
| `Exact` | one rounding or none; or `null` |
| `Fast`, `Approx`, `Coarse` | an approximation with a published error |
| `Checked` | `null` when the result is not meaningful |
| `OrZero`, `normalizeOr` | a defined value in the degenerate case |
| `Saturating` | clamped into the range of the target |

Doc comments state, where it applies, the `Domain`, the `Error` and how it was established, the `Special` values (NaN,
±0, ±inf, subnormals) and the `Property` sheet. A numeric failure is a value, never an exception.

**Accuracy or identical bits?** Accuracy bounds hold on every tested target. Identical bits do not, because the compiler may
fuse `a * b + c`: only the `@float(strict)` functions promise them, such as `Pure64`, `Pure32`, `PureTrig64` and
`Fma64`. The full list is in [`LIMITATIONS.md`](LIMITATIONS.md#2-behaviour-you-must-know).

## Performance

Speed against a plain loop that computes the same thing, on one Ryzen 9 9900X. **Below 1×, calx is slower.**

| Where it wins | Baseline | `x86-64-v3` |
|---|---|---|
| `SinCosPure::sincosX8` against the platform | 11.5× | 19.7× |
| `RayBatch32`, ray against triangles | 11.0× | 21.5× |
| `ArrayOps32::dot` | 6.3× | 15.6× |
| `Transform32::normalize` | 4.3× | 6.7× |
| `ShallowFace32`, eight lanes | 2.7× | 10.4× |

| Where it loses | Baseline | `x86-64-v3` | Use instead |
|---|---|---|---|
| `Fft32` against a scalar transform | 0.47×–0.97× | 1.2×–1.7× | build for v3 |
| fast reciprocal, square root, divide | 0.18×–0.31× | 0.24×–0.60× | the hardware operation |
| `VoxelWalker32` against a hand-written walk | 0.37×–0.61× | 0.37×–0.61× | `VoxelStride32`, unless ties must be exact |

`axle build` defaults to `-O1`, which does not vectorise: build with `--release`, and add `--target-cpu x86-64-v3` if your
machines allow it. Timings move by about 10 % between runs, more on a few rows. Protocol, full tables and IR analysis:
[`performance.md`](doc/handbook/performance.md).

## Limits

The ones most likely to matter to you; the full list is in [`LIMITATIONS.md`](LIMITATIONS.md).

- **Platforms:** x86-64 only. The figures come from Windows; CI runs the tests on Windows and Linux. No NEON backend and no run-time CPU detection.
- **Linear algebra** is mostly f64: in f32, LU, Cholesky and conjugate gradient exist, not QR, SVD or eigenvalues.
- **FFT** is f32 only. **Contact and dynamics** are f64 only.
- **Not a physics engine:** calx gives contacts, masses and constraint rows; the solver loop is yours.
- **No formal proofs:** the properties are derived, tested or measured, and each sheet says which.

## Architecture

One crate; each file holds one concept, and a unit imports only units of a lower level.

| Level | Unit | May import |
|---|---|---|
| 0 | `scalar` | nothing |
| 1 | `core` | scalar |
| 1 | `simd/backend` | nothing |
| 2 | `numerics` | scalar, core, simd/backend |
| 2 | `simd/layout` | scalar, core |
| 3 | `geometry` | scalar, core, numerics, simd/backend, simd/layout |
| 3 | `interpolation`, `linalg` | scalar, core |
| 4 | `simd/kernel` | every unit above |

Axle has no operator overloading and no arithmetic on a generic type, so f32 and f64 are separate files kept in step by
hand. The reasons behind each choice are in the [decision records](doc/decisions/).

## Tests

| Target | Checks | Failures |
|---|---|---|
| default | **24,652,604** | **0** |
| `--target-cpu x86-64-v3` | **24,655,126** | **0** |
| `--target-cpu x86-64-v4` | **24,655,114** | **0** |

Run on 2026-12-30 with Axle 0.25.0. Behaviours are described by **1,300 property sheets**; nine are not named by a test yet.
Reference values are computed outside the library, never by the function under test.
The number of checks depends on the target: some are made only on a hit, and a ray parallel to a plane hits or misses by a
rounding that fused multiply-add changes.

```bash
cd tests && axle run --release        # exit status: the number of failed checks
cd benchmarks && axle run --release   # the measurements
```

## Documentation

| Document | What you find there |
|---|---|
| [`LIMITATIONS.md`](LIMITATIONS.md) | what is missing, what lost, what the compiler forced |
| [`CONVENTIONS.md`](CONVENTIONS.md) | names, layout, policies: read it before contributing |
| [`CHANGELOG.md`](CHANGELOG.md) | what changed and why |
| [`doc/properties/`](doc/properties/README.md) | the property sheets: statement, domain, error, test |
| [`doc/handbook/highlights.md`](doc/handbook/highlights.md) | the detailed inventory with measured gains |
| [`doc/handbook/performance.md`](doc/handbook/performance.md) | the measurements and the IR analysis |
| [`doc/handbook/migration.md`](doc/handbook/migration.md) | every renamed function, old to new |
| [`doc/handbook/coverage.md`](doc/handbook/coverage.md) | the specification, section by section |
| [`doc/decisions/`](doc/decisions/) | the nine decision records |

## License

[MIT](LICENSE).
