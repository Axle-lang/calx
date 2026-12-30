# Properties — geometry

Shapes (`Ray3f`, `Segment3f`, `Plane3f`, `Aabb2f`, `Aabb3f`, `Sphere3f`, `Capsule3f`, `Cylinder3f`, `Triangle2f`,
`Triangle3f`, `Obb3f`, `Frustumf`) and queries (`Nearest3f`, `Intersect3f`), with their hand-kept f64 twins. Format: [README](README.md).

Checks are in `tests/src/geometry/geometry32_suite.axle` and its hand-kept twin `geometry64_suite.axle`, so each is
checked in both widths; a check name below is the f32 function, and its f64 twin ends in `64`.

Every sheet states its degenerate cases, because that is where geometry code is wrong: touching counts as
intersecting (the shapes are *closed*), an empty box contains nothing, a ray along a face hits it, a parallel ray
misses a plane, a triangle with no area is missed. Two kinds of check recur and are worth naming. A check **against
sampling** compares a query with a brute-force march or grid over the shape, which has no cleverness to share a
mistake with the code under test. A check **against the definition** (the frustum against the clip volume) joins two
independent routes to the same answer.

---

### GEO-PLANE-001 — A plane from a point and a normal is normalised

- **Statement:** `fromPointNormal(p, n)` has the unit normal `n / |n|` and `d = n̂ · p`.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkPlane32`.

### GEO-PLANE-002 — The signed distance is positive on the normal's side

- **Statement:** `signedDistance` is `n · p - d`: 3 above, -3 below the plane `y = 2`; `flip` negates it.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkPlane32`.

### GEO-PLANE-003 — `closestPoint` is on the plane and as far as the distance says

- **Statement:** The projected point has distance zero to the plane, and is `|signedDistance|` from the query, to a short-expression tolerance (not to a relative one: a point nearly on the plane has a distance that is mostly rounding).
- **Contract:** Approximate; absolute tolerance.
- **Level:** Tested
- **Check:** `checkPlane32`.

### GEO-PLANE-004 — `side` classifies with a tolerance

- **Statement:** `1` beyond `+tolerance`, `-1` beyond `-tolerance`, `0` within it.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkPlane32`.

### GEO-PLANE-005 — No direction gives the zero normal

- **Statement:** `fromPointNormal` with a zero normal gives the zero normal and `d = 0`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkPlane32`.

### GEO-PLANE-006 — Counter-clockwise points see the normal toward them

- **Statement:** `fromThreePointsChecked(0, x, y)` has normal `+z`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkPlane32`.

### GEO-PLANE-007 — Collinear or coincident points have no plane

- **Statement:** `null`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkPlane32`.

### GEO-PLANE-008 — The plane through three points contains them

- **Statement:** Each of the three has distance zero to within a short-expression tolerance.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkPlane32`.

### GEO-AABB-001 — Measures of a box

- **Statement:** Volume, surface area, centre, extents, size, longest axis and corner enumeration on a known box.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-002 — A box is closed

- **Statement:** A point on a face or corner is inside; just beyond is outside.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-003 — Touching boxes intersect

- **Statement:** Boxes sharing a face intersect, symmetrically; a gap does not.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-004 — `intersection` is the shared box or `null`

- **Statement:** `null` when disjoint; for touching boxes a degenerate box at the shared face.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-005 — The empty box contains and intersects nothing

- **Statement:** `empty().isEmpty()`; it contains no point, intersects no box, has volume and surface area zero.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-006 — The empty box is the identity of union

- **Statement:** `empty.union(b) = b`; `fromPoints([])` is empty; any box contains the empty box; the empty box transforms to empty.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-007 — A NaN point is in no box

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-008 — Growing and shrinking

- **Statement:** `expandBy(1)` adds 2 to each size; `expandBy(-5)` of a small box is empty; `expandToInclude` reaches the point.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-009 — The nearest point and distance

- **Statement:** `closestPoint` clamps onto the box and is the point itself inside; `distanceSquaredTo` is 9 at 3 away and 0 inside.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-010 — A box from points contains them all

- **Statement:** For random point sets.
- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-011 — `transform` is the tight bound of the transformed corners

- **Statement:** Arvo's method equals the box of the eight transformed corners, to rounding, for random rotations, scales and translations.
- **Contract:** Approximate.
- **Level:** Derived (Arvo, 1990) and Tested
- **Check:** `checkAabb32`.

### GEO-AABB-012 — Union contains both; intersection is inside both

- **Statement:** And `intersection` is `null` exactly when `intersects` is false.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB-013 — The closest point is in the box and no sampled point is nearer

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkAabb32`.

### GEO-AABB2-001 — Measures of a rectangle

- **Statement:** Area, centre and size on a known rectangle.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb2f`.

### GEO-AABB2-002 — A rectangle is closed

- **Statement:** A point on a corner is inside; just beyond is outside.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb2f`.

### GEO-AABB2-003 — Touching rectangles intersect

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb2f`.

### GEO-AABB2-004 — The empty rectangle

- **Statement:** Contains nothing, area zero, identity of union.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb2f`.

### GEO-AABB2-005 — Nearest point and distance

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb2f`.

### GEO-AABB2-006 — A rectangle from points

- **Statement:** The smallest rectangle containing them; empty for no points.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb2f`.

### GEO-AABB2-007 — `intersection`, `expandBy` and `isFinite` of a rectangle, as the box has them

- **Statement:** `intersection` is the shared rectangle or `null`; `expandBy(m)` moves every side out by `m`; `isFinite` is false when a corner has a NaN.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAabb2f`.

### GEO-SPHERE-001 — A sphere is closed

- **Statement:** A point on the surface or at the centre is inside; just beyond is outside.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-SPHERE-002 — Signed distance

- **Statement:** Positive outside, negative inside.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-SPHERE-003 — Touching spheres intersect

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-SPHERE-004 — A sphere and a box

- **Statement:** Touching intersect; a gap does not.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-SPHERE-005 — A negative radius is empty

- **Statement:** It contains nothing and intersects nothing.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-SPHERE-006 — Volume and surface area

- **Statement:** `4/3 PI r³` and `4 PI r²` within 2 ulp.
- **Contract:** Error 2 ulp.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-SPHERE-007 — The bounding box of a sphere

- **Statement:** Centre plus and minus the radius.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-SPHERE-008 — The bounding sphere of a box contains its corners

- **Statement:** And the bounding sphere of the empty box is empty.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-SPHERE-009 — The nearest surface point

- **Statement:** Radially toward the query point; the point above the centre for a query at the centre.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-SPHERE-010 — A similarity transform moves and scales the sphere exactly

- **Statement:** The radius scales by the uniform scale; the centre is the transformed centre; transformed points stay inside.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-SPHERE-011 — A non-uniform transform gives a bounding sphere

- **Statement:** The sphere contains the transformed surface point on the stretched axis.
- **Contract:** A bound, not a fit.
- **Level:** Tested
- **Check:** `checkSphere32`.

### GEO-CAPSULE-001 — A capsule is closed

- **Statement:** Points within `radius` of the axis, ends included, are inside.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-CAPSULE-002 — Signed distance of a capsule

- **Statement:** The distance to the axis minus the radius.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-CAPSULE-003 — The bounding box of a capsule

- **Statement:** The box of the axis grown by the radius.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-CAPSULE-004 — Volume of a capsule

- **Statement:** `PI r² (|ab| + 4/3 r)` within 4 ulp.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-CAPSULE-005 — A capsule with equal ends is a sphere

- **Statement:** Containment and volume agree.
- **Contract:** Exact for containment; 4 ulp for volume.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-CAPSULE-006 — Containment agrees with the signed distance, and everything inside is in the bounding box

- **Statement:** For random capsules and points.
- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-CYL-001 — A cylinder is the closed solid between its end planes

- **Statement:** Side, rim and both end discs are inside; just beyond is outside; a NaN is outside.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-CYL-002 — Volume and height

- **Statement:** `PI r² h` within 2 ulp.
- **Contract:** Error 2 ulp.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-CYL-003 — The bounding box of a tilted cylinder is tight

- **Statement:** Each extent is `r sqrt(1 - d²)` beyond the axis ends.
- **Contract:** Error 4 ulp.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-CYL-004 — A cylinder with equal ends is the ball of its radius

- **Statement:** It has no axis, so no end planes.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-CYL-005 — Everything inside a cylinder is in its bounding box and in the capsule of the same axis and radius

- **Statement:** For random cylinders and points.
- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkCapsuleCylinder32`.

### GEO-TRI3-001 — Measures of a triangle

- **Statement:** Area, normal, area normal and centroid of the unit right triangle.
- **Contract:** Exact; centroid 1 ulp.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI3-002 — Winding sets the normal

- **Statement:** Counter-clockwise gives `+z`, clockwise `-z`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI3-003 — Barycentric coordinates of known points

- **Statement:** A vertex has weight 1 on itself; an interior point has the weights that reproduce it; the weights sum to 1.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI3-004 — `containsPoint`

- **Statement:** Inside, on an edge and at a vertex are contained; outside the triangle or off its plane is not.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI3-005 — A degenerate triangle

- **Statement:** Collinear vertices: area 0, no normal, `barycentricChecked` is `null`, contains nothing.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI3-006 — Barycentric coordinates round-trip

- **Statement:** `barycentric(pointAt(uvw))` is `uvw` and sums to 1, for random triangles of area above 0.2.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI3-007 — A point built from barycentric coordinates is contained

- **Statement:** For random triangles.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI2-001 — Signed area

- **Statement:** Positive counter-clockwise: 6 for the 4-by-3 triangle.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI2-002 — Clockwise gives a negative signed area and the same area

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI2-003 — Containment is winding-independent and closed

- **Statement:** Interior, edge and vertex are contained for either winding; outside and NaN are not.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI2-004 — Barycentric coordinates sum to 1 and reproduce vertices

- **Contract:** Error 2 ulp.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI2-005 — Centroid

- **Statement:** The mean of the vertices.
- **Contract:** Error 2 ulp.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-TRI2-006 — A degenerate triangle has zero signed area

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkTriangle32`.

### GEO-OBB-001 — The centre is inside; volume

- **Statement:** `8 hx hy hz` within 1 ulp.
- **Contract:** Error 1 ulp.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-002 — An oriented box is closed

- **Statement:** Every corner is on the boundary (within rounding); a point just beyond a face along an axis is outside, just short of it inside.
- **Contract:** Approximate on the boundary.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-003 — The local frame round-trips

- **Statement:** `toLocal` of a point offset along an axis is that offset.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-004 — An axis-aligned oriented box bounds as the box

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-005 — The nearest point is in the box and no sampled point is nearer

- **Statement:** And the squared distance agrees with it.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-006 — The bounding box contains every corner and is touched on each side

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-007 — Identical boxes intersect; distant ones do not

- **Statement:** Symmetrically.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-008 — Touching axis-aligned oriented boxes intersect; a gap does not

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-009 — For aligned boxes the oriented test agrees with the axis-aligned one except within the tolerance of a touch

- **Statement:** Clearly overlapping boxes intersect; clearly apart ones do not.
- **Contract:** Conservative within tolerance.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-010 — The separating-axis test is sound

- **Statement:** If a sampled point of one box is inside the other, the boxes intersect.
- **Contract:** Exact comparison.
- **Level:** Derived (separating-axis theorem) and Tested
- **Check:** `checkObb32`.

### GEO-OBB-011 — The separating-axis test is symmetric

- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-012 — Boxes whose bounding spheres are apart are separate

- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-OBB-013 — Oriented box against sphere

- **Statement:** Touching intersects; a gap does not.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkObb32`.

### GEO-FRUSTUM-001 — Points ahead are in; behind, beyond and aside are out

- **Statement:** For `OpenGl` and `Direct3d` frusta; a NaN point is out.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFrustum32`.

### GEO-FRUSTUM-002 — The near plane faces the camera

- **Statement:** A point just in front of it is in, just behind it out.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFrustum32`.

### GEO-FRUSTUM-003 — The planes are unit and point in

- **Contract:** Error 8 ulp.
- **Level:** Tested
- **Check:** `checkFrustum32`.

### GEO-FRUSTUM-004 — The OpenGL frustum is the clip volume

- **Statement:** A point is inside exactly when its clip coordinates are in `[-w, w]` on every axis, away from the boundary (where rounding decides).
- **Contract:** Exact away from the boundary.
- **Level:** Derived (Gribb and Hartmann, 2001) and Tested; two independent routes
- **Check:** `checkFrustum32`.

### GEO-FRUSTUM-005 — The `Direct3d` frustum is the clip volume

- **Statement:** As above with depth in `[0, w]`.
- **Contract:** Exact away from the boundary.
- **Level:** Tested
- **Check:** `checkFrustum32`.

### GEO-FRUSTUM-006 — Sphere classification

- **Statement:** A small sphere ahead is `Inside`, one far aside `Outside`, one on the near plane `Intersecting`.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkFrustum32`.

### GEO-FRUSTUM-007 — Box classification

- **Statement:** As for spheres, and a box behind the camera is `Outside`.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkFrustum32`.

### GEO-FRUSTUM-008 — Classification is conservative

- **Statement:** A box or sphere containing a visible point is never `Outside`.
- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkFrustum32`.

### GEO-FRUSTUM-009 — A singular matrix gives an empty frustum

- **Statement:** It contains no point and classifies everything `Outside`, and does not trap.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFrustum32`.

### GEO-RAYPLANE-001 — A ray hits a plane at the distance along it

- **Statement:** `t` in units of the direction: a downward unit ray from height 5 hits at 5; at half speed, 2.5 for a direction of length 2.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkRayPlaneSphere32`.

### GEO-RAYPLANE-002 — A plane behind the origin is a miss

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayPlaneSphere32`.

### GEO-RAYPLANE-003 — Parallel, in-plane and zero-direction rays miss

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayPlaneSphere32`.

### GEO-RAYSPHERE-001 — A ray hits a sphere at its near surface

- **Statement:** `t` in units of the direction.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkRayPlaneSphere32`.

### GEO-RAYSPHERE-002 — From inside, the ray leaves through the far side

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayPlaneSphere32`.

### GEO-RAYSPHERE-003 — A grazing ray hits at the tangent point

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayPlaneSphere32`.

### GEO-RAYSPHERE-004 — Misses

- **Statement:** Passing wide, pointing away, a zero direction and an empty sphere are misses.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayPlaneSphere32`.

### GEO-RAYSPHERE-005 — Against marching along the ray

- **Statement:** The first sampled point inside the sphere is no earlier than the reported hit and no more than a step later.
- **Contract:** Bounded by the step.
- **Level:** Tested
- **Check:** `checkRayPlaneSphere32`.

### GEO-RAYSPHERE-006 — A hit from outside is on the surface

- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkRayPlaneSphere32`.

### GEO-RAYAABB-001 — A ray hits a box at its entry face

- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkRayAabb32`.

### GEO-RAYAABB-002 — From inside the box the ray starts in it

- **Statement:** `t = 0`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayAabb32`.

### GEO-RAYAABB-003 — A box behind the origin is a miss

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayAabb32`.

### GEO-RAYAABB-004 — A ray parallel to a slab hits inside it and misses outside it

- **Statement:** No division by the zero component.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayAabb32`.

### GEO-RAYAABB-005 — A ray along a face hits the closed box

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayAabb32`.

### GEO-RAYAABB-006 — A corner graze hits and a near miss does not

- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkRayAabb32`.

### GEO-RAYAABB-007 — Degenerate input is a miss

- **Statement:** The empty box, a zero direction from outside, and a NaN origin.
- **Contract:** Exact.
- **Level:** Tested; the NaN origin was a defect this check found (a NaN passed every comparison and reported a hit at 0)
- **Check:** `checkRayAabb32`.

### GEO-RAYAABB-008 — Against marching along the ray

- **Statement:** The first sampled point inside the box is no earlier than the reported hit and no more than a step later.
- **Contract:** Bounded by the step.
- **Level:** Tested
- **Check:** `checkRayAabb32`.

### GEO-RAYAABB-009 — A hit from outside is on the boundary

- **Statement:** On the closed box, within tolerance, and not inside the shrunken box.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkRayAabb32`.

### GEO-RAYOBB-001 — An oriented box with no rotation answers as the axis-aligned box

- **Contract:** Exact comparison of hit and miss.
- **Level:** Tested
- **Check:** `checkRayAabb32`.

### GEO-RAYOBB-002 — A ray down a rotated box's own axis hits at the right distance; across it misses

- **Contract:** Error 8 ulp.
- **Level:** Tested
- **Check:** `checkRayAabb32`.

### GEO-RAYTRI-001 — A ray hits a triangle with its distance and coordinates

- **Statement:** `t`, the barycentric `u`, `v` and the normal of a known hit.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkRayTriangle32`.

### GEO-RAYTRI-002 — The hit is double-sided and the normal faces the origin

- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayTriangle32`.

### GEO-RAYTRI-003 — Misses

- **Statement:** Outside the triangle, behind the origin, parallel, in the plane, and a degenerate triangle.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRayTriangle32`.

### GEO-RAYTRI-004 — A closed triangle: an edge and a vertex are hit

- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkRayTriangle32`.

### GEO-RAYTRI-005 — The distance scales with the direction's length

- **Contract:** Exact on this case.
- **Level:** Tested
- **Check:** `checkRayTriangle32`.

### GEO-RAYTRI-006 — A ray aimed at an interior point hits it

- **Statement:** At the distance to it and with the barycentric coordinates aimed at; the only acceptable miss is a ray almost in the plane.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkRayTriangle32`.

### GEO-RAYTRI-007 — The coordinates reproduce the hit point

- **Statement:** `pointAt(1 - u - v, u, v)` is `ray.pointAt(t)`.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkRayTriangle32`.

### GEO-RAYTRI-008 — The normal is unit and faces the ray

- **Contract:** Error 8 ulp.
- **Level:** Tested
- **Check:** `checkRayTriangle32`.

### GEO-NEAR-001 — Nearest parameter on a segment

- **Statement:** Clamped to `[0, 1]`; `0` for a degenerate segment.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNearest32`.

### GEO-SEG-001 — Segment measures

- **Statement:** Length, midpoint, endpoints at 0 and 1 exactly, degeneracy, direction.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNearest32`.

### GEO-NEAR-002 — Crossing segments

- **Statement:** Distance and both parameters.
- **Contract:** Exact on this case.
- **Level:** Tested
- **Check:** `checkNearest32`.

### GEO-NEAR-003 — Parallel segments

- **Statement:** The distance between them.
- **Contract:** Exact on this case.
- **Level:** Tested
- **Check:** `checkNearest32`.

### GEO-NEAR-004 — End to end

- **Statement:** Parameters at the ends.
- **Contract:** Exact on this case.
- **Level:** Tested
- **Check:** `checkNearest32`.

### GEO-NEAR-005 — Degenerate segments are points

- **Statement:** Point to segment, segment to point, point to point.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkNearest32`.

### GEO-NEAR-006 — Point against triangle

- **Statement:** Above the interior, beyond an edge, beyond the hypotenuse, beyond a vertex, and on the triangle.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkNearest32`.

### GEO-NEAR-007 — A triangle with no interior

- **Statement:** The nearest point is on its edges and is finite.
- **Contract:** Exact on this case.
- **Level:** Tested
- **Check:** `checkNearest32`.

### GEO-NEAR-008 — No sampled point of the triangle is nearer

- **Statement:** For random triangles and points.
- **Contract:** Approximate.
- **Level:** Tested against sampling
- **Check:** `checkNearest32`.

### GEO-NEAR-009 — The nearest point is on the triangle

- **Statement:** Its barycentric coordinates are non-negative to a small slack.
- **Contract:** Approximate.
- **Level:** Tested
- **Check:** `checkNearest32`.

### GEO-NEAR-010 — Segment-segment against a grid of samples

- **Statement:** The parameters are in `[0, 1]`, the points are the segments' points at them, and the distance is no more than any sampled pair's.
- **Contract:** Approximate.
- **Level:** Derived (Ericson) and Tested against sampling
- **Check:** `checkNearest32`.

### GEO-PAIR-001 — Capsule against capsule

- **Statement:** Axes within the sum of the radii intersect; a gap does not; a negative radius never.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkPairs32`.

### GEO-PAIR-002 — Capsule against sphere

- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkPairs32`.

### GEO-PAIR-003 — Sphere and box pairs, box against box

- **Statement:** Touching intersects; a gap does not.
- **Contract:** Exact on these cases.
- **Level:** Tested
- **Check:** `checkPairs32`.

### GEO-PAIR-004 — Capsule intersection is symmetric and sound

- **Statement:** A point in both capsules implies they intersect.
- **Contract:** Exact comparison.
- **Level:** Tested against sampling
- **Check:** `checkPairs32`.

### GEO-PAIR-005 — A capsule against a sphere is a capsule against a degenerate capsule

- **Contract:** Exact comparison.
- **Level:** Tested
- **Check:** `checkPairs32`.

### GEO-EDGE-001 — `Sphere3f::transform` contains the image of the sphere, shear included

- **Statement:** The radius is multiplied by the largest column length when the columns are orthogonal (exact for a similarity), and otherwise by the smaller of the Frobenius norm and `sqrt(|M|_1 |M|_inf)`; every point of the sphere maps inside the result.
- **Domain:** any `Mat4f`.
- **Contract:** A bounding sphere, never smaller than the image.
- **Level:** Tested on 200 points of the sphere under a shear, and on a similarity and an axis scale for exactness.
- **Check:** `checkGeometryEdges32, checkGeometryEdges64`.

### GEO-EDGE-002 — The nearest point of a triangle with coincident vertices is finite

- **Statement:** `pointOnTriangle` of a triangle with two or three equal vertices is the nearest point of the segment (or point) it is.
- **Domain:** any point.
- **Contract:** Exact up to rounding.
- **Level:** Tested for all three coincident pairs and the point triangle.
- **Check:** `checkGeometryEdges32, checkGeometryEdges64`.

### GEO-EDGE-003 — `segmentParameter` for segments of any length

- **Statement:** The parameter on a segment of length `1e38` or `1e-38` is `0.5` / `0.25` where it should be, a degenerate segment gives `0`, a point past the end gives `1`.
- **Domain:** finite points.
- **Contract:** A few epsilons.
- **Level:** Tested
- **Check:** `checkGeometryEdges32, checkGeometryEdges64`.

### GEO-EDGE-004 — `raySphere` for directions of any length

- **Statement:** The distance `t` satisfies `origin + t * direction` on the sphere for a direction of length `1e38`, `1e-38`, or any other finite size; a zero direction is a miss.
- **Domain:** finite rays.
- **Contract:** A few epsilons relative in the hit point.
- **Level:** Tested
- **Check:** `checkGeometryEdges32, checkGeometryEdges64`.

### GEO-EDGE-005 — Triangle degeneracy and barycentric coordinates at any size

- **Statement:** `isDegenerate` is true exactly for collinear, coincident or non-finite vertices at any size (a triangle with edges of `1e38` is not degenerate, a collinear one is); `barycentric` of a huge or tiny triangle gives the right coordinates.
- **Domain:** any triangle.
- **Contract:** A few epsilons.
- **Level:** Tested
- **Check:** `checkGeometryEdges32, checkGeometryEdges64`.

### GEO-EDGE-006 — A box wider than the float range has finite half-sizes

- **Statement:** `Aabb3f::halfExtents` halves before subtracting.
- **Domain:** any box.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkGeometryEdges32, checkGeometryEdges64`.

### GEO-EDGE-007 — `rayAabb` rejects non-finite rays and accepts axis-parallel ones

- **Statement:** A NaN or infinity in the origin or direction is a miss; a ray along an axis through the box hits at the exact distance, and one outside the slab misses.
- **Domain:** any ray.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkGeometryEdges32, checkGeometryEdges64`.

## Properties — probes of the compiler and of the shapes at the edge of the float range

Two probes that pin a measured fact rather than a function's contract: where the sums of squares of the sphere tests overflow, and what swapping two arrays does on Axle 0.24.0. Format: [README](README.md).

Checks are in `tests/src/geometry/sphereprobe_suite.axle` and `tests/src/scalar/swap_suite.axle`.

---

### GEO-SPHERE-OVF-001 — The sphere tests hold at every radius

- **Statement:** `Sphere3f::contains`, `intersectsSphere`, `intersectsAabb` and `Intersect3f::capsuleSphere` go through `Sphere3f::within`, which compares squares below a radius of 1e18 (1e150 in f64) and scaled lengths above. No radius up to 1e37 gives a wrong answer, by bisection over the bit patterns and on 8,000 random spheres and pairs. (Until 2026-12-27 the squares overflowed: every point read as inside from a radius of 2^64, 2^63 for a sum of two.)
- **Domain:** finite centres and points, `radius >= 0`.
- **Contract:** The rounding of one length.
- **Level:** Tested
- **Check:** `checkSpOvfContains`, `checkSpOvfPairs`.

### LANG-SWAP-001 — Swapping two local arrays in straight-line code keeps both

- **Statement:** `let t = a; a = b; b = t;` on two local arrays (`i32[]`, `f64[]`, different lengths) exchanges them, both stay intact across thousands of fresh allocations that would reuse freed memory, a write to one does not touch the other, and two swaps in a row return to the start. Measured on Axle 0.24.0 with `--release` (the test program's build). **The same swap inside a loop body whose temporary is declared in the body (`for (...) { let t = a; a = b; b = t; }`) frees one array twice from the second iteration on and kills the process with `0xC0000374`, at `-O0` to `-O3`**; it is not tested (it would end the program), and the loops of this suite declare the temporary before the loop (`var t = ...; for (...) { t = a; a = b; b = t; }`), which is correct.
- **Domain:** local arrays, straight-line code or a hoisted temporary.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSwapLocals`.

### LANG-SWAP-002 — Swapping two array fields does not compile, and local names for them swap correctly

- **Statement:** `let t = self.a; self.a = self.b; self.b = t;` is refused by the compiler (E0765: the field is handed to a new owner while `self` still owns it), so the double free cannot be written. What compiles is checked: local names for the arrays of an object, swapped and written through, leave the object's own fields intact (the arrays are shared, not copied, so a write through the local lands in the field) across 200 rounds with allocation churn.
- **Domain:** arrays reached through the fields of a class.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSwapFields`.

### LANG-SWAP-003 — A double-buffered loop with a hoisted temporary equals the copying loop

- **Statement:** 500 rounds of a three-point average that reads one buffer, writes the other and swaps them through a temporary declared before the loop give the same bits as the same rounds written with a copy back, and conserve the total to 1e-9.
- **Domain:** 257 cells, a pulse far from the boundary.
- **Contract:** Exact (same bits).
- **Level:** Tested
- **Check:** `checkSwapPingPong`.

### GEO-VOXEL-005 — `VoxelStride32` and `VoxelStride64` visit the cells of the ray

- **Statement:** On 4,000 random rays of 200 steps the f64 walk visits the cells of `VoxelWalker64` in the same order, with the same times to 1e-12 relative; the middle of each segment lies in its cell; the entry face looks back at the cell just left; an origin on a boundary is in the cell that starts there; equal times step x before y before z.
- **Domain:** finite rays, cells in `i32`.
- **Contract:** Exact cells away from ties; ties on the rounded times.
- **Level:** Tested
- **Check:** `checkStrideWalk` in `tests/src/geometry/contracts_suite.axle`.

### GEO-VOXEL-006 — the drift of the f32 walk

- **Statement:** Over 3,000 rays of 512 steps, the time of `VoxelStride32` is within **7.3e-6** relative of the f64 walk and 129 cells of 1,536,000 differ from it (near an edge, where the order of two crossings flips).
- **Domain:** 512 steps from an origin in the unit cell.
- **Contract:** Time within `n EPSILON / 2` relative after `n` steps.
- **Level:** Empirical
- **Check:** `checkStrideDrift` in `tests/src/geometry/contracts_suite.axle`.

### GEO-DEFAULT-001 — the default geometric structs

- **Statement:** `Aabb3 {}` is the empty box, `Transform {}` the identity, `Plane3 {}` the ground (`y = 0`, normal up), `Ray3 {}` starts at the origin along `-Z`, `Frustum {}` contains every finite point (no culling until it is set).
- **Domain:** both widths.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkDefaults` in `tests/src/geometry/contracts_suite.axle`.
