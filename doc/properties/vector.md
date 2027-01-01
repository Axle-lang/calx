# Properties — vectors

`Vec2f`, `Vec3f`, `Vec4f` and their hand-kept f64 twins. Format: [README](README.md).

Checks are in `tests/src/core/vector32_suite.axle` and its hand-kept twin `vector64_suite.axle`, so each is checked in
both widths; a check name below (`checkLength32`) is the f32 function, and its f64 twin is `checkLength64`. Where a
bound is quoted in ulps it is the same for both widths: it is a property of the expression, not of the format.

The `VEC-` sheets are written against `Vec3f`; `Vec2f` (`VEC2-`) and `Vec4f` (`VEC4-`) repeat the same contracts
for their own methods and the sheets say what is specific to them.

---

### VEC-ARITH-001 — Component-wise operations compute the component-wise result

- **Statement:** `add`, `sub`, `mul`, `div`, `scale`, `neg` act on each component as the scalar operation does.
- **Contract:** Exact (each component is one IEEE operation).
- **Level:** Tested
- **Check:** `checkArithmetic32`.

### VEC-ARITH-002 — In-place forms equal the value forms

- **Statement:** `addIn`, `subIn`, `scaleIn` give the same components as `add`, `sub`, `scale`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkArithmetic32`.

### VEC-ARITH-003 — Division by a zero component is IEEE

- **Statement:** `div` by a zero component gives an infinity or a NaN; it never traps.
- **Contract:** As ADR 0002.
- **Level:** Tested
- **Check:** `checkArithmetic32`.

### VEC-ARITH-004 — Addition is commutative bit for bit and subtraction inverts it to rounding

- **Statement:** `a+b` and `b+a` have identical bits; `(a+b)-b` is `a` within a few epsilons of the operands.
- **Contract:** Commutativity exact; the inverse approximate.
- **Level:** Tested
- **Check:** `checkArithmetic32`.

### VEC-DOT-001 — The dot product is symmetric

- **Statement:** `a.dot(b)` and `b.dot(a)` have identical bits.
- **Contract:** Exact: each product commutes and the sum runs in the same order.
- **Level:** Derived (multiplication commutes in IEEE) and Tested
- **Check:** `checkDotCross32`.

### VEC-DOT-002 — The dot product is linear in its first argument, to rounding

- **Statement:** `(a+b).dot(c)` is `a.dot(c)+b.dot(c)` within 8 epsilons of `(|a|+|b|)|c|`.
- **Contract:** Approximate: floating addition is not associative.
- **Level:** Tested
- **Check:** `checkDotCross32`.

### VEC-CROSS-001 — The cross product is right-handed

- **Statement:** `x × y = z`, `y × z = x`, `z × x = y`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkDotCross32`.

### VEC-CROSS-002 — The cross product is antisymmetric

- **Statement:** `a × b` and `-(b × a)` have identical bits.
- **Contract:** Exact: `p - q` is exactly `-(q - p)`.
- **Level:** Tested
- **Check:** `checkDotCross32`.

### VEC-CROSS-003 — The cross product is orthogonal to both factors, to rounding

- **Statement:** `(a × b) · a` and `(a × b) · b` are within a tolerance relative to the sizes of the factors.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkDotCross32`.

### VEC-LEN-001 — Length of exact cases

- **Statement:** `length(3,4,12) = 13`, `lengthSquared = 169`, `lengthFast(-3,4,0) = 5`, the zero vector has length 0.
- **Contract:** Exact for these.
- **Level:** Tested
- **Check:** `checkLength32`.

### VEC-LEN-002 — `length` does not overflow or underflow where `lengthSquared` does

- **Statement:** A component of `MAX/4` has a finite length of `component * sqrt(3)` to 4 ulp; at `MIN_NORMAL` the squared length underflows to zero and `length` is still `component * sqrt(3)` to 4 ulp.
- **Contract:** Error 4 ulp. This is what the scaling is for.
- **Level:** Tested
- **Check:** `checkLength32`.

### VEC-LEN-003 — `length` special values

- **Statement:** A NaN component gives a NaN; an infinite component gives `+inf`.
- **Contract:** As ADR 0002.
- **Level:** Tested
- **Check:** `checkLength32`.

### VEC-LEN-004 — Length is non-negative and `lengthFast` agrees with it for ordinary components

- **Statement:** `length(v) >= 0`; `length` and `lengthFast` are within 4 ulp for components in `[-100, 100]`.
- **Contract:** Non-negativity exact.
- **Level:** Tested
- **Check:** `checkLength32`.

### VEC-LEN-005 — Length is homogeneous

- **Statement:** `length(k v) = |k| length(v)` within 6 ulp.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkLength32`.

### VEC-LEN-006 — `length` is within 2 ulp of the wider-format value

- **Statement:** Against `sqrt(x² + y² + z²)` computed in the next wider format and rounded once.
- **Contract:** Error 2 ulp.
- **Level:** Tested
- **Check:** `checkLength32`.

### VEC-NORM-001 — A normalised vector has length 1

- **Statement:** `length(normalized(v))` is 1 within 4 ulp for `v` of length above 0.001; `normalizeChecked` agrees on a unit axis.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkNormalize32`.

### VEC-NORM-002 — The three normalisations differ only on a vector with no direction

- **Statement:** For the zero vector: `normalize` is NaN, `normalizeOrZero` is zero, `normalizeChecked` is `null`; the same for an infinite or NaN component (zero and `null`). A *finite* vector always has a direction, however large or small (`VEC-EDGE-001`).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNormalize32`.

### VEC-NORM-003 — Normalisation survives the edges of the range

- **Statement:** Components of `MAX/4` and of `MIN_NORMAL` still normalise to length 1 within 4 ulp.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkNormalize32`.

### VEC-PROJ-001 — Projection and rejection split a vector

- **Statement:** `projected + rejected` is the vector; `rejected` is orthogonal to the projection axis, to rounding; projecting on the zero vector gives the zero vector.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkProjectReflect32`.

### VEC-REFL-001 — Reflection preserves length and is an involution

- **Statement:** `|reflect(v, n)| = |v|` within 8 ulp and `reflect(reflect(v, n), n) = v` to rounding, for unit `n`; `(1,-1,0)` about `unitY` is `(1,1,0)` exactly.
- **Contract:** Approximate; the example exact.
- **Level:** Tested
- **Check:** `checkProjectReflect32`.

### VEC-REFR-001 — An index ratio of one passes straight through

- **Statement:** `refract(n, 1) = v` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkProjectReflect32`.

### VEC-REFR-002 — Total internal reflection gives the zero vector

- **Statement:** A grazing ray with `eta = 1.5` has no refracted ray.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkProjectReflect32`.

### VEC-REFR-003 — Refraction obeys the law of refraction

- **Statement:** The tangential component is `eta` times the incident tangential component, within 8 ulp.
- **Contract:** Error 8 ulp.
- **Level:** Tested
- **Check:** `checkProjectReflect32`.

### VEC-ANGLE-001 — Angles between axes

- **Statement:** `angle(x, y)` is `HALF_PI` within 1 ulp, parallel is 0, antiparallel is `PI` within 1 ulp.
- **Contract:** Error 1 ulp.
- **Level:** Tested
- **Check:** `checkAngle32`.

### VEC-ANGLE-002 — A tiny angle keeps its digits

- **Statement:** `angle((1,0,0), (1,1e-4,0))` equals `atan(1e-4)` within 2 ulp; `acos(a·b)` would return zero.
- **Contract:** Error 2 ulp.
- **Level:** Tested; `atan2(|a×b|, a·b)` is the standard remedy for the arccosine losing half its digits near 0 and PI
- **Check:** `checkAngle32`.

### VEC-ANGLE-003 — A zero vector gives the angle zero

- **Statement:** `atan2(0, 0)` is 0 by IEEE.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAngle32`.

### VEC-ANGLE-004 — The angle is in `[0, PI]` and symmetric

- **Statement:** `angle(a, b) = angle(b, a)` within 2 ulp.
- **Contract:** Error 2 ulp.
- **Level:** Tested
- **Check:** `checkAngle32`.

### VEC-MINMAX-001 — Component-wise minimum, maximum and absolute value

- **Statement:** As the scalar operations, per component.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkComponentwise32`.

### VEC-MINMAX-002 — A NaN component propagates through `min` and `max`

- **Statement:** As `SCAL-MINMAX-002`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkComponentwise32`.

### VEC-CLAMP-001 — `clamp` and `saturate` limit each component

- **Statement:** Into `[lo, hi]` and `[0, 1]`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkComponentwise32`.

### VEC-CLAMP-002 — `clamp` keeps a NaN

- **Statement:** As `SCAL-CLAMP-002`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkComponentwise32`.

### VEC-LERP-001 — `lerp` is exact at both ends

- **Statement:** `lerp(a, b, 0) = a` and `lerp(a, b, 1) = b` bit for bit.
- **Contract:** Exact; as `SCAL-LERP-001`.
- **Level:** Tested
- **Check:** `checkComponentwise32`.

### VEC-FINITE-001 — `isFinite` is false for a NaN or an infinity in any component

- **Statement:** The three-component case, a NaN and an infinity.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkComponentwise32`.

### VEC-SLERP-001 — `slerp` is the first direction at 0 and the second at 1

- **Statement:** To rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkSlerp32`.

### VEC-SLERP-002 — The midpoint of the arc from x to y is `(sqrt(1/2), sqrt(1/2), 0)`

- **Statement:** Within 4 ulp.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkSlerp32`.

### VEC-SLERP-003 — `slerp` has constant angular speed

- **Statement:** A quarter of the way is a quarter of the angle, within 8 ulp.
- **Contract:** Error 8 ulp.
- **Level:** Tested
- **Check:** `checkSlerp32`.

### VEC-SLERP-004 — Parallel directions take the limit and stay finite

- **Statement:** `slerp(x, x, t) = x`, finite.
- **Contract:** Exact in the fallback branch.
- **Level:** Tested
- **Check:** `checkSlerp32`.

### VEC-SLERP-005 — The result is a unit vector for unit inputs

- **Statement:** Within 64 ulp over random directions up to 3 radians apart.
- **Contract:** Error 64 ulp: the bound reflects two sines and a division, and is loose on purpose.
- **Level:** Tested
- **Check:** `checkSlerp32`.

### VEC2-PERP-001 — `perpDot` is the signed area

- **Statement:** `x.perpDot(y) = 1` and `y.perpDot(x) = -1`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-PERP-002 — `perpendicular` turns a quarter turn counter-clockwise

- **Statement:** `unitX → unitY`, `unitY → -unitX`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-PERP-003 — `perpDot` is exactly antisymmetric

- **Statement:** `a.perpDot(b)` and `-(b.perpDot(a))` have identical bits.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-PERP-004 — The perpendicular is orthogonal

- **Statement:** `perp(a) · a` is zero to 1e-4 over random vectors in `[-10, 10]`.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-ROT-001 — `rotate(HALF_PI)` turns x into y

- **Statement:** Within 1 ulp on y and 4 epsilons on x.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-ROT-002 — Rotation preserves length

- **Statement:** Within 4 ulp over random vectors.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-LEN-001 — Length of exact cases

- **Statement:** `length(3,4) = 5`, `lengthFast(3,4) = 5`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-LEN-002 — `length` does not overflow

- **Statement:** Components of `MAX/2` have a finite length.
- **Contract:** Finite.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-NORM-001 — The three normalisations, in the plane

- **Statement:** As `VEC-NORM-002` and `VEC-NORM-001`.
- **Contract:** As those.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-ANGLE-001 — Signed and unsigned angles

- **Statement:** `x.signedAngleTo(y) = HALF_PI`, `y.signedAngleTo(x) = -HALF_PI`, each within 1 ulp; the unsigned angle between `x` and `-y` is `HALF_PI`.
- **Contract:** Error 1 ulp.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-ARITH-001 — Plane arithmetic

- **Statement:** `add`, `dot`, `lerp` on small exact cases.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC2-ARITH-002 — `fromAngle(0)` is `unitX`; reflection about `unitY` flips y

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec2f`.

### VEC4-ARITH-001 — Moving between three and four components

- **Statement:** `fromVec3` appends `w`; `xyz` drops it; `xyzDivided` divides by `w`, and a zero `w` gives an infinity.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec4f`.

### VEC4-ARITH-002 — Four-component dot and sum on exact cases

- **Statement:** The dot product and the sum with a splat.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec4f`.

### VEC4-ARITH-003 — `lerp` at 1 is the target, `saturate` limits

- **Statement:** Component-wise.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec4f`.

### VEC4-ARITH-004 — The four unit vectors

- **Statement:** `unitX`, `unitY`, `unitZ`, `unitW` have a one in their own component and zeros elsewhere; they are orthogonal.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec4f`.

### VEC4-LEN-001 — Length of an exact case

- **Statement:** `length(1,2,2,4) = 5`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVec4f`.

### VEC4-LEN-002 — `length` does not overflow

- **Statement:** Components of `MAX/4` have a finite length.
- **Contract:** Finite.
- **Level:** Tested
- **Check:** `checkVec4f`.

### VEC4-NORM-001 — The three normalisations, in four dimensions

- **Statement:** As `VEC-NORM-002` and `VEC-NORM-001`.
- **Contract:** As those.
- **Level:** Tested
- **Check:** `checkVec4f`.

### VEC-EDGE-001 — Normalisation keeps the direction of a vector whose length overflows or underflows

- **Statement:** `normalize`, `normalizeOrZero` and `normalizeChecked` (Vec2f, Vec3f, Vec4f) divide by the largest component first, so `(3e38, 3e38, 3e38)` and a vector of subnormal-adjacent size give their unit direction; zero, infinite and NaN vectors still have none (zero vector / `null`).
- **Domain:** any finite non-zero vector.
- **Contract:** Within a few ulp of the exact unit vector.
- **Level:** Tested (huge, tiny, mixed signs, all three dimensions, and the three degenerate inputs).
- **Check:** `checkVectorEdges32, checkVectorEdges64`.

### VEC-EDGE-002 — Projection onto a vector of any size

- **Statement:** `projectOnto` (Vec2f, Vec3f) works on the other vector divided by its largest component, so the squared length cannot overflow or underflow; a zero vector gives the zero vector.
- **Domain:** finite vectors.
- **Contract:** Within a few ulp.
- **Level:** Tested
- **Check:** `checkVectorEdges32, checkVectorEdges64`.

### VEC-EDGE-003 — The angle between vectors does not depend on their lengths

- **Statement:** `angleTo` and `signedAngleTo` divide both vectors by their largest component first; a zero vector gives `0`.
- **Domain:** finite vectors.
- **Contract:** Within a few ulp of the exact angle.
- **Level:** Tested
- **Check:** `checkVectorEdges32, checkVectorEdges64`.

### VEC-EDGE-004 — `slerp` stays on the unit sphere through opposite and nearly opposite directions

- **Statement:** For unit inputs the result is a unit vector at angle `t` times the total angle from the start, for every `t`, including exactly opposite inputs (an arbitrary perpendicular plane) and inputs within a few epsilons of opposite; `t = 0` gives the start.
- **Domain:** unit vectors, `t` in `[0, 1]`.
- **Contract:** Unit length and angle to a few ulp.
- **Level:** Tested on opposite, near-opposite (200 random pairs) and ordinary pairs.
- **Check:** `checkVectorEdges32, checkVectorEdges64`.

### VEC-EDGE-005 — `maxAbs` reports a NaN

- **Statement:** `maxAbs` of any vector with a NaN component is a NaN, of one with an infinite component is `+inf`, and otherwise the largest magnitude.
- **Domain:** any.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVectorEdges32, checkVectorEdges64`.

### VEC-EDGE-006 — `anyPerpendicular` is a unit vector perpendicular to its argument

- **Statement:** For every direction (including the axes) the result has length one and a dot product with the argument of zero to a few epsilons; the zero vector gives `unitX`.
- **Domain:** any vector.
- **Contract:** Within a few epsilons.
- **Level:** Tested
- **Check:** `checkVectorEdges32, checkVectorEdges64`.

### VEC-NORM-OR-001 — `normalizeOr` gives the direction or the fallback

- **Statement:** The bits of `normalizeOrZero` where there is a direction; the fallback as given (not normalised) for a zero vector or one with a NaN or infinite component. On `Vec2`, `Vec3`, `Vec4`, both widths.
- **Domain:** every vector.
- **Contract:** That of `normalizeOrZero`.
- **Level:** Tested
- **Check:** `checkFndVectors` in `tests/src/numerics/foundations_suite.axle`.

### VEC-COMP-001 — signed extremes and the sum of the components

- **Statement:** `maxComponent` and `minComponent` are one of the components and bound the others; a NaN component gives a NaN; `sum` adds in declaration order; `component(k)` of a `Vec3` is `x`, `y`, `z` for 0, 1, 2 and `unitAxis(k)` has 1 there and 0 elsewhere.
- **Domain:** every vector.
- **Contract:** Exact for the extremes; IEEE sums in order.
- **Level:** Tested
- **Check:** `checkFndVectors` in `tests/src/numerics/foundations_suite.axle`.
