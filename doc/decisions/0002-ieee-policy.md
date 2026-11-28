# ADR 0002 — IEEE 754 policy

Status: accepted, 2026-11-27. Supported by probe P1 (ADR 0000).

A function's behaviour at the awkward points of the number line is part of its contract, so it is stated once
here and each function's `Special:` line says only where it departs from it.

| Topic | Policy |
|---|---|
| NaN | Propagates. An operation with a NaN operand gives a NaN, and no function turns one into a plausible number (`clamp` returns a NaN for a NaN in any of its three arguments, `min` and `max` report one). A NaN is detected with `isNaN`, never with its bits. |
| Signed zero | `-0.0` and `+0.0` compare equal and are kept distinct wherever a result can tell them apart (`sign`, `min`, `max`, `remainder`, rounding, `copySign`). |
| Infinity | Arithmetic follows IEEE: `1/0 = +inf`, `inf − inf = NaN`. A function that cannot give a meaningful answer for an infinity says so and returns a NaN. |
| Subnormals | Never flushed to zero by the library. A kernel that wants flush-to-zero says so in its name and its doc. |
| Rounding | Round to nearest, ties to even, always. The library never changes the rounding mode. |
| Division and remainder | `/` and `%` do not trap. A function that divides says what it returns when the divisor is zero. |
| Fused multiply-add | `mulAdd` may fuse or not and must not be compared bit for bit across builds. `Fma32::fma` and `Fma64::fma` are one rounding on every target. |
| Comparisons | Ordered, as the language gives them: every comparison with a NaN is false except `!=`. `nearAbs`, `nearRel` and `nearUlp` are false for a NaN. |
| Float → integer | Casts saturate and map a NaN to zero. `Convert` names the other behaviours (`Checked`, `Exact`). |
| Fast-math | Never on globally. `@float(fast)` is allowed on one function, and that function's doc announces it and says what it assumes (no NaN, no infinity). A function must not change its contract with the CPU. |

## The guard that does not trap

Division by zero does not stop the program, which makes it the more dangerous: an infinity or NaN that appears
three functions later is harder to find than a defined answer at the source. A function that can divide by zero
therefore documents its result (`normalizedOrZero`, `inverseLerp`'s zero-width range) rather than letting an
infinity through by default. The guard costs a compare and a branch the predictor learns; measurement may remove
it from a named `…Fast` variant, and only there.

## Contraction

Axle emits ordinary float arithmetic with the LLVM `contract` flag, so on a target with a fused instruction the
compiler may turn `a * b + c` into one rounding wherever it sees fit. calx does not prevent this, because doing so
would cost speed on every target for no accuracy gain. What follows is the precise promise:

- the documented **error bounds** hold with or without fusion, and are measured at the baseline target;
- the **bits** of a result are *not* promised to be the same across targets or builds, except in the functions marked
  `@float(strict)`, where the method depends on every rounding happening as written (`Fma32`, `Fma64`, `sumOdd`,
  `Expansion64`, the exact predicates);
- a caller who needs bit reproducibility across machines uses those functions, or compares with `nearUlp`.

Corrected 2026-11-28: `clamp` returns a NaN for a NaN *bound* too (it ignored one); "Contraction" added, stating that bit patterns, unlike accuracy bounds, are not promised across targets.
