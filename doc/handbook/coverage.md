# Coverage: what the specification asked for and what calx has

A reading of the specification ("Axle Math — spécification de conception et feuille de route") against the repository. Every row is
**done** (in the repository and tested), **partial**, **not done** (with the reason), or **refused** (decided against,
with the reason). Nothing is marked done that a test does not run.

## 1. The specification, section by section

| § | Asked | Status | Where / why |
|---|---|---|---|
| 2 | Layers, no upward import | done | a table of levels (`simd` split in backend, layout and kernels), `CONVENTIONS.md` §1; every import of `src/` respects it |
| 3 | Contract in the name (`Rn`, `Fast`, `Approx`…) | done | `CONVENTIONS.md` §3; `Rn` reserved, unused |
| 3.3 | IEEE-754 policy (NaN, ±0, subnormals, FMA, conversions) | done | ADR 0002 |
| 4.1 | f32/f64 scalar functions | done / partial | `F32`/`F64` (`clamp`, `remainder`, `floorMod`, `round…`, `hypot`, `lerp`, `smoothstep`, `nearAbs/Rel/Ulp`), `Bits32/64` (`nextUp`, `ulp`, classification), `Fma32/64`, `Trig32/64`. `sqrt`, `cbrt`, `exp`, `ln`, `log2`, `log10`, `pow`, `asin`, `acos`, `atan`, `sinh`, `cosh`, `tanh`, `floor`, `ceil`, `trunc` are the **language's own methods**, `F32`/`F64` neither wrap nor replace (calx also has deterministic reimplementations, `Pure64`, `Pure32` and `PureTrig32`/`64`, for code that must call no platform function); their accuracy is now *measured* (`NUM-PLATFORM-001`: within 1 ulp of f64 on 2,000,000 random draws, the cube root within 2) |
| 4.2 | Documented constants | done | `Consts32/64`, each rounded exactly with its error in ulps |
| 4.3 | Controlled conversions | done | `Convert` (saturating, checked, IEEE) |
| 5.1 | `Vec2/3/4`, f/d | done | robust length, `normalizedOrZero`/`Checked`, projection, reflection, refraction, angle, `slerp`; `Vec2i`, `Vec3i` and `IBox3` since 2026-12-27; `UVec` not done |
| 5.2 | Layouts: compact, aligned, AoS/SoA/AoSoA | done / partial | `Vec3f` compact, `Vec3Soa`, **`Vec3Aosoa8`** (measured against the others); no size or alignment is promised or tested (the language reports none): ADR 0003 |
| 5.3 | `Mat2/3/4`, TRS, look-at, projections, normal matrix | done | OpenGL and `…Zo` variants, `…FlipY` (Vulkan clip space), reverse-Z (finite and infinite far), `Transformf`/`d` (TRS with `mul`, `inverse`, `lerp`), `timesAffine`, `Relative` (f64 to f32 relative to the camera); **rectangular matrices not done** |
| 5.4 | Quaternions, dual quaternions | done | |
| 6 | Geometry primitives and queries | done / partial | rays, planes, AABB 2D/3D, OBB, sphere, capsule, cylinder, triangles, frustum; the intersections listed; **`Line` (infinite) not done** (`Segment3f` and `Ray3f` cover the uses) |
| 7 | Interpolation | done | Hermite, Catmull-Rom, Bézier, angle wrap, easing, `slerp` |
| 8.1 | `reciprocal_approx`, `rsqrt_approx`, `sqrt_fast`, `div_fast`, Newton refinement | done | and **measured to lose to the hardware** on the test machine |
| 8.1 | Division by a constant with a precomputed multiplier | done | `DivConst` (u32 and i32, scalar and eight lanes, 7×–16× the native divide on lanes; the scalar form was not a win on the test machine) |
| 8.3 | Argument reduction (Cody-Waite, Payne-Hanek) | done | `TrigReduce64` |
| 8.4 | Minimax / Chebyshev approximation with method and error | done | **`FastMath32`**: `exp2`, `exp`, `log2`, `log`, `pow`, `atan`, `atan2`, `acos`, `asin`, each with a measured bound; coefficients are in the source with the method in the header. Rational and piecewise approximations: **not done** (polynomials met every bound). Deterministic accurate forms with no platform call: **`Pure64`** (`exp2` `exp` `expm1` `ln` `log2` `log1p` `pow`, 1 to 3 ulp), `Pure32` and its eight-lane forms, `PureTrig32`/`64`, `SinCosPure`, `GaussRule`, `Chapman64` |
| 8.5 | `erf`, gamma, Bessel, hyperbolics | done / partial | `Erf64` (`erf`, `erfc`, inverses), `Gamma64`, `Bessel64` (orders 0 and 1: J, Y, I, K); hyperbolics are the language's and `Hyper32/64` are the deterministic ones. Higher-order Bessel, Airy, elliptic and incomplete gamma: not done |
| 9 | LU, QR, Cholesky, SVD, symmetric eigen, solvers, conditioning | done | f64, with a partial f32 set (Cholesky, LU, CG) and sparse solvers (`Csr64`, sparse Cholesky, CG, BiCGSTAB); **polar decomposition and ILU/IC not done** |
| 10.1 | Interval arithmetic | done | `Intervald` widens by one float (two for `exp` and `ln`); `IntervalDirected64` rounds in the right direction (never wider, but 3×–7× slower for `times`, `divided`, `sqrt`) |
| 10.2 | Error tracking, ulp / abs / rel comparisons | done | `Trackedf`, `nearAbs/Rel/Ulp` |
| 10.3 | Robust predicates | partial | `orient2d`, `orient3d`, `collinear`, `coplanar`: exact. `incircle` / `insphere` (f64 and f32): exact (`Incircle64`, `Incircle32`). **Robust distance comparison and robust intersection: not done** |
| 11 | SIMD: backends, dispatch, masks, tails | partial | scalar and an eight-lane `f32x8` path, masks (`select`, `movemask`), tails, and batch kernels (`Transform32`, `Cull32`, `ArrayOps32`, `Shading8`, `Filter32`, `Sh9`, `Reach32`, `AngleBatch32`, `SortKey32`, `FastLanes32`); **f64 and wider lanes:** `f64x4` array kernels (`ArrayOps64`, `Pure64X4`, `Blas64` inside `Matrix::timesVector`, LU and Cholesky) and sixteen-lane `f32` forms (`Pure32X16`, `HashX16`, `Noise32X16`, `Pack32X16`, `ArrayOps32X16`, `FastLanes32X16`) exist (ADR 0008 records the lane types of Axle 0.23.0): `f64x4` wins 2.9× to 16× on arrays, sixteen lanes tie eight at the baseline and at `x86-64-v3` and win 1.0× to 1.9× on AVX-512 targets, `f64x8` gives nothing over `f64x4`. **AVX2/AVX-512/NEON-specific backends and CPUID dispatch: not done**, because Axle picks the instruction set from `--target-cpu` and exposes no probe. |
| 12 | Property sheets with levels | done | `doc/properties/`, each sheet tied to its test |
| 13.1–13.2 | Unit and property-based tests | done | deterministic random draws, golden rows from rational arithmetic |
| 13.3 | Differential tests against MPFR | partial | against exact rational arithmetic and the f64 platform functions; MPFR itself was not available |
| 13.4 | Fuzzing | **not done** | deterministic sweeps only; Axle has no fuzzer |
| 14 | Benchmarks (hot/cold, tails, real scenarios) | done / partial | `doc/handbook/performance.md`; alignment and thermal stability not measured |
| 15 | No allocation in the basic operations | done | the dense `Matrix` and the decompositions allocate by design |
| 16.4 | Changelog of precision changes | done | `CHANGELOG.md` |
| 17 | Phases 0 to 5 | see above | phase 2 (AVX2/AVX-512/NEON) and parts of phases 4–5 are the "not done" rows |

## 2. Float division

calx's contract depends on one fact about the language: **integer division traps, float division does not.** On Axle 0.23.0 the program `1.0 / 0.0` prints `inf` and `0.0 / 0.0` prints `NaN`, in f32 and in f64 (ADR 0000, probe P1).
calx's `perspectiveChecked` answers `null` for a degenerate frustum, and `perspective` follows IEEE.
