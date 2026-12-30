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

### GEO-DYNTREE-001 — The tree answers what a list of its boxes answers

- **Statement:** Through 12,000 random insertions, removals and moves, `query` gives each live box that overlaps, once; with a margin of 0 it gives nothing else, and with a margin only boxes whose fat box overlaps. `move` changes the tree exactly when the box leaves its fat box. Emptied, the tree is as new.
- **Domain:** finite, non-empty boxes; others are refused.
- **Contract:** Exact (on the fat boxes).
- **Level:** Tested (3 sequences, 600 queries each)
- **Check:** `treeAgainstList`, `treeSpecials`.

### GEO-DYNTREE-002 — The tree is balanced after every operation

- **Statement:** The two sides of a node differ by at most one level, every box contains its children's, and the depth is at most `1.4405 log2(n + 2)`; 5,001 boxes, 5,000 of them given in sorted order, are at most 17 deep.
- **Contract:** Exact.
- **Level:** Derived (AVL: a leaf is hung beside a node of height 0 or 1 only, so one rotation is enough) and Tested (every 100 operations)
- **Check:** `treeAgainstList`, `treeSpecials`.

### GEO-DYNTREE-003 — Rays, and the order of the answers

- **Statement:** `queryRay` gives the boxes that `Intersect3f::rayAabb` meets within `maxT`, one by one. Two trees given the same operations answer in the same order, whatever room they started with.
- **Contract:** Exact, Deterministic.
- **Level:** Tested (1,800 rays)
- **Check:** `treeAgainstList`, `treeSpecials`.

### GEO-BOXGRID-001 — The grid answers each overlapping box once

- **Statement:** For boxes from less than a cell to 60 cells wide, on cell borders, near the origin and five million cells away (where keys fold), `query` gives exactly the boxes of the list that overlap, once each, for queries from a point to the whole world. An array too short gets the first answers and the full count is returned.
- **Domain:** finite, non-empty boxes; others are refused.
- **Contract:** Exact.
- **Level:** Tested (12 grids, 300 queries each)
- **Check:** `gridAgainstList`.

### GEO-BOXGRID-002 — The order of the answers is fixed

- **Statement:** Large boxes in the order of insertion, then cell by cell (z, y, x upward) with the last inserted first; the same query gives the same list.
- **Contract:** Deterministic.
- **Level:** Tested
- **Check:** `gridAgainstList`.

### GEO-HULL2-001 — The plane hull is convex, contains every point and keeps only corners

- **Statement:** Every point is on or left of every edge, and every corner turns strictly left, by exact signs: for random points, a small lattice with repeated points, points within an ulp of a line, and points near a circle. The f32 form gives the corners of the f64 form on the same points.
- **Domain:** that of `Predicate64::orient2d`.
- **Contract:** Exact.
- **Level:** Tested (300 sets of up to 120 points)
- **Check:** `hulls2`.

### GEO-HULL3-001 — The space hull is closed, convex, contains every point and keeps only corners

- **Statement:** No point is outside a face, each directed edge has its reverse once, and faces and corners satisfy Euler's formula, by exact signs: for random and spherical clouds, coarse lattices, points within rounding of a plane, points in the faces of a cube, prisms with many points in each end, a cloud 1e-7 wide at distance 1, and repeated points. No corner is in the hull of the others. Points in one plane give no face.
- **Domain:** that of `Predicate64::orient3d`.
- **Contract:** Exact.
- **Level:** Tested (160 sets of up to 73 points, a 5 x 5 x 5 lattice, 1,500 points on a sphere)
- **Check:** `hulls3`.

### GEO-HULL3-002 — Volume, area and containment of the hull

- **Statement:** The 5 x 5 x 5 lattice has a volume of 64 and an area of 96 exactly; the unit corner tetrahedron 1/6 to 1e-16; a turned and reordered copy of a cloud the same volume to 1e-12. `contains` is true for the points of the set and false far away.
- **Contract:** Rounded for the measures, Exact for `contains`.
- **Level:** Tested
- **Check:** `hulls3`.

### GEO-ENCLOSE-001 — `ofPoints` is the smallest sphere

- **Statement:** The radius exceeds the smallest over the spheres of all pairs, triples and quadruples by at most 8.9e-16 (f64) and 1.1e-7 (f32), relatively. On 20,004 points whose smallest sphere is known the radius and the centre are right to 1e-14 and 1e-13. On 3,000 points on a unit sphere, the hard case, the radius is 1 to 6.7e-16. Every point is inside to one rounding.
- **Domain:** finite points whose squared distances do not overflow. No point gives a radius of -1.
- **Contract:** Rounded.
- **Level:** Tested (500 small sets, 20 large, 60 near-degenerate)
- **Check:** `spheres`.

### GEO-ENCLOSE-002 — `ofPointsFast` contains the points

- **Statement:** Every point is inside to one rounding, and the radius was at most 1.205 times the smallest.
- **Contract:** Conservative.
- **Level:** Tested for the containment, Empirical for the ratio (500 small sets)
- **Check:** `spheres`.

### GEO-ENCLOSE-003 — Spheres around spheres

- **Statement:** `ofTwo` has the smallest radius, half of the largest extent, to 4e-15, and leaves at most 1.8e-15 of either outside. `ofSpheresApprox` contains all its spheres; its radius was at most 1.22 times that of the smallest sphere of 200 points on each. Empty spheres add nothing.
- **Domain:** centres and radii up to 4 in the test.
- **Contract:** Rounded; Conservative for `ofSpheresApprox`.
- **Level:** Tested (3,000 pairs, 300 sets), Empirical for the ratio
- **Check:** `spheresOfSpheres`.

### GEO-TRIANGULATE-001 — A polygon with holes gives `n + 2 h - 2` triangles that turn left

- **Statement:** The count is that of Euler's formula, each triangle turns left by the exact sign, and the areas add up to the area of the polygon to 1e-11. For winding outlines, stars with up to nine holes, and outlines and holes with aligned vertices, given in either direction. The f32 form gives the same triangles on f32 points. Short arrays, fewer than three points and rings of fewer than three are refused with `-1`.
- **Domain:** simple rings that do not touch each other.
- **Contract:** Exact decisions.
- **Level:** Tested (500 polygons of 3 to 134 vertices)
- **Check:** `triangulations`.

### GEO-TRIANGULATE-002 — The triangles cover the polygon once

- **Statement:** A random point is in exactly one triangle when the crossing rule says it is in the polygon, and in none otherwise.
- **Contract:** Exact.
- **Level:** Tested (500 polygons, 60 points each)
- **Check:** `triangulations`.

### GEO-CLIP-001 — A cut by a plane keeps the inner part

- **Statement:** The parts on the two sides have area vectors that add up to the whole to 5.4e-15 (f64) and 2.9e-6 (f32); no vertex is past the plane by more than 1.4e-15 and 5.4e-7. The polygon walked the other way gives the same bits (the cut is `@float(strict)`). A polygon that touches the plane from inside is unchanged; short arrays are refused.
- **Domain:** convex polygons for the room of `n + 1`; coordinates up to 5 in the test.
- **Contract:** Rounded.
- **Level:** Tested (5,000 polygons, one in five cut through a vertex)
- **Check:** `clipping`.

### GEO-CLIP-002 — A cut by several planes

- **Statement:** A triangle cut by the six planes of a box has the share of its area that a lattice of 20,100 points on it has inside the box, to 0.012 (the resolution of the lattice), and stays in the box to 1e-13.
- **Contract:** Rounded.
- **Level:** Tested (100 triangles)
- **Check:** `clipping`.

### GEO-FLOW-001 — The field is the cost to the nearest goal

- **Statement:** The costs equal those of a relaxation in f64 to 2.9e-7, relatively, for one to four goals, uniform and random cell costs, four and eight directions; unreached cells are infinite. With one goal and costs of 1 they equal those of `AStar` on `GridGraph`. Goals outside the grid or on a wall are ignored.
- **Domain:** positive costs; grids up to 30 x 30 in the test.
- **Contract:** Rounded.
- **Level:** Tested (200 grids)
- **Check:** `flows`.

### GEO-FLOW-002 — The steps lead to a goal and cost what the field says

- **Statement:** From every reached cell, following `stepX` and `stepY` ends on a goal after no more steps than there are cells, and the costs paid add up to the cost of the field to 1e-5.
- **Contract:** Rounded.
- **Level:** Tested (200 grids, every cell)
- **Check:** `flows`.

### GEO-COVER-001 — Each open cell is in exactly one rectangle

- **Statement:** The rectangles hold every open cell once and no wall, and `rectAt` names the one that holds a cell.
- **Contract:** Exact.
- **Level:** Tested (250 grids up to 32 x 32, 58,076 open cells)
- **Check:** `covers`.

### GEO-COVER-002 — The doorways are the shared sides

- **Statement:** Each unit of a doorway lies between its two rectangles, and their lengths add up to the number of sides shared by cells of different rectangles.
- **Contract:** Exact.
- **Level:** Tested (250 grids)
- **Check:** `covers`.

### GEO-COVER-003 — A path over the rectangles is a path over the cells

- **Statement:** Two cells are joined in the graph when, and only when, they are joined by steps over open cells. `corridor` and `PortalPath2f::shortest` give a path that stays on open cells, sampled 400 times a segment, and is no longer than the way through the middles of the doorways, with and without an inset. It is the shortest in its corridor and not always the shortest of all.
- **Contract:** Exact for the reach, Rounded for the path.
- **Level:** Tested (4,374 paths)
- **Check:** `covers`.
