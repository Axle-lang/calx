# Properties — motion

Rotations split, limited, averaged and interpolated; springs that do not depend on the frame rate; limbs that
reach a point; paths measured by their length; and the search of keys. Every error is the worst seen by the
suites `rot64_suite`, `rot32_suite`, `ik64_suite`, `ik32_suite`, `path64_suite` and `path32_suite`, at x86-64-v2
and v3. Format: [README](README.md).

---

### ROT-SWINGTWIST-001 — swing and twist multiply back to the rotation

- **Statement:** `split(q, a)` gives `swing * twist = q`, the twist about `a`, the swing about an axis
  perpendicular to `a` with `w >= 0`; `twistAngle` and `swingAngle` return the roll and the lean the rotation
  was built from, whatever the sign of `q`.
- **Domain:** unit `q` and `a`. At a swing of exactly half a turn the twist is undetermined and the identity is
  returned.
- **Contract:** bounded error: the product within 7e-16 (f64) and 3.6e-7 (f32) per component; the angles within
  2.1e-15 and 1.4e-6 rad, the roll being divided by the cosine of half the lean.
- **Level:** Empirical (20,000 random rotations per width)
- **Check:** `checkSwingTwist64`, `checkSwingTwist32`.

### ROT-SWINGTWIST-002 — the limits hold and change only what they limit

- **Statement:** after `clampSwing` the image of the axis is at most `maxAngle` from it, on the same side, with
  the same twist; after `clampTwist` the roll is in `[lo, hi]` and the swing is unchanged; a rotation inside the
  limits comes back bit for bit.
- **Domain:** as above, `0 <= maxAngle <= PI`, `-PI <= lo <= hi <= PI`; twist kept: swings under 3 rad.
- **Contract:** exact inside the limits; otherwise within 16 epsilons for the cone and 128 for the roll.
- **Level:** Tested (20,000 random rotations per width)
- **Check:** `checkSwingLimits64`, `checkSwingLimits32`.

### ROT-LOG-001 — the rotation vector is the inverse of the exponential

- **Statement:** `fromRotationVector(toRotationVector(q)) = ±q`, with a length in `[0, PI]`; vectors of 1e-12
  come back with their relative precision.
- **Domain:** unit `q`.
- **Contract:** bounded error: 6e-16 (f64), 2.9e-7 (f32) per component.
- **Level:** Empirical (20,000 random rotations, 200 of them near half a turn)
- **Check:** `checkRotCurves64`, `checkRotCurves32`.

### ROT-HERMITE-001 — the glTF cubic

- **Statement:** `hermite` is the normalised component-wise cubic Hermite with tangents times `dt`; it passes
  through both keys; negating `b` with its tangent changes nothing.
- **Domain:** unit keys, any tangents. A blend that vanishes gives the identity.
- **Contract:** bounded error: 32 epsilons over the length of the blend.
- **Level:** Tested (5,000 random segments against `Curve32` / `Curve64`)
- **Check:** `checkRotCurves64`, `checkRotCurves32`.

### ROT-SQUAD-001 — squad passes through its keys with a continuous angular velocity

- **Statement:** with `squadControl` points and keys evenly spaced in time the angular velocities on both sides
  of a key are equal; keys on one steady turn give that turn.
- **Domain:** keys within about 1.2 rad of each other, any signs.
- **Contract:** bounded error: keys within 8 epsilons, the steady turn within 16. The jump of velocity measured
  by differences is 7.4e-8 rad per segment in f64 with a step of 1e-4, which is the error of the differences;
  f32 allows only a step of 0.01 and shows 7.5e-4.
- **Level:** Tested (3,000 random sets of four keys)
- **Check:** `checkRotCurves64`, `checkRotCurves32`.

### ROT-MEAN-001 — the average of rotations is the dominant eigenvector

- **Statement:** `QuatMean::mean` maximises `sum w (m . q)²`; it does not depend on signs, nor beyond 1e-13 on
  order; for two equal weights it is `slerp` at one half.
- **Domain:** at least one positive weight, and a largest eigenvalue separated from the next by 1 percent.
  Nearer a tie the average is ill-conditioned, and at a tie it is not unique.
- **Contract:** conditional: within 8e-15 rad of the eigenvector of `SymmetricEigen`; 4.2e-7 against the f32
  `slerp`.
- **Level:** Tested (1,500 sets of 2 to 10 rotations per width)
- **Check:** `checkRotMean64`, `checkRotMean32`.

### NUM-SPRING-001 — one step of a spring is any number of smaller steps

- **Statement:** `step(s, g, h, dt)` solves `x'' = -2 w x' - w² (x - g)`, `w = 1.678346990016661 / h`; one step
  equals 1,000 steps of `dt / 1000`; half the distance is left after `h` from rest, without overshoot. `decay`
  likewise for the first order.
- **Domain:** `dt >= 0`. A half-life that is not positive arrives at once; `dt <= 0` moves nothing.
- **Contract:** bounded error: against the equation (Runge-Kutta, 4,000 steps) 5.4e-15 (f64), 1.1e-7 (f32); one
  step against 1,000: 1.3e-13 and 7.6e-5, the rounding of a thousand steps; `decay` 3.9e-14 and 3.3e-5.
- **Level:** Tested (60 random springs per width, positions within 1, speeds within 4)
- **Check:** `checkSpring64`, `checkSpring32`.

### NUM-SPRING-002 — vectors and rows are the scalar spring

- **Statement:** `step2` and `step3` give `step` on each component, and `applyRow` gives `apply` on each entry,
  within rounding; `applyRow` touches nothing past `n`. The bits are not promised: on a target with fused
  products the compiler may fuse one form and not the other.
- **Domain:** rows: f32, arrays of `n` or more (otherwise nothing is done).
- **Contract:** vectors within 8 epsilons of the sum of the sizes of the terms (`|target| + |ee e| + |ev v|` for
  the value, `|ve e| + |vv v|` for the velocity); rows within 1.5e-6 on `x` and 4e-6 on `v` for values within 3.
- **Level:** Tested
- **Check:** `checkSpring64`, `checkSpring32`.

### NUM-SPRING-003 — the spring of a rotation does not depend on the step either

- **Statement:** one `stepRotation` equals 100 smaller ones even when the spin is not about the axis of the
  offset; about one axis it is the scalar spring; the velocity returned is the derivative of the orientation.
- **Domain:** an offset under half a turn during the step.
- **Contract:** bounded error: 4.2e-14 (f64), 2e-6 (f32) per component; 1.4e-15 and 7.2e-7 against the scalar
  spring; the velocity within 1.8e-9 of a difference quotient (f64).
- **Level:** Tested (400 random states per width)
- **Check:** `checkSpringRotation64`, `checkSpringRotation32`.

### GEO-TWOBONE-001 — the two segments keep their length and meet the target

- **Statement:** `|mid - root| = l1`, `|end - mid| = l2`, `end = target` when `|l1 - l2| <= |target - root| <=
  l1 + l2`; the middle joint is in the half plane of the pole; out of reach the limb is straight.
- **Domain:** positive lengths. Degenerate targets and poles give finite limbs.
- **Contract:** bounded error, relative to `l1 + l2`: lengths 3.9e-15 (f64), 2.4e-6 (f32) for lengths up to 30
  to 1; the target 3.1e-16 and 1.8e-7; the plane 3.5e-15 and 2.6e-6.
- **Level:** Empirical (40,000 random limbs per width)
- **Check:** `checkTwoBone64`, `checkTwoBone32`.

### GEO-TWOBONE-002 — the soft reach has no kink

- **Statement:** `softDistance` is the distance below `(l1 + l2)(1 - softness)`, continuous in value and slope
  there, increasing, and never above the reach.
- **Domain:** `0 <= softness < 1`.
- **Contract:** bounded error: 16 epsilons against the closed form.
- **Level:** Tested (4,000 distances at a softness of 0.1)
- **Check:** `checkTwoBoneSoft64`, `checkTwoBoneSoft32`.

### GEO-FABRIK-001 — the chain keeps its lengths, its root, and usually arrives

- **Statement:** after `solve` every segment has its length, `pts[0]` its bits, and `error` is the distance to
  the target; a target out of reach leaves the chain straight, and no rounds (`maxIterations` of 0 or less) leave
  one within reach untouched.
- **Domain:** `n >= 2`, positive lengths.
- **Contract:** lengths within 3.4e-15 (f64), 1.5e-6 (f32) relative. Convergence is **not** guaranteed: of 3,429
  random chains of 4 to 20 points with the target at 0.35 to 0.9 of their length, one in ten straight along the
  line to it, 3,421 came within 1e-4 of the length in 64 rounds (2.9 on average); 8 did not.
- **Level:** Empirical (4,000 random chains per width)
- **Check:** `checkFabrik64`, `checkFabrik32`.

### CURVE-ARC-001 — the length of a path

- **Statement:** `length` and `lengthAt` are the integral of the speed.
- **Domain:** cubic Bézier pieces; how close the speed comes to zero sets the error.
- **Contract:** bounded error, relative: 1.8e-15 (f64) on parabolas, whose length is closed; 2.3e-13 (f64),
  1.7e-7 (f32) on paths whose slowest speed is over a fifth of the fastest; 1.4e-5 on paths with a near-cusp;
  1.9e-4 on a true cusp, both widths.
- **Level:** Empirical (60 parabolas, 40 random paths against extrapolated chord sums, one cusp with a closed
  length)
- **Check:** `checkPathLength64`, `checkPathLength32`.

### CURVE-ARC-002 — a distance back to a parameter

- **Statement:** `lengthAt(parameterAt(s)) = s`, clamped to the path; points at equal distances are equally
  spaced.
- **Domain:** as above. The spacing is that of `lengthAt`: near a cusp a step of 0.01 was up to 0.4 percent
  short.
- **Contract:** bounded error: 3.3e-16 (f64), 1.8e-7 (f32) of the length; spacing within 2.1e-5 and 2.9e-4 on
  paths without a near-cusp.
- **Level:** Tested (8,000 distances per width)
- **Check:** `checkPathLength64`, `checkPathLength32`.

### CURVE-ARC-003 — the nearest point of a path

- **Statement:** `nearest(p)` is as near as the best of 20,001 samples.
- **Domain:** two minima closer than a sixteenth of a piece may be taken for one.
- **Contract:** excess over the samples 0 (f64), 1.3e-7 of the length (f32); none of 200 searches picked a wrong
  minimum.
- **Level:** Empirical (200 random points and paths per width)
- **Check:** `checkPathNearest64`, `checkPathNearest32`.

### CURVE-ARC-004 — the frame does not twist

- **Statement:** `frameAt` is the start normal carried without rotation about the tangent; it is orthonormal and
  right-handed, and a planar path keeps the normal of its plane through inflections.
- **Domain:** paths without a cusp.
- **Contract:** bounded error: 2e-4 rad per piece against a transport in 5,000 steps per piece (both widths: it
  is the method's error at eight cells); orthonormal within 3.4e-16 and 1.6e-7.
- **Level:** Empirical (30 random paths per width)
- **Check:** `checkPathFrame64`, `checkPathFrame32`.

### CURVE-KEY-001 — the hint changes the time, not the answer

- **Statement:** `segment` and `segmentFrom` return the largest `k <= n - 2` with `times[k] <= t`, `0` before
  the first key, for any hint; `fraction` is in `[0, 1]`.
- **Domain:** sorted times, repeats allowed.
- **Contract:** exact.
- **Level:** Tested (400 searches in each of 40 tracks of 0 to 39 keys against a linear scan)
- **Check:** `checkKeySearch64`, `checkKeySearch32`.
