# ADR 0007 — Fast functions are measured, vectorised where they pay, and batch layouts are chosen by measurement

Status: accepted, 2026-11-28.

## Context

A consumer that draws raises a cosine to a shininess per sample, encodes sRGB per pixel, takes
an arctangent per vertex, and transforms thousands of points per frame. The specification asks for fast, bounded-error
approximations (§8) and for layouts chosen by measurement (§5.2). Two facts found while writing them shape the decision:

- A scalar polynomial approximation of `exp`, `log2` or `pow` **loses to the platform's function** on the development machine
  (0.24× to 0.73× the platform in the reference run, `doc/handbook/performance.md`; the one exception is `atan2Fast`, 1.40× at the baseline on inputs with `x > 0` (1.17× with both signs) and 0.90× at `x86-64-v3` with `x > 0`), because the platform's loop is itself vectorised. The same
  polynomial on eight lanes **wins** (2.35× to 3.58× at the baseline, 5.0× to 8.4× at `x86-64-v3`).
- The platform's f32 functions are already within one ulp of the exact value (two for the cube root), so a `Fast` function is
  a trade of up to a few ulp for speed and nothing else.

## Decision

- `FastMath32` provides `exp2Fast`, `expFast`, `log2Fast`, `logFast`, `powFast`, `atanFast`, `atan2Fast`, `acosFast`, `asinFast`
  on f32. Each documents its domain and a **measured** error bound, falls back to the platform outside its domain (so it is
  never wrong, only sometimes not fast), and is exact where it should be (`exp2Fast(n)`, `expFast(0)`, `log2Fast(2^k)`).
- `FastArray32` provides the same for arrays on eight lanes (`exp2`, `exp`, `log2`, `powScalar`), with the scalar function
  taking over for any block of eight that leaves the domain. **A consumer that processes arrays uses `FastArray32`; the scalar
  `Fast` functions are for a loop that cannot be vectorised, and the benchmark says when even that does not pay.**
- The default for scalar `exp`, `ln`, `pow` stays the platform's. Nothing in calx calls a `Fast` function behind a caller's back.
- Batch layouts: `Vec3f` stays the compact value; `Vec3Soa` stays the default batch (three streams, simplest kernels);
  `Vec3Aosoa8` (blocks of eight, `x0..x7 y0..y7 z0..z7`) is offered **beside** it, with a kernel and a test, because whether it
  wins is a measurement and the measurement is mixed (equal to SoA in cache, 1.05× to 1.20× streamed). A consumer picks by
  benchmarking its own workload; neither layout is imposed on the public types.
- sRGB (`Srgb32`, `Srgb64`), real quadratics (`Quadratic`) and compensated statistics (`Summation`, `RunningStats`) are added
  because the consumers need them and each has a failure mode the naive code has (a darkened mip level, a lost small root, a negative variance).

## Alternatives refused

- **Replacing the platform's functions with calx's** — they are already within one ulp; there is nothing to gain and a bound to lose. calx also has `Pure64`, `Pure32` and `PureTrig32`/`64`, accurate to 1 to 3 ulp with no platform call. They do not replace the platform's functions: they exist for deterministic code, lose to the platform on scalar code at the baseline, and win only on eight lanes. The default for `exp`, `ln` and `pow` is the platform's.
- **Making the scalar `Fast` functions "faster" by dropping the fallback** — a function that is wrong for a NaN or a subnormal is worse than a slow one.
- **One layout for everything** — the measurement does not support it, in either direction.
- **A rasteriser kernel (edge functions, depth test) in calx** — out of scope for a maths library; calx supplies the vertex-stage batches and the per-pixel functions.

## Consequences

- The coefficients are data in `FastMathCoefficients32`, fitted offline by a Remez exchange, so a
  change of degree or domain needs the fit redone (the header of `fastmath32.axle` says how, and the tests re-measure every bound).
- Every bound is an assertion in `tests/src/numerics/fastmath_suite.axle`, with a margin of one ulp over the measured maximum.
