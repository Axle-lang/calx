# Properties of the pure formulas

Formulas that are single functions of a few numbers and have a published definition: the edge function and barycentric weights of a triangle,
the specular lobe of a half-vector model, the steps of an ordinary differential equation solver, steering and kinematics formulas, the shortest path through a
corridor of portals, the blend of transforms. The format is explained in [README](README.md).

## Barycentric coordinates in the plane (`Barycentric2f`, `Barycentric2d`)

Checks are in `tests/src/geometry/barycentric32_suite.axle` and its f64 twin `barycentric64_suite.axle`. The exact reference is integer arithmetic on a grid of
sixteenths.

### GEO-BARY-001 — The edge function is the cross product, exact on a grid of sixteenths

- **Statement:** `edge(a, b, p) = (bx - ax)(py - ay) - (by - ay)(px - ax)`: positive on the left of `a -> b`, zero on its line, negative on the right. For coordinates that
  are multiples of 1/16 below 200, 20,000 random triples give the f32 value equal to the integer one divided by 256, exactly. `edgeRebased` is `edge` of coordinates
  measured from an origin, and stays exact for coordinates around 4096 where the plain form loses bits; `signedArea2` is `edge(a, b, c)`.
- **Domain:** finite coordinates; exact when the products fit the significand (f32: coordinates of the form `k / 16` below 256 from the origin).
- **Contract:** Exact on that grid; one rounding per product otherwise.
- **Level:** Tested (exact integer reference).
- **Check:** `checkBaryEdge32`, `checkBaryEdge64`.

### GEO-BARY-002 — A point on a shared edge belongs to exactly one of the two triangles

- **Statement:** `ownsEdge(a, b)` is true for exactly one of `a -> b` and `b -> a` for any edge of non-zero length (20,000 random edges), and for neither of a zero-length edge.
  Two triangles on opposite sides of a common edge never both contain a grid point of the edge, and between them contain every grid point of its open segment; a
  point of the line beyond the ends is in neither (3,000 random pairs, points `a + k s` on and around the edge).
- **Domain:** finite coordinates; exact when the edge values are.
- **Contract:** Exact.
- **Level:** Tested.
- **Check:** `checkBaryTie32`, `checkBaryTie64`.

### GEO-BARY-003 — The weights sum to one, reproduce the point, and are in [0, 1] exactly inside

- **Statement:** For random triangles and points the three weights sum to one, `sum w_i v_i = p`, all weights positive implies `contains`, and a weight below zero implies
  not `contains`. At the vertices of a triangle with whole coordinates the weights are exactly 1, 0, 0. A triangle of zero area gives NaN weights. `weights8` (`weights4` in f64)
  is `weights` on eight (four) points at once, lane for lane.
- **Domain:** a triangle of non-zero area.
- **Contract:** Sum to 1 within `1e-4` (f32) and `1e-12` (f64) in the test's range; lanes within `1e-6`.
- **Level:** Tested.
- **Check:** `checkBaryWeights32`, `checkBaryWeights64`.

### GEO-BARY-004 — Perspective interpolation is the 3D linear interpolation seen through the projection

- **Statement:** With screen weights `lambda_i = beta_i W_i / sum(beta_j W_j)` (the 3D barycentric coordinates `beta` of a point of a triangle with clip coordinates `W_i`),
  `perspectiveInterpolate(lambda, a, 1 / W)` equals `sum beta_i a_i` (5,000 random cases, relative to the sum of the magnitudes). With equal reciprocals it is the plain
  weighted sum. The eight-lane form equals the scalar one.
- **Domain:** `sum lambda_i / W_i` not zero.
- **Contract:** `2e-5` relative (f32), `1e-12` (f64).
- **Level:** Tested.
- **Check:** `checkBaryPerspective32`, `checkBaryPerspective64`.

### GEO-BARY-005 — `contains` accepts either winding and rejects a degenerate triangle and a NaN

- **Statement:** Counter-clockwise and clockwise triangles contain the same points; a triangle of zero area and a NaN coordinate contain nothing.
- **Domain:** any coordinates.
- **Contract:** Exact.
- **Level:** Tested.
- **Check:** `checkBaryContains32`, `checkBaryContains64`.

## Steps of ordinary differential equation solvers (`Integrator32`, `Integrator3f`, `Integrator64`, `Integrator3d`)

Checks are in `tests/src/numerics/integrator32_suite.axle` and `integrator64_suite.axle`. The reference is the harmonic oscillator `x'' = -x`, `x(0) = 1`, `v(0) = 0`.

### ODE-STEP-001 — The Euler, semi-implicit, velocity Verlet and position Verlet steps have orders 1, 1, 2 and 2, and the symplectic ones keep the energy bounded

- **Statement:** The error at `t = 1` falls by a factor of 1.8 to 2.2 when the step is halved for explicit Euler and for the semi-implicit step, and by 3.5 to 4.5 (velocity Verlet) and 3 to 5
  (position Verlet) for the second-order steps. Over 20,000 steps of 0.05 the energy of explicit Euler exceeds 100 times its initial value, that of the semi-implicit step stays within 0.03 of
  1/2 and that of velocity Verlet within 0.002. On a constant acceleration the steps agree with the exact quadratic path where they are exact (position Verlet, velocity Verlet), and the vector
  forms are the scalar steps on each component.
- **Domain:** finite state, `dt` not zero.
- **Contract:** the orders above; exact on a constant acceleration for the second-order steps.
- **Level:** Tested (measured orders and energy against the exact oscillator).
- **Check:** `checkIntOrders32`, `checkIntOrders64`, `checkIntEnergy32`, `checkIntEnergy64`, `checkIntRk4Forms32`, `checkIntRk4Forms64`, `checkIntVectors32`, `checkIntVectors64`.

### ODE-STEP-002 — The classical Runge-Kutta step has order 4 and is exact on a constant acceleration

- **Statement:** The error at `t = 1` falls by a factor of 12 to 20 when the step is halved (4, then 8 steps), is below `5e-6` with 16 steps, and `rk4Finish` on four equal accelerations is the exact
  quadratic. The stage states (`rk4Stage2`, `rk4Stage3`, `rk4Stage4`) are the documented ones.
- **Domain:** finite state.
- **Contract:** order 4.
- **Level:** Tested.
- **Check:** `checkIntOrders32`, `checkIntOrders64`, `checkIntRk4Forms32`, `checkIntRk4Forms64`, `checkIntVectors32`, `checkIntVectors64`.

### ODE-STEP-003 — The decay factors: exact `exp(-c dt)` and backward Euler `1/(1 + c dt)`

- **Statement:** `dragFactor(c, 0)` and `dragFactor(0, dt)` are exactly 1; a very large `c dt` gives 0; over `c dt` up to about 4 the relative error against the exponential is below `2e-6` (f32) and `5e-15` (f64).
  `dragFactorImplicit` is in `(0, 1]` for any `c dt >= 0` and within `2e-6` of the exact factor at `c dt = 0.001`.
- **Domain:** `c dt >= 0`.
- **Contract:** the error of `Pure32::exp` / `Pure64::exp`; the same bits at every build target.
- **Level:** Tested.
- **Check:** `checkIntDrag32`, `checkIntDrag64`.

### ODE-STEP-004 — The eight-lane (four in f64) steps are the scalar steps on independent states

- **Statement:** `semiImplicitX8` (with a damping factor) and `eulerX8` give, lane for lane, the scalar result.
- **Domain:** finite state.
- **Contract:** within `1e-6` (f32).
- **Level:** Tested.
- **Check:** `checkIntLanes32`, `checkIntLanes64`.

## Motion formulas on vectors (`Kinematics3f`, `Kinematics3d`)

Checks are in `tests/src/core/kinematics32_suite.axle` and `kinematics64_suite.axle`.

### VEC-KIN-001 — Clamping a length and moving toward a point

- **Statement:** `clampedLength(v, max)` returns `v` when it is not longer than `max` and otherwise a vector of length `max` in the same direction (2,000 random vectors); `(1e20, 0, 0)` clamps to
  `(max, 0, 0)` (a squared length would overflow); a limit that is not positive gives zero; a NaN component stays NaN. `moveToward` goes `maxStep` along the line to the target and lands exactly on it when
  within `maxStep`; a step that is not positive stays.
- **Domain:** finite vectors.
- **Contract:** the length within `1e-5` (f32).
- **Level:** Tested.
- **Check:** `checkKinClamp32`, `checkKinClamp64`.

### VEC-KIN-002 — Seek, arrive and steer

- **Statement:** `seek` has length `maxSpeed` toward the target and is zero at the target; `arrive` is `seek` outside the slow radius, half speed at half the radius, zero at the target, and `seek` for a radius
  that is not positive; `steer` is `desired - velocity` limited to the force.
- **Domain:** finite vectors, `maxSpeed >= 0`.
- **Contract:** within 2 to 3 ulp.
- **Level:** Tested.
- **Check:** `checkKinSeek32`, `checkKinSeek64`.

### VEC-KIN-003 — Separation from close neighbours

- **Statement:** The result is the sum over the neighbours within the radius (and not at the point) of the unit vector away from them times `1 - distance / radius`; the neighbours outside, at the point,
  beyond `count` or with a radius that is not positive contribute nothing.
- **Domain:** finite vectors.
- **Contract:** within 2 ulp.
- **Level:** Tested.
- **Check:** `checkKinSeparation32`, `checkKinSeparation64`.

### VEC-KIN-004 — The bounce with a coefficient of restitution

- **Statement:** For `v . n < 0` the result has the normal component `-e (v . n)` and the same tangential component (2,000 random unit normals and velocities); a velocity moving away or along the surface is returned
  unchanged; `e = 1` reverses the normal component, `e = 0` removes it.
- **Domain:** `n` unit, `e >= 0`.
- **Contract:** within `1e-4` (f32).
- **Level:** Tested.
- **Check:** `checkKinBounce32`, `checkKinBounce64`.

## The blend of transforms

### MAT-BLEND-001 — `Mat4::blendWeighted` is the entry-by-entry weighted sum, and maps a point to the weighted average of the points

- **Statement:** For `0.25 a + 0.75 b` the entries equal the weighted sum within `1e-6` (f32); a point is sent to `0.25 a(p) + 0.75 b(p)` when the weights sum to 1; one matrix with weight 1 is that matrix; the count is limited
  to the shorter of the two arrays and a count of 0 gives the zero matrix; the blend of the identity and a half turn is not a rotation (it collapses the axes that the turn reverses), which is why a rigid blend uses
  dual quaternions (`DualQuatf::blendMany`, `DQ-BLEND-001`).
- **Domain:** finite matrices and weights.
- **Contract:** within `1e-6` (f32) and `1e-12` (f64).
- **Level:** Tested.
- **Check:** `checkMat4Blend32`, `checkMat4Blend64`.

## The shortest path through a corridor of portals (`PortalPath2f`, `PortalPath2d`)

Checks are in `tests/src/geometry/portalpath32_suite.axle` and `portalpath64_suite.axle`.

### GEO-PORTAL-001 — The path crosses every portal, is no longer than the polyline through the portal midpoints, and has the right corner count at the edges

- **Statement:** For 60 random corridors of 1 to 12 portals the path starts and ends at the given points, crosses every portal and is no longer than the midpoint polyline; a straight corridor gives two corners; no
  portal gives start and goal; a start equal to the goal with nothing to go round gives one corner (a corner is never repeated); outputs too short give `-1`. Over 1,500 random slanted corridors, more than 400 of
  which meet the precondition (the portals crossed transversally and in order), the length equals the minimum over the crossing points to `1e-5` relative.
- **Domain:** portals crossed transversally and in order (documented); for any other input the path still passes through every portal but may not be the shortest.
- **Contract:** exact decisions (the sign of cross products of the input, no tolerance); length within `1e-5` relative of the minimum.
- **Level:** Tested against a brute-force minimisation.
- **Check:** `checkPpFunnel`, `checkPpSlanted`, `checkPpFunnel64`, `checkPpSlanted64`.

### GEO-PORTAL-002 — The path is the shortest, and a degenerate portal is a corner

- **Statement:** The length equals the shortest path found by an exhaustive search over the visibility between portal ends, on all 60 corridors (more than 15 of which bend); a portal whose two ends are equal
  is a corner the path passes through.
- **Domain:** as `GEO-PORTAL-001`.
- **Contract:** within `1e-3` relative of the oracle.
- **Level:** Tested against an exhaustive oracle.
- **Check:** `checkPpFunnel`, `checkPpFunnel64`.
