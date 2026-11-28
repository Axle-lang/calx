# Properties — transforms, animation, deterministic trigonometry and the fast paths of the basic vector functions

The TRS `Transformf` / `Transformd`, the affine matrix product, reverse-Z projections, the quaternion exponential map, Y-X-Z Euler angles,
the deterministic slerp and `PureTrig32` / `PureTrig64`, the camera-relative f64-to-f32 conversion `Relative`, the dual-quaternion blend, the NaN-to-low clamp, and the one-division fast path of `length` / `normalized`.
Format: [README](README.md).

Checks are in `tests/src/anim/anim32_suite.axle` and its hand-kept twin `anim64_suite.axle` (each check runs in both widths; a check
name below is the f32 function and its f64 twin ends in `64`), and in `tests/src/anim/anim_misc_suite.axle` for what has one width
or is shared (`PureTrig`, `Relative`, `F32::clampNumber`).

---

### NUM-PURETRIG-001 — `PureTrig64::sin` and `cos` are within a few ulp of the true values with arithmetic alone

- **Statement:** For `|x| <= 1e6`, `sin` and `cos` are within **2 ulp** of the exact value, **also next to a multiple of PI/2**, where the result is as small as `1e-17` and a reduction that drops the tail of PI/2 loses its digits (the three-slice reduction was 25,533 ulp off at `58 PI / 2` and 6 ulp at PI; the reduction is now five slices, 185 bits): the 178 rows of `golden_puretrig.axle` (the f64 nearest `k PI / 2` and its neighbours up to `k = 636619`, the odd multiples of `PI / 4`, plain values) against 110-digit values. Against the platform's functions on random draws they are within 3 ulp (2 for the function, one for the platform value); `sin² + cos²` is one to `4e-16`. **`sin` is odd and `cos` even bit for bit on every row**, because the magnitude is reduced and the sign applied afterwards (`floor(x 2/PI + 1/2)` is not odd-symmetric at odd multiples of `PI / 4`, which broke it: 1,506 of 36,000 probes differed). `sin(-0.0)` is `-0.0`, `cos(0) = 1`. A NaN, an infinity, or a magnitude above `1e6` gives a NaN; `PureTrig64::wrapAngle` reduces an angle up to `1e15` modulo `2 PI` in f64 for the callers (`Quat::fromRotationVector`, `fromEulerYxz`) that need more. `PureTrig32::sin/cos` are within one f32 ulp of the exact f64 value (faithful).
- **Domain:** `|x| <= 1e6` (a multiple of up to 20 bits in the five-slice Cody-Waite reduction).
- **Contract:** 2 ulp in f64; faithful in f32.
- **Level:** Tested against 110-digit references and the platform as a secondary reference.
- **Check:** `runGoldenPureTrig`, `checkPureTrigSinCos`, `checkPureTrig32`.

### NUM-PURETRIG-002 — `PureTrig64::atan` and `atan2` are within 3 ulp with every IEEE special case exact

- **Statement:** `atan` is within 4 ulp of the platform's (3 for the function, one for the platform value; a relative bound, so a small result is held as tightly as a large one), odd, with `atan(+-inf) = +-PI/2`; `atan2` follows IEEE bit for bit for the zeros (`atan2(+-0, -0) = +-PI`, `atan2(+-0, +0) = +-0`), the infinities (`atan2(+-y, +-inf)`, `atan2(+-inf, +-inf) = +-PI/4 or +-3PI/4`) and NaN, and is within 4 ulp of the platform's elsewhere. `F32::atan2Pure` and `F64::atan2Pure` are these.
- **Contract:** 3 ulp.
- **Level:** Tested.
- **Check:** `checkPureTrigInverse`, `checkPureTrig32`.

### NUM-PURETRIG-003 — `acos` and `asin` keep their digits near `+-1` and are exact at the ends

- **Statement:** `acos(1) = 0`, `acos(-1) = PI`, `asin(+-1) = +-PI/2`; `acos(x) + asin(x) = PI/2` to `1e-15`; both within 5 ulp of the platform's (4 for the function away from `+-1`, one for the platform value); a NaN outside `[-1, 1]`. Near 1, `acos(1 - d)` is `sqrt(2 d) (1 + d / 12)` to `1e-12` relative, where `acos` of the rounded cosine would have lost the digits.
- **Contract:** 4 ulp away from `+-1`.
- **Level:** Tested.
- **Check:** `checkPureTrigInverse`, `checkPureTrig32`.

### QUAT-INTEGRATE-001 — the exponential map advances an orientation by its angular velocity, with no drift

- **Statement:** `fromRotationVector(v)` is the rotation about `v` by `|v|` (equal to `fromAxisAngle`, below and above the series threshold at `|v| = 0.1`; the identity for the zero vector). `q.integrate(omega, dt)` over many steps of a constant `omega` equals the rotation by the total angle times `q`, and the length stays one after ten thousand steps. **A rotation vector of any length up to `2e15` gives its rotation**, not NaNs (the half angle is reduced modulo `2 PI` in f64 from the exact components, so the length is not rounded in f32 either: `(3e6, 0, 0)` and `(1e9, 0, 0)` are right to 3e-7 against the platform's sine of the exact half angle); beyond `2e15` the result is NaNs.
- **Contract:** the series is exact to `1e-10` (about `1e-15` in f64: the series stops at the sixth power of a half angle below `0.05`); the steps agree to a few tens of epsilons.
- **Level:** Tested.
- **Check:** `checkIntegrate32`, `checkHugeAngles32`.

### QUAT-INTEGRATE-002 — a body-frame velocity is a world-frame velocity rotated by the orientation

- **Statement:** `q.integrateBody(w, dt)` is the same rotation as `q.integrate(q.rotate(w), dt)`.
- **Contract:** a few epsilons.
- **Level:** Tested.
- **Check:** `checkIntegrate32`.

### QUAT-EULERYXZ-001 — `fromEulerYxz` is `Ry * Rx * Rz` and `toEulerYxz` inverts it, including at the pole

- **Statement:** `Mat3::fromQuat(fromEulerYxz(yaw, pitch, roll))` is `rotationY(yaw) * rotationX(pitch) * rotationZ(roll)`; for pitch in `(-PI/2, PI/2)` the angles come back (`toEulerYxz` returns `(pitch, yaw, roll)`); at pitch `+-PI/2` the roll is zero and the yaw carries the rotation about the vertical, so that rebuilding gives the same rotation. **Near the pole** the pole branch starts where the cosine of the pitch is below `sqrt(epsilon)` (3.5e-4 in f32, 1.5e-8 in f64), not at 8 epsilons (the formula's `atan2` of two numbers of size `cos(pitch)` carries an error of `epsilon / cos(pitch)`, larger than the `cos(pitch)` that dropping the roll costs: rebuilding the rotation from the angles was `0.015` radian off in f64 at a pitch `1e-14` from the pole): pitches `PI/2 - d` for `d` from `1e-3` to `1e-6` (f32) and `1e-6` to `1e-14` (f64), both poles, rebuild the rotation to `6e-4` (f32) and `6e-8` (f64) in the quaternion components. `fromEulerYxz` of a half angle beyond `1e5` reduces it modulo `2 PI` in f64 (`yaw = 3e6` is a rotation, not NaNs). `yaw()`, `pitch()` and `roll()` are its components; the identity gives `+0` angles.
- **Contract:** a few epsilons away from the pole; `sqrt(epsilon)` at it.
- **Level:** Tested.
- **Check:** `checkEulerYxz32`, `checkEulerNearPole32`, `checkHugeAngles32`.

### QUAT-PURE-001 — `slerpPure` is `slerp` with no platform call

- **Statement:** Within a few tens of epsilons of `slerp` as a rotation, unit length, `t = 0` and `1` give the ends, 90 degrees about Y at one half is 45 degrees, `-q` takes the shortest path, identical quaternions give themselves. Using only `PureTrig32` and arithmetic, its result is the same bits on every machine.
- **Contract:** a few tens of epsilons.
- **Level:** Tested.
- **Check:** `checkSlerpPure32`.

### QUAT-PURE-002 — `nlerpPure` is `nlerp`

- **Statement:** Equal to `nlerp` bit for bit (the same code: arithmetic and the correctly rounded square root only).
- **Contract:** exact.
- **Level:** Tested.
- **Check:** `checkSlerpPure32`.

### QUAT-PURE-003 — `angleBetweenPure` is the rotation angle, exact for tiny rotations

- **Statement:** `a.angleBetweenPure(b)` is the angle of the rotation taking `a` to `b` in `[0, PI]` (`4 atan2(|a - b|, |a + b|)` after the sign flip): the angle to a `slerpPure` at `t` is `t` times the total, a rotation of `0.0005` rad is measured to `2e-7` (where `acos` of the dot product is quantised to `7e-4`), equal quaternions give `+0`.
- **Contract:** a few epsilons.
- **Level:** Tested.
- **Check:** `checkSlerpPure32`.

### QUAT-FROMTO-001 — `fromTwoVectors` takes the first vector to the second even near a half turn

- **Statement:** For `u = (1, 0, 0)` and unit `v` with `u . v` from `-0.9999995` to `0.9`, `q.rotate(u)` is within `1e-5 + 1e-7 / sin` of `v` (the conditioning of the problem: an f32 unit vector is off by `6e-8`, which over a sine of `1e-3` is a direction error of `6e-5`); exactly opposite vectors give a half turn about a perpendicular axis; identical or zero vectors give the identity. (A version that returns a fixed half turn below `-0.999999` is off by `1.4e-3` there.)
- **Contract:** as stated.
- **Level:** Tested.
- **Check:** `checkFromTwoVectors32`.

### MAT-AFFINE-001 — `timesAffine` is `times` for affine matrices, in 36 multiplications

- **Statement:** For matrices with last row `0 0 0 1`, `a.timesAffine(b)` equals `a.times(b)` within a few epsilons and has its last row exactly `0 0 0 1`; `composeTrs(parent, t, r, s)` is `parent.times(fromTrs(t, r, s))`.
- **Contract:** a few epsilons.
- **Level:** Tested.
- **Check:** `checkAffine32`.

### MAT-AFFINE-002 — the cofactor matrix is `det` times the normal matrix

- **Statement:** `Mat3::cofactor` of a matrix is `det` times its inverse transpose; `Mat4::normalMatrixUnscaled` equals `normalMatrix().scaled(det)` and, normalised, gives the same normals; under a mirroring transform (`det < 0`) its columns are reversed (`diag(-1, 1, 1)` gives `diag(1, -1, -1)`).
- **Contract:** a few epsilons.
- **Level:** Tested.
- **Check:** `checkAffine32`.

### MAT-REVZ-001 — reverse-Z projections map near to 1 and far to 0

- **Statement:** `perspectiveZoReversed(fov, aspect, near, far)` maps a view-space point at distance `near` to depth 1 and at `far` to 0, depth falls with distance, and equals `perspectiveZo(...).depthReversed()` to a few epsilons; `depthReversed` twice is the original; the `FlipY` forms are the same with `y` negated; `orthographicZoFlipYReversed` maps near to 1 and far to 0; the `Checked` forms answer `null` for a frustum that is not valid (and for an empty orthographic box).
- **Contract:** a few epsilons.
- **Level:** Tested.
- **Check:** `checkReverseZ32`.

### GEO-FRUSTUM-011 — the frustum of a reverse-Z matrix has the world's near plane as its `near`

- **Statement:** `Frustumf::fromViewProjectionReversedZo(perspectiveZoReversed(...))` has a near plane at distance `near` with normal `(0, 0, -1)` and a far plane at `-far` with normal `(0, 0, 1)` (view space, the signed-distance convention `n . p - d`), to `1e-5` relative. (`fromViewProjectionZo` of the same matrix has them swapped.) For the **infinite** reverse-Z projection (`perspectiveReverseZInfinite`) there is no far plane: it is a plane nothing is behind (`d = -infinity`), so a sphere or a box in front of the camera, however far, is kept by `classifySphere`, `classifyAabb`, `containsPoint`, `Cull32::spheres` and `Cull32::boxes` on both backends, and one behind the camera is culled by the near plane.
- **Contract:** `1e-5` relative.
- **Level:** Tested.
- **Check:** `checkReverseZ32`, `checkReverseInfinite32`, `checkReverseInfinite64`.

### ANIM-TRS-001 — a `Transformf` is the map `p -> R (S p) + t` and agrees with its matrix

- **Statement:** `toMat4` equals `Mat4f::fromTrs`; `transformPoint` and `transformDirection` equal the matrix's; `fromMat4Checked(toMat4())` gives back the translation, scale and rotation (up to the sign of the quaternion); a shear and a projective matrix give `null`; the identity is uniform.
- **Contract:** a few epsilons.
- **Level:** Tested.
- **Check:** `checkTransform32`.

### ANIM-TRS-002 — composition and inversion are exact when the outer scale is uniform, and go through matrices otherwise

- **Statement:** With a uniform outer scale, `a.mul(b).toMat4()` equals `a.mulAffine(b)` and applies `b` then `a`; for any scales the translation of `mul` is the outer transform applied to the inner translation; `a.mul(a.inverse())` is the identity and `inverse` undoes `transformPoint` for a uniform scale; for a non-uniform scale `toMat4().times(inverseAffine())` is the identity and `isUniformScale` is false, and **`inverse().transformPoint(origin)` is where the exact inverse sends the origin** (the translation is `-S^-1 R^T t`, it was `-R^T S^-1 t`: for scale `(1, 2, 3)`, a rotation about z and `t = (1, 2, 3)` the old translation was `(-1.405, 0.162, -1)` against the exact `(-2.188, -0.230, -1)`); the map differs from the exact inverse elsewhere (no triple holds a shear).
- **Contract:** a few tens of epsilons.
- **Level:** Tested.
- **Check:** `checkTransform32`, `checkTransformInverseOrigin32`.

### ANIM-TRS-003 — `lerp` blends the parts, the rotation by the deterministic slerp

- **Statement:** `t = 0` and `t = 1` give the ends; the midpoint translation is the average and the midpoint rotation is `slerpPure` at one half; the same call twice gives the same bits.
- **Contract:** a few epsilons.
- **Level:** Tested.
- **Check:** `checkTransform32`.

### CONV-RELATIVE-001 — a position seen from a camera is subtracted in f64 and then narrowed

- **Statement:** At a camera ten million units from the origin, `relativeVec3(p, origin)` is exactly the f32 value of the offset when the offset is a binary fraction (where narrowing the two positions first is off by up to a whole unit); `narrowVec3` then `widenVec3` is exact for f32-representable values; `relativeVec3Array` and `relativeSoaArrays` equal the per-element form and do nothing if an array is shorter than `n`.
- **Contract:** half an ulp of the difference.
- **Level:** Tested.
- **Check:** `checkRelative`.

### CONV-RELATIVE-002 — a model matrix re-based on a camera agrees with the f64 map

- **Statement:** `narrowMat4` and `widenMat4` are exact for f32-representable entries; `relativeMat4(m, origin)` applied to a local point gives the f64 world point minus the camera position to `2e-5`, for a model matrix whose translation is ten million units from the origin.
- **Contract:** `2e-5` absolute at the distances tested.
- **Level:** Tested.
- **Check:** `checkRelative`.

### DQ-BLEND-001 — the dual-quaternion blend keeps a twisted vertex at its radius

- **Statement:** For two rigid motions, the identity and a half turn about Y, with weights one half each, the linear blend of their matrices collapses the vertex `(1, 0, 0)` onto the axis (radius below `1e-5`) and `DualQuatf::blendMany` keeps its radius at one; a weight of one is the motion itself; negating a dual quaternion changes nothing (`q` and `-q` are one rotation).
- **Contract:** a few epsilons.
- **Level:** Tested.
- **Check:** `checkDualQuatBlend32`.

### VEC-FAST-001 — the fast path of `length` and `normalized` agrees with the scaled path, and special values keep their meaning

- **Statement:** For lengths spread over 36 decades (f32; 600 in f64), `length` is within 2 ulp of the f64 reference and `normalized`, `normalizedOrZero` and `normalizedChecked` within an epsilon, on either side of the fast path's range (squared length between `1e-30` and `1e30`; `1e-290` and `1e290` in f64) and across its boundary; the zero vector gives a length of zero, NaNs from `normalized`, the zero vector from `normalizedOrZero` and `null` from `normalizedChecked`; NaN and infinite vectors give `null` and the zero vector; a subnormal or a near-overflow vector is still normalised correctly; the two- and four-component forms likewise (300 random vectors across 36 decades, the zero, NaN, infinite, `1e30` and `1e-30` cases: `normalizedOrZero` equals `normalized` bit for bit, `normalizedChecked` is not `null`). `normalized`, `normalizedOrZero` and `normalizedChecked` of every width and dimension are `@float(strict)`, so that the three give the same bits at every build target (at `x86-64-v3` the compiler fused the squares differently in each and they differed by an ulp).
- **Contract:** length 2 ulp (measured worst 2), components one epsilon.
- **Level:** Tested at both targets.
- **Check:** `checkFastVectors32`, `checkFastVectorsDims32`.

### SCAL-CLAMPNUM-001 — `clampNumber` turns a NaN into the lower bound; `clamp` keeps it visible

- **Statement:** `clampNumber(NaN, lo, hi) = lo`, values inside are unchanged, below `lo` gives `lo`, above `hi` gives `hi`, infinities saturate; `clamp(NaN, lo, hi)` is still a NaN.
- **Contract:** exact.
- **Level:** Tested.
- **Check:** `checkClampNumber`.
