# Performance: what was measured, and what it says

**Machine:** AMD Ryzen 9 9900X (12 cores), Windows 11. The clock frequency was not recorded or controlled. **Compiler:**
Axle 0.23.0. **Program:** `benchmarks/`, built in release mode and run twice: at the compiler's default baseline
(`x86-64-v2`, "v2" below) and with `--target-cpu x86-64-v3` (AVX2 and FMA, "v3").

Every figure below is copied from a raw output file in [`benchmarks/`](benchmarks/):

| File | What it is |
|---|---|
| `2026-11-28-baseline-x86-64-v2.txt`, `2026-11-28-x86-64-v3.txt` | the first run, **before** the review of 2026-11-28 |
| `2026-11-28-after-review-baseline-x86-64-v2.txt`, `2026-11-28-after-review-x86-64-v3.txt` | after the review's code and benchmark fixes |
| `2026-11-28-after-ir-baseline-x86-64-v2.txt`, `2026-11-28-after-ir-x86-64-v3.txt` | after the IR analysis below; **this document quotes these** unless it says otherwise |

**Protocol.** Array and geometry rows: the median of 15 rounds after 3 warm-up rounds, in nanoseconds per operation, with
the spread (median absolute deviation) and best round in the file. The 16-million-element row has 7 rounds and 1
warm-up. Linear-algebra rows: 201 (n = 50), 41 (n = 100) or 11 (n = 200) timed solves after 1 warm-up, median and best
printed. One machine, one build per column: these say what happened here, not what will happen elsewhere. Explanations
marked *(hypothesis)* were not tested.

**How much to trust a difference.** Two runs of unchanged code differed by up to about 10 % on most rows, and by up to 2× on
a few: the small-length `dot` rows at odd `n` (v3, `n = 7`: 1.54 ns in one run, 3.09 ns in the next, same code), and the
v3 Cholesky and QR rows at `n = 100` (42.9 and 175.5 µs in one run, 58.8 and 219.8 µs in the next). A difference smaller than
that is not a finding. The v3 rows named here are quoted with both values.

## What the review changed in the benchmark itself

An independent review of this repository found that several of the first run's figures did not measure what they said.
They were fixed and re-run:

- **The "cost of a call" row for `n = 0` was dead code** (0.00 ns, the compiler deleted the call). Its repair
  attempts are instructive: making the length unknowable was not enough, because the call stayed loop-invariant and was
  hoisted; rewriting an array element before every call measured a store-forwarding stall (10 ns), not the call. The
  table now alternates between two arrays, reports the loop's own overhead (0.36 ns) separately, and starts at `n = 1`.
- **The `Transform32::normalize` comparison mixed algorithm and vectorisation**: the "core loop" used exact `sqrt` and
  divide, the kernel the fast reciprocal square root. A like-for-like baseline (the same `rsqrtRefined` in a plain loop over
  the core types) is now a row of its own.
- **Only the last element of each output array went into the checksum**; the whole output now does.
- **`Mat4f::times` is a dependent chain of 8 products** (latency per product), not throughput, and is labelled so.
- **The linear-algebra rows had 3 to 9 rounds** and no spread; they now have 11 to 201 and show the best round.

## What the IR analysis found

The library was compiled at `-O0`, `-O1`, `-O2` and `-O3` (`axle build -O n --emit llvm`, `--emit hir`, `--emit checks`) with
each hot function behind an `@inline(never)` wrapper that returns a sum of every output (so nothing is dead).

- **The levels.** `-O0` runs no optimisation: every helper is a call. `-O1` (the default of `axle build`) runs the HIR
  transforms and LLVM's canonicalisation: helpers are inlined (the HIR turns `Vec3f::zero()`, `unitX()` and `cross` into
  literals) but nothing is vectorised. `-O2` adds LLVM's vectoriser and SLP. **`-O3` produced byte-identical IR to `-O2`** for
  this program, and the HIR is identical from `-O1` to `-O3`: a `[profile.release] opt-level = 3` buys nothing over 2 here.
- **Bounds checks are not in the hot loops.** `--emit checks` on the SIMD and geometry kernels reports 9 kept checks, all in
  `Gauss32::invert` (the cold fallback) and the Payne-Hanek reduction (a cold path); in `dot`, `axpy`, `Cull32::spheres`, and the
  SVD and QR inner loops every access is either elided (`LoopBoundsHoist`) or covered by one precheck before the loop.
  86 checks remain in loops across the dense linear algebra, almost all in `SymmetricEigen::decompose` (28), the SVD's final
  sorting and copying (26) and QR/LU pivot-column reads (strided accesses the analysis cannot relate to the length).
- **`f32x8.sum()` is a call into the runtime, through memory** (`__axle_simd_reduce_fadd_f32x8(ptr, ptr)`, an external
  function the optimiser cannot inline). Every vector `dot`, `sum` and `sumFinite` paid a call and a store/load for its
  final horizontal sum. They now add the eight lanes as a balanced tree of `extractelement`s, inlined: the emitted `dot` has no
  call at all (60 instructions, `-O2`). Effect: `dot` of 16 elements at v3 fell from 3.24 ns (wide8) to 1.31 ns, and of 63
  from 4.41 to 3.5 ns (v2: 1.84 to 1.70 and 5.17 to 4.29); the call cost is now no worse than the scalar loop from about 8 to 16 elements.
- **`Quatf::slerp` called `sinf` three times and `atan2` once.** For unit quaternions `sin(w) = |a - b| |a + b| / 2`, so one of the
  three `sinf` is gone (two remain, plus the `atan2` through f64).
- **`Mat4f::inverse`'s 16 divisions by the determinant are one `fdiv <16 x float>`** after SLP vectorisation: LLVM does not
  turn them into multiplications by a reciprocal (that would change the result), it only vectorises them.
- **`@inline(never)` on the cold pivoted-elimination fallback of `Mat4f::inverse`: no clear winner.** It removes a `malloc` and a
  panic call from the hot function (289 to 253 instructions at `-O2`; `main` of a micro-benchmark shrinks from 592 to 197
  instructions). Its effect on speed depends on the surrounding code, in both directions, and is not noise: an isolated loop
  of 1,000,000 inversions, 10 interleaved runs of each variant (median of 21 rounds per run, spread under 0.01 ns), gave
  at v2 1.37 ns without the attribute and 1.53 ns with it (12 % slower), and at v3 2.14 ns without and 1.22 ns with it (43 % faster).
  In the full benchmark's `main` the same two variants gave the opposite at v3 (1.07 ns without, 1.80 ns with). The assembly shows
  why: without the attribute LLVM leaves the sixteen divisions by the determinant as ten scalar `divss` in the isolated
  loop, with it as one vector `divps`/`vdivps`; whether the vectoriser takes the divisions depends on how much code was inlined
  around them. No variant wins in every context; the attribute is **not** applied, and an earlier statement here that it
  made the row slower was drawn from one run and was wrong for the isolated loop.
- **`Fma64::fma` and `Trig32::sin` are not inlined** (they are large; each is a `fastcc` call), and `sinFast` uses a *saturating*
  float-to-int conversion (`llvm.fptosi.sat`) where a plain one would do for `|x| <= 6000`; the language offers no unsaturated cast.
- **All arithmetic carries the `contract` flag** (`fmul contract float`, …): at v3 the compiler may fuse `a * b + c` anywhere,
  which is why bit patterns are not promised across targets (ADR 0002, "Contraction").

## The fast functions are slower than the hardware here

On this CPU a hardware divide, square root and reciprocal beat three Newton steps from a bit-trick guess, and the platform
`sin` beats the polynomial. The specification anticipates this ("sur certains CPU, une division matérielle peut être
suffisamment rapide ou plus précise qu'une séquence d'approximations"). The library reports it.

| 1,000,000 f32 | hardware / platform | calx function | calx over hardware (v2) | (v3) |
|---|---|---|---|---|
| `1 / x` | 0.12 ns | `reciprocalRefined` 0.65 ns | 0.18× | 0.27× |
| `sqrt(x)` | 0.45 ns | `sqrtFast` 1.42 ns | 0.31× | 0.60× |
| `a / b` | 0.12 ns | `divFast` 0.68 ns | 0.18× | 0.34× |
| `sin(x)`, [-6000, 6000] | 7.34 ns | `Trig32::sinFast` 10.58 ns | 0.69× | 0.71× |

`Trig32::sinFast` is 1.59× faster than the accurate `Trig32::sin` (16.81 ns, computed through f64; 1.28× at v3).

Consequence: the default is the exact operation. `reciprocalApprox`, `rsqrtApprox`, `sqrtFast`, `divFast` and
`sinFast` are for a target whose divide or square root is slow, or for a loop where nothing exact is available, as inside
the vector normalisation below. Use them with a benchmark in hand.

## Vector kernels

| 100,000 elements, ns per element | core loop | scalar kernel | wide8 kernel | wide8 / core loop | wide8 / scalar kernel |
|---|---|---|---|---|---|
| `Transform32::points` | 0.57 | 0.26 | 0.29 | 1.96× | 0.88× |
| `Transform32::normalize` | 3.43 (exact), 2.39 (same rsqrt) | 2.45 | 0.56 | 6.12× (exact), 4.26× (same rsqrt) | 4.37× |
| `Cull32::spheres` | 4.38 | 0.66 | 0.69 | 6.38× | 0.95× |

At v3: points 1.72× and 1.08×; normalize 12.51× (exact), 7.12× (same rsqrt) and 7.31×; cull 9.93× and 0.72× (the
vector cull kernel is *slower* than its scalar twin at v3).

For 1,000,000 elements, `ArrayOps32::dot`: wide8 is 5.92× scalar (0.36 → 0.06 ns; 12.20× at v3, where the scalar loop
is 0.74 ns). `axpy`: 0.99× (1.00× at v3).

What the table shows:

1. For `points`, `cull` and `axpy` the scalar kernel and the wide8 kernel are equal within about 12 % at v2 (and cull is slower
   in wide8 at v3). Both are far faster than the loop over `core` types for `points` and `cull`. The layout (separate x, y,
   z arrays) accounts for the gain there, not the hand-written lanes. *(Hypothesis: the compiler vectorises the scalar loop
   itself.)* The wide8 versions stay as differential tests of the scalar ones.
2. `normalize` and `dot` are where wide8 beats its own scalar twin (4.37× and 5.92×). *(Hypothesis: the scalar `normalize`
   has a branch per element, and a floating-point sum cannot be reordered by the compiler.)* For `normalize`, 1.4× of the
   gain over the exact core loop is the algorithm and 4.26× is the lanes (v2): the first report's 12.9× credited the lanes
   with both.
3. `Cull32::spheres` agrees exactly with `Frustumf::classifySphere` in the tests and is 6× to 10× faster than the
   geometry loop.

## Cost of a call at small lengths (`dot`, ns per call, loop overhead 0.36 ns included)

| n | 1 | 8 | 16 | 63 |
|---|---|---|---|---|
| v2 scalar | 0.53 | 1.43 | 2.85 | 11.27 |
| v2 wide8 | 0.71 | 1.43 | 1.70 | 4.29 |
| v3 scalar | 0.97 | 1.44 | 3.64 (2.87 in an earlier run) | 16.00 |
| v3 wide8 | 1.98 | 1.18 | 1.33 | 3.50 |

The odd lengths (7, 9) are not tabulated: at v3 they swung from 1.5 to 3.5 ns between runs of the same code (see the note on
trust above). Where both runs agree: the vector call is no faster than the scalar one for a single element, equal at 8, and
1.7× to 3× faster from 16. **Below about 8 elements call the scalar backend.** (Before the horizontal sum was inlined the
crossover at v3 was past 16 elements: 3.24 ns against 2.98 at `n = 16`.)

## Memory

`dot` costs 0.04 ns per element on 1,024 elements repeated (cache-hot) and 0.14 ns on 16,000,000 streamed (0.03 and 0.11 ns at
v3): the large array is 3.2× (v2) to 4.1× (v3) slower per element, so most of the time on a large array is spent waiting
for memory. Fusing passes over a large array should gain more than a wider vector. That was not measured here. Alignment
was not varied.

## Geometry and matrices (ns per operation, v2 | v3)

| | v2 | v3 |
|---|---|---|
| ray / box | 14.06 | 2.15 |
| ray / sphere | 2.41 | 1.98 |
| ray / triangle | 3.21 | 1.71 |
| `Mat4f::times` (dependent chain: latency) | 5.64 | 3.98 |
| `Mat4f::inverse` | 1.45 | 1.08 |
| `Mat4f::inverseAffine` | 0.52 | 0.52 |

Ray / triangle was 15.87 ns in the first run: its robust parallel test took three vector lengths, each with three
divisions; the review replaced the divisions by a cheaper maximum, and the figure fell to 3.21 ns. Ray / sphere keeps its
previous 2.4 ns because the scaled path (division of the direction by its largest component) is taken only when the squared
length leaves a comfortable range. `Mat4f::inverse` went from 1.17 to 1.45 ns (v2): the price of the determinant range test
that lets it fall back to pivoted elimination. `Mat4f::times` was 11.98 ns in the first run and is 5.64 ns now with no change to
its code: *(hypothesis: a different inlining decision in the benchmark's `main`; treat the row as 6 to 12 ns.)* The ray tests
are 1.2× (sphere) to 6.5× (box) faster at v3. *(Hypothesis: the compiler vectorises the benchmark loop across rays, so these figures are throughput,
not the latency of one query.)* The inverse figures are throughput of a loop whose result is only summed, and are likely
flattered by the compiler.

## Linear algebra (µs per solve, f64, dense; v2 | v3; median)

| n | LU | Cholesky | QR least squares | SVD (one-sided Jacobi) |
|---|---|---|---|---|
| 50 | 18.7 \| 17.4 | 8.6 \| 9.3 | 28.9 \| 29.9 | 794.5 \| 952.1 |
| 100 | 99.7 \| 94.3 | 39.4 \| 58.8 (42.9) | 174.2 \| 219.8 (175.5) | 5986.2 \| 7564.7 |
| 200 | 694.9 \| 645.7 | 313.0 \| 318.2 | 1252.5 \| 1225.2 | not run |

(Values in brackets are the same cell in the previous v3 run; see the note on trust.) Cholesky takes about half the time of LU. QR takes
about 1.7× LU at n = 100 and 1.8× at n = 200 (it was 2.7× and 3× before the review: the reflector is now applied along rows, which are
contiguous, instead of down columns; the arithmetic and the results are bit for bit the same). The Jacobi SVD takes about 42× LU at
n = 50 and 60× at n = 100; storing the working copy by columns, as the review did, improved it by about 3 % (n = 50) to 11 % (n = 100) at
v2 and made it slower at v3 (794 → 952 µs at n = 50 is outside the noise, and the cause was not found). None of these is a tuned
kernel (no blocking, no vectorisation); the claim is correctness, not speed against a LAPACK.

## Not measured

Long-run thermal and frequency behaviour; comparison with intrinsics, MPFR or an external library (none is installed
here); aligned against unaligned data; animation and shading workloads (no such consumer in this repository); AVX-512 and
NEON backends (they do not exist; see `LIMITATIONS.md`); the cost of the robustness fixes outside the rows above (the
Gauss-Jordan fallback of the small-matrix inverses runs only for an out-of-range determinant and was not timed); the speed of
`Quatf::slerp` (the `sinf` removed above is an IR count, not a timing).
