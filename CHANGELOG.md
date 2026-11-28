# Changelog

## Unreleased

First complete version, for Axle 0.23.0. Nothing is tagged or committed yet.

- `scalar`: constants, float bits, `F32`/`F64`, software fused multiply-add, conversions, exact expansions.
- `numerics`: Cody-Waite and Payne-Hanek argument reduction, `Trig64`/`Trig32`, fast reciprocal and rsqrt.
- `core`: vectors, matrices, quaternions, dual quaternions, complex numbers, intervals, error tracking (f32 and f64).
- `geometry`: shapes, intersection and nearest-point queries, robust `orient2d`/`orient3d`.
- `interpolation`: curves, angle helpers, easing.
- `linalg`: LU, QR, Cholesky, SVD, symmetric eigen, iterative solvers, conditioning (f64 only; ADR 0006).
- `simd`: scalar and `Wide8` backends, structure-of-arrays layout, array, transform and cull kernels.
- Tooling: f64 twin generator, constant and golden-table generators, layer, suite and property checkers, CI workflow.
- Benchmarks and a measured performance report (`doc/handbook/performance.md`).

### Review of 2026-11-28 (four independent reviewers, then fixes)

Fixed, each with a regression test and a property sheet (`*-EDGE-*`):

- `scalar`: `remainder` with `2|y|` overflowing; `clamp` with a NaN bound; `smoothstep`/`smootherstep` with a NaN and equal
  edges; `nearAbs`/`nearRel` on infinities; `floorMod` returning its own divisor; `Fma64::fma` now correctly rounded outside
  `[2^-250, 2^250]` (golden rows added) and with IEEE zero signs.
- `numerics`: the sign of zero in `sinCos` and `sinFast`; Newton error constants now measured over every f32 mantissa
  (`rsqrtRefined` is within 1.5e-7, not 1.4e-7).
- `core`: normalisation, projection, angle, `slerp` (vector and quaternion), `fromTwoVectors`, `inverse` of the small matrices,
  `decomposeTrsChecked`, `Trackedf` overflow, `Intervalf::mid`; new `Vec3f::anyPerpendicular`, `maxAbs` for every vector and
  matrix, `Gauss32`/`Gauss64` pivoted inversion.
- `geometry`: `Sphere3f::transformed` under shear, `pointOnTriangle` with coincident vertices, scale-safe `raySphere`,
  `segmentParameter`, `isDegenerate`, `barycentric`, `Aabb3f::extents`.
- `linalg`: norms and `isSymmetric` with NaN, scale-invariant SVD, SVD with non-finite entries, checked shape forms,
  true residual in conjugate gradient, one condition estimate per solve, QR and SVD loops over contiguous memory.
- `simd`: `dot` and `sum` with four accumulators and no reduction below one vector; branch-free `countLess`; `Cull32` reads its
  planes once.
- Tooling: `check_properties.py` sees every sheet (547 where it saw 537) and ignores comments; `check_layers.sh` sees indented,
  brace, `pub(crate)` and inline imports; `check_suites.sh` checks every file and every entry point; `check_all.sh` runs every
  generator's `--check`; CI checks the format and the types, runs the tests on Windows and Linux, and builds the benchmarks.
- `tools/find_divergences.py` (in `check_all.sh`): indexes every `.axle` declaration and reads every document and comment for paths,
  `Type::member` references, type names, ADR numbers and generated twins that the code cannot back, for headers that do not name their
  file, and for public items with no doc comment; none left. README rewritten.
- Documentation: false claims corrected (layout tests, `Rn`, `column3`, proof levels, benchmark protocol), performance report rewritten;
  ADR 0001, 0002, 0003 and 0005 carry a dated "Corrected" line.
- Benchmarks: the call-cost row no longer deleted by the compiler, a like-for-like normalisation baseline, whole-array checksums,
  11 to 201 timed solves per linear-algebra row with the best round, the dependent product chain labelled as latency.
- Tests hardened: tolerances on angles tightened by 8×, a vacuous disjunction split, and loops whose guarded checks could silently not
  run now count and assert them (`LA-LU-004`, `GEO-PLANE-008`, `GEO-RAYTRI-006`).
- IR analysis (`-O0` to `-O3`, HIR, LLVM, bounds-check inventory): `f32x8.sum()` replaced by an inlined lane tree (it was a call into the
  runtime through memory); one `sinf` fewer in `Quatf::slerp`; `-O3` found identical to `-O2`; no bounds check left in the SIMD,
  geometry or SVD/QR inner loops. See `doc/handbook/performance.md`.
- `@inline(never)` on the cold fallback of `Mat4f::inverse` measured with 10 interleaved runs per variant: 12 % slower at `x86-64-v2`,
  43 % faster at `x86-64-v3` in an isolated loop, the opposite in the full benchmark; not applied.
