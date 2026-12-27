# Properties — projections, unprojection, shadow-map fit and light fall-off

The projections with depth 0 to 1 and y down (`perspectiveZoFlipY`, `perspectiveReverseZInfinite`, `orthographicZoFlipY`), the unprojection of a
point, the ray through a pixel, the corners of a frustum, the shadow-map fit, and the light fall-off functions `Light32` / `Light64`.
Format: [README](README.md).

Checks are in `tests/src/projection/projection32_suite.axle` and its hand-kept twin `projection64_suite.axle`, so each is checked in both
widths; a check name below is the f32 function, and its f64 twin ends in `64`. The conventions are those of
[ADR 0001](../decisions/0001-math-conventions.md), with the Vulkan clip space spelled out: depth runs 0…1, and `y` grows
downward in the `…FlipY` forms (the OpenGL forms keep it growing upward).

---

### MAT-VK-001 — `perspectiveZoFlipY` is the OpenGL projection with the usual Vulkan fix applied

- **Statement:** For random field of view, aspect, near and far, `{y: -1, z: (z + w) / 2} * perspective(…)` equals `perspectiveZoFlipY(…)`
  within 128 epsilons of the scale; `perspectiveZoFlipY` is `perspectiveZo` with its second row negated, exactly;
  `flippedY` applied twice is the identity; a point at the near plane has depth 0 and one at the far plane depth 1; its `y` is minus that of
  `perspectiveZo`, its `x` the same; `orthographicZoFlipY` is `orthographicZo` with the second row negated, and maps the box corner `(right, top, -far)`
  to `(1, -1, 1)`; `m32` is `-1`.
- **Contract:** Exact against `perspectiveZo`; 128 epsilons against the product with the fix (the product rounds twice).
- **Level:** Tested, and Derived: `0.5 (f + n)/(n - f) z + n f/(n - f) - 0.5 z` is `f/(n - f) z + n f/(n - f)`.
- **Check:** `checkVkMatrices32`.

### MAT-VK-002 — Reverse-Z with an infinite far plane maps distance `d` to depth `near / d`

- **Statement:** The near plane maps to depth 1, a point at ten times the near distance to 0.1, at a thousand times to 0.001, and the depths
  decrease with distance and stay positive; `perspectiveReverseZInfiniteFlipY` has the opposite `y` and the same depth; the `w` of the clip
  position stays positive for points in front. The depth is within `1e-4` absolute.
- **Contract:** `1e-4` absolute (f32 `near / d` with `d / near` up to a thousand).
- **Level:** Derived (`z_clip = near`, `w_clip = -z` for the matrix with `m22 = 0`, `m23 = near`) and Tested.
- **Check:** `checkVkMatrices32`.

### MAT-VK-003 — `unprojectPoint` undoes the projection

- **Statement:** For random cameras and points in front of them, `unprojectPoint(project(p), inverse(viewProj))` is `p` within the tolerance of a
  128-epsilon product of the scale, for the Vulkan matrix and for the reverse-Z infinite one.
- **Contract:** Approximate (an inverse and two products).
- **Level:** Tested
- **Check:** `checkVkUnproject32`.

### MAT-VK-004 — `orthoFitToFrustum` holds every point, and snapping is stable in the world

- **Statement:** For the eight corners of a camera frustum, points that slide by a fraction of a texel from round to round, and random light directions, every point lands inside the clip box (`x`, `y` within 1 and `z`
  within 0…1, with `1e-6` of slack) with no snapping and with maps of 7, 64, 512 and 1024 texels; with no snapping the box is touched on `x`; a vertical
  light fits; while the points slide by `1e-4` per step (twenty steps, far less than a texel) the clip position of a **fixed world point** moves at most twice with a 1024-texel
  map (a jump when a texel boundary is crossed) and at every step (at least 15 of 20) with no snapping; no points, a zero or non-finite direction, or a non-finite point give `null`; a single point is held.
- **Contract:** `1e-6` containment slack (the sides are never moved inward); the grid is the smallest power of two not below `longest side / size`, fixed in light space at the world origin, and widens each side by less than one texel.
- **Level:** Tested
- **Check:** `checkOrthoFit32`.

### MAT-VK-005 — The checked projections refuse what describes no volume

- **Statement:** `perspectiveZoFlipYChecked`, `perspectiveReverseZInfiniteChecked`, `perspectiveReverseZInfiniteFlipYChecked` and
  `orthographicZoFlipYChecked` answer `null` for a field of view outside `(0, PI)`, a non-positive aspect or near, a far not beyond the near, an empty
  box and any non-finite number, and a matrix otherwise.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVkChecked32`.

### GEO-PIXEL-001 — The ray through a pixel passes through the point that projects there

- **Statement:** For 40 random world points, the pixel a point projects to (y-down Zo, y-up OpenGL, and y-down reverse-Z with the depths 1 and 0.01 given)
  gives a ray whose line passes within `1e-3` of the point (the reverse-Z rays with depths (1, 0.01) and, for the infinite projection, (1, 0), whose far end is at infinity: the direction is then finite, unit and still passes through the point); the direction is a unit vector; the centre pixel of a camera on the `z` axis
  has the origin on the axis one near-distance in front of the eye and the direction `-z`.
- **Contract:** `1e-3` absolute at a scale of ten.
- **Level:** Tested
- **Check:** `checkRayPixel32`.

### GEO-FRUSTUM-010 — `corners` returns the eight corners of the clip box, near four then far four

- **Statement:** Each corner projects to a clip-box corner (`|x| = |y| = 1`, depth 0 or 1; −1 or 1 for OpenGL's range) within `1e-3`; the first four are at view
  distance `near` and the last four at `far`; the first corner is the clip `(-1, -1)` one, the third `(+1, +1)`; the centroid is inside `fromViewProjectionZo`.
- **Contract:** `1e-3` of the scale.
- **Level:** Tested
- **Check:** `checkFrustumCorners32`.

### NUM-LIGHT-001 — `attenuationSmooth` is 1 at the light, 0 at the range, and falls monotonically

- **Statement:** `1` at `d = 0`; `0` at `range` and beyond; `0.25` at half the range (2 ulp); `0` for a non-positive range; non-increasing over a grid and
  always within `[0, 1]`.
- **Contract:** Exact at the ends, 2 ulp inside.
- **Level:** Tested
- **Check:** `checkLight32`.

### NUM-LIGHT-002 — `inverseSquare` is windowed to 0 at the range and follows the inverse square near the light

- **Statement:** `1` at `d = 0`; `0` at `range` and beyond; `0` for a non-positive range; `1 / (d² + 1)` within `0.1 %` at `d = 0.5` with a range of a thousand;
  non-increasing over a grid and within `[0, 1]`.
- **Contract:** Exact at the ends, `0.1 %` near the light.
- **Level:** Tested
- **Check:** `checkLight32`.

### NUM-LIGHT-003 — A cone factor is 1 inside the inner angle, 0 outside the outer, smooth between

- **Statement:** For inner 0.3 and outer 0.6 radians: `1` on the axis and at the inner angle (1e-5), `0` at the outer angle, at a right angle and behind;
  `0.5` at the midpoint of the two cosines (1e-4); non-increasing as the angle grows; an inner angle not smaller than the outer gives a hard edge with a finite `invDelta`.
- **Contract:** Exact at 0 and on the axis; `1e-5` at the inner angle; `1e-4` at the midpoint.
- **Level:** Tested
- **Check:** `checkLight32`.

### MAT-PROJ-005 — `perspectiveGl` and `orthographicGl` are the unsuffixed matrices

- **Statement:** Equal to `perspective` and `orthographic`: the suffix names the clip space (OpenGL, depth -1…1).
- **Domain:** as those.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNamesAndDefaults` in `tests/src/geometry/contracts_suite.axle`.
