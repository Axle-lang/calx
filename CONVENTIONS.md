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
| 1 | `core` | vectors, matrices, quaternions, transforms, complex and dual numbers, intervals and error tracking | scalar |
| 1 | `simd/backend` | the `Backend` choice (`Scalar`, `Wide8`) | nothing |
| 2 | `numerics` | approximations, deterministic functions, noise, hashing, random numbers, packing, colour, shading, media, sound, FFT, statistics | scalar, core, simd/backend |
| 2 | `simd/layout` | structure-of-arrays and blocked batches (`Vec3Soa`, `Vec3Aosoa8`) | scalar, core |
| 3 | `geometry` | primitives, intersections, robust predicates, voxel walks, distance fields, swept boxes, contacts, hulls, mass, limbs, navigation | scalar, core, numerics, simd/backend, simd/layout |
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

**An operation is a verb, and answers a new value**: `a.add(b)`, `v.scale(k)`, `v.normalize()`, `m.transpose()`. The form
that changes its receiver ends in `In` and takes `mut self`: `addIn`, `scaleIn`. A question reads as one: `isFinite`,
`contains`, `distanceTo`.

**One operation, one name**, whatever the type:

| Operation | Name |
|---|---|
| Sum, difference, product, quotient, opposite | `add`, `sub`, `mul`, `div`, `neg` |
| By a number | `scale` |
| Composition of two transforms or rotations | `mul` (`mulAffine` when a cheaper form needs a promise) |
| Matrix by vector | `mulVec` |
| A transform applied to a point, a direction | `transformPoint`, `transformDirection`; `rotate` for a rotation |
| Do two shapes meet, and where | `intersects`, `intersection` |
| Half the size of a box | `halfExtents` |
| Number of elements held, room for more | `count`, `capacity` |
| Search of a spatial structure | `query` + what is searched: `queryRadius`, `queryBox` |
| Factorise a matrix; again with new values | `factor` (`T \| null`), `refactor` (`bool`) |
| Fractal sum of a noise | `fbm` + the noise + the dimension: `fbmPerlin3`, `fbmValue2` |
| Eight, sixteen, four lanes | the name + `X8`, `X16`, `X4` |
| Nearest element of a structure | `nearest`, answering its id and `distanceSquared` in one value |
| With an explicit tolerance | the name + `With`: `rank`, `rankWith` |

**A point is one argument.** A function takes a `Vec3f`, a `Ray3f`, an `Aabb3f` or a `Vec3Soa`, not its coordinates one by
one, and answers one value rather than leaving a part of the answer in a workspace.

No single letters and no private abbreviations: `Brdf32::distribution`, not `d`. Accepted short forms are those of the
field: `sin`, `lerp`, `fbm`, `rcp`, `rsqrt`, and the `Q`, `R`, `U`, `S`, `V` of a decomposition.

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

**Lines stay short**, 100 columns at most (`axle fmt`). When a call or an expression grows long, name its parts in
local variables and pass those.
Lanes are loaded into named locals before the call that computes on them, never inside its arguments.
A sum of several products gets one name per term, and a blank line separates the steps of a function.
A step is several lines: a blank line never isolates a single declaration, a counter from its loop, or the `return` of a
function of a few lines.
Constants of a rule or of a fit are named above the class, not in the body that uses them.

**No conditional inside a conditional.** A clamp is `clamp` or `clampNumber`, a pick by axis is `component`, a sign is
`signI32`; anything else is a small function with one `if` per case.

**Three cases of one value or more are a `match`.** Over an enum it names every variant, without `_`, when each has its own
answer: a variant added later then fails to compile until it is handled. A set of operations or shapes is an enum, not
numbers explained in a comment.

**A comment says why**: the identity a step uses, the case a guard is for, the reason an order matters. What the line does
is said by its names.

**Use what the language has.** A lane has `-x`, `abs`, `floor`, `ceil`, `round`, `trunc`, `sqrt` and `fma`; a hand-written
form needs a measurement that shows it is faster, or a result that differs.

A function that has a `Property:` line has a sheet and a test, and the other way round.

## 4. Policies fixed once

These are the answers a consumer should never have to guess; each has an ADR.

- **Math conventions** (ADR 0001): right-handed; column-major storage; column vectors (`M · v`, and
  `a.mul(b)` applies `b` first); quaternions are Hamilton `(x, y, z, w)`; default clip space is OpenGL
  (−1…1) with explicit `…Zo` variants for 0…1. A conversion between conventions is a named function.
- **IEEE 754** (ADR 0002): a NaN propagates; `-0.0` and `+0.0` are distinct where a result can tell; subnormals
  are not flushed; `/` and `%` do not trap; no function changes its *accuracy* contract by CPU (the *bits* may differ
  where the compiler fuses `a * b + c`: only the `@float(strict)` functions fix them, ADR 0002 "Contraction"); fast-math
  exists only as a local `@float(fast)` that the function's doc announces.
- **Sizes in batch kernels**: a kernel that writes an output refuses the whole batch when an array is too small (it writes nothing, and an output `count` is set to 0 where there is one); a reduction (`dot`, `sum`, `sumFinite`, `countLess`) given an `n` beyond an array stops at the first access out of range, because the language checks every access, and never reads past the end.
- **Layouts** (ADR 0003): vector and matrix types are plain fields in declaration order; no size or alignment is
  promised or tested (the language cannot report one); structure-of-arrays forms live in `src/simd/layout/`, after
  measurement.
- **Sizes in the dense linear algebra**: a wrong size is a mistake in the program, and stops it as an index out of
  range does; it never reads the wrong entries. The `Checked` forms answer `null`.
- **A factorisation that does not exist is `null`**, so one in hand can always be solved with. There is no flag to
  look at and no `Checked` twin to remember.
- **Comparisons**: there is no universal `approxEqual`. `nearAbs`, `nearRel` and `nearUlp` are separate
  because they answer different questions, and a tolerance is always an argument.

## 5. Types

- **Data is a struct, identity is a class.** A vector, matrix or quaternion is a value struct; a class appears
  only for something with identity or storage (a buffer, a worker). Both are public: a struct field is `pub`.
- **Constants are on a class**, because `static` storage belongs to a class: `Consts32::PI`. The class is never
  instantiated; it is a namespace that Axle can type.
- **No operator overloading** exists, so every operation is a named method: `a.add(b)`, `v.scale(k)`.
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

In the compiler calx targets (0.26.0), a float literal takes the width of the `f32` beside it: with `a : f32`,
`a * 0.5`, `1.0 / a` and `let b : f32 = 1.0 / 3.0;` are `f32` arithmetic and need no `as f32`. A literal with nothing
beside it stays `f64`, so an untyped `let third = 1.0 / 3.0;` is an `f64`: type it (`let third : f32 = 1.0 / 3.0;`)
before it reaches an `f32` parameter, since a lossy conversion is never implicit.
