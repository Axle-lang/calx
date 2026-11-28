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
