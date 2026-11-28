# Limitations

What calx does not do, and what it cannot do because of the compiler it is written against (Axle 0.23.0). Nothing here is
hidden in the code; each item is also stated where the affected function lives.

## Not implemented

- **SIMD backends.** There is a scalar backend and a `Wide8` backend (`f32x8`). There are no AVX2-specific, AVX-512 or NEON
  backends, and no CPUID probe: the Axle compiler chooses the instruction set from `--target-cpu`, and calx does not
  second-guess it. The reference run is at the default baseline (`x86-64-v2`) and at `x86-64-v3`; the whole programme was also run at
  `x86-64-v4` (AVX-512). The test program passes at the baseline, `x86-64-v3` and `x86-64-v4`.
- **Wider lanes exist, and calx uses them only where they win.** Axle 0.23.0 has `f32x4`, `f32x16`, `f64x2`, `f64x4`, `f64x8`, `u32x8`, `u32x16`, `u64x4`, `i64x4` and others (ADR 0008 records
  1,688 compile probes). Float lanes have `+ - * / %`, comparisons `eq lt gt`, `select`, `fma`, `shuffle`, `reinterpret`, `movemask`, `sum`; they have **no** `abs`, `floor`, `ceil`, `round`, `sqrt`, `rcp`,
  unary minus, `le ge ne`, per-lane `min` or `max`, shifts, bit operations, float-to-integer conversion or gather. Integer lanes have shifts (`>>>` too), bit operations and `mulHigh`. There are `f64x4` kernels
  (`ArrayOps64`, `Pure64X4`, `Blas64` inside `Matrix::timesVector` and the LU and Cholesky factorisations) and sixteen-lane `f32` forms (`Pure32X16`, `HashX16`, `Noise32X16`, `Pack32X16`, `ArrayOps32X16`, `FastLanes32X16`).
  Not done: an `f64x8` kernel (it measured no gain over `f64x4`), a `Backend` value for the wide forms (they are separate classes), `SinCos64X4`, an f64 ray batch, and any kernel that needs a gather or a float-to-integer conversion
  (those take the scalar path, or the magic-number rounding where it works). Sixteen lanes only tie eight at the baseline and at `x86-64-v3` and lose on `sum` (0.41× cached); they win 1.0× to 1.9× on AVX-512 targets.
- **No special functions** beyond trigonometry: no `erf`, gamma, Bessel.
- **The platform's `exp`/`ln`/`pow` stay the default.** They are the language's methods, measured within 1 ulp (`NUM-PLATFORM-001`). calx has a deterministic family that calls no platform function (`Pure64`, `Pure32` and its eight-lane forms, `PureTrig32`/`64`; 1 to 3 ulp), and the *fast* family (`FastMath32`, `FastArray32`) with measured bounds, on f32 only. The deterministic scalar forms are slower than the platform's at the baseline (`Pure64::pow` 0.34× at the baseline, 0.27× at `x86-64-v3`).
- **No f64 `exp`/`log`/`pow`/trigonometric *fast* functions, and no array kernel for `atan2`, `acos` or the sRGB encode.** (The f64 reciprocal, square root and divide do exist: `Reciprocal64::divFast`, `sqrtFast`, `rsqrtApprox`.)
- **No incircle / insphere predicates.** Robust `orient2d` and `orient3d` (f64 and f32 inputs) are implemented with
  adaptive expansions.
- **No root finders beyond the real quadratic** (`Quadratic`), no cubic or iterative solver, no optimisation; statistics are limited to compensated
  sums and running mean and variance (`Summation`, `RunningStats`).
- **No rational or piecewise approximations, no division by a constant with a precomputed multiplier, no `IVec`/`UVec`, no rectangular
  matrices, no infinite `Line`, no polar decomposition**: `doc/handbook/coverage.md` lists each with its reason.
- **Linear algebra is f64 only and dense only** (ADR 0006). No sparse matrices, no blocked kernels beyond the `f64x4` row kernels, no f32
  solvers.
- **Intervals use outward widening, not directed rounding**: each bound is moved one float outward (`exp` and `ln`: two floats each side, Empirical). Results are valid but
  wider than a directed-rounding implementation would give.
- **No formal proofs.** Properties carry a level (Proven / Derived / Tested / Empirical / Assumed); **no sheet is at
  "Proven"**: the arguments that exist are the comments next to the algorithms, and a "Derived" sheet names the published
  result it rests on. There is no `doc/proofs/`.
- **No `Result`/exception for shape errors in the dense `Matrix` operators**: `times`, `plus`, `minus`, `timesVector` do not check
  sizes (the `…Checked` forms do, and the solvers refuse bad shapes with `converged = false`).
- **No fuzzing beyond deterministic pseudo-random sweeps and golden tables.** The tests use fixed-seed generators and exact
  rational references; there is no coverage-guided fuzzer, and Axle has none to offer.
- **Not measured:** long-run thermal behaviour, aligned against unaligned data, comparison with intrinsics or MPFR, and
  a whole application frame: every figure is a kernel against a plain loop that computes the same thing.
  See `doc/handbook/performance.md`.

## Limits of the implementation

- **Determinism is per function, and is claimed only where it is tested.** The compiler fuses `a * b + c` at `--target-cpu x86-64-v3` unless a function is `@float(strict)`. `Pure64`, `Pure32` (scalar, eight and sixteen lanes), `SinCosPure::sincosX8` / `sinX8` / `cosX8`, `Phase64::reduce`, `PureTrig32` / `64`, `GaussRule::make`, `Chapman64`, the normalised forms of `Vec2` / `Vec3` / `Vec4`, `Pure64X4`, the `Noise64` Perlin functions (the f64 table form and its row kernel), the exact expansions and `Fma64` are `@float(strict)`: identical bits at the baseline and at `x86-64-v3` (470 golden bit patterns in `tests/src/numerics/golden_purebits.axle` guard it). **Not strict, not claimed:** `SinCosPure::sincosReduced64` (it calls `Trig64`), `FastMath32`, `FastLanes32` and every other lane kernel, `Noise32`, the filters and the shading functions: they agree within their stated tolerances and their last bits may differ between targets. The accuracy bounds hold at both targets everywhere.
- **Vector fused multiply-add changes bits.** A wide kernel and its scalar twin give different last bits at `--target-cpu x86-64-v3` (`Aosoa32::points`: 233 of 1,000 points differ bitwise at v3, none at the baseline). Tests compare within a few ulp or within a few epsilons of the sum of the terms (a result that cancels has no meaningful ulp bound), and the suite passes at both targets.
- **`Fft32` loses at the baseline.** At `x86-64-v2` an `f32x8` is two 128-bit registers and the fused pass spills: the lane transform is 0.47× to 0.97× the scalar one there (fused 0.62× at 4096 points, 0.47× to 0.54× in 2-D), and 1.04× to 1.68× at v3. Power-of-two sizes only; no real-signal or 3-D form.
- **`Noise32` is not bit-compatible with `Noise64`**: the eight-lane form hashes its gradients, the f64 form reads a permutation table. A Java-exact table takes `Noise64` with `JavaRandom`. Even then only the table is Java-exact: a port of Java's `ImprovedNoise` draws its three offsets before shuffling and `Permutation::fromJavaRandom` does not; `BlendedNoise` is not assembled (the bricks are: `perlin3At`, `octaves3Multi`).
- **`Chapman64` is fitted for `X >= 91`** (planet radius over scale height) and, below the horizon, for `X sin(chi) >= 10`; outside, the answer is not within the stated 1e-7.
- **Domains of the deterministic trigonometry.** `PureTrig32`/`64` answer NaN beyond |x| = 1e6; `sincosX8` is accurate to about 4e-8·|x| up to 2^22 and NaN beyond; `Phase64::reduce` stops at 1e15 (above about 1e9 the f64 product already has an error above 1e-7 rad). Reduce a large phase with `Phase64` before taking a sine.
- **The grid walker is 2.2× to 2.6× slower than a hand-written walk** (0.39× to 0.45× in the reference run, at both targets), and `skipEmpty` pays only in a sparse volume (0.46× in a dense one, a tie at a cap of 16, 2.5× in a nearly empty one). The walker is exact (boundary times recomputed from the origin, a tie rule as a parameter, no NaN on a zero direction); a program that wants speed on short rays can walk by hand.
- **Some benchmark rows depend on the benchmark program** (`ray / triangle`, `ray / sphere`, `Mat4f::inverse`: 3.21 against 17.71 ns for the same code in two programs); `performance.md` says which rows.
- **Cholesky at small orders does not gain from the `f64x4` row kernels** (10.8 µs at n = 50 and 47.5 µs at n = 100, baseline, against 8.6 and 39.4 µs with scalar rows), while LU does (n = 200: 695 → 408 µs); the cause was not investigated.

## Measured and disappointing

- `reciprocalRefined`, `sqrtFast`, `divFast` are slower than the hardware operations on the machine used (0.18× to 0.31×
  at the default baseline, 0.24× to 0.60× at `x86-64-v3`). `Trig32::sinFast` is slower than the platform `sin` (0.69×) but
  faster than the accurate `Trig32::sin` (1.33×). They are kept because the specification asks for them and other targets
  may differ.
- The scalar `FastMath32` functions lose to the platform's on f32 (0.24× to 0.73×) except `atan2Fast` at the baseline (1.40× for `x > 0`, 1.17× with both signs; at `x86-64-v3` 0.90× and 1.18×); only the eight-lane
  `FastArray32` kernels win (2.35× to 8.40×). The blocked batch layout `Vec3Aosoa8` is 1.09× to 1.57× `Vec3Soa` in cache and 1.02× to 1.17× from memory (the memory gain is small, and the blocked scalar kernel is 3.6× slower than SoA scalar).
- Several SIMD kernels (`Transform32::points`, `Cull32::spheres`, `axpy`) are no faster than their scalar twin, and at
  `x86-64-v3` the vector `Cull32::spheres` runs at 0.91× the speed of its scalar twin; the structure-of-arrays layout is the gain.
  They remain as differential tests.
- The vector `dot` is no faster than the scalar one below about 8 elements (`f32x8.sum()` is a runtime call in Axle 0.23.0).
- The singular value decomposition is about 60× to 160× the cost of an LU solve (62× at n = 50, 89× at n = 100 at the baseline). Storing its working copy by columns improved it
  by 3 % to 11 % at `x86-64-v2` and made it slower at `x86-64-v3` (794 to 952 µs at n = 50); the cause was not found.
- Timings on the development machine are not stable: unchanged code differed by about 10 % between runs on most rows and by
  up to 2× on a few (small-length `dot` at odd lengths, some `x86-64-v3` linear-algebra rows). Read the trust note at the top of
  `doc/handbook/performance.md` before quoting a figure.
- The speed of `Mat4f::inverse` depends on how much code the compiler inlines around it: the same function, with and without
  `@inline(never)` on its cold fallback, was 12 % slower or 43 % faster at `x86-64-v3` depending on the loop it sat in
  (10 interleaved runs each, `doc/handbook/benchmarks/`). No variant wins everywhere, and none is forced.

## Accuracy limits that are part of the contract

- `Trig32::sinFast`/`cosFast`: valid for |x| ≤ 6000, absolute error ≤ 1e-7; relative error is only about 2 ulp where |result| ≥ 0.01
  (near the zeros it can be hundreds of ulp).
- `FastMath32`/`FastArray32`: bounds in ulp are measured maxima plus a margin of one, over dense grids and random draws, not proofs; the
  coefficients were fitted offline (ADR 0007).
- `Srgb32.toLinear` is within 8 ulp of the definition (the f32 base is rounded before the power); `decodeTable` is computed in f64.
- `Quadratic` does not scale its coefficients: `b^2` overflowing or `4ac` underflowing give the IEEE results of those operations.
- `Fma64` is a software emulation: correctly rounded for every finite input whose result is a normal number or zero (factors
  outside [2^-250, 2^250] are scaled by exact powers of two); a *subnormal* result is the two-rounding `a * b + c`. It is not
  a replacement for a hardware instruction in speed.
- Bit patterns are not promised identical across targets: arithmetic is emitted with the LLVM `contract` flag, so the compiler may
  fuse `a * b + c` where the target has a fused instruction. The accuracy bounds hold either way; only the `@float(strict)`
  functions (the fused multiply-add, the exact expansions, and the deterministic family listed under "Limits of the implementation") fix the bits (ADR 0002, "Contraction").
- `Quatf::fromTwoVectors` for nearly opposite directions is accurate to `eps / gap` (`gap` = distance of the second vector from
  the negated first): the unit vector is itself rounded, which no algorithm can undo. `Vec3f::slerp` near an angle of PI picks the
  plane from the rounded inputs, and exactly opposite inputs take an arbitrary plane.
- The small matrices' closed-form inverse falls back to pivoted elimination when the determinant leaves
  `[2^24 MIN_NORMAL, MAX / 2^24]`; a matrix whose *cofactors* overflow with the determinant in range is not detected.
- Sums of squares in `Sphere3f` containment and the capsule/sphere tests are not scaled; they should overflow for radii above
  about `1.8e19` (f32); not probed.
- 86 bounds checks remain inside loops of the dense linear algebra (28 in `SymmetricEigen::decompose`, 26 in the SVD's sorting and
  copying, the rest in strided column reads of QR and LU): the compiler's analysis cannot relate `i * n + k` to a length. The
  hot inner loops of the SVD and QR, and every SIMD, geometry and vector kernel measured, have none.
- Jacobi eigen/SVD: no claim of high relative accuracy is made.

## Language limits that shaped the design

- **Swapping two arrays with `let t = a; a = b; b = t` frees one of them twice** on Axle 0.23.0 and corrupts the heap (exit code `0xC0000374`), silently until the next allocation; code that needs two buffers copies between them.
- **No float-to-integer lane conversion and no `laneMin`/`laneMax` on float lanes**, and no vector gather: table lookups per lane are scalar for that reason.
- **Rename hazards of the twins**: a name that contains the width (`m32` of a 4×4 matrix) is rewritten by a width rename, so a twin's field names are checked by a test (`Mat4d.m32`).

Found by probes (`doc/decisions/0000-probes.md`) on Axle 0.23.0:

- No function or operator overloading, and no `+` on a generic number type: vector and matrix types are distinct per width
  (`Vec3f`, `Vec3d`), with twins kept in step by hand (ADR 0005).
- A bare float literal is f64: f32 code uses typed local bindings (CONVENTIONS §6).
- Names are unique per package, so functions are `static fn` on classes (`F32::clamp`), not free functions.
- `static` on a struct field is rejected (P5); constants live on classes. A function called `f32.axle` is rejected too (P5b).
- Fixed-size array fields were unreliable on older compilers: matrices use named fields (`m00` … `m33`).
- No bit-cast between f32 and i32 outside `unsafe`; the only `unsafe` in the library is `scalar/bits`.
- Lib crates are not type-checked alone; the `tests` package imports the library and `axle check` runs there.
- `axle test` and `axle doc` do not exist; tests are a program whose exit code is the number of failures.
- `f32x8.sum()` is a call into the runtime through memory (`__axle_simd_reduce_fadd_f32x8`), not an instruction, and `.fma()` on
  vectors goes through a trampoline; the kernels add the lanes by extraction and write `a * b + c`.
- `-O3` produced IR identical to `-O2` for most of the library (not for `FastArray32::powScalar`, 4× larger, with no measurable speed gain: every benchmark row agrees between `-O2` and `-O3`), and the HIR is identical from `-O1` to `-O3`; `axle build` defaults to `-O1`,
  which does not vectorise. A release build is `-O2` or `--release`.
- The `--emit hir` dump is a provisional `{:#?}` debug print in 0.23.0, not a stable format.
