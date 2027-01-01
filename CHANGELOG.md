# Changelog

## Unreleased

First complete version, written for Axle 0.23.0 and moved to Axle 0.26.0. Measured figures are from the reference run of `doc/handbook/performance.md` (baseline \| `x86-64-v3`); the counts of checks and
property sheets are in the README.

### Axle 0.26 (2027-01-01, breaking)

- **Requires Axle 0.26.0** (manifest and CI). Static functions of the primitive and lane types are called with `::`, and a buffer that a lane is stored into is a `mut` argument, at the call too:
  `Biquad::process`, `Dct8::stripLoad16` and `islowBatch16`, `EntropyScan::lanes`, `VoxelMask16::visibleFacesX16`.
- **New:** `Vec3f` and `Vec3d` have `component(axis)` and `unitAxis(axis)`, `F32` and `F64` have `signI32`, `IntMath` has `clampI64`.
- **Renamed:** `Kinematics3d::seek` and `arrive` are `seekVelocity` and `arriveVelocity`, as in `Kinematics3f`.
- **The lanes use the built-in `sqrt`, `floor`, `ceil`, `round`, `trunc`, `abs` and `-x`** in place of the hand-written ones. `Pure32::sqrtX8`, `Pure32X16::sqrtX16` and `FastMath32B::sqrtBlock` are now correctly rounded for every
  float (they were within 3e-7, and `sqrtBlock` was wrong below 1e-30), so results built on them change in the last bits. Alone, the roots are 2× to 3× faster and the roundings 2× to 7×. `Noise32::floorX8` and
  `FastLanes32::floorFast` hold for every float, no longer only below 2^22.
- `GridFlow32` and `GridFlow64` compute the two sides of a face together: `rusanov` and `hll` in `f64` take 3.2 and 4.4 ns, from 3.7 and 4.9.
- No nested conditional is left outside the clamps themselves, dense functions are split, and comments say why a step is there.

### One name per operation (2026-12-30, breaking)

- **Every rename and changed contract is in [`doc/handbook/migration.md`](doc/handbook/migration.md)**; the naming rules are in `CONVENTIONS.md` §2.
- LU and QR answer `null` when there is no factorisation; the `singular` flag, `solveChecked` and `factorChecked` are gone. New: `LuDecomposition::determinantOf`, `Svd::solve` without a tolerance.
- The FFT plan decides the form of the transform and a refused size has no plan. 1-D transforms are 20 to 40 % faster at `x86-64-v3`, 3-D ones 1.6×.
- `Projectionf` and `Projectiond` hold the projections: one `perspective`, `perspectiveInfinite` and `orthographic`, with the clip space as first argument, in place of 27 functions of `Mat4`.
- A kernel that refuses its input answers `false`; it used to say nothing. `Biquad` takes hertz and a sample rate. `Vec3Soa.set` keeps `count`, and `push` adds a vector.
- The dense operators and solves check their sizes and stop on a mismatch instead of reading the wrong entries.
- **Values in place of loose numbers.** A point, a ray, a box, a sphere or a colour is one argument: `Bvh`, `KdTree`, `NeighborGrid`, `HashGrid3`, `VoxelWalker32`/`64`, `Barycentric2f`/`2d`, `PortalPath2f`/`2d`, `Particles32`, `Raster32`, `Steering`. A nearest-point query answers the point and its squared distance (`KdNeighbor`, `HashGridNeighbor`), no longer half in the workspace.
- One type for the same thing: `Rgb3X8` for eight colours, `GerstnerWave32` for a wave, `PixelLayout` and `YccRows` for `Ycc8::convert`, the enum `VoxelTie` for ties on a voxel edge.
- **Fixes:** `Particles32::collideBox` wrote two axes and answered `true` when the x or y arrays were short; it now writes nothing and answers `false`. Skinning kernels answer `false` when they refuse a batch.
- Long functions are split and dense formulas name their terms. The results are the same bits as before, except where the migration table says otherwise. Faster on the way: `Swept3f::moveAndCollide` and sweeps 1.4×, `Murmur3` 128 bits 1.4×, `AngleBatch32::atan2` on lanes 1.35×, `RayBatch32` against boxes without SIMD 2.2× (`rayBox`) and 4.5× (`rayBoxes`), `Particles32::integrate` 1.4× to 1.5×, `Bvh::closestHit` 1.05×, `Cull32` on eight lanes 1.35× for spheres and 1.2× for boxes with AVX2. Slower: the same `Cull32` kernels by 6 % without AVX.

### Bundle-adjustment solver: one factorisation, many right-hand sides (2026-12-30)

- **Requires Axle 0.25.0** (manifest and CI).
- `SchurSystem::factorDamped` and `solveFactored` split `solveDamped`; `solveInto` does not allocate. `addCoupling` answers the number of the coupling, `setCoupling` and `clearValues` refill a system without finding its pattern again, `useOrder` sets the elimination order of the cameras. By default the system now takes the better of minimum degree and the camera order.
- `BlockCholesky::analyze`, `refactor` and `solveInto` do the same for a `BlockSparseSpd`; `BlockSparseSpd::fromPattern` takes a known pattern. `factor` copies its order instead of taking it.
- **Changed layout:** the blocks of `BlockCholesky::values` below the diagonal are stored transposed.
- The results differ from the previous version in the last bits: the elimination order and the kernels changed.
- **`BlockCholesky` without a valid factor** (after a `refactor` that failed) says so: `isFactored` is false, `solveInto` answers false, `solve` and `logDeterminant` give NaN. It used to answer from the broken factor.
- `MinDegree` and `Rcm` give the same orders as before; minimum degree is 1.9× to 5× faster (0.93 ms for a 1,600-node grid).
- **Fixes:** `ArrayOps32::scale`, `axpy` and `clamp` write nothing when an array is shorter than the count, as the f64 forms do; `Mat4d::orthoFitToFrustum` keeps its texel a power of two not below the ideal size beyond 2^300; `Lut1d32::linearRows` no longer allocates; `SparseBicgstab` makes at most the four restarts it announces.
- Timings: `doc/handbook/performance.md`. Properties: LA-SPARSE-005, LA-SPARSE-006.

### Generic functions asked for by an engine (2026-12-27, Axle 0.25.0)

Everything here is a function of numbers; nothing takes an engine type. Errors are in the sheets named, timings in `doc/handbook/performance.md`.

- **Changed contracts.** `Sphere3` no longer overflows at a large radius (it answered "inside" for every point from 2^64). `FftPlan` has a `fused` field and `calibrate`, and `Fft32::transform` runs the form the plan picked. `Plane3`, `Ray3`, `Aabb3`, `Transform` and `Frustum` have default field values.
- **Scalars, vectors, lanes** (`scalar.md`, `vector.md`, `lanes.md`, `numerics.md`): `sqrtOrZero`, `remap`, `acosClamped`, `asinClamped`, `atan2Coarse` (1.2e-5 rad), `normalizeOr`, `maxComponent`, `minComponent`, `sum`, `clampNanHigh`, saturated decays, `LaneTail32`, `Vec2i`, `Vec3i`, `IBox3`, `perspectiveGl`, `orthographicGl`.
- **Ranges and random numbers** (`hash64.md`, `noise.md`, `sampling2.md`): checksums and hashes of `b[from..to]`; `Pcg32` save, jump, shuffle, permutation; `AliasTable`, `Reservoir`, `PoissonDisc`, `PoissonLattice`, `ShapeSampling`, `RotatedFan`, `BlueNoise`.
- **Noise and derivatives** (`dual.md`, `noisefields.md`): dual numbers; `LatticeNoise32` (same bits at every target), `NoiseGrad32`, `Worley32`, `TileNoise32`, `Fractal32`, `CurlNoise32`, `NoiseBake32`.
- **Geometry** (`geometry.md`, `queries.md`): `VoxelStride32`/`64`, rays and sweeps against round solids, `Toi64`, `HeightPyramid`, `DynamicTree`, `BoxGrid`, convex hulls, triangulation, polygon clipping, enclosing spheres, `FlowField`, `GridCover`.
- **Contacts and mass** (`contact.md`): contact manifolds with stable ids, `ConvexQuery3d` (GJK and EPA) with a proven lower bound, `ConvexMotion3d`, `MassProps3d`, constraint rows, soft constraints, balance.
- **Motion and sound** (`motion.md`, `audio.md`): swing and twist, rotation curves and means, springs exact for any time step, two-bone and FABRIK limbs, paths by arc length, key search; windows, biquads, a sinc resampler, gains, band-limited waves.
- **Light, colour, images** (`lighting.md`): visible-normal sampling, multiple scattering, cloth, exact sphere and disc irradiance, colour spaces, tone curve inverses, histogram, wavelet filter, history clip, mip chain.
- **Water, media, bits, graphs** (`media.md`): shallow-water face flux, caustics, phase functions, participating media, atmosphere, sun and moon, packed integers, bit streams, union-find, topological order, sparse set.

### Overview

Domain sections, newest additions included, then the audits and the verification. Measured figures are baseline \| `x86-64-v3`, one machine; ratios near 1 are ties, and every loss is listed in `LIMITATIONS.md` §3. Counts of checks and property IDs: README.

### Scalar and exact arithmetic

- Constants rounded exactly to each width, float bits (`nextUp`, `ulp`, classification), `F32`/`F64` (`clamp`, `clampNumber`, `remainder`, `floorMod`, `hypot`, `lerp`, `smoothstep`, `nearAbs`/`nearRel`/`nearUlp`), conversions
  (saturating, checked, exact), and `Fma64`, a software fused multiply-add correctly rounded outside `[2^-250, 2^250]` too and with IEEE zero signs.
- Exact expansions (`twoSum`, `twoProduct`, expansion sums) behind the robust `orient2d` / `orient3d`.
- `IntMath`: `floorDiv` / `floorMod` for 32 and 64 bits (correct for negatives, `floorMod` by -1 is 0), `slotOf`, `chunkSplit`, `floorToInt`, `fract` (never 1.0), Morton keys, an `IRect` that works in 64 bits, exact `div255`, `mulDiv255`, `lerpU8`.
  `slotOf` is 1.30× \| 2.63× the two-division form with a run-time side.

### Elementary and special functions

- Argument reduction (Cody–Waite, Payne–Hanek), `Trig64` / `Trig32`, `sinFast` / `cosFast`, fast reciprocal and inverse square root with their measured errors (they lose to the hardware: 0.18× to 0.31× at the baseline).
- `FastMath32` (`exp2Fast`, `expFast`, `log2Fast`, `logFast`, `powFast`, `atanFast`, `atan2Fast`, `acosFast`, `asinFast`: minimax polynomials with a measured bound each, platform fallback outside the domain) and `FastArray32` on eight lanes
  (2.35× to 3.58× the platform loop at the baseline, 5.0× to 8.4× at v3). The scalar forms lose to the platform except `atan2Fast` at the baseline (1.40× for `x > 0`, 1.17× with both signs).
- A deterministic family that calls no platform function and is `@float(strict)`, so its results are the same at every build target: `Pure64` (`exp2` `exp` `expm1` `ln` `log2` `log1p` `pow`, 1 to 3 ulp against 90-digit references), `Pure32` and its eight- and
  sixteen-lane forms, `PureTrig32` / `PureTrig64`, `SinCosPure` (`sincosX8`: 11.5× \| 19.7× the platform's `sin` and `cos`), `Phase64::reduce`, `GaussRule`, `Chapman64` (39× an 80-node quadrature). 470 golden bit patterns guard the determinism.
  The scalar forms lose to the platform at the baseline (`pow` 0.34×, `log2` 0.38×).
- `Srgb32` / `Srgb64`, `Quadratic` (compensated discriminant), `Summation` and `RunningStats`, `Welford32`, `Ewma`, `ExposureMeter`.
- **Roots and special functions:** `Cubic`, `Bisection64`, `Brent64` (4.4× bisection, 5.96 against 48.78 iterations), `Newton64`, `Halley64` (fewer iterations, not faster per solve), `Erf64` (`erf` 2 ulp, `erfc` 3 ulp, `erfInv`, `erfcInv`; `erfc(26) = 5.66e-296` where `1 - erf` gives 0), `Bessel64` (J0, J1, Y0, Y1, I0, I1, K0, K1; 3 to 7 ulp), `IntervalDirected64` (bit-equal to an exact rational reference; 1.84× `Intervald` for `add`, 0.34×/0.27×/0.15× for `mul`/`div`/`sqrt`).
- **Lane operations and kernels:** `LaneMath32`/`X16`/`LaneMath64` (18 float-lane operations built without compiler support; bit-exact except any-NaN-equals-NaN), `FastMath32B`, `FastArray32B` (acos 8.4×|18.9×, asin 4.7×|12.5×, atan 8.7×|26.5× the platform loop), `SrgbRows32` (table encode 20.8×|19.7×, exact 5.1×, decode 1.2×), `DivConst` (u32 10.7×|16.1×, i32 7.0×|13.1×; every divisor 1..65535 equals `/`), `PureTrigBig32`/`64` (up to the largest finite float, at most 1 ulp from mpmath).

### Noise, hashing, random numbers, containers, interpolation

- `Noise64` (improved Perlin equal to Ken Perlin's reference, a table shuffled by `java.util.Random`, row kernel, octaves, simplex, value noise, fbm, domain warp), `Noise32` (hashed, scalar and eight lanes: `perlin3X8` 3.3× \| 5.4×), `Hash` (`mix64`, `hash3i`, eight-lane hashes,
  floats strictly below 1), `SplitMix64`, `Xoroshiro128pp`, `Pcg32`, `JavaRandom` (call for call), `Lemire` bounded integers, `Halton`, `R2`, `Sobol2` with Owen scrambling, hemisphere, sphere and disc maps.
- `Trilinear`, `Bilinear`, `CatmullRom`, `Spline1`, smooth steps. `mix` is exact at both ends. The row kernel of Perlin does not pay on a coarse column (0.95× to 0.97×).
- **Hashing** (`hash64.md`): `Hash64` (`fnv1a64`, `fnv1a32` against the published vectors; `fnv1a64Words`, a word-wise mix that is **not** FNV-compatible: mean avalanche 29.1 of 64 bits; `combine`), `Fingerprint128`, `Crc32` (table and slicing-by-8) and `Adler32`, `PackKey` (21 bits per axis, exact on the full range of each axis), `HashX4` (`u64x4` lanes bit-identical to `Hash::mix64`, `hash3i` and the two voxel lattice hashes of a voxel engine; `lattice24Gamma` reproduces a SplitMix-based `hashMix`, which adds the SplitMix increment first). `fnv1a64Words` is 4.1× | 4.0× the byte loop on 64 KiB; slicing-by-8 is 4.2× | 4.2× the table `Crc32`. **The lane hashes do not win**: `hash3X4` 1.06× | 1.02×, `lattice24X4` 0.83× | 0.79×. A golden test pins every hash constant and checks the eight- and sixteen-lane hash twins against each other; it also pins `0xC2B2AE35` in `lowdiscrepancy.axle` (a Murmur3 `fmix32` constant, not a typo of `0xC2B2AE3D`).
- **Bits and structures** (`structs.md`): `Popcount` (`hamming256`, `nearestHamming256`, `nearest2Hamming256`: the scalar `popcnt` is used, since the `i64x4` popcount is 1.26× slower at the baseline and ties at v3), `BitSet` (`count` about 30× | 20× the bit loop; `nextSet` wins at low density only), `PrefixSum` (`f32` on `Wide8` about 2× scalar), `I64Map` (open addressing, backward-shift removal, `getOr` 1.2 ns at 64 entries against 12.4 ns for a scan, and 1.2 to 2.3 ns at 1,024 entries against 164 to 308 ns), `StampSet` and `I64Map::clear` in O(1) by generation (1.7 to 3 ns against 260 to 340 ns to zero 16,384 cells), `SlotCache` (LRU, O(1) find and eviction). The suites kill the six mutations tried (backward-shift removal, eviction, tie-break, generation wrap, tail mask, prefix shuffle).
- **Further hashes:** `XxHash` (`xxh64Words` 4.2×|4.35× the word FNV; the byte forms tie or lose), `Murmur3` (0.81×–0.88×).

### Vectors, matrices, rotations, projections

- Vectors, matrices, quaternions, dual quaternions, complex numbers, intervals and error tracking at both widths; lengths that do not overflow, a fast path for `length` and `normalize`, `inverse` with a Gauss–Jordan fallback.
- `Transformf` / `d` (TRS with `mul`, `inverse`, `lerp`, `toMat4`), `Mat4::mulAffine`, `composeTrs`, `Relative` (f64 to f32 relative to a camera), `Quat::integrate`, `fromEulerYxz` / `toEulerYxz`, `slerpPure` (deterministic; 2.2× to 2.5× slower than the platform's `slerp`),
  `Aabb2` `intersection` / `expandBy`, `Vec4` unit vectors, `Mat2::toColumnMajor`, checked orthographic projections.
- Projections with depth 0 to 1 and y down (`perspectiveZoFlipY`, `orthographicZoFlipY`), reverse-Z (finite and infinite far), `unprojectPoint`, `Ray3::fromPixel`, `Frustum::corners`, `orthoFitToFrustum` (shadow-map fit anchored in world space), `Light32` / `Light64` (fall-off, spot cone).
- **Rectangular matrices:** `Mat2x3`, `Mat3x2`, `Mat3x4`, `Mat4x3` (f32 and f64).

### Geometry and spatial structures

- Shapes and queries, nearest points, SAT, frustum classification, robust predicates; `RayBatch32` (ray against box 7.9× \| 15.6×, triangle 11.0× \| 21.5×, on eight lanes), `VoxelWalker32` / `64` (anchor-relative, exact ties, no NaN on a zero direction;
  2.2× to 2.6× slower than a hand-written walk), `PseudoAngle` / `AngleBins`, `AngleBatch32` (`atan2` on lanes 15× \| 36×), `DistanceField` (5.5× \| 6.3×), `Swept3f` / `d` (swept box, move and collide, step up), `Reach32`.
- `Cull32` (spheres, boxes, clip-space outcodes, back faces), `Transform32` (points, directions, normals, clip coordinates), `Vec3Soa` and `Vec3Aosoa8` layouts, `Addressing32` (wrap modes, mip level). Batch kernels refuse an undersized output whole.
- **Spatial** (`spatial.md`): `KdTree` (implicit median tree, `nearest`, `kNearest`, `radius`, 8-lane leaf, reusable `KdWorkspace`; results bit-identical to a brute-force loop), `Incircle64` / `Incircle32` (`incircle` and `insphere`, Shewchuk filter then exact expansions; 4.3 ns on the filter path, about 2.5 µs on the exact path; `insphere` 15 ns and 9.6 to 14.5 µs), `VoxelMask16` (visible faces of a 16 × 16 layer in 2.8 ns against 990 ns for a cell loop; the greedy mesher returns the same rectangle list as a cell-by-cell greedy mesher). Nearest at 1e5 points: kd-tree 258 ns, grid 239 ns, loop 63,049 ns; 8-nearest at 1e5: 825 ns against 57,443 ns. **Radius queries lose to the grid** (722 against 298 ns at 1e5), and the greedy run masks are *slower* at v3 than at the baseline (740 against 501 ns at density 8/16; cause not investigated).
- **Sparse hash grid:** `HashGrid3` (sparse, unbounded; wins only against a naive loop, 19.6×|10.4× at 1e5).

### Shading and post-processing on planar lanes

- `FastLanes32`, `Brdf32` (GGX without cancellation, Smith, Schlick, Fresnel), `ToneMap32` / `ToneMap8`, `Sh9`, `Filter32` (spatial filter, blur, Catmull-Rom upscale), `Shading8`, `Pack32` (rounded unorm / snorm, octahedral normals, half floats), `SortKey32`.
  Measured: normalise 3.1× \| 5.9×, SH9 4.3× \| 5.5×, tone map 3.4× \| 11.9×, spatial filter 2.1× \| 3.5×, exposure meter 2.6× \| 12×; the table-driven tone map loses to the formula on lanes (no gather).


### Linear algebra, sparse solvers and the FFT

- LU, Householder QR, Cholesky, cyclic-Jacobi eigen, one-sided Jacobi SVD, conjugate gradient, Jacobi and Gauss–Seidel, `LinearSolve` with residual, backward error and a condition estimate (from the factors in hand, including a symmetric positive-definite form),
  `solveTransposed`. Dense and f64 only (ADR 0006).
- `FftPlan` / `Fft32` on planar arrays, one and two dimensions. It loses to the scalar transform at the baseline (0.47× to 0.97×) and wins 1.2× to 1.7× at v3.
- **Linear algebra** (`linalg.md`): `BlockSparseSpd` and `BlockCholesky` (6 × 6 or 3 × 3 blocks, block-CSR), `SchurSystem` for bundle adjustment (cameras reduced, points back-substituted), `Small3` / `Small4` / `Small6` without allocation (`Small6` Cholesky solve 2.5× | 2.4× `Cholesky`; `mulWide` 5.5× | 6.3× `Matrix::mul` and 1.6× | 1.7× `Small6::mul`), `CgWorkspace` (Jacobi-preconditioned CG, no allocation per solve: 2.1× `conjugateGradient` at n = 12 mostly from the preconditioner; 1.2× a recreated workspace at n = 12 and a tie at n = 200), `So3` and `Se3` (exp, log, jacobians, adjoint; angles from 1e-300 to π). The sparse Schur solution takes 2.38 | 2.39 ms at 100 cameras and 8.13 | 7.53 ms at 300 against 6.61 | 6.06 ms and 117 | 114 ms for a dense reduced system (2.5× to 2.8× and 14× to 15×; the 300-camera system is banded, which favours the sparse form). Three mutations of the Schur and Lie code were caught.
- **Sparse and f32 linear algebra:** `Csr64` (SpMV 32×|19–23× the dense `mulVec` at 1 %), `MinDegree` and `Rcm` orderings (40×40 grid: L has 21,717 non-zeros with `MinDegree`, 64,039 natural, 188,210 random), `SparseCholesky` (0.22 ms against 93 ms dense, 40×40), `SparseCg`, `SparseBicgstab`, `BlockOrdering` (80 cameras, 1,066 blocks → 390), `Matrix32`, `Blas32`, `Cholesky32`, `LuDecomposition32`, `CgWorkspace32`.
- **FFT and tables:** `Rfft32` (1.55×–1.81× the complex transform at v3), `Fft3d32` (1.2×–2.1× line by line), `Bluestein32` (29×–108× the O(n²) loop), `Lut1dBuild` (adaptive tables: exp needs 95 segments where uniform needs 256; sqrt 112 against 4096).

### Waves, water and particle fluids; pure formulas; tables and phasors

- `Hyper32` / `Hyper64` (`sinh`, `cosh`, `tanh`, deterministic; `tanhX8`: 4.27× | 3.46× the scalar form, which is 0.59× | 0.67× the exponential form; f64 0.82× | 0.61×).
- `Waves32` / `Waves64` (dispersion and its inverse, capillary waves, phase and group speed, Gerstner surface and `gerstner8`: 8.93× | 14.56×; the inverse is 5.74× | 3.64× a 40-step fixed-point iteration), `Spectra64`, `Gamma64`, `Gaussian32` / `64`
  (`boxMullerX8` 5.69× | 10.36×), `HeightField32` / `64` and `FieldRows32` (bit-equal to the scalar form), `Optics32` / `64` (`fresnelUnpolarisedX8` 1.70× | 3.11×).
- `Sph32` / `Sph64` (six kernels with gradients and 2D forms, cohesion, Tait pressure, ideal gas, CFL limits, density-constraint helpers; `poly6X8` 2.46× | 1.76×), `GridFlow32` / `64` (back-tracing of orders 1 to 3, `catmullRom` and `monotoneCubic`, `rusanov` and `hll`, hydrostatic
  depth, Manning friction, red-black SOR: with the optimal factor the residual after 300 sweeps on 129 by 129 cells is 0.054 where factor 1 leaves 32.96), `FluidProps32` / `64`.
- `Barycentric2f` / `2d` (`weights8` 1.64× | 1.36×), `Brdf32::blinnPhong` and `blinnPhongX8` (3.35× | 3.69×; scalar 0.61× | 0.58× the platform `pow`), `Integrator32` / `64` (`semiImplicitX8` 1.53× | 1.10×), `Kinematics3f` / `3d`, `PortalPath2f` / `2d`, `Mat4f::blendWeighted`.
- Raw outputs: `doc/handbook/benchmarks/2026-11-28-formulas-baseline-x86-64-v2.txt`, `2026-11-28-formulas-x86-64-v3.txt`, `2026-11-28-fluids-baseline-x86-64-v2.txt`, `2026-11-28-fluids-x86-64-v3.txt`.
  The monotone cubic is 0.19× | 0.17× Catmull-Rom; `hll` is 0.77× | 0.78× `rusanov`.
- **Waves and tables** (`numerics.md`): `Phasor32` / `Phasor64` (f32: worst phase error 4.9e-6 over 1e6 steps with renormalisation every 64 and exact re-anchoring every 256; without re-anchoring it drifts to 1.5e-2), `Lut1d32` (`exp(-x/8)` linear error 7.3e-4 | 4.7e-5 | 2.3e-7 at 64 | 256 | 4096 segments; sRGB decode 256 segments 5.5× to 13× `Srgb32::toLinear`), `SortKey64` (stable radix on `i64` and `f64` keys; **0.89× to 0.94× the merge sort at 1e3 keys**, 7.9× | 8.6× at 1e5 and 7.0× | 6.9× at 1e6 for `f64`, up to 16.8× for narrow `i64` keys), `OceanRows32` (a wave step 12× to 14× | 26× to 28× the `Trig32` loop with `sincosX8`, 39× to 47× | 49× to 68× with the phasor).

### Block-transform kernels

- **Kernels for an image encoder or decoder** (`doc/handbook/audits.md`): `Ycc8`, `Chroma8`, `Dct8`, `Quant16`, `HuffGen` (13× the reference merge), `EntropyScan`, `EntropyCounter`, `RestartBands`, `ImageMetrics32` (SSIM 8×–11× the f64 definition). In the real program: +10 % at the baseline, **−3 % to −4 % at v3**, byte-identical output; the entropy coder is 58 %–75 % of the time and no kernel here speeds it up.

### Wider lanes

- ADR 0008 records what each of the vector shapes of Axle 0.23.0 supports (`f32x4`, `f32x16`, `f64x2`, `f64x4`, `f64x8`, `u32x16`, `u64x4` and others; float lanes have no `abs`, `floor`, `sqrt`, float-to-integer conversion or gather).
- `ArrayOps64`, `Pure64X4`, `Blas64` inside `Matrix::mulVec` and the LU and Cholesky factorisations (`dot` 2.86× \| 8.93×, matrix-vector 2.16× \| 4.33×, LU at n = 200 408 \| 309 µs), and sixteen-lane `f32` forms (`FastLanes32X16`, `Pure32X16`, `HashX16`,
  `Noise32X16`, `Pack32X16`, `ArrayOps32X16`): they tie eight lanes at the baseline and at v3 and win 1.0× to 1.9× on AVX-512 targets. `f64x8` gives nothing over `f64x4`.


### Audits and process (2026-12-05)

- `doc/handbook/audits.md` records the three audits: what downstream code needed (every gap found is now written, each with a suite, a property sheet and a benchmark row; the losses are in `LIMITATIONS.md` §3), the claim-by-claim check of `LIMITATIONS.md` against Axle 0.24.0, and the block-transform kernels.
- The work-in-progress modules (`geometry/nav`, `geometry/spatial`, `Rgba8`, `Particles32`, `Raster32`, `Shade32`, `Skin32`, `SweepAndPrune`) were wired into `src/lib.axle` and `tests/src/main.axle`; `SweepAndPrune` moved to `simd/kernel` because it imports the level-4 `SortKey32`.
- Diagnostics settled: the `Cholesky` small-order slowdown did not reproduce (call overhead of `dotAt`; threshold 16); the array swap corrupts the heap inside a loop with a body-declared temporary; `Sphere3f` overflows from radius 2^64 (a probe suite pins it); three compiler defects were worked around (a v4 miscompile of a pivot search, a field left dangling after assignment from a local array, mutually importing files) — see `LIMITATIONS.md` §5.
- The comparisons of the wide `FastArray32` kernels with the scalar functions (`SIMD-FASTMATH-001`) allow 2 ulp: the compiler's fusion gives one ulp on a few lanes at v3 and v4.
- README: the Highlights section is short tables and lists with one convention for speed figures.

### Axle 0.24.0 syntax

- Requires Axle 0.24.0 (`axle = ">=0.24"` in the manifest). `let mut` is `var`; a call that hands a variable to a `mut` parameter writes `mut` before it (`checkWidths(mut r)`); a struct a body changes in part is read out with `copy` (`var a2 = copy a;`).
- A lossy numeric conversion is never implicit, so the few places that relied on it say what they mean (`let third : f32 = 1.0 / 3.0;`, `as f32`, a test helper of the width of its operand). A float literal beside an `f32` takes its width, so the `as f32` on such literals is no longer needed.
- Test and benchmark code reads the random draws into named locals before they enter a larger call.
- The test program passes at the baseline, `x86-64-v3` and `x86-64-v4` (9,227,960 / 9,228,100 / 9,228,100 checks, 0 failures).


### Verification, documentation, benchmarks

- A property sheet per behaviour tied to its test, golden values computed in exact rational arithmetic, tests run at the baseline and at `x86-64-v3`, a determinism statement per function, ADRs 0000 to 0008, `CONVENTIONS.md`, `LIMITATIONS.md`,
  the coverage of the specification, and a CI workflow (format, type-check, tests on Windows and Linux).
- Benchmarks with raw outputs for every table of `doc/handbook/performance.md`, and the IR, HIR and assembly analysis at `-O0` to `-O3` (`f32x8.sum()` is a call into the runtime and is replaced by an inlined lane tree; `-O3` buys nothing over `-O2`;
  no bounds check is left in the SIMD, geometry or SVD/QR inner loops).
- The test program: 10,974,734 checks at the baseline, 10,974,874 at v3 and at v4, 0 failures at all three; 1,058 property IDs.
