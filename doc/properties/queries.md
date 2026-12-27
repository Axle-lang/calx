# Properties — round shapes, sweeps, height fields, dynamic boxes, hulls, polygons, grid ways

`Cone3f` / `Cone3d`, `Enclosing3f` / `Enclosing3d` (`src/geometry/shape/`), `RayRound3f` / `RayRound3d`, `RoundSweep3f` / `RoundSweep3d`, `Toi64`
(`src/geometry/query/`), `HeightPyramid` (`src/geometry/field/`), `DynamicTree`, `BoxGrid` (`src/geometry/spatial/`), `ConvexHull2f` / `ConvexHull2d`,
`ConvexHull3d` (`src/geometry/hull/`), `Triangulate2f` / `Triangulate2d`, `PolyClip3f` / `PolyClip3d` (`src/geometry/polygon/`), `FlowField`, `GridCover`
(`src/geometry/nav/`). Format: [README](README.md).

Checks are in `tests/src/geometry/`: `roundray_suite.axle`, `heightpyramid_suite.axle`, `dynamicboxes_suite.axle`, `hullshape_suite.axle`,
`polygoncut_suite.axle` and `gridway_suite.axle`. Each compares with a brute-force reference written in the suite, or with the definition of the
result. The measured numbers are the worst of the runs at `x86-64-v2` and `x86-64-v3`. *Gap* is the distance between the two surfaces at the touch
that was found, which is zero for an exact answer.

---

### GEO-CONE-001 — A cone contains the points between its apex and its base

- **Statement:** `contains` agrees with the signed distance to the base plane and to the side, but for points within 1e-5 of the surface; `volume` agrees with the share of random points inside; `boundingAabb` equals the box of the apex and of 720 points of the rim to 1e-4. A cone with no axis contains nothing.
- **Domain:** finite points, coordinates up to 4 in the test.
- **Contract:** Rounded.
- **Level:** Tested (200 cones, 2,000 points each)
- **Check:** `coneShape`.

### GEO-RAYROUND-001 — A ray against a capsule or a cylinder finds the first point of the solid

- **Statement:** Hit or miss agrees with the least gap along the ray, found by a ternary search in f64, unless that is within the tolerance of zero. The point found has a gap of at most 7.9e-6 (f32) and 1.9e-14 (f64) with origins within 20 of the centre, 5.2e-3 and 1.1e-11 with origins up to 10,000 away on each axis. The hit is the entry, not the exit; the normal is a unit vector that opens the gap at speed 1.
- **Domain:** finite rays of any non-zero length; radius not negative. An origin inside gives `t = 0` and the normal `-direction`; a zero or NaN direction, a negative radius and a solid behind give `null`.
- **Contract:** Rounded, closed solids.
- **Level:** Tested (50,000 rays in each width, one in four parallel to an axis of the space or of the solid)
- **Check:** `roundRays`, `roundRaySpecials`.

### GEO-RAYROUND-002 — A ray against a cone finds the first point of the solid

- **Statement:** As GEO-RAYROUND-001, with a gap of at most 1.2e-5 (f32) and 1.8e-14 (f64) near, 3.7e-3 and 9.6e-12 far. The other nappe of the infinite cone is never hit. At the apex the normal is the direction from the base to the apex.
- **Domain:** as GEO-RAYROUND-001; a cone with no axis is a miss.
- **Contract:** Rounded, closed solids.
- **Level:** Tested (25,000 rays in each width)
- **Check:** `roundRays`, `roundRaySpecials`.

### GEO-ROUNDSWEEP-001 — A ball or a capsule against a half-space

- **Statement:** The first touch agrees with the bisection of the gap: at most 2.1e-6 (f32) and 2.3e-15 (f64) of gap left. The point given is on the plane, at the radius from the axis.
- **Domain:** finite inputs of about 10; a unit normal; radius not negative.
- **Contract:** Rounded. An overlap at the start gives `t = 0`.
- **Level:** Tested (3,000 sweeps in each width)
- **Check:** `roundSweeps`.

### GEO-ROUNDSWEEP-002 — A ball or a capsule against a triangle

- **Statement:** The first touch agrees with a bisection on the distance from the axis to the triangle (a nested ternary search in f64): at most 1.7e-6 (f32) and 3.2e-15 (f64) of gap left. The normal opens the gap at speed 1, and the point is on the triangle at the radius from the axis. With a radius of zero the ball gives the hit of `rayTriangle`.
- **Domain:** as GEO-ROUNDSWEEP-001; both sides of the triangle; motions and axes with zero components included.
- **Contract:** Rounded.
- **Level:** Tested (3,000 sweeps in each width, 2,000 points)
- **Check:** `roundSweeps`, `roundSweepSpecials`.

### GEO-ROUNDSWEEP-003 — A ball or a capsule against a box

- **Statement:** As GEO-ROUNDSWEEP-002 with the distance to a solid box: at most 1.3e-6 (f32) and 2.1e-15 (f64) of gap left. Axis-aligned capsules, motions along an axis, flat boxes, and boxes that are a segment or a point are covered. `segmentAabb` is within 2e-6 of a ternary search.
- **Domain:** as GEO-ROUNDSWEEP-001; an empty box is a miss.
- **Contract:** Rounded.
- **Level:** Tested (3,000 sweeps in each width, 1,500 segments)
- **Check:** `roundSweeps`, `roundSweepSpecials`.

### GEO-TOI-001 — Conservative advancement stops before the first contact and never passes it

- **Statement:** For a rod that turns onto a floor, the time found is not after the exact one (an arcsine), and the gap there is at most the tolerance; with a tolerance of 1e-9 the angle is at most 5.9e-9 short and 84 distances were asked at most. A ball of radius 0.001 at 1,000 units a second stops at a wall of no thickness.
- **Domain:** a true bound on the speed at which the gap shrinks; `tolerance > 0`.
- **Contract:** Conservative.
- **Level:** Derived (a step is never longer than `gap / speed`) and Tested (2,000 rods)
- **Check:** `advancement`.

### GEO-TOI-002 — A search that did not finish says so

- **Statement:** When the steps run out, `finished` is false and `t` is a time before the contact; a NaN gap ends the search unfinished; a speed of zero looks at the start only; shapes that touch at the start answer `t0`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `advancement`.

### GEO-TOI-003 — Two convex solids in rigid motion

- **Statement:** With `ConvexMotion3d` the time found for a capsule that turns onto a box is not after the exact one (an arcsine), and for random solids that turn and meet the gap is positive at every one of 40 earlier times; `speedBound` is never beaten by the gap's change between two times.
- **Domain:** constant velocities and angular velocities about the centres; a tolerance of 1e-9 (cores with corners) or 1e-5 (any kind) was tested.
- **Contract:** Conservative: the gap is the proven lower bound `ConvexGap3d.atLeast`. The angle is at most 2.7e-9 short for a tolerance of 1e-9; over 151 contacts of boxes, cylinders, cones, capsules and hulls the distance left is at most 1e-5, the tolerance.
- **Level:** Tested
- **Check:** `checkConvexMotion` in `convexquery_suite.axle`.

### GEO-HEIGHT-001 — The pyramid follows its samples

- **Statement:** After `setSample` on any sample, the borders included, every ray still finds what a walk of all triangles finds. A field with fewer than two samples on a side has no surface.
- **Contract:** Exact.
- **Level:** Tested (30 fields changed 40 times each, 500 rays a field)
- **Check:** `runHeightPyramid`, `heightSpecials`.

### GEO-HEIGHT-002 — A ray finds the first triangle it crosses

- **Statement:** The hit is the first over all triangles, tried one by one with their own plane arithmetic: at most 1.3e-13 apart. Rays from above and below, vertical, along the grid lines, along the diagonals and through samples. Where growing or shrinking the triangles by 1e-9 changes the reference, the answer is one of the two or between them. The normal is a unit vector against the ray and equals the slope of `heightAt`; the height at the hit equals the ray's to 9.9e-14.
- **Domain:** finite rays; fields of up to 25 x 25 samples, cells of 0.3 to 3, within 50 of the origin in the test.
- **Contract:** Rounded.
- **Level:** Tested (30,000 rays)
- **Check:** `runHeightPyramid`, `heightSpecials`.

### GEO-HEIGHT-003 — No ray passes between two triangles

- **Statement:** Rays aimed at samples and at points of the grid lines of a rough 256 x 256 field, from above it to below it, all hit. They look into 2.1 cells on average and 8 at most; a ray above the highest sample looks into none.
- **Contract:** Exact.
- **Level:** Tested (100,000 rays)
- **Check:** `heightCracks`.
