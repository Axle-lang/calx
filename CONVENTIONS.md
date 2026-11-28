# Conventions

How calx is written. These are the rules a new file is held to; the reasons are in `doc/decisions/`, and the
facts about the language that force them are in `LIMITATIONS.md`. Where a rule is checked by a tool, the tool is
named, because a rule nobody enforces is a wish.

The code, comments and documents are in English, as in the other Axle libraries.

## 1. Layout

One crate: everything is under `src/`, and `tests/` (its own package, which depends on calx by path),
`doc/` and `benchmarks/` sit beside it. Inside `src/`, the first level is a **layer**, the second an
**area**, and a file is one concept:

```
src/lib.axle                       wiring header: every public name re-exported flat, no logic
src/<layer>/<area>/<concept>.axle  src/scalar/bits/bits32.axle
```

| Level | Unit | Holds | May import |
|---|---|---|---|
| 0 | `scalar` | constants, the float encoding, scalar operations, software fused multiply-add, conversions, exact expansions, integer maths | nothing |
| 1 | `core` | vectors, matrices, quaternions, transforms, complex numbers, intervals and error tracking | scalar |
| 1 | `simd/backend` | the `Backend` choice (`Scalar`, `Wide8`) | nothing |
| 2 | `numerics` | approximations, deterministic functions, noise, hashing, random numbers, packing, colour, shading, FFT, statistics | scalar, core, simd/backend |
| 2 | `simd/layout` | structure-of-arrays and blocked batches (`Vec3Soa`, `Vec3Aosoa8`) | scalar, core |
| 3 | `geometry` | primitives, intersections, robust predicates, voxel walks, distance fields, swept boxes | scalar, core, numerics, simd/backend, simd/layout |
| 3 | `interpolation` | curves and easing | scalar, core |
| 3 | `linalg` | decompositions and solvers | scalar, core |
| 4 | `simd/kernel` | the SIMD kernels over arrays and batches | every unit above |

A unit may import its own layer's other areas and any unit of a **lower** level; nothing imports sideways or upward
between units. Inside one layer the areas import each other freely, because the compiler already refuses a cycle
between files (there is none). `simd` is split in three
(backend, layout, kernels) because `geometry` and `numerics` use `Backend` and `Vec3Soa` while `Cull32` and
`AngleBatch32` use `geometry`.

Every `use crate::` edge of `src/` respects the table: none goes upward or sideways between units, and there is no
cycle between files.

The compiler does not enforce a direction between directories of one crate, so the table above is a convention (a `grep 'use crate::'` per layer
reproduces the check). A consumer writes `use calx::Vec3f;`: `lib.axle` re-exports flat, and a name is
declared in the file that owns it.

A directory is created when something fills it, never in advance. `lib.axle` has a comment that maps the
layers and no logic.

## 2. Names

| Thing | Style | Example |
|---|---|---|
| Type | PascalCase, precision as a suffix | `Vec3f`, `Mat4d`, `Quatf`, `F32`, `Bits64` |
| Method, function, field, local | camelCase | `lengthSquared`, `nextUp`, `ulpDistance` |
| Constant | SCREAMING_SNAKE; a module-level one is prefixed by its file | `BITS32_SIGN`, `FMA64_SPLIT` |
| Class constant | SCREAMING_SNAKE on a class | `Consts64::PI`, `Consts32::EPSILON` |
| File | lower_snake, a width as a suffix, never `f32`/`f64` (keywords) | `float32.axle`, `vec3f.axle` |
| Directory | lower_snake, the layer then the area | `scalar/bits/` |
| Boolean | `is`, `has`, `can` | `isNegative`, `isSubnormal` |

The spec writes `sqrt_fast`; Axle writes `sqrtFast`. Global names are shared by the whole package (E0003), so a
module-level helper or constant carries its file's prefix, and the twin of the other width renames the prefix.

**Methods are verbs or adjectives that say whether they change the value.** A non-mutating method that returns a
changed copy is a participle: `scaled`, `negated`, `normalized`, `reflected`. A method that changes its receiver
says so with `In` — `addIn`, `scaleIn` — and takes `mut self`.

## 3. The contract is in the name

A function whose precision differs from the obvious reading says so in its name; **an approximation is never
named as if it were exact**.

| Suffix | Means |
|---|---|
| *(none)* | the documented standard precision; the doc says how much |
| `Rn` | *reserved*: correctly rounded to nearest, guaranteed. No function uses it yet; `Fma32::fma`/`Fma64::fma` say "correctly rounded" in their own contract |
| `Exact` | a single rounding, or no rounding: the mathematical result, or `null` |
| `Fast`, `Approx` | an approximation with a published error bound |
| `Checked` | answers `T \| null` when the result is not meaningful |
| `OrZero` | answers a defined value (zero) in the degenerate case |
| `Saturating` | clamps into the target's range |

Every numeric function's doc carries, as they apply:

```
Domain:   the inputs it is defined for
Error:    absolute / relative / ulp bound, and how it was established
Special:  what it does with NaN, ±0, ±inf, subnormals
Property: the ID of its sheet in doc/properties/
```

A function that has a `Property:` line has a sheet and a test, and the other way round.

## 4. Policies fixed once

These are the answers a consumer should never have to guess; each has an ADR.

- **Math conventions** (ADR 0001): right-handed; column-major storage; column vectors (`M · v`, and
  `a.times(b)` applies `b` first); quaternions are Hamilton `(x, y, z, w)`; default clip space is OpenGL
  (−1…1) with explicit `…Zo` variants for 0…1. A conversion between conventions is a named function.
- **IEEE 754** (ADR 0002): a NaN propagates; `-0.0` and `+0.0` are distinct where a result can tell; subnormals
  are not flushed; `/` and `%` do not trap; no function changes its *accuracy* contract by CPU (the *bits* may differ
  where the compiler fuses `a * b + c`: only the `@float(strict)` functions fix them, ADR 0002 "Contraction"); fast-math
  exists only as a local `@float(fast)` that the function's doc announces.
- **Sizes in batch kernels**: a kernel that writes an output refuses the whole batch when an array is too small (it writes nothing, and an output `count` is set to 0 where there is one); a reduction (`dot`, `sum`, `sumFinite`, `countLess`) given an `n` beyond an array stops at the first access out of range, because the language checks every access, and never reads past the end.
- **Layouts** (ADR 0003): vector and matrix types are plain fields in declaration order; no size or alignment is
  promised or tested (the language cannot report one); structure-of-arrays forms live in `src/simd/layout/`, after
  measurement.
- **Comparisons**: there is no universal `approxEqual`. `nearAbs`, `nearRel` and `nearUlp` are separate
  because they answer different questions, and a tolerance is always an argument.

## 5. Types

- **Data is a struct, identity is a class.** A vector, matrix or quaternion is a value struct; a class appears
  only for something with identity or storage (a buffer, a worker). Both are public: a struct field is `pub`.
- **Constants are on a class**, because `static` storage belongs to a class: `Consts32::PI`. The class is never
  instantiated; it is a namespace that Axle can type.
- **No operator overloading** exists, so every operation is a named method: `a.plus(b)`, `v.scaled(k)`.
- **Never an exception in a hot function.** A checked exception forces `!` on every caller. A degenerate input
  gives a documented value (`OrZero`), `null` (`Checked`), or a NaN by IEEE rules.
- **Visibility is the narrowest rung that works** (`pub(file)`, `pub(crate)`, `pub`). `pub(crate)` does not
  reach another crate, including the tests crate: if a test needs it, it is public API and gets a contract.
- **Division is guarded where it can be zero** and says what it returns. Float division does not trap, but an
  infinity that arrives silently three functions later is a worse failure than a defined answer at the source.

## 6. f32 and f64

Axle has no generics over a number type and no overloading, so each width is its own file.

- The **f32 file is the reference**; its f64 twin is **kept in step by hand** (a header line in each says so). The twins were
  produced by a rewrite by whole identifier and are textually identical apart from the width's names; a change to one
  is made to the other.
- Constants are data, rounded exactly to each width (the method is in the file header).
- What is genuinely width-specific (`Bits32`/`Bits64`, `Fma32`/`Fma64`) is written by hand in both, and says so in
  its header.
- **The same checks run on both widths**: the test file of an f32 class has a twin for f64, with tolerances taken from the
  width's own epsilon (not copied from the other width).

### Float literals

In the compiler calx targets (0.23.0), an Axle float literal is `f64` unless the surrounding position pushes an
`f32` down to it, and only two positions do: the operand of a **`return`**, and an **argument** of a call. Elsewhere
— a typed `let`, a field, an assignment — a literal inside arithmetic stays `f64` and the statement fails to compile
(`let x : f32 = k * 0.5;`, `m.m01 = eps * 8.0;`). An *untyped* `let` of such an expression is not reliably `f32`: it was
accepted where it was next used as a call argument and rejected where it met a struct-literal field. A bare literal
(`let x : f32 = 0.5;`, `x < 0.0`) is fine anywhere.

So, in code kept in step for both widths:

- inside a `return` or an argument, write the literal as is, with the variable on the left (`t * -2.0 + 3.0`);
- anywhere else, bind it first: `let one : f32 = 1.0; let r = x + one;`.

## 7. Comments and documents

- Every `.axle` file begins `// name — what it is`, then a paragraph on *why*: the constraint, the measurement,
  the alternative that was refused. A comment says why, never what.
- Every public item has a `/** … */` of one sentence ending in a full stop; a longer one explains the
  contract. Every field has one.
- A claim about precision is a number with a source: *tested to 2 ulp*, *proved in <reference>*, *measured at 0.43
  ulp*. "Accurate" and "fast" are not claims.
- A property sheet's **Level** is honest: a test is not a proof, and a **Tested** sheet says so.
- A design decision with an alternative gets an ADR in `doc/decisions/`, numbered: a *changed decision* is a new ADR that
  supersedes the old one. An *error of fact* in an ADR (a test that does not exist, a function with another name) is corrected
  in place.

## 8. Tests

- There is no test runner, so a suite is `pub fn runX(mut r : Report)` and `main` calls it; the exit code is the
  failure count. Adding a suite means adding its call to `main`; nothing else notices a suite that is never called.
- Every check names a property ID. A float comparison reports **bit patterns**, never decimals.
- Random draws come from `Rng` (SplitMix64) with a fixed seed. A failure is reproducible from the log.
- **A loop that checks nothing passes.** A test that guards its assertions with `if (x != null)` or `if (area > t)` inside a
  loop counts the cases it really checked and asserts the count (`inverted == 20`, `planesChecked >= 290`).
- Hand-picked cases are the *cases that go wrong* — zeros, neighbours of one, the subnormal edge, infinities,
  NaN, the float just below a half. Random draws find what a list misses; they do not replace it.
- Expected values for hard functions are computed outside the library, in exact rational arithmetic
  (committed as data tables), never by calling the function under test.

## 9. Formatting and tools

`axle fmt` is the formatter and `[fmt] max_line_width = 110` is in every manifest.

```
axle fmt --check; (cd tests && axle check); (cd tests && axle run --release)     what CI runs
```
