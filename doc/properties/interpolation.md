# Properties — interpolation

The curves (`Curve32`, `Curve3f`), angle arithmetic (`Angle32`) and easing functions (`Easing32`), with their generated
f64 twins. Format and checker: [README](README.md).

Checks are in `tests/src/interpolation/interpolation32_suite.axle` and its generated twin
`interpolation64_suite.axle`, so each is checked in both widths; a check name below is the f32 function, and its f64
twin ends in `64`.

---

### CURVE-HERMITE-001 — A Hermite curve passes through its endpoints

- **Statement:** `hermite(p0, m0, p1, m1, 0) = p0` exactly; at 1 it is `p1` to rounding.
- **Contract:** Exact at 0 (Horner form: every other term has a factor `t`); approximate at 1.
- **Level:** Derived (the Hermite basis is 1 at 0 for `p0` and 1 at 1 for `p1`) and Tested
- **Check:** `checkHermite32`.

### CURVE-HERMITE-002 — The derivative at the ends is the requested tangent

- **Statement:** `hermiteDerivative(…, 0) = m0` and `(…, 1) = m1` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkHermite32`.

### CURVE-HERMITE-003 — `hermiteDerivative` is the slope of `hermite`

- **Statement:** A centred difference with step 1e-3 agrees to 0.05, which is its truncation error for tangents and values up to 10.
- **Contract:** Approximate; bound set by the finite difference, not the function.
- **Level:** Tested
- **Check:** `checkHermite32`.

### CURVE-HERMITE-004 — A cubic is reproduced

- **Statement:** The Hermite curve through a cubic's endpoint values and slopes equals the cubic within 16 ulp.
- **Contract:** Error 16 ulp.
- **Level:** Derived (a cubic is determined by two values and two slopes) and Tested
- **Check:** `checkHermite32`.

### CURVE-CATMULL-001 — A Catmull-Rom segment passes through its middle two points

- **Statement:** At `t = 0` it is `p1`, at `t = 1` it is `p2`, to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkCatmullRom32`.

### CURVE-CATMULL-002 — A Catmull-Rom segment is a Hermite segment with central-difference tangents

- **Statement:** `catmullRom(p0, p1, p2, p3, t)` equals `hermite(p1, (p2-p0)/2, p2, (p3-p1)/2, t)` to rounding. This joins two independent routes to the same answer.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkCatmullRom32`.

### CURVE-CATMULL-003 — Evenly spaced collinear points give the line

- **Statement:** `catmullRom(0, 1, 2, 3, 0.3) = 1.3` within 4 ulp.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkCatmullRom32`.

### CURVE-BEZIER-001 — A Bézier curve is exact at both ends

- **Statement:** `bezier(a, …, 0) = a` and `bezier(…, d, 1) = d`, bit for bit, quadratic and cubic.
- **Contract:** Exact: de Casteljau on `lerp`, which is exact at both ends (`SCAL-LERP-001`).
- **Level:** Tested
- **Check:** `checkBezier32`.

### CURVE-BEZIER-002 — A Bézier curve stays in the hull of its control values

- **Statement:** For `t` in `[0, 1]`, within a short expression's rounding of `[min, max]` of the controls.
- **Contract:** Approximate.
- **Level:** Derived (every de Casteljau step is a convex combination) and Tested
- **Check:** `checkBezier32`.

### CURVE-BEZIER-003 — Degree elevation preserves the curve

- **Statement:** A quadratic equals the cubic with controls `a`, `a + 2(b-a)/3`, `c + 2(b-c)/3`, `c`.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkBezier32`.

### CURVE-BEZIER-004 — `bezierCubicDerivative` is the slope of `bezierCubic`

- **Statement:** A centred difference with step 1e-3 agrees to 0.05.
- **Contract:** Approximate; bound set by the finite difference.
- **Level:** Tested
- **Check:** `checkBezier32`.

### CURVE-BEZIER-005 — Reversing the control points reverses the curve

- **Statement:** `bezier(a, b, c, d, t)` is `bezier(d, c, b, a, 1 - t)` to rounding.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkBezier32`.

### CURVE-BEZIER-006 — Evenly spaced collinear controls give the line

- **Statement:** `bezierCubic(0, 1, 2, 3, 0.3) = 0.9` within 4 ulp.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkBezier32`.

### CURVE3-001 — A curve in space is the scalar curve on each coordinate

- **Statement:** Each function of `Curve3f` returns the components of the same-named `Curve32` function applied to the components, bit for bit.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCurve3f`.

### CURVE3-002 — Spatial Bézier curves are exact at both ends

- **Statement:** Per coordinate.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCurve3f`.

### CURVE3-003 — Spatial quadratic Bézier and Hermite derivative sanity

- **Statement:** A quadratic at the middle is finite; the Hermite derivative at 0 is the first tangent.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkCurve3f`.

### ANGLE-WRAP-001 — `wrap` maps into `(-PI, PI]`

- **Statement:** `wrap(PI) = PI`, `wrap(-PI) = PI`, `wrap(0) = 0`, `wrap(TAU + 0.5) = 0.5` and `wrap(-TAU - 0.5) = -0.5` to a few ulp.
- **Contract:** Exact at the half turn; error 4 ulp for the rest.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-WRAP-002 — `wrap` of a NaN or an infinity is not a number

- **Contract:** As ADR 0002.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-WRAP-003 — `wrapPositive` maps into `[0, TAU)`

- **Statement:** `wrapPositive(0) = 0`, `wrapPositive(-0.5) = TAU - 0.5`.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-WRAP-004 — `wrap` is in range for any angle

- **Statement:** For random angles in `[-100, 100]`, `-PI < wrap(a) <= PI`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-WRAP-005 — `wrap` is the same direction

- **Statement:** `sin` and `cos` of `wrap(a)` and `a` agree to 8 short-expression tolerances.
- **Contract:** Approximate: the reduction is exact for the float `TAU`, which is not 2π.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-WRAP-006 — `wrapPositive` is in range

- **Statement:** `0 <= wrapPositive(a) < TAU`, strictly: a tiny negative angle whose exact result would round to `TAU` is held just inside (`ANGLE-EDGE-001`).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-DELTA-001 — `delta` is a signed angle of at most a half turn

- **Statement:** In `(-PI, PI]`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-DELTA-002 — `delta` is antisymmetric

- **Statement:** `delta(b, a) = -delta(a, b)`, except at the half turn where both are `PI`.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-DELTA-003 — `a + delta(a, b)` is `b` modulo a turn

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-DELTA-004 — 350° to 10° is +20°

- **Statement:** `delta(350°, 10°) = 20°` and `delta(10°, 350°) = -20°`, within 64 ulp.
- **Contract:** Error 64 ulp: the inputs are rounded angles in radians.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-LERP-001 — `lerp` hits both ends modulo a turn

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-LERP-002 — `lerp` stays on the short arc

- **Statement:** The signed distance from the start to the result is `t` of `delta`.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-LERP-003 — `lerp(350°, 10°, 0.5)` is 0°

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-MOVE-001 — `moveToward` steps by at most the step and arrives

- **Contract:** Error 1 ulp.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### ANGLE-MOVE-002 — `moveToward` takes the short arc across the wrap

- **Statement:** From 350° toward 10° by 5° is 355°.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkAngleWrap32`.

### EASE-ENDS-001 — Every easing function is exactly 0 at 0 and exactly 1 at 1

- **Statement:** All 26 functions, bit for bit.
- **Contract:** Exact: the families whose formulas only approach the ends return them by a special case on equality.
- **Level:** Tested
- **Check:** `checkEasingEnds32`.

### EASE-REFLECT-001 — The `Out` form is the reflection of the `In` form

- **Statement:** `out(t) = 1 - in(1 - t)` for the quad, cubic, quart, sine, circ, back and bounce families, within a few short-expression tolerances. The elastic family is excluded: its published `Out` is not the reflection of its published `In`.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkEasingShape32`.

### EASE-SYMMETRY-001 — The `InOut` form is symmetric about the middle

- **Statement:** `f(t) + f(1 - t) = 1` for the quad, cubic, quart, sine, circ, expo and back families.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkEasingShape32`.

### EASE-RANGE-001 — `bounceOut` stays in `[0, 1]`

- **Statement:** On a 400-step sweep.
- **Contract:** Within a short-expression tolerance of 1.
- **Level:** Tested
- **Check:** `checkEasingShape32`.

### EASE-MONOTONE-001 — The `InOut` quad, sine, expo, circ and cubic functions never decrease on [0, 1]

- **Statement:** On a 400-step sweep.
- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkEasingShape32`.

### EASE-MID-001 — Midpoint values

- **Statement:** `quadIn(0.5) = 0.25`, `quadOut(0.5) = 0.75`, `quadInOut(0.5) = 0.5`, `cubicOut(0.5) = 0.875`, `cubicIn(0.5) = 0.125`, `sineInOut(0.5)` and `expoInOut(0.5)` are 0.5 within 1 ulp.
- **Contract:** Exact for the polynomials.
- **Level:** Tested
- **Check:** `checkEasingShape32`.

### EASE-BACK-001 — The back and elastic families overshoot

- **Statement:** `backIn(0.25) < 0`, `backOut(0.75) > 1`, `elasticOut(0.15) > 1`.
- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkEasingShape32`.

### EASE-UNCLAMPED-001 — An easing function is not clamped

- **Statement:** `quadIn(2) = 4` and `quadIn(-1) = 1`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkEasingShape32`.

### ANGLE-EDGE-001 — `wrapPositive` is in `[0, TAU)`

- **Statement:** For every input, including a tiny negative angle whose exact answer rounds to `TAU`, `wrapPositive` is at least zero and strictly below `TAU` (the underlying `floorMod` holds the endpoint just inside); `wrap` stays in `(-PI, PI]`.
- **Domain:** finite angles.
- **Contract:** Exact apart from the held endpoint.
- **Level:** Tested
- **Check:** `checkAngleEdges32, checkAngleEdges64`.
