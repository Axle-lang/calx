# Properties — contact, mass and constraint rows

Contact generation (`ClipPoly3d`, `SegmentBox3d`, `Manifold3d`, `Contact3d`), distance and penetration of convex solids
(`Convex3d`, `ConvexQuery3d`), mass properties (`MassProps3d`), and the small functions a rigid-body solver is built from
(`ConstraintRow64`, `SoftConstraint64`, `Balance64`, `SupportPolygon64`). All in f64. Format: [README](README.md).

Checks are in `tests/src/geometry/`: `convexquery_suite.axle`, `contact_suite.axle`, `massprops_suite.axle` and
`dynamics_suite.axle`. The errors quoted are the worst seen at x86-64-v2 and x86-64-v3, on solids of size about 1 within
a few units of the origin.

A distance is checked by its **certificate**, which needs no second algorithm: the witness points belong to the solids, so
the distance is not larger than claimed, and the support planes across the normal are that far apart, so it is not
smaller.

---

### COL-CLIP-001 — A cut keeps the half of the polygon behind the plane

- **Statement:** After `clip(origin, normal, offset, plane)` the polygon is its part where `(x - origin) · normal <= offset`.
- **Domain:** A convex polygon; at most 16 vertices, one more a cut.
- **Contract:** The areas of the two sides of a cut add up to the whole within 5.4e-15 (polygons of radius 2); a new vertex is within 8.9e-16 of the plane.
- **Level:** Tested
- **Check:** `checkClipPoly`.

### COL-CLIP-002 — Vertex ids name features, not positions

- **Statement:** A vertex that survives keeps its id; a new one gets `cutId(ia, ib, plane)`. A configuration moved by 1e-9 gives the same ids in the same order.
- **Domain:** Input ids below 4096. Distinct triples can collide: the id is folded to 12 bits.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkClipPoly`.

### COL-SEGBOX-001 — The closest points of a segment and a box

- **Statement:** `parameterLocal` gives the `t` of the point of the segment nearest the box, and the middle of the stretch when a whole stretch is nearest; `closest` gives both points.
- **Domain:** Finite; half-sizes not negative. A zero segment gives `t = 0.5`.
- **Contract:** The distance is at most 8.9e-16 above that of a scan refined by a ternary search; reversing the segment moves the point by at most 1.7e-15; in the world frame the error is 8.6e-15.
- **Level:** Tested
- **Check:** `checkSegmentBox`.

### COL-SUPPORT-001 — The support point is in the solid and no point is farther

- **Statement:** `support(d)` is a point of the core, and no point of the core is farther along `d`; with `margin` along the unit `d` the same holds for the solid.
- **Domain:** Every kind, directions along the axis of a cylinder or a cone included, where the rim point is ill defined.
- **Contract:** Outside the solid by at most 3.1e-15; never beaten by a rejection sample of 2000 points.
- **Level:** Tested
- **Check:** `checkSupport`.

### COL-GJK-001 — The distance agrees with the closed forms

- **Statement:** Sphere-sphere, sphere-capsule, capsule-capsule and capsule-box distances equal the closest-point formulas, overlaps within the margins included.
- **Contract:** 6.3e-15; at most 9 support points for a capsule and a box.
- **Level:** Tested
- **Check:** `checkGjkClosedForms`.

### COL-GJK-002 — The distance is certified for every pair of kinds

- **Statement:** For separate solids the witness points are on the solids, `distance` apart along `normal`, and the support planes across `normal` are `distance` apart.
- **Domain:** Distances above 1e-3 on solids of size 1.
- **Contract:** Cores with corners: gap 8.6e-14, at most 9 support points. A cylinder or a cone: gap 6.0e-8, at most 58. Swapping the solids changes the distance by 1.8e-15. With a curved core the gap is that of the normal: near the answer the descent of the distance falls below rounding first. It is reported as converged when proven within 1e-6 of the size; nearer than about 1e-4 this can fail with a cylinder or a cone, and `converged` is then false. `atLeast` is a proven lower bound in every case.
- **Level:** Tested
- **Check:** `checkGjkCertificate`.

### COL-EPA-001 — The penetration of two boxes is the least overlap of the 15 axes

- **Statement:** For overlapping boxes `-distance` is the least overlap over the separating axes, and the verdict (apart or not) agrees.
- **Domain:** Overlaps above 1e-6; a quarter of the pairs with parallel axes.
- **Contract:** 3.2e-15; at most 35 support points; no wrong verdict in 20 000 pairs.
- **Level:** Tested
- **Check:** `checkEpaBoxes`.

### COL-EPA-002 — The penetration of any pair is certified and least

- **Statement:** The support planes across `normal` overlap by `-distance`, and no sampled direction (at random or close to the answer) separates the solids sooner. Differences without volume (crossing axes, the same solid twice) have the exact depth.
- **Domain:** Every pair of kinds; depths above 1e-3.
- **Contract:** Certificate 1.3e-8, never beaten; the witness points differ from `normal * distance` by up to 1.8e-5 on curved cores; swapping changes the depth by 2.8e-10. Up to 296 support points where two rims meet.
- **Level:** Empirical. A search over 150 000 random pairs (93 549 overlaps), not kept in the suite, found every query converged and one gap above 1e-6 (1.2e-6). `converged` is false when the budget runs out, and when every face of the polytope is too thin to have a normal; the answer is then a flat one, with a unit normal (a case that no test reaches).
- **Check:** `checkEpaCurved`, `checkEpaDegenerate`.

### COL-MANIFOLD-001 — Four points stand for the contact

- **Statement:** `reduceToFour` keeps input points unchanged, distinct, at most four; the largest depth falls by at most 1e-4 of the size of the contact.
- **Contract:** The kept points span at least 0.61 of the widest spacing (half is guaranteed by the choice of the farthest point).
- **Level:** Tested
- **Check:** `checkReduce`.

### COL-CONTACT-001 — Contacts of spheres, capsules and boxes are on both surfaces

- **Statement:** The verdict and the depth equal those of `ConvexQuery3d`; the deepest point, moved half its depth along the normal, is on the surface of each solid.
- **Domain:** The axis of a capsule outside the box; see COL-CONTACT-003 for inside.
- **Contract:** Depth 3.2e-15, points 3.8e-15. The extra points of a capsule lying along something are on the surfaces within 0.13 of the radius.
- **Level:** Tested
- **Check:** `checkContactRound`.

### COL-CONTACT-002 — A capsule lying down is held at both ends of the stretch

- **Statement:** Capsules side by side, and a capsule along a face, give a point at each end of the common stretch; a capsule standing up gives one point. The ids survive a small move.
- **Contract:** 1e-15 on the worked cases.
- **Level:** Tested
- **Check:** `checkContactAlongside`.

### COL-CONTACT-003 — A capsule whose axis is in the box

- **Statement:** The depth is the least over three faces and three edge directions, a face being preferred within 5 %.
- **Contract:** 1 to 1.0526 times the depth found by EPA.
- **Level:** Tested
- **Check:** `checkContactCapsuleInside`.

### COL-CONTACT-004 — Contacts of two boxes

- **Statement:** The verdict is that of `ConvexQuery3d`; the depth is at most `1 / (0.98 · 0.95) = 1.075` times the least; one to four points, each on both boxes.
- **Contract:** Ratio 1 to 1.0526 seen; points outside by 3.4e-15. Swapping the boxes changes the depth by at most 4.9 % and picks another normal in 1.8 % of the pairs, all near ties.
- **Level:** Tested
- **Check:** `checkContactBoxes`.

### COL-CONTACT-005 — The ids of a resting box survive a jostle

- **Statement:** A box flat on another at any heading, moved by a micrometre and turned by a microradian, gives the same ids at the same places; the ids of one manifold are distinct.
- **Contract:** 39 964 of 39 964 points recognised.
- **Level:** Empirical
- **Check:** `checkContactIds`.

### COL-CONTACT-006 — Contacts with a half-space

- **Statement:** The verdict and the depth are those of the lowest point by the support function; the points are on the plane and on the solid.
- **Contract:** Depth 1.8e-15, points 4.9e-15.
- **Level:** Tested
- **Check:** `checkContactPlane`.

### MASS-SHAPE-001 — Closed forms of box, sphere, cylinder, capsule and cone

- **Statement:** Mass, centre and inertia about the centre equal the integrals over the solid.
- **Contract:** 6.8e-13 relative against a Simpson quadrature of the discs (the error of the quadrature's sums); the box on a worked case.
- **Level:** Tested
- **Check:** `checkMassShapes`.

### MASS-MESH-001 — Mass properties of a closed mesh

- **Statement:** `mesh` gives the mass, centre and inertia of the solid inside a closed, consistently wound mesh, connected or not; inside out, the negative mass.
- **Domain:** Closed meshes. Not checked.
- **Contract:** 7.2e-15 relative against the closed form of a turned box; 5.9e-12 at 17 km from the origin, where the vertices themselves are rounded.
- **Level:** Tested
- **Check:** `checkMassMesh`.

### MASS-SHIFT-001 — Parallel axes, unions and differences

- **Statement:** Two halves of a box add up to it, a part taken out leaves the rest, and `inertiaAbout(p)` is `I + m d²` about every axis through `p`.
- **Contract:** 1.2e-15, 1.1e-13 and 5.6e-15 relative. A difference loses the digits that cancel.
- **Level:** Tested
- **Check:** `checkMassShift`.

### MASS-AXES-001 — Principal axes

- **Statement:** `principalOf(m)` gives ascending moments and a rotation with `R diag Rᵀ = m`. A matrix of NaN leaves the identity as its axes.
- **Domain:** Any symmetric matrix, equal moments included (their axes are then arbitrary).
- **Contract:** Rebuilt within 4.7e-15 of the largest entry, orthonormal within 4.6e-15, moments within 2.0e-15 of `SymmetricEigen`.
- **Level:** Tested
- **Check:** `checkMassAxes`.

### DYN-ROW-001 — The effective mass of a linear and an angular row

- **Statement:** The impulse `along(...)` along `n` changes the relative speed of the two points by 1; `about(...)` does so for a rotation. Two fixed bodies give 0.
- **Contract:** 1.3e-15.
- **Level:** Tested
- **Check:** `checkRows`.

### DYN-ROW-002 — The point joint

- **Statement:** The impulse `-point(...) v` cancels the relative velocity `v` of the anchors.
- **Contract:** 4.3e-13 on velocities up to 3, for moments of inertia between 0.1 and 5.
- **Level:** Tested
- **Check:** `checkRows`.

### DYN-ROW-003 — The hinge

- **Statement:** One `impulse(w)` leaves a relative angular velocity along the hinge axis only.
- **Contract:** 1.2e-14.
- **Level:** Tested
- **Check:** `checkRows`.

### DYN-ROW-004 — The cone limit

- **Statement:** `error` is the angle between the axes less the limit, and turning the second axis about `axis` opens it at the same rate.
- **Domain:** Unit axes. Angles from 1e-9 to 3.13 radians.
- **Contract:** 8.9e-16 radians.
- **Level:** Tested
- **Check:** `checkCone`.

### DYN-SOFT-001 — A soft row is implicit Euler on a damped spring

- **Statement:** One `impulse` from an accumulated 0 gives the speed of an implicit Euler step of the spring of that frequency and damping ratio, and a second pass adds nothing. `biasRate <= 1 / h`.
- **Domain:** `hertz >= 0` (0 is a rigid row), `ratio >= 0`, `h > 0`.
- **Contract:** 8e-16 relative. As an integrator it is first order: a critical 2 Hz spring is off by 2.0e-4 after half a second at 0.5 ms and by half that at 0.25 ms.
- **Level:** Tested
- **Check:** `checkSoft`.

### DYN-PD-001 — The stable drive evaluates its spring at the end of the step

- **Statement:** The torque equals `-kp (x' - target) - kd (v' - targetVelocity)` at the state the step ends in.
- **Domain:** Positive inertia, gains not negative; the inertia given is the one that moves.
- **Contract:** Residual 3.3e-16 relative. At 60 steps a second and `kp = 50000`, `kd = 300`, the explicit drive diverges and this one settles below 1e-12.
- **Level:** Tested
- **Check:** `checkDrive`.

### DYN-CAPTURE-001 — The capture point stops the inverted pendulum

- **Statement:** With the foot at `capturePoint`, the closed solution of the linear inverted pendulum keeps only its decaying part.
- **Contract:** 5.2e-15.
- **Level:** Tested
- **Check:** `checkBalance`.

### DYN-COP-001 — Two routes to the centre of pressure

- **Statement:** The mean of the contact points weighted by their normal forces equals the point found from the total force and moment, friction included; `null` when nothing pushes.
- **Contract:** 1.9e-15.
- **Level:** Tested
- **Check:** `checkBalance`.

### DYN-SUPPORT-001 — The support polygon and its margin

- **Statement:** The corners are strictly convex and counter-clockwise; `margin` is the distance to the nearest edge, negative outside; `nearest` is the closest point.
- **Domain:** Any points, repeated or in line; one or two corners have no inside.
- **Contract:** 8.9e-16 against every pair of points.
- **Level:** Tested
- **Check:** `checkSupportPolygon`.
