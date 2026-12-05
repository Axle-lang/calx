# Properties — matrices, quaternions, dual quaternions, complex numbers

`Mat2f`, `Mat3f`, `Mat4f`, `Quatf`, `DualQuatf`, `Complexf` and their hand-kept f64 twins. Format:
[README](README.md).

Checks are in `tests/src/core/transform32_suite.axle` and its hand-kept twin `transform64_suite.axle`, so each is
checked in both widths; a check name below is the f32 function, and its f64 twin ends in `64`. The conventions
under test are those of [ADR 0001](../decisions/0001-math-conventions.md): right-handed, column vectors,
column-major, `a.times(b)` applies `b` first, Hamilton quaternions.

Where a property joins two independent routes to the same answer (a quaternion's rotation against the matrix
built from it, an inverse against the product it must give, a decomposition against the composition it undoes),
the sheet says so: a convention error shows up there as a mirror image and nowhere else.

---

### MAT-IDENT-001 — The identity is neutral

- **Statement:** `identity.transformPoint(p) = p`, and `m.times(identity)` and `identity.times(m)` are `m` bit for bit.
- **Contract:** Exact: every term is a multiplication by 0 or 1.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-MUL-001 — `a.times(b)` applies `b` first

- **Statement:** `translation(t).times(scaling(s))` takes `p` to `s p + t`; the reverse order takes it to `s (p + t)`.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-MUL-002 — A product acts as its factors in turn

- **Statement:** `x.times(y).transformPoint(v)` is `x.transformPoint(y.transformPoint(v))` within 16 epsilons of the scale.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-MUL-003 — Matrix multiplication is associative to rounding

- **Statement:** `(x y) z` and `x (y z)` agree within 128 epsilons of the scale.
- **Contract:** Approximate: floating addition is not associative.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-TRANSPOSE-001 — The transpose is an involution

- **Statement:** `m.transposed().transposed()` is `m` bit for bit.
- **Contract:** Exact.
- **Level:** Derived (it only moves entries) and Tested
- **Check:** `checkMat4Algebra32`.

### MAT-TRANSPOSE-002 — The transpose reverses a product

- **Statement:** `(x y)ᵀ` and `yᵀ xᵀ` agree to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-TRANSPOSE-003 — Rows and columns are the transpose's columns and rows

- **Statement:** `m.row(1).z` is `m.column(2).y`; `mᵀ.column(3).x` is `m.row(3).x`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-POINT-001 — `transformPoint` is the affine part of `apply`

- **Statement:** `transformPoint(v)` and `apply((v, 1)).xyz` agree to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-POINT-002 — `transformDirection` ignores the translation

- **Statement:** It equals the upper 3×3 applied to the direction.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-DET-001 — Determinants of known matrices

- **Statement:** `det(scaling(2,3,4)) = 24`, `det(identity) = 1`, a rotation has determinant 1 within 8 ulp.
- **Contract:** Exact for the diagonal; 8 ulp for the rotation.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-DET-002 — The determinant is multiplicative

- **Statement:** `det(x y) = det(x) det(y)` within 64 ulp for random affine matrices.
- **Contract:** Error 64 ulp.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-DET-003 — The determinant of the transpose is the same

- **Statement:** Within 16 ulp.
- **Contract:** Error 16 ulp.
- **Level:** Tested
- **Check:** `checkMat4Algebra32`.

### MAT-INV-001 — `m · m⁻¹` is the identity

- **Statement:** Both products are within 640 epsilons of the identity for random affine matrices with scales in [0.5, 2].
- **Contract:** Conditional on conditioning: the matrices are well conditioned by construction.
- **Level:** Tested
- **Check:** `checkMat4Inverse32`.

### MAT-INV-002 — `inverseAffine` agrees with `inverse` on an affine matrix

- **Statement:** Within a short expression's tolerance.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Inverse32`.

### MAT-INV-003 — `inverseChecked` accepts an invertible matrix

- **Statement:** It does not answer `null` for the random affine matrices.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Inverse32`.

### MAT-INV-004 — The inverse undoes the transform

- **Statement:** `inv.transformPoint(m.transformPoint(v))` is `v` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Inverse32`.

### MAT-INV-005 — Singular and non-finite matrices

- **Statement:** `inverseChecked` is `null` for a flattened, zero or NaN matrix; the plain `inverse` of a flattened matrix is not finite.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Inverse32`.

### MAT-INV-006 — A projective matrix inverts

- **Statement:** `P · P⁻¹` is the identity to rounding for a perspective matrix.
- **Contract:** Conditional on the near/far ratio.
- **Level:** Tested
- **Check:** `checkMat4Inverse32`.

### MAT-NORMAL-001 — The normal matrix keeps a normal perpendicular

- **Statement:** Under a non-uniform scaling, `(M t) · (N n) = 0` for a tangent `t` and normal `n` with `t · n = 0`.
- **Contract:** Exact on this case.
- **Level:** Tested
- **Check:** `checkMat4Inverse32`.

### MAT-NORMAL-002 — A rotation is its own normal matrix

- **Statement:** The inverse transpose of a rotation equals it to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Inverse32`.

### MAT-ROT-001 — Quarter turns about the axes

- **Statement:** About Z takes x to y; about X takes y to z; about Y takes z to x (the right-hand rule).
- **Contract:** Approximate (cos and sin of a rounded angle).
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-ROT-002 — `rotationAxis` generalises the axis rotations

- **Statement:** `rotationAxis(unitZ, a)` is `rotationZ(a)`; a zero axis gives the identity.
- **Contract:** Approximate; exact for the identity.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-ROT-003 — A rotation matrix is orthogonal

- **Statement:** `R Rᵀ` is the identity to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-ROT-004 — A rotation matrix and its quaternion rotate alike

- **Statement:** `fromQuat(q).transformDirection(v)` is `q.rotate(v)` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-PROJ-001 — The OpenGL perspective maps near to −1 and far to +1

- **Statement:** After the perspective divide, a point on the near plane has depth −1 and one on the far plane depth +1, within 8 ulp.
- **Contract:** Error 8 ulp.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-PROJ-002 — The Zo perspective maps near to 0 and far to 1

- **Statement:** Depth 0 within a short tolerance and 1 within 8 ulp.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-PROJ-003 — The edge of the field of view lands on the edge of the clip square

- **Statement:** A point at the top of the vertical field of view has clip y of 1 within 16 ulp.
- **Contract:** Error 16 ulp.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-PROJ-004 — `perspectiveChecked` refuses parameters that describe no frustum

- **Statement:** `null` for a zero or `PI` field of view, a non-positive aspect or near plane, a far plane not beyond the near one, a NaN; a valid frustum answers a matrix, for both clip spaces.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-ORTHO-001 — The orthographic box maps to the clip cube

- **Statement:** The corners `(left, bottom, -near)` and `(right, top, -far)` map to `(-1, -1, -1)` and `(1, 1, 1)` within 2 ulp.
- **Contract:** Error 2 ulp.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-ORTHO-002 — The Zo orthographic box maps depth to 0…1

- **Statement:** Depth 0 at the near plane, 1 at the far plane.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-ORTHO-003 — A box with no extent has no checked orthographic matrix

- **Statement:** `orthographicChecked` and `orthographicZoChecked` answer `null` when `right == left`, `top == bottom`, `far == near` or a bound is not finite, and the plain matrix otherwise.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-LOOKAT-001 — `lookAt` puts the eye at the origin and the target straight ahead

- **Statement:** The eye maps to the origin; the target maps to `(0, 0, -distance)`.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-LOOKAT-002 — `lookAt` keeps the up direction up

- **Statement:** Up in the world maps to positive y in the view.
- **Contract:** Exact (a sign).
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-LOOKAT-003 — `lookAtChecked` refuses a degenerate camera

- **Statement:** `null` when the eye is the target or `up` is parallel to the view direction.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-LAYOUT-001 — `toColumnMajor` writes columns contiguously

- **Statement:** The sixteen entries land at `at` to `at + 15` column by column and nothing outside.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-LAYOUT-002 — Field names are row then column

- **Statement:** `m10` is row 1, column 0; `m01` is row 0, column 1; the translation is the last column.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-LAYOUT-003 — An out-of-range column or row is the zero vector

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-CLIP-001 — The two clip-space conventions are two different matrices

- **Statement:** `perspective` and `perspectiveZo` differ.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Construction32`.

### MAT-TRS-001 — `decomposeTrsChecked` recovers translation, rotation and scale

- **Statement:** For random positive scales, the decomposition of `fromTrs(t, q, s)` returns `t`, `s` and a quaternion that is `q` or `-q`, to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Decompose32`.

### MAT-TRS-002 — Recomposing the decomposition reproduces the matrix

- **Statement:** `fromTrs(decompose(m)) = m` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Decompose32`.

### MAT-TRS-003 — A reflection comes back as a negative x scale

- **Statement:** And recomposes to the same matrix.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat4Decompose32`.

### MAT-TRS-004 — A shear or a degenerate scale has no decomposition

- **Statement:** `null` for a sheared matrix, a zero scale and an infinite scale.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat4Decompose32`.

### MAT3-INV-001 — `m · m⁻¹` is the identity in 3×3

- **Statement:** Both orders, within 128 epsilons.
- **Contract:** Conditional on conditioning.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT3-INV-002 — `inverseChecked` accepts an invertible matrix

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT3-INV-003 — `inverseTransposed` is the transpose of the inverse

- **Statement:** To rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT3-INV-004 — A singular 3×3 has determinant zero and no checked inverse

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT3-DET-001 — The determinant of rotation times scaling is the product of the scales

- **Statement:** Within 16 ulp.
- **Contract:** Error 16 ulp.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT3-QUAT-001 — A rotation matrix converts to the quaternion it came from

- **Statement:** `fromQuat(q).toQuat()` is `q` or `-q`, with unit length within 8 ulp.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT3-QUAT-002 — All four branches of the conversion

- **Statement:** A half turn about each axis, and a small rotation about each, convert back.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT3-LAYOUT-001 — Column-major layout of the 3×3

- **Statement:** `row(0).z` is the third column's first entry; `toColumnMajor` writes columns in turn.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT2-ROT-001 — A quarter turn takes x to y

- **Statement:** Within 1 ulp on y.
- **Contract:** Error 1 ulp.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT2-INV-001 — `m · m⁻¹` is the identity in 2×2

- **Statement:** To rounding.
- **Contract:** Conditional on conditioning.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT2-INV-002 — A singular 2×2 has no checked inverse

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT2-LAYOUT-001 — `toColumnMajor` writes the columns in turn

- **Statement:** The four entries land at `at .. at + 3` in the order `m00 m10 m01 m11`; nothing else is written.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT2-DET-001 — The determinant of the transpose is the same

- **Statement:** Within 4 ulp.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### MAT2-DET-002 — `det(scaling(2, 5)) = 10`

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMat3Mat2d32`.

### QUAT-ROT-001 — A quarter turn about Z takes x to y; the identity does nothing

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-ROT-002 — A quaternion rotates as its matrix does

- **Statement:** `q.rotate(v)` is `Mat3::fromQuat(q).apply(v)` to rounding.
- **Contract:** Approximate. This joins two independent routes to the same answer.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-ROT-003 — A rotation preserves length

- **Statement:** Within 16 ulp.
- **Contract:** Error 16 ulp.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-ROT-004 — A quaternion and its negation are the same rotation

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-ROT-005 — An axis with no direction gives the identity

- **Statement:** A zero or NaN axis.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-MUL-001 — The Hamilton product applies the right factor first

- **Statement:** `q.times(p).rotate(v)` is `q.rotate(p.rotate(v))` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-MUL-002 — The conjugate of a unit quaternion is its inverse

- **Statement:** `q.conjugate().rotate(q.rotate(v)) = v`, and `q · q⁻¹` is the identity, to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-MUL-003 — The product is associative to rounding

- **Statement:** `(q p) q` and `q (p q)` are the same rotation.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-NORM-001 — A built quaternion is unit

- **Statement:** Length 1 within 8 ulp.
- **Contract:** Error 8 ulp.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-NORM-002 — The three normalisations of a quaternion

- **Statement:** Zero gives NaNs, the identity, and `null` for `normalized`, `normalizedOrIdentity`, `normalizedChecked`; an infinite component also gives `null`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-NORM-003 — A long product drifts from unit and renormalising restores it

- **Statement:** After 2000 products the norm is within 1 % of one; `normalizedOrIdentity` brings it to one within 8 ulp.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatRotation32`.

### QUAT-EULER-001 — `fromEulerXyz` is the product of the three axis rotations

- **Statement:** Its matrix is `Rx · Ry · Rz`, intrinsic X then Y then Z.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatEuler32`.

### QUAT-EULER-002 — The Euler angles come back

- **Statement:** `fromEulerXyz(toEulerXyz(q))` is `q`, with the middle angle in `[-PI/2, PI/2]`, for middle angles up to 1.4 radians.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatEuler32`.

### QUAT-EULER-003 — Gimbal lock is recovered as a rotation

- **Statement:** At a middle angle of `±PI/2` the angles are not unique, but `fromEulerXyz` of the returned ones is the same rotation, with `z = 0`. The middle angle is taken by `atan2`, not `asin`, which is ill-conditioned there.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatEuler32`.

### QUAT-EULER-004 — Zero angles give the identity

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkQuatEuler32`.

### QUAT-AA-001 — Axis and angle round-trip

- **Statement:** `angle()` is the angle within 8 ulp and `axis()` the axis, for angles in `[0.01, 3]`.
- **Contract:** Error 8 ulp.
- **Level:** Tested
- **Check:** `checkQuatBuild32`.

### QUAT-AA-002 — A small angle keeps its digits

- **Statement:** A rotation of 1e-4 radians has `angle()` within 2 ulp; `2 acos(w)` would lose half the digits.
- **Contract:** Error 2 ulp.
- **Level:** Tested
- **Check:** `checkQuatBuild32`.

### QUAT-AA-003 — The identity has axis x and angle zero

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkQuatBuild32`.

### QUAT-TWOVEC-001 — `fromTwoVectors` takes the first direction onto the second

- **Statement:** To rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatBuild32`.

### QUAT-TWOVEC-002 — `fromTwoVectors` is unit

- **Statement:** Within 8 ulp.
- **Contract:** Error 8 ulp.
- **Level:** Tested
- **Check:** `checkQuatBuild32`.

### QUAT-TWOVEC-003 — Parallel directions give the identity

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatBuild32`.

### QUAT-TWOVEC-004 — Opposite directions give a half turn

- **Statement:** About an axis perpendicular to the first.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatBuild32`.

### QUAT-TWOVEC-005 — A zero vector gives the identity

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatBuild32`.

### QUAT-SLERP-001 — `slerp` is the first rotation at 0 and the second at 1

- **Statement:** To rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatInterp32`.

### QUAT-SLERP-002 — `slerp` is unit

- **Statement:** Within 64 ulp (two sines and a division).
- **Contract:** Error 64 ulp; loose on purpose.
- **Level:** Tested
- **Check:** `checkQuatInterp32`.

### QUAT-SLERP-003 — `slerp` takes the short way

- **Statement:** Negating the target does not change the path.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatInterp32`.

### QUAT-SLERP-004 — `slerp` has constant angular speed

- **Statement:** The rotation from the start to the result is `t` of the rotation from the start to the end.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatInterp32`.

### QUAT-SLERP-005 — The midpoint of a rotation of 1 radian is 0.5 radian

- **Statement:** Within 4 ulp.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkQuatInterp32`.

### QUAT-SLERP-006 — Nearly equal rotations take the limit and stay finite and unit

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatInterp32`.

### QUAT-NLERP-001 — `nlerp` is unit

- **Statement:** Within 8 ulp.
- **Contract:** Error 8 ulp.
- **Level:** Tested
- **Check:** `checkQuatInterp32`.

### QUAT-NLERP-002 — `nlerp` takes the short way

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkQuatInterp32`.

### DQ-001 — A dual quaternion carries its rotation and translation

- **Statement:** `translation()` and `rotation()` return what `fromRotationTranslation` was given.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkDualQuat32`.

### DQ-002 — A dual quaternion transforms as the matrix does

- **Statement:** `transformPoint` and `transformDirection` agree with `Mat4::fromTrs(t, q, 1)`.
- **Contract:** Approximate. Two independent routes.
- **Level:** Tested
- **Check:** `checkDualQuat32`.

### DQ-003 — Composition matches the matrix product

- **Statement:** `d1.times(d2)` acts as `m1.times(m2)`.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkDualQuat32`.

### DQ-004 — The inverse undoes the transform

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkDualQuat32`.

### DQ-005 — A blend stays rigid

- **Statement:** The real part is unit within 8 ulp and orthogonal to the dual part.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkDualQuat32`.

### DQ-006 — A blend is the endpoints at 0 and 1

- **Statement:** Translations agree to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkDualQuat32`.

### DQ-007 — The identity transform changes nothing

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkDualQuat32`.

### DQ-008 — A dual quaternion with no rotation has no direction

- **Statement:** For a zero real part `normalizedChecked` is `null`, `normalizedOrIdentity` is the identity and `normalized` is not finite (NaNs, as `Quatf::normalized`); for a valid one the checked form is not `null`. `isFinite` is true for the identity.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkDualQuat32`.

### CPLX-ARITH-001 — Complex arithmetic on exact cases

- **Statement:** `i · i = -1`, the conjugate negates the imaginary part, the sum, product and modulus of small integers.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkComplex32`.

### CPLX-DIV-001 — Division inverts multiplication

- **Statement:** `(a b) / b = a` and `b · (1 / b) = 1` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkComplex32`.

### CPLX-SQRT-001 — The square root squares back, with a non-negative real part

- **Statement:** `sqrt(a)² = a` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkComplex32`.

### CPLX-SQRT-002 — The principal branch follows the sign of zero

- **Statement:** `sqrt(-4) = 2i`; `sqrt(-4 - 0i)` has a non-positive imaginary part; `sqrt(0) = 0`.
- **Contract:** Exact.
- **Level:** Tested; the negative-zero case was a defect this check found (the sign was read with `>= 0`, which is true for `-0.0`)
- **Check:** `checkComplex32`.

### CPLX-POLAR-001 — Polar form round-trips

- **Statement:** `fromPolar(abs(a), arg(a))` is `a` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkComplex32`.

### CPLX-ABS-001 — `abs` agrees with the square root of the squared modulus

- **Statement:** Within 4 ulp for ordinary values.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkComplex32`.

### CPLX-EXP-001 — Euler's identity

- **Statement:** `exp(i PI) = -1` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkComplex32`.

### CPLX-RANGE-001 — `abs` does not overflow where the squared modulus does

- **Contract:** Finite.
- **Level:** Tested
- **Check:** `checkComplex32`.

### CPLX-RANGE-002 — Division does not overflow at the edge of the range

- **Statement:** `z / z = 1` and `z / real(z) = 1 + i` for components near `MAX / 4`.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkComplex32`.

### CPLX-RANGE-003 — Division by zero is IEEE

- **Statement:** `1 / 0` is not finite and does not trap.
- **Contract:** As ADR 0002.
- **Level:** Tested
- **Check:** `checkComplex32`.

### CPLX-ARG-001 — The argument

- **Statement:** `arg(-1) = PI`, `arg(0) = 0`, `arg(i) = HALF_PI` within 1 ulp.
- **Contract:** Error 1 ulp.
- **Level:** Tested
- **Check:** `checkComplex32`.

### QUAT-EDGE-001 — `fromTwoVectors` takes `a` to `b` for nearly and exactly opposite directions

- **Statement:** The returned quaternion is unit and `rotate(a)` is `b` to within `eps / gap`, where `gap` is the distance of `b` from `-a`: the rounding of the unit vector `b` limits any algorithm to that. For `b = -a` it is a half turn about a perpendicular axis.
- **Domain:** non-zero `a`, `b`.
- **Contract:** `O(eps / gap)` error in the image of `a`.
- **Level:** Tested at gaps from 0.5 to 0.001 and on 100 random near-opposite pairs.
- **Check:** `checkTransformEdges32, checkTransformEdges64`.

### QUAT-EDGE-002 — `slerp` is exact slerp at every angle

- **Statement:** The angle is `2 atan2(|a - b|, |a + b|)`, accurate at every angle, so the interpolated rotation angle is `t` times the total to a few epsilons relative, with no `nlerp` approximation at small angles; `t = 0` and `t = 1` give the ends; the negated target takes the same short way.
- **Domain:** unit quaternions.
- **Contract:** A few epsilons relative in the rotation angle.
- **Level:** Tested (an angle of 0.03, where the old fallback was off by 1.4e-5 relative).
- **Check:** `checkTransformEdges32, checkTransformEdges64`.

### QUAT-EDGE-003 — A huge or tiny quaternion has an inverse and a direction

- **Statement:** `inverse` divides by the norm twice, `normalized`, `normalizedOrIdentity` and `normalizedChecked` go through the scaled `Vec4f` normalisation; the zero quaternion still gives `null` / the identity.
- **Domain:** finite quaternions.
- **Contract:** A few epsilons relative.
- **Level:** Tested
- **Check:** `checkTransformEdges32, checkTransformEdges64`.

### MAT-EDGE-001 — The inverse exists when it is representable, whatever the determinant does

- **Statement:** `inverse` and `inverseChecked` of `Mat2f`, `Mat3f` (and `inverseTransposed`) and `Mat4f` return the inverse of `diag(s, s, s)` and `diag(s, s, s, 1)` for `s` so small that the determinant underflows and so large that it overflows (Gauss-Jordan elimination with partial pivoting takes over when the determinant leaves `[2^24 MIN_NORMAL, MAX / 2^24]`); a singular matrix still has no inverse (`null`, or NaNs from `inverse`).
- **Domain:** finite matrices.
- **Contract:** A few epsilons relative; singular gives NaNs.
- **Level:** Tested
- **Check:** `checkTransformEdges32, checkTransformEdges64`.

### MAT-EDGE-002 — `decomposeTrsChecked` refuses what it cannot express

- **Statement:** A shear above 64 machine epsilons, a last row other than `(0, 0, 0, 1)` (to the same tolerance), a zero or non-finite scale give `null`; a matrix from `fromTrs` decomposes.
- **Domain:** any `Mat4f`.
- **Contract:** Tolerance of 64 epsilons of the width.
- **Level:** Tested
- **Check:** `checkTransformEdges32, checkTransformEdges64`.

## Properties — dual-quaternion skinning (`DualQuatf::blendMany`, `DualQuatd::blendMany`, `Skin32::blendPointsDq`)

### DQ-SKIN-001 — the four-bone dual-quaternion blend keeps a twisted vertex at its radius and ignores the sign of a bone

- **Statement:** For `blendMany` in `f32` and in `f64`: the identity blended with a half turn about Y at weights one half each moves the vertex `(1, 0, 0)` so that its radius about the Y axis is one and its `y` is 0, where the linear blend of the two matrices collapses it to a radius below `1e-5`; a weight of one on a bone gives that bone's motion on the vertex; replacing a bone by its negation (`real` and `dual` negated) does not change the blended motion of random points over 30 random pairs of bones with weights `w` and `1 - w`. `Skin32::blendPointsDq` applies `blendMany` to the four bones of each vertex and moves the point by the result; no test calls it, and the weights-that-do-not-sum-to-one and zero-sum cases of the documentation are not checked either.
- **Domain:** unit dual quaternions; weights as stated.
- **Contract:** Within `16 * epsilon * (scale + 1)` of the width, with `scale` 2 for the radius and the single-bone case and 10 for the sign case.
- **Level:** Tested for `blendMany` (the checks are those cited by `DQ-BLEND-001`); Assumed for `blendPointsDq`, which no test calls.
- **Check:** `checkDualQuatBlend32`, `checkDualQuatBlend64` (in `tests/src/anim/`).
