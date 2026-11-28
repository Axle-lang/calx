# ADR 0000 — What the compiler was measured to do

Status: accepted, 2026-11-27. Compiler: `axle 0.23.0` (the installed release, not the `axle` repository's
development branch).

Every design decision in calx that depends on a fact about the language rests on a probe: a throwaway program
compiled and run against the installed compiler, never a claim from documentation alone, because the
documentation in the compiler's repository describes syntax the installed release does not have. This is the
record. A probe that changes result on a new compiler is a reason to revisit the ADR that cites it.

| # | Question | Result | Decision it feeds |
|---|---|---|---|
| P1 | Does float `/` or `%` trap? Float → int of a NaN? | No. `1/0` is `inf`, `0/0` and `1%0` are NaN, `sqrt(-1)` is NaN; a NaN cast to `i32` is `0`, an infinity saturates. | ADR 0002 |
| P2 | Does `T \| null` hold a struct, with `??`? | Yes: `V \| null`, `x ?? V { … }`. | `…Checked` returns `T \| null` |
| P3 | Can a workspace of crates carry the layers? | Yes (path dependencies, `pub use` re-export, one LLVM unit, so cross-crate inlining works). | Considered, then refused: ADR 0004 |
| P4 | `@inline(always)`, `@float(strict\|fast\|contract)` on a `static fn`? | Accepted. | `mulAdd`, `Fma64` |
| P5 | `static` on a struct field? | Rejected: *static cannot be applied to a struct field*. A `class` carries static storage. | Constants live on `Consts32`/`Consts64` classes |
| P5b | A file or module named `f32`? | Rejected: `f32` is a keyword in a `use` path. | `float32.axle`, never `f32.axle` |
| P6 | A float's bits without a cast? | `(&slot) as ptr<i32>` in `unsafe` works, with `i32`, `i64`, either direction. | The one `unsafe` class, `Bits32`/`Bits64` |
| P7 | Does `axle check` work on a library alone? | No: it reports *no `main` function*. A consumer program checks it. | `tests/` is the check |
| P8 | `pub(crate)` across packages? | No: *only the crate declaring it reaches it*. | A test needs it → it is public API with a contract |
| P9 | Float literals in `f32` code? | A literal takes `f32` only where a `return` operand or a call argument pushes the type down. In a `let`, a field or an assignment, a literal inside arithmetic stays `f64` and the statement is an error. A bare literal is fine anywhere. | CONVENTIONS §6 |
| P10 | `if` as an expression? | No; the ternary `c ? a : b` is. | style |
| P11 | Global constant forms? | `const N : i32 = 1 << 31;` and `0x7F800000` fold; an exponent literal needs a mantissa dot (`5.0e-324`, not `5e-324`). | `Bits32` masks, the constants tables |
| P12 | Exponent literals at the format's edges? | `1.17549435e-38` (f32), `4.9406564584124654e-324` (f64) are accepted and denote the right values. | `MIN_NORMAL`, `MIN_SUBNORMAL` |
| P13 | Arrays? | `let xs : f32[] = [a, b, c];` is a literal; a binding that is written into is `let mut`. | golden tables |

Not yet probed (they belong to later milestones): bounded-trait dispatch for SIMD kernels, `axle bench` over a
library, `--target-cpu` in the manifest, whether the 0.23.0 vector types accept `f32` literals in lane
arguments.
