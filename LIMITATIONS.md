# Limitations

What calx does not do, what it does badly, and what it cannot do because of the compiler it is written against (Axle 0.26.0).
Every compiler claim below was re-checked against 0.24.0 on 2026-12-05; those marked 0.25 or 0.26 were checked again on that version (claim-by-claim verdicts and the downstream needs audit: `doc/handbook/audits.md`). Nothing here is hidden in the code; each item is also
stated where the affected function lives.

Sections: [1 Not implemented](#1-not-implemented) · [2 Behaviour you must know](#2-behaviour-you-must-know) ·
[3 Measured, and it lost](#3-measured-and-it-lost) · [4 Accuracy contracts](#4-accuracy-contracts) ·
[5 Compiler and language limits](#5-compiler-and-language-limits) · [6 What was not verified](#6-what-was-not-verified)

## 1. Not implemented

Each item below is *possible* with the compiler as it is, unless it says otherwise; it is only not written.

### Targets and lanes
- **SIMD backends.** A scalar backend and a `Wide8` backend (`f32x8`). No AVX2-specific, AVX-512 or NEON backend and no CPUID probe: the compiler
  picks the instruction set from `--target-cpu`, and calx does not second-guess it. The test program passes at the baseline (`x86-64-v2`),
  `x86-64-v3` and `x86-64-v4`.
- **Wide lanes are used only where they win.** Axle has `f32x4`, `f32x16`, `f64x2`, `f64x4`, `f64x8`, `u32x8`, `u64x4`, `i64x4` and more (ADR 0008:
  1,688 compile probes). calx has `f64x4` kernels (`ArrayOps64`, `Pure64X4`, `Blas64`, `LaneMath64`) and sixteen-lane `f32` forms (`Pure32X16`, `HashX16`,
  `Noise32X16`, `Pack32X16`, `ArrayOps32X16`, `FastLanes32X16`, `LaneMath32X16`). Sixteen lanes tie eight at the baseline and at v3 and lose on `sum`
  (0.41× cached); they win 1.0× to 1.9× on AVX-512 targets.
- **Not written:** an `f64x8` kernel (no gain over `f64x4` measured), a `Backend` value for the wide forms (they are separate classes), `SinCos64X4`,
  an f64 ray batch, f64 *fast* `exp`/`log`/`pow`/trigonometry (the f32 *fast* family exists), a lane `sincos` in f64 (`Phasor64::anchorRows` calls
  `Trig64` per texel), a slope output for `OceanRows32`.
- **No gather, no float-to-integer lane conversion, no `rcp`/`rsqrt`/`le`/`ge`/`ne`/per-lane `min`/`max`/`copySign` and no rounding of ties to even on float
  lanes** in the compiler (0.26.0). calx builds them from `reinterpret`, `select` and the magic-number rounding (`LaneMath32`, `LaneMath32X16`, `LaneMath64`).
  `abs`, `-x`, `floor`, `ceil`, `round`, `trunc`, `sqrt` and `fma` are built in.
  Table lookups per lane stay scalar. Integer lanes have shifts, bit operations, `mulHigh`, `dotPairs`, `shuffle`, `saturate`, `storeCompressed`.

### Numerics
- **Special functions:** `Gamma64` (`gamma`, `lnGamma`, relative error about 1e-14), `Erf64` (`erf`, `erfc`, `erfInv`, `erfcInv`) and `Bessel64`
  (`J0 J1 Y0 Y1 I0 I1 K0 K1`) exist. Not written: Bessel of higher order, Airy, elliptic integrals, incomplete gamma and beta. The language's `f64` has
  `cbrt`, `sinh`/`cosh`/`tanh`, `trunc`, `round`, `math::atan2` and `math::hypot`, but no `expm1`, `log1p`, `copySign` or `fma`
  (calx has `Pure64::expm1`/`log1p` and `Fma64`).
- **Roots:** `Quadratic`, `Cubic`, `Bisection64`, `Brent64`, `Newton64`, `Halley64` exist. No polynomial solver beyond degree 3, no multi-dimensional
  solver, no optimisation. Statistics are compensated sums and running mean and variance (`Summation`, `RunningStats`).
- **Intervals:** `Intervald` widens each bound one float outward (`exp`, `ln`: two floats). `IntervalDirected64` rounds in the right direction (never wider,
  strictly narrower in 67 % of random cases) but is **3× to 7× slower** for `mul`, `div` and `sqrt` (0.34×, 0.27×, 0.15×) and faster only for `add` (1.84×).
- **Linear algebra is f64** (ADR 0006), with exceptions: a partial f32 set (`Matrix32`, `Blas32`, `Cholesky32`, `LuDecomposition32`, `CgWorkspace32`: no
  `solveTransposed`, `inverse`, norms, `…Checked` forms, QR, SVD or eigen in f32). Sparse: `Csr64` (the transpose is the CSC; no separate `Csc64`),
  `SparseCholesky` with `MinDegree`/`Rcm` orderings, `SparseCg`, `SparseBicgstab`, `BlockSparseSpd`, `BlockCholesky`, `SchurSystem`, `BlockOrdering`.
  Not written: ILU/IC preconditioners, a supervariable AMD (`MinDegree` updates exact degrees one node at a time, see §3), a threaded or preconditioned-CG
  `SchurSystem`, blocked dense kernels beyond the `f64x4` row kernels.
  `CgWorkspace` solves a dense `Matrix`; `SparseCg` a `Csr64`.
- **Rectangular matrices:** four shapes only, each as an f32 and an f64 twin: `Mat2x3`, `Mat3x2`, `Mat3x4`, `Mat4x3` (rows × columns). `Mat2x3` and `Mat4x3`
  carry `transpose`, the mixed `mul` and `product`; `Mat3x2` and `Mat3x4` do not (two files that import each other miscompile, §5). No product with a square
  matrix on the left, no general `m × n`.
- **FFT:** `Fft32` (complex, power of two), `Rfft32` (real, 1-D and 2-D), `Fft3d32`, `Bluestein32` (any length). All f32; no f64 FFT; plans own scratch, so one plan
  serves one call at a time. Not written: a number-theoretic transform, a multi-threaded transform.
- **Division by a constant:** `DivConst` (u32 and i32, scalar and eight lanes, libdivide-style). `i32::MIN / -1` returns `MIN` (the one documented difference from `/`).
  No 64-bit form.
- **Hashing:** `Hash64`, `HashX4`, `Crc32`, `Adler32`, `Fingerprint128`, `XxHash`, `Murmur3`. Not written: SipHash, wyhash, a cryptographic hash. `XxHash` and `Murmur3`
  lose to the word-wise FNV on short keys (§3).
- **Containers:** `BitSet`, `I64Map`, `StampSet`, `SlotCache`, `PackKey`, `SortKey64`. Not written: a radix sort for `i64`/`f64` below about 1e3 keys (the merge sort wins
  there), a general-purpose hash map with deletion beyond `I64Map`.
- **Spatial:** `Bvh`, `KdTree`, `NeighborGrid` (dense, capped at 4,194,304 cells), `HashGrid3` (sparse, unbounded, **f64 only**), `SweepAndPrune`, `NavGraph`/`AStar`/`PortalPath2f`.
  `DynamicTree` moves boxes one at a time (f32 only, no nearest-hit ray); `BoxGrid` is rebuilt. No k-d tree insertion.
- **Tables and curves:** `Lut1d32` and `Lut1dBuild` (`fromFunction` with a lambda that captures scalars only, `fromFunctionAdaptive`).
- **Not written, with the reason in `doc/handbook/coverage.md`:** rational or piecewise approximations, `UVec` (`Vec2i`, `Vec3i` and `IBox3` exist), an infinite `Line`, a polar decomposition.
- **`incircle` / `insphere` are exact only for f64 magnitudes in `[2^-90, 2^100]` (or zero)** and for every finite f32; outside that range the expansion can overflow.
  Robust `orient2d` and `orient3d` are exact for f64 and f32.
- **`Noise32` is not bit-compatible with `Noise64`**: the eight-lane form hashes its gradients, the f64 form reads a permutation table. A Java-exact table takes `Noise64`
  with `JavaRandom`; only the table is Java-exact (`Permutation::fromJavaRandom` does not draw the three offsets before shuffling); `BlendedNoise` is not assembled.

### Generic functions of 2026-12-27: what they leave out
- **Light:** no rectangle or tube light (they need a fitted table that was neither fitted nor validated); area lights give diffuse irradiance only.
- **Contact:** f64 only, no lanes. Cylinders, cones and hulls get one contact point against another solid. Nearer than about 1e-4 with a cylinder or a cone the distance may not be certified: `converged` is false, and `atLeast` is the bound to use.
- **Geometry:** no convex decomposition; `ConvexHull3d` is O(n · faces), for a few thousand points; the smallest sphere *of spheres* is approximate (at most 1.22 times a lower bound).
- **Motion:** `Fabrik3f` missed 8 of 3,429 reachable targets in 64 rounds; path length loses digits on a true cusp (1.9e-4).
- **Sound:** f32 samples; `BiquadBank` is noisy at a low corner (-45 dB at 20 Hz); `PolyBlep` lowers aliasing by 11.7 to 20 dB and does not remove it; the resampler falls up to 7.4 dB short of the attenuation asked for.
- **Noise:** the footprint filter of `LatticeNoise32` is a band limit, not a mean (NOISE-LATTICE-003); no f64 twin of the new noises.
- **Traits:** `GapAt` is the library's only trait, and `ConvexMotion3d` implements it.

### Block-transform kernels
Kernels that can serve an image encoder or decoder exist (`doc/handbook/audits.md` §3). Not done: a multi-threaded driver for `RestartBands`, an adaptive or trellis quantiser, a decoder.

### Proof and test practice
- **No formal proofs.** Properties carry a level (Proven / Derived / Tested / Empirical / Assumed); **no sheet is at "Proven"**; there is no `doc/proofs/`.
- **No fuzzing** beyond fixed-seed pseudo-random sweeps, golden tables and exact rational references. Axle has no coverage-guided fuzzer.
- **Some reference data comes from outside the repository** (mpmath for `PureTrigBig64`, numpy for SSIM, `xxhash`/`mmh3` for the hashes); the values are committed in the tests, the scripts are not.

## 2. Behaviour you must know

- **The platform's `exp`/`ln`/`pow` stay the default.** They are within 1 ulp (`NUM-PLATFORM-001`). calx offers a deterministic family that calls no platform function
  (`Pure64`, `Pure32` and its eight-lane forms, `PureTrig32`/`64`; 1 to 3 ulp) and a *fast* family (`FastMath32`, `FastMath32B`, `FastArray32`, `FastArray32B`; f32 only, measured bounds).
  The deterministic scalar forms are slower than the platform's (`Pure64::pow` 0.34× at the baseline, 0.27× at v3).
- **Determinism is per function, and claimed only where tested.** The compiler fuses `a * b + c` at `x86-64-v3` unless a function is `@float(strict)`. Strict (identical bits
  at the baseline and at v3; 470 golden bit patterns in `tests/src/numerics/golden_purebits.axle`): `Pure64`, `Pure32` (scalar, 8 and 16 lanes), `SinCosPure::sincosX8`/`sinX8`/`cosX8`,
  `Phase64::reduce`, `PureTrig32`/`64`, `PureTrigBig32`/`64`, `GaussRule::make`, `Chapman64`, the normalised `Vec2`/`Vec3`/`Vec4`, `Pure64X4`, the `Noise64` Perlin functions,
  the exact expansions, `Fma64`. **Not strict, not claimed:** `SinCosPure::sincosReduced64` (it calls `Trig64`), `FastMath32`, `FastLanes32`, every other lane kernel,
  `Noise32`, the filters, the shading functions, `HashGrid3` distances (1 ulp at v4). They agree within their tolerances; their last bits may differ between targets.
- **The same expression can have two values at `x86-64-v3`.** Without `@float(strict)` the compiler may compute a value twice, once fused and once not, and rewrite `(-a) - (-e)` as `e - a`. A test that
  compares the sign of a determinant at a point and at its opposite saw two points that differ in the last bit. Make the points in a `@float(strict)` function when an exact predicate must see the same ones
  (`icSpherePoint` in `tests/src/geometry/incircle_suite.axle`). Seen on 0.26.0.
- **Vector fused multiply-add changes bits.** A wide kernel and its scalar twin differ in the last bits at v3 (`Aosoa32::points`: 233 of 1,000 points at v3, none at the baseline). Tests compare
  within a few ulp, or within a few epsilons of the sum of the terms; integer kernels (`Ycc8`, `Dct8`, `Quant16`, `DivConst`, hashes) are bit-exact at every target.
- **Domains of the deterministic trigonometry.** `PureTrig32`/`64` answer NaN beyond |x| = 1e6 (`PureTrigBig64` goes to the largest finite f64 and is 2.5× to 3.5× slower than the
  platform `sin`); `sincosX8` is accurate to about 4e-8·|x| up to 2^22 and NaN beyond; `Phase64::reduce` stops at 1e15.
- **`Chapman64` is fitted for `X >= 91`** and, below the horizon, for `X sin(chi) >= 10`; outside, the answer is not within the stated 1e-7.
- **A wrong size stops the program in the dense operators and direct solves** (`mul`, `add`, `sub`, `mulVec`, `LuDecomposition::solve`, `Svd::solve`, …), as an index out of range does. For sizes that
  come from outside, the `…Checked` forms of `Matrix` answer `null`; the iterative solvers answer `converged = false`.
- **Scratch ownership.** Workspaces and plans (`KdWorkspace`, `HashGridWorkspace`, `CgWorkspace`, `RfftPlan`, `Fft3dPlan`, `BluesteinPlan`) own their scratch: one per concurrent caller.
  `SchurSystem` and `BlockCholesky::refactor` do too.
- **Benchmark rows depend on the benchmark program** (`ray / triangle`, `ray / sphere`, `Mat4f::inverse`: 3.21 against 17.71 ns for the same code in two programs; the speed of
  `Mat4f::inverse` moved by -12 % to +43 % with how much the compiler inlines around it). `doc/handbook/performance.md` says which rows.

## 3. Measured, and it lost

Kept for tests, for other targets, or because the specification asks for them. Ratios are the new form over the old one at the baseline | v3; below 1 the new form is slower.

**Scalar and fast math**
- `reciprocalRefined`, `sqrtFast`, `divFast`: 0.18×–0.31× | 0.24×–0.60× the hardware operations. `Trig32::sinFast` is 0.69× the platform `sin` but 1.33× the accurate `Trig32::sin`.
- The scalar `FastMath32` functions lose to the platform's (0.24×–0.73×) except `atan2Fast` at the baseline (1.40× for `x > 0`); only the eight-lane `FastArray32` kernels win (2.35×–8.40×).
- Lane `floor`, `ceil`, `trunc` (`LaneMath32`) lose to the platform loop LLVM vectorises (0.33×|0.53×, 0.34×|0.53×, 0.56×|0.75×). `fract` 1.49×|0.86×. The large wins of `min` (23×) and
  `roundEven` (45×) come from the branchy scalar `F32::min` and the scalar rounding, not from fast lanes.
- `PureTrigBig64::sin`: 0.65×|0.61× the platform `sin` at |x| < 1e5, 0.29×|0.31× at 2^930.
- The scalar `decodeRow` of `SrgbRows32` is 0.89× at the baseline; the exact 8-lane encode costs about 2.5× the fast one.

**Layouts and kernels**
- `Vec3Aosoa8` is 1.09×–1.57× `Vec3Soa` in cache and 1.02×–1.17× from memory; the blocked scalar kernel is 3.6× slower than SoA scalar.
- `Transform32::points`, `Cull32::spheres`, `axpy`: no faster than their scalar twin; at v3 `Cull32::spheres` is 0.91×. The structure-of-arrays layout is the gain. They remain as differential tests.
- The vector `dot` is no faster than the scalar one below about 8 elements (`f32x8.sum()` is a runtime call).
- **`VoxelWalker32` is 2.2×–2.6× slower than a hand-written walk** (it decides ties exactly and does not accumulate; `VoxelStride32`/`64` are the plain walk, as fast as the hand-written one); `skipEmpty` pays only in a sparse volume (0.46× dense, a tie at a cap of 16, 2.5× nearly empty).
- The greedy voxel mask kernels are slower than the scalar ones at v3 (cause not investigated).

**Hashing and structures**
- `HashX4`: `hash3X4` 1.01×–1.07×, `lattice24X4` **0.78×–0.84×**. The `i64x4` popcount is 1.26× slower than scalar `popcnt` at the baseline (a tie at v3). The tiled Hamming matcher ties.
  `PrefixSum` on `i32`/`i64` lanes was removed (0.43 ns against 0.22 ns). `BitSet::nextSet` on a dense set is 0.2× the word loop at v3 at 50 % density.
- `XxHash` and `Murmur3` against the word-wise FNV (`fnv1a64Words`, 5.3 bytes/ns): `xxh64` 0.99×|1.02×, Murmur x86_32 0.84×|0.88×, Murmur x64_128 0.81×; on 16-byte keys `xxh32` is 0.60×|0.69×,
  Murmur 0.51×|0.59×. Only `xxh64Words` wins (4.2×|4.35×). A single key: `xxh64OfU64` 1.16 | 0.86 ns against `Hash64::combine` 0.70 | 0.31.
- **Radius queries:** `KdTree` is 0.4×–0.7× `NeighborGrid` (a tie with brute force at 1e3 points; it wins for nearest and k-nearest). `HashGrid3` is 0.51×|0.47× the dense grid at 1e3 and 0.19×|0.22× at 1e5
  (it wins only where a dense grid cannot exist); `move` wins only where a rebuild is the sole alternative.

**Linear algebra and transforms**
- `SparseCg` is **3× to 7× slower than `SparseCholesky` refactoring and solving** on the 2-D Laplacians measured; use it for systems whose factor does not fit. Sparse lanes tie the scalar loop on rows of 5–20
  entries at v3 (0.97×–1.07×); the lane kernel is used from 8 entries per row. `MinDegree::order` costs about 5× the numeric factorisation (0.93 ms for 1,600 nodes): reuse the analysis.
- The singular value decomposition costs 60×–160× an LU solve. Storing its working copy by columns gained 3 %–11 % at the baseline and lost at v3 (cause not found).
- **`Fft32` loses at the baseline.** At `x86-64-v2` an `f32x8` is two 128-bit registers and the fused pass spills: 0.47×–0.97× the scalar transform (1.04×–1.68× at v3). In addition `Fft32::forward` at v2 is
  about 3× slower when log2 n is even than odd; `FftPlan::make` picks the form by that parity (`usesRadix4`), and `calibrate` measures it. `Rfft32` is 1.55×–1.81× the complex transform at v3, not 2× (the untangle costs a sixth).
  `Bluestein32` per point costs 1.6×–4.6× a power of two (n = 1000) and 8.6×–10.5× (n = 4099).
- **Cholesky at small orders:** the earlier claim of 10.8 µs against 8.6 µs did not reproduce (the same code drifts between 5.4 and 10 µs between blocks of one process). The real cost is the call overhead of `dotAt`
  (0.4–0.8 ns): below length 16 a plain loop is up to 11 % faster; from n = 50 up the vector form gains (1.8× at n = 200).
- `Cholesky32` 1.15×–1.8× and `LuDecomposition32` 1.2×–1.7× the f64 forms: f32 gains little and loses digits (Hilbert 8×8 has no correct digit).

**Image and coding kernels**
- Inside a complete image encoder the block kernels gave **+10 % at v2 and −3 % to −4 % at v3** (the program's own 16-block SoA DCT and quantiser win at v3); `Ycc8` against the program's scalar loop is about 1 %; the float AAN DCT is slower than islow.
  `Quant16` beats the program's 32-bit quantiser 3.1× at the baseline and 1.5× at v3.
- **Noise:** timings on the development machine move by about 10 % between runs and up to 2× on a few rows. Read the trust note at the top of `doc/handbook/performance.md` before quoting a figure.

## 4. Accuracy contracts

- `Trig32::sinFast`/`cosFast`: |x| ≤ 6000, absolute error ≤ 1e-7; relative error only about 2 ulp where |result| ≥ 0.01 (near zeros, hundreds of ulp).
- `FastMath32`/`FastArray32`/`FastMath32B`: bounds in ulp are measured maxima plus one margin, over dense grids and random draws, not proofs; coefficients fitted offline (ADR 0007). Measured: inverse trig kernels
  sqrt block ≤ 1 ulp, atan ≤ 2 ulp, acos and asin ≤ 3 ulp (result ≥ 0.01; absolute 4.3e-7 and 2.0e-7). `SrgbRows32::encodeRow` is within 1 code of `encodeByte` (98.4 % equal); `encodeRowExact` is exact.
- `Srgb32.toLinear` is within 8 ulp of the definition; `decodeTable` is computed in f64.
- `Erf64`: `erf` 2 ulp, `erfc` 3 ulp (1 ulp subnormal; **not precise to the digit above x ≈ 26.5**, where the result is subnormal), `erfInv`/`erfcInv` 2 ulp. `Bessel64`: 3–7 ulp; `J` and `Y` beyond x = 20 are accurate in
  *absolute* terms near a zero (about 2e-17 of the amplitude), not relatively.
- `Cubic`: relative error at most 1.4e-15 on three-root cubics. `Quadratic` does not scale its coefficients: `b²` overflowing or `4ac` underflowing give the IEEE results of those operations.
- `Fma64` is a software emulation: correct for every finite input whose result is normal or zero (factors outside [2^-250, 2^250] are scaled by exact powers of two); a *subnormal* result is the two-rounding `a * b + c`. Slower than hardware.
- `Rfft32`/`Fft3d32`/`Bluestein32` relative error (against the rms of the f64 spectrum) ≤ 7e-7 for the sizes tested (n up to 4099). The inverse is unscaled (no 1/n), like `Fft32`.
- f32 solvers: forward error up to 1.5·2⁻²⁴·κ (`Cholesky32`), 0.47·2⁻²⁴·κ (`LuDecomposition32`).
- `Quatf::fromTwoVectors` for nearly opposite directions is accurate to `eps / gap`; `Vec3f::slerp` near PI picks its plane from the rounded inputs; exactly opposite inputs take an arbitrary plane.
- The small matrices' closed-form inverse falls back to pivoted elimination when the determinant leaves `[2^24 MIN_NORMAL, MAX / 2^24]`; a matrix whose *cofactors* overflow with the determinant in range is not detected.
- **`ShallowFace32`/`64` are second order over a level bed only**, first order over a slope (the sill is the higher of the two cell beds). A lake at rest has a mass flux of exactly zero, but
  its momentum balance leaves 2.4e-7 of the pressure: over 300 steps the surface stays bit-exact only if the caller drops speeds below 1e-4 m/s, and otherwise drifts by up to 1.2e-6 m.
- `Ephemeris64` is checked against one published sun position (0.0010° in zenith, 0.0056° in azimuth) and four moon dates (0.2°), not over a range of dates and places.
- 86 bounds checks remain inside loops of the dense linear algebra (28 in `SymmetricEigen::decompose`, 26 in the SVD's sorting and copying, the rest in strided column reads of QR and LU): the compiler cannot relate
  `i * n + k` to a length. The hot inner loops of the SVD and QR, and every SIMD, geometry and vector kernel measured, have none.
- Jacobi eigen/SVD: no claim of high relative accuracy.

## 5. Compiler and language limits

Found on Axle 0.23.0 and 0.24.0 (`doc/decisions/0000-probes.md`); each re-checked on 0.24.0 unless stated.

**Miscompiles and crashes — work around them**
- **Swapping with a temporary declared inside a loop** (`for … { let t = a; a = b; b = t; }`) kills the process (exit code `0xC0000374`, heap corruption) from the second iteration, at `-O0` to `-O3`. A straight-line swap,
  even twice in a row, is correct (the 0.23.0 "freed twice" report is the same defect). Workaround: declare `var t` before the loop. Swapping two class fields does not compile (E0765). Still so on 0.25.0.
- **A field assigned from a local array that then leaves scope dangles** (`self.f = other.rowPtr`): later calls fail with factorisation errors or "index out of bounds", with no warning. Copy the array. Axle 0.25.0 refuses the assignment (E0502).
- **`x86-64-v4`: a pivot search written inline in `LuDecomposition32::factor`** produced a garbage index (a pointer-sized value) and an out-of-bounds abort; moving the search into an `@inline(never)` function fixes it.
  The baseline and v3 were unaffected. Other loops of the shape `var p = k; for … { if (v > best) { best = v; p = i; } }` may be at risk at v4.
- **Two files that import each other miscompile** (E0016). Keep imports acyclic; the rectangular matrices are one-directional for this reason.
- A `pub(file)` class called before its declaration in the same file is refused. A module named `f32` cannot be imported (`use …::f32::…` does not parse): the f32 linear algebra lives in `dense/single/`.
- The `--emit hir` dump is a provisional debug print, not a stable format.

**Missing lane operations** — see §1. `f32x8.sum()`, `.max()` and `.fma()` are instructions at `x86-64-v3` since 0.26 (they were runtime calls). Kernels still add lanes in an order written
out, because that order fixes the rounding of the result.

**Language**
- Generics exist (`fn id<T>`, `class Box<T>`); `pub` methods of a class overload by parameter type, free functions do not (E0003). There is **no `+` or `*` on a generic `T`** (E0001, also with a bound) and no operator
  overloading: vector and matrix types are distinct per width (`Vec3f`, `Vec3d`), twins kept in step by hand (ADR 0005). Rename hazard: a name containing the width (`m32` of a 4×4 matrix) is rewritten by a width
  rename, so a twin's field names are checked by a test (`Mat4d.m32`).
- Function values exist (`(f32) => f32`); lambdas capture scalars only, not arrays.
- A float literal beside an `f32`, or passed to an `f32` parameter, takes that width; a bare one is `f64`. Since 0.26 `f32x8::splat(1.0)` takes the literal as it is (it was E0716).
- Names are unique per package, so helpers are `static fn` on classes (`F32::clamp`) or prefixed with the file name; a function called `f32.axle` is rejected; `static` on a struct field is rejected: constants live on classes.
- `mut x` / `own x` is required at the declaration and at the call (E0798).
- A struct with an `f32[4]` field compiles on 0.24; whether it is reliable at run time was not re-tested, so matrices use named fields (`m00` … `m33`).
- No scalar bit-cast between f32 and i32 outside `unsafe` (`as` converts the value); the only `unsafe` in the library is `scalar/bits`. A **lane
  `reinterpret` does it without `unsafe`**: `i32x4::reinterpret(f32x4::splat(x))[0]` gives the bits.
- A divisor held in a local constant array is folded into a multiplication: a benchmark of native division must take its divisors from a runtime generator.
- `-O3` produced IR identical to `-O2` for most of the library (not for `FastArray32::powScalar`, 4× larger with no measurable gain); the HIR is identical from `-O1`; `axle build` defaults to `-O1`, which does not
  vectorise. A release build is `-O2` or `--release`.

**Tooling**
- Lib crates are not type-checked alone; the `tests` package imports the library and `axle check` runs there. `axle test` and `axle doc` do not exist: tests are a program whose exit code is the number of failures.

## 6. What was not verified

- Long-run thermal behaviour, aligned against unaligned data, comparison with hardware intrinsics or MPFR, and whole application frames: every figure is a kernel against a plain loop that computes the same thing.
- The benchmark program as a whole was **not rerun** after the second wave of kernels: the figures of the new kernels come from their own scenario runs (medians of repeated rounds; quiet runs reproduce within about
  10 %, some rows within 70 %).
- The kernels of `blockcodec/` were integrated into one encoder on a synthetic 768×512 image only.
- Tests embed regular subsamples of the largest measurement sets (Bessel, erf); the full sweeps were run in scratch packages and are described in the suite headers.
