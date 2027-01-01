# ADR 0008 — Which vector shapes Axle 0.23.0 has, what each supports, and what calx does with them

Status: accepted, 2026-11-28. Compiler: `axle 0.23.0` (Windows, LLVM backend).

## Context

calx's first SIMD kernels use two shapes, `f32x8` and `i32x8`. Which other vector shapes the compiler accepts, and what each supports,
decides which kernels are worth writing (an `f64x4` array kernel, a sixteen-lane form, an integer hash on `u32x16`). This ADR records the result of probing.

## Method

A driver generated one tiny program per (shape, operation) pair, 19 shapes and between 80 and 100 operations each, and
ran `axle check` on it: **1,688 compile probes**. A second set of runtime probes ran the operations whose meaning matters (multiplies, shifts, the magic-number
rounding, `mulHigh`, `popcount`, `movemask`). The language reference is the SIMD chapter of the Axle documentation; where the reference and the compiler agree
the table says so, and the three places where they differ are marked.

## Shapes that exist

All of these compile (`T.splat`, `T.load`, `v.store`, `T(a, b, ...)`, `T.select`, `shuffle`, lane access, `sum`/`max`/`min`, `reinterpret`):

| width | shapes |
|---|---|
| 128 bits | `f32x4` `f64x2` `i32x4` `i64x2` `u8x16` `i16x8` ... |
| 256 bits | `f32x8` `f64x4` `i32x8` `u32x8` `i64x4` `u64x4` `u8x32` `i16x16` `u16x16` |
| 512 bits | `f32x16` `f64x8` `i32x16` `u32x16` `i64x8` `u64x8` |

A shape wider than the target's registers is split by the backend: a `u32x16` on a target with SSE only is four independent 128-bit chains.
Every width compiles on every target (`x86-64-v2`, `x86-64-v3` and `x86-64-v4` were accepted).

## What each family supports

Float lanes (`f32xN`, `f64xN`):

| operation | result |
|---|---|
| `+ - * /` and `%` | yes (`%` is the lane-wise remainder) |
| `eq` `lt` `gt` | yes, giving the matching integer mask (`i32xN` for `f32xN`, `i64xN` for `f64xN`) |
| `select(mask, a, b)`, `a.fma(b, c)`, `sum()`, `max()`, `min()` (horizontal) | yes. **`fma` and the horizontals go through the start-up dispatch (a runtime call): write `a * b + c` and extract lanes in hot loops**. Instructions at `x86-64-v3` since 0.26 |
| `shuffle([..])`, `shuffle(b, [..])`, `v[k]`, `v.lane(k)`, `v.withLane(k, x)` | yes (indices and `k` are literals) |
| `movemask()` | **no on floats** (`E0718`): compare first, then `movemask()` the mask |
| `reinterpret` to any same-width shape | yes (`f64x4` from `i64x4`, `u64x4`, `f32x8`, `i32x8`, `u8x32`, ...) |
| `storeCompressed(buf, i, mask)` | yes |
| unary `-` | **no** (`E0001`): write `zero - a`. Yes since 0.26 |
| `abs`, `floor`, `ceil`, `round`, `trunc`, `sqrt`, `rcp`, `rsqrt` | **no** (`E0714` no method, or `E0718` integer lanes only for `abs`). Yes since 0.26, except `rcp` and `rsqrt` |
| `le`, `ge`, `ne` | **no** (`E0714`) |
| per-lane `min(b)`, `max(b)` | **no** (`E0715`: `min` and `max` take no argument, they are the horizontal ones) |
| `& | ^ ~ << >>`, `laneMin`, `laneMax`, `mulHigh`, `popcount`, `leadingZeros`, saturating ops | **no**, integer lanes only (`E0001` / `E0718`) |
| `convert`, `saturate` between int and float | **no**, `E0718`: "works on integer lanes (i8 ... u64), not float lanes" (the documentation says so too) |
| gather (`T.load(arr, indexVector)`, `T.gather`, `v.gather`) | **no**: `E0716` ("`load` expects integer, got `i64x4`"), `E0714` |

Integer lanes (`i32xN`, `u32xN`, `i64xN`, `u64xN`, `u8xN`, `i16xN`, ...):

| operation | result |
|---|---|
| `+ - * / %`, comparisons `eq lt gt`, `select`, `sum`, `max`, `min`, `shuffle`, lane access | yes (`u64x4 * u64x4` keeps the low 64 bits, `u32x16 * u32x16` the low 32: runtime-checked) |
| `& | ^ ~`, `<<`, `>>` (arithmetic on signed, logical on unsigned), `>>>` (logical on any), shifts by a vector | yes (`i64x4(-8) >> 1` is `-4`, `>>> 60` is `15`) |
| `movemask()` (`i32`, or `i64` for 64 lanes) | yes |
| `laneMin`, `laneMax`, `abs` (signed only), `addSaturating`, `subSaturating`, `mulHigh`, `popcount`, `leadingZeros` | yes (`u32x16::mulHigh` of `0xFFFF0000` by `0x10000` is `65535`; `popcount(u64 all ones)` is 64) |
| `dotPairs` | `i16xN` and `i32xN` only |
| `convert` between integer shapes of the same lane count | yes, widening (`u64x8::convert(u32x8)` keeps `4000000000`) and narrowing (low bits), 42 pairs |
| `saturate` to a narrower integer shape | yes, 16 pairs (`i16x8` from `i32x8`, `u8x16` from `i32x16`, ...) |
| `reinterpret` | yes, 114 same-width pairs including to and from floats |
| `fma`, `sqrt`, float comparisons | no |

The three places the compiler differs from, or goes beyond, a first reading of the reference: float `%` exists; `movemask` of a mask works but a
float vector has none; and **no spelling of a float-to-integer lane conversion exists** (`convert`, `saturate`, `truncate`, `toInt`, `toFloat`, `fromInt`, `cast`,
`trunc`, `floorToInt`, `roundToInt` were all tried on f32 and f64 lanes of every width: all rejected).

## What calx does about what is missing

Update, 2027-01-01: Axle 0.26 has `abs`, `-x`, `floor`, `ceil`, `round`, `trunc` and `sqrt` on lanes, and calx uses them. `sum()` is no longer a runtime call
at `x86-64-v3`; the kernels keep their written-out trees because the order fixes the rounding. The other points below still hold.

- **No float-to-integer conversion**: the magic number does the rounding and the integer reading in two operations. For f64, `x + 1.5 * 2^52` rounds to
  nearest even in the hardware addition (`1.5 -> 2`, `-2.5 -> -2`, runtime-checked), the sum minus the number is the integer as a float, and the low bits of the sum
  reinterpreted as `i64x4` minus `0x4338000000000000` are the integer (`Pure64X4`, `|x| < 2^51`). An integer back to a float is the same trick in reverse
  (`(e + 1024) | 0x4330000000000000` reinterpreted, minus `2^52 + 1024`).
- **No `abs`, `floor`, `sqrt`, negation**: `abs` is `reinterpret` and a mask, `floor` the magic number and a corrective select, a square root a reciprocal-square-root
  guess with Newton steps, negation `0 - x` (`FastLanes32`, `FastLanes32X16`).
- **No gather**: a table lookup per lane stays scalar; kernels that need one (the sRGB decode, a Catmull-Rom history fetch) are scalar there.
- **Reductions**: `sum()` is a runtime call; every kernel extracts lanes (`v[0] + v[1] + ...`) as a balanced tree.

## Decision

- f64 kernels use `f64x4` (not `f64x8`: see the measurements) and are separate classes (`ArrayOps64`, `Pure64X4`, `Blas64`), taking the existing `Backend`
  (`Wide8` means "the vector path"; the name is the enum's, not a lane count).
- Sixteen-lane forms are **separate classes** (`FastLanes32X16`, `Pure32X16`, `HashX16`, `Noise32X16`, `Pack32X16`, `ArrayOps32X16`), not a new `Backend` value, so that no
  existing `if (backend == Backend::Wide8)` kernel can silently treat a new variant as the scalar path.
- Which shape wins depends on the target, and the measurements in `doc/handbook/performance.md` decide what is recommended: sixteen lanes gain 1.4x to 1.9x on an
  AVX-512 target (`x86-64-v4`) and gain 0 to 30 percent (or lose up to 26 percent on reductions) at the baseline and at `x86-64-v3`. The forms are kept
  because they never lose by more than the noise of the measurement except in two reductions, and win clearly where the registers are 512 bits wide.

## Consequences

- A kernel author reads this table instead of probing again. If a later compiler adds `sqrt`, `abs`, `floor` or a conversion, the workarounds above shrink and this ADR is
  re-run (the probe driver is a few dozen lines and takes about ten minutes).
- Eight f64 lanes (`f64x8`) were not given a kernel: on the machine measured the four-lane forms already reach the memory bandwidth of the streamed reductions, and a
  512-bit f64 form is a second copy to keep in step.
