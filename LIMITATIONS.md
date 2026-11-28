# Limitations

What calx does not do, and what it cannot do because of the compiler it is written against (Axle 0.23.0). Nothing here is
hidden in the code; each item is also stated where the affected function lives.

## Not implemented

- **SIMD backends.** There is a scalar backend and a `Wide8` backend (`f32x8`). There are no AVX2-specific, AVX-512 or NEON
  backends, and no CPUID probe: the Axle compiler chooses the instruction set from `--target-cpu`, and calx does not
  second-guess it. Kernels were benchmarked at the default baseline (`x86-64-v2`) and at `x86-64-v3` only.
- **No f64 SIMD kernels.** The SIMD layer is f32. The installed compiler offers no vector `sqrt`, so kernels that need one use
  the reciprocal-square-root approximation (documented per kernel) or fall back to the scalar path.
- **No special functions** beyond trigonometry: no `erf`, gamma, Bessel. They were to be added only when a consumer needed
  them; none does.
- **No `exp`/`log` family** with published error tables. Only the trigonometric functions have argument reduction
  and a measured error table.
- **No incircle / insphere predicates.** Robust `orient2d` and `orient3d` (f64 and f32 inputs) are implemented with
  adaptive expansions.
- **No statistics, no root finders, no optimisation.**
- **Linear algebra is f64 only and dense only** (ADR 0006). No sparse matrices, no blocked or vectorised kernels, no f32
  solvers.
- **Intervals use outward widening, not directed rounding**: each bound is moved one float outward. Results are valid but
  wider than a directed-rounding implementation would give.
- **No formal proofs.** Properties carry a level (Proven / Derived / Tested / Empirical / Assumed); **no sheet is at
  "Proven"**: the arguments that exist are the comments next to the algorithms, and a "Derived" sheet names the published
  result it rests on. There is no `doc/proofs/`.
- **No `Result`/exception for shape errors in the dense `Matrix` operators**: `times`, `plus`, `minus`, `timesVector` do not check
  sizes (the `…Checked` forms do, and the solvers refuse bad shapes with `converged = false`).
- **No fuzzing beyond deterministic pseudo-random sweeps and golden tables.** The tests use fixed-seed generators and exact
  rational references; there is no coverage-guided fuzzer, and Axle has none to offer.
- **No migration** of smalt or ludax to calx. That is a change to their repositories.
- **Not measured:** long-run thermal behaviour, aligned against unaligned data, animation and shading workloads, comparison
  with intrinsics or MPFR. See `doc/handbook/performance.md`.

## Measured and disappointing

- `reciprocalRefined`, `sqrtFast`, `divFast` are slower than the hardware operations on the machine used (0.18× to 0.31×
  at the default baseline, 0.27× to 0.60× at `x86-64-v3`). `Trig32::sinFast` is slower than the platform `sin` (0.69×) but
  faster than the accurate `Trig32::sin` (1.59×). They are kept because the specification asks for them and other targets
  may differ.
- Several SIMD kernels (`Transform32::points`, `Cull32::spheres`, `axpy`) are no faster than their scalar twin, and at
  `x86-64-v3` the vector `Cull32::spheres` runs at 0.72× the speed of its scalar twin; the structure-of-arrays layout is the gain.
  They remain as differential tests.
- The vector `dot` is no faster than the scalar one below about 8 elements (it was 16 to 32 before the horizontal sum was inlined; `f32x8.sum()` is a runtime call in Axle 0.23.0).
- The singular value decomposition is about 40× to 60× the cost of an LU solve. Storing its working copy by columns improved it
  by 3 % to 11 % at `x86-64-v2` and made it slower at `x86-64-v3` (794 to 952 µs at n = 50); the cause was not found.
- Timings on the development machine are not stable: unchanged code differed by about 10 % between runs on most rows and by
  up to 2× on a few (small-length `dot` at odd lengths, some `x86-64-v3` linear-algebra rows). Read the trust note at the top of
  `doc/handbook/performance.md` before quoting a figure.
- The speed of `Mat4f::inverse` depends on how much code the compiler inlines around it: the same function, with and without
  `@inline(never)` on its cold fallback, was 12 % slower or 43 % faster at `x86-64-v3` depending on the loop it sat in
  (10 interleaved runs each, `doc/handbook/benchmarks/`). No variant wins everywhere, and none is forced.
- The first benchmark report overstated the SIMD normalisation gain (12.9× against the exact scalar loop: 4.3× is the lanes, the rest
  the cheaper algorithm) and contained a call-cost row the compiler had deleted; `doc/handbook/performance.md` explains both and
  quotes the corrected run.

## Accuracy limits that are part of the contract

- `Trig32::sinFast`/`cosFast`: valid for |x| ≤ 6000, absolute error ≤ 1e-7; relative error is only about 2 ulp where |result| ≥ 0.01
  (near the zeros it can be hundreds of ulp). An earlier claim of a tighter ulp bound was wrong and was corrected.
- `Fma64` is a software emulation: correctly rounded for every finite input whose result is a normal number or zero (factors
  outside [2^-250, 2^250] are scaled by exact powers of two); a *subnormal* result is the two-rounding `a * b + c`. It is not
  a replacement for a hardware instruction in speed.
- Bit patterns are not promised identical across targets: arithmetic is emitted with the LLVM `contract` flag, so the compiler may
  fuse `a * b + c` where the target has a fused instruction. The accuracy bounds hold either way; only the `@float(strict)`
  functions (the fused multiply-add, the exact expansions and predicates) fix the bits (ADR 0002, "Contraction").
- `Quatf::fromTwoVectors` for nearly opposite directions is accurate to `eps / gap` (`gap` = distance of the second vector from
  the negated first): the unit vector is itself rounded, which no algorithm can undo. `Vec3f::slerp` near an angle of PI picks the
  plane from the rounded inputs, and exactly opposite inputs take an arbitrary plane.
- The small matrices' closed-form inverse falls back to pivoted elimination when the determinant leaves
  `[2^24 MIN_NORMAL, MAX / 2^24]`; a matrix whose *cofactors* overflow with the determinant in range is not detected.
- Sums of squares in `Sphere3f` containment and the capsule/sphere tests are not scaled; they should overflow for radii above
  about `1.8e19` (f32). Reported by a reviewer and **not probed**.
- 86 bounds checks remain inside loops of the dense linear algebra (28 in `SymmetricEigen::decompose`, 26 in the SVD's sorting and
  copying, the rest in strided column reads of QR and LU): the compiler's analysis cannot relate `i * n + k` to a length. The
  hot inner loops of the SVD and QR, and every SIMD, geometry and vector kernel measured, have none.
- Jacobi eigen/SVD: no claim of high relative accuracy is made.

## Language limits that shaped the design

Found by probes (`doc/decisions/0000-probes.md`) on Axle 0.23.0, except the three marked *(ludax notes)*, which come from ludax's friction notes and were designed around without a separate probe:

- No function or operator overloading, and no `+` on a generic number type: vector and matrix types are distinct per width
  (`Vec3f`, `Vec3d`), with twins generated by `tools/gen_f64.py` (ADR 0005).
- A bare float literal is f64: f32 code uses typed local bindings (CONVENTIONS §6).
- *(ludax notes)* Names are unique per package, so functions are `static fn` on classes (`F32::clamp`), not free functions.
- `static` on a struct field is rejected (P5); constants live on classes. A function called `f32.axle` is rejected too (P5b).
- *(ludax notes)* Fixed-size array fields were unreliable on older compilers: matrices use named fields (`m00` … `m33`).
- No bit-cast between f32 and i32 outside `unsafe`; the only `unsafe` in the library is `scalar/bits`.
- Lib crates are not type-checked alone; the `tests` package imports the library and `axle check` runs there.
- `axle test` and `axle doc` do not exist; tests are a program whose exit code is the number of failures.
- `f32x8.sum()` is a call into the runtime through memory (`__axle_simd_reduce_fadd_f32x8`), not an instruction, and `.fma()` on
  vectors goes through a trampoline (*ludax notes*); the kernels add the lanes by extraction and write `a * b + c`.
- `-O3` produced IR identical to `-O2` for this library, and the HIR is identical from `-O1` to `-O3`; `axle build` defaults to `-O1`,
  which does not vectorise. A release build is `-O2` or `--release`.
- The `--emit hir` dump is a provisional `{:#?}` debug print in 0.23.0, not a stable format.
