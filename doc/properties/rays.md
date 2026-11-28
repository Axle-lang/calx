# Properties of rays, grids, angles, distance fields and swept boxes

The properties of the code a ray tracer, a voxel renderer and a character controller lean on: the grid walk (`VoxelWalker32`/`64`), the
eight-lane intersection kernels (`RayBatch`, `RayBatch32`), the pseudo-angle and its bins (`PseudoAngle`, `AngleBins`, `AngleBatch32`),
the distance transforms (`DistanceField`), the swept box (`Swept3f`/`Swept3d`) and the reach tests (`Reach32`). The format is explained in
[README](README.md). The tests are in `tests/src/geometry/` (`voxelray32_suite.axle` and its f64 twin, `raybatch_suite.axle`, `angle_suite.axle`,
`distancefield_suite.axle`, `swept3f_suite.axle` and its twin) and `tests/src/simd/reach_suite.axle`.

## The grid walk

### GEO-VOXEL-001 — Every step enters a neighbouring cell at a boundary of the ray, and no cell is skipped

- **Statement:** At each `advance`, exactly the crossed axes change by one cell in the direction of the ray, the parameter never decreases, the ray's point at the middle of the segment since the last step is inside the cell that was left, and its point at the new parameter is on the boundary between the two cells. A ray along an axis visits one cell per unit, forever.
- **Domain:** finite origin (relative to an anchor cell, up to a hundred million cells away) and direction, zero components allowed.
- **Contract:** exact in the cells; the entry parameter within `5e-4` of a cell (f32), `1e-7` (f64).
- **Level:** Tested on thousands of random rays, with zero and negative components and distant anchors.
- **Check:** `checkVoxelWalk32`, `checkVoxelWalk64`.

### GEO-VOXEL-002 — A start on a boundary is in the cell that begins there; the anchor shifts the cell and nothing else

- **Statement:** The start cell is `anchor + floor(origin)`, so `-0.5` is in cell `-1`, `-1.0` in `-1`, `-1.0000001` in `-2`, `3.0` in `3` whichever way the ray points (a ray from `3.0` running down enters cell `2` at `t = 0`). The same local walk from two anchors gives the same axes and parameters, with the cells differing by the anchor.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkVoxelBoundaries32`, `checkVoxelBoundaries64`.

### GEO-VOXEL-003 — Ties follow the stated convention, and a ray with no direction does not move

- **Statement:** When boundaries coincide, `TIE_LOW` steps x then y then z, `TIE_HIGH` z then y then x, and `TIE_DIAGONAL` steps every tied axis at once (`crossed` is the bit set). A zero direction, a direction below `1e-30` in magnitude, a NaN or an infinity, and a NaN origin give a walker whose `advance` returns `-1`. `maxSteps` ends the walk. Rays through corners satisfy GEO-VOXEL-001 under all three conventions.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkVoxelTies32`, `checkVoxelWalk32`, `checkVoxelTies64`, `checkVoxelWalk64`.

### GEO-VOXEL-004 — A jump over an empty cube lands where the plain walk leaves it

- **Statement:** `skipEmpty(radius)` moves the walker to the cell the plain walk first enters outside the cube of `2 radius + 1` cells, with the same parameter (within `1e-3`), within a cell on a tied crossing, and the walk goes on from there; it does nothing for a non-positive radius or a ray that never leaves. A jump of a thousand cells has the error of one division.
- **Contract:** parameter within `1e-3` (f32).
- **Level:** Tested
- **Check:** `checkVoxelSkip32`, `checkVoxelSkip64`.

## Eight rays at a time

### GEO-RAYBATCH-001 — The reciprocal direction follows the zero rule, and the box kernel agrees with the scalar query

- **Statement:** `RayBatch::inverse(d)` is `1 / d` for `|d| >= 1e-30`, `+1e30` for a smaller magnitude and NaN for a NaN or an infinity. `rayBox` on eight lanes equals the scalar backend (hit flags exactly, distances within 4 ulp) and agrees with `Intersect3f::rayAabb` on hit and entry distance (within `1e-5` relative), but for a ray that grazes an edge to within rounding (fewer than one in five hundred).
- **Contract:** as stated.
- **Level:** Tested on random boxes (including flat ones) and rays (zero and tiny components, origins on slab planes).
- **Check:** `checkRbInverse`, `checkRbBoxRandom`, `checkRbShort`.

### GEO-RAYBATCH-002 — The box conventions: faces, zero direction, inside, NaN, empty

- **Statement:** A ray along a face hits it; one just outside a face, parallel, misses. An origin inside gives `tmin = 0` and the exit in `tmax`; on the surface pointing in, `0`. A zero direction hits (at `0`) inside the box and misses outside it. A NaN or infinite origin, an infinite or NaN direction miss. The empty box is a miss for every ray. A miss writes zeros. One ray against many boxes (`rayBoxes`) agrees with the scalar backend and the scalar query.
- **Contract:** exact in the hit flags.
- **Level:** Tested
- **Check:** `checkRbBoxHand`, `checkRbBoxes`.

### GEO-RAYBATCH-003 — The sphere kernel agrees with the scalar query

- **Statement:** Hit flag, and entry distance (the exit from inside), agree with `Intersect3f::raySphere` for every ray (distance within `5e-6` relative, from three Newton steps for the square root); a block with an extreme discriminant or direction length is computed by the scalar function; a ray behind, a miss, a zero direction, a NaN origin and a negative radius are misses.
- **Contract:** `5e-6` relative.
- **Level:** Tested, with directions from `1e-25` to `1e20` in length.
- **Check:** `checkRbSphere`.

### GEO-RAYBATCH-004 — The plane kernel agrees with the scalar query

- **Statement:** Distance (within 4 ulp) and hit flag equal `Intersect3f::rayPlane`: a ray parallel to the plane (including one in it) or meeting it behind the origin is a miss.
- **Contract:** 4 ulp.
- **Level:** Tested
- **Check:** `checkRbPlane`.

### GEO-RAYBATCH-005 — The ray-triangle kernel agrees with the scalar query

- **Statement:** For the batch of rays against one triangle, `t`, `u`, `v` and the hit flag equal `Intersect3f::rayTriangle` (within `1e-4` relative) except for a ray within rounding of an edge or of parallel (fewer than one in five hundred); a hit on a vertex or an edge counts; a ray in the plane, behind the origin or with a NaN is a miss; a degenerate triangle is a miss for every ray; the two backends agree.
- **Contract:** `1e-4` relative.
- **Level:** Tested
- **Check:** `checkRbTriangle`.

### GEO-RAYBATCH-006 — One ray against many triangles agrees with the scalar query

- **Statement:** As GEO-RAYBATCH-005 for one ray and triangles in structure-of-arrays form.
- **Contract:** as GEO-RAYBATCH-005.
- **Level:** Tested
- **Check:** `checkRbTriangles`.

## Angles without an arctangent

### GEO-ANGLE-001 — The pseudo-angle is monotone in the angle, below four, and exact on the axes and diagonals

- **Statement:** `PseudoAngle::value(dx, dz)` is `0`, `1`, `2`, `3` along `+x`, `+z`, `-x`, `-z`, `0.5`, `1.5`, `2.5`, `3.5` on the diagonals, independent of the length, in `[0, 4)` always (a vector a hair below `+x` is held at the largest f32 below `4`), `0` for the zero vector and for a NaN or an infinity; it increases with `atan2(dz, dx)` taken counter-clockwise from `+x`, and equals the f64 image of the angle to `3e-6`.
- **Contract:** monotone; `3e-6` absolute.
- **Level:** Tested over 30,000 random angle pairs.
- **Check:** `checkAnValues`, `checkAnMonotone`.

### GEO-ANGLE-002 — A bearing bin is the bin of the angle, except within rounding of an edge

- **Statement:** `AngleBins::bin(dx, dz)` equals `floor(atan2(dz, dx) mod 2pi / (2pi / bins))` computed in f64 from the same components, for 1 to 1000 bins and lengths from `1e-10` to `1e10`, except within a thousandth of a bin of an edge (the axes included): a few in a thousand at most; a result is always in `[0, bins)`; the zero vector and non-finite ones are in bin `0`; a table of fewer than one bin has one.
- **Contract:** exact but within `1e-3` of a bin of an edge.
- **Level:** Tested on 180,000 vectors.
- **Check:** `checkAnBins`.

### GEO-ANGLE-003 — The eight-lane pseudo-angle is the scalar one, bit for bit

- **Statement:** `AngleBatch32::pseudoAngle` on eight lanes equals `PseudoAngle::value` for every element, specials included (NaN, infinities, signed zeros); a short output is left alone.
- **Contract:** exact.
- **Level:** Tested for every length from 0 to 40.
- **Check:** `checkAnBatch`.

### GEO-ANGLE-004 — The eight-lane atan2 has an absolute error under 3e-7

- **Statement:** `AngleBatch32::atan2` is within `3e-7` radians of the f64 `atan2` of the same components (measured 2.6e-7 over 80,000 vectors), keeps the sign of a zero `y`, and equals `FastMath32::atan2Fast` bit for bit on blocks that contain a zero vector, an infinity or a NaN.
- **Contract:** `3e-7` absolute.
- **Level:** Empirical (measured) and Tested
- **Check:** `checkAnAtan2`.

### GEO-ANGLE-005 — The batch bins are the scalar bins

- **Statement:** `AngleBatch32::angleBins` equals `AngleBins::bin` for every element on both backends.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkAnBinsBatch`.

## Distance transforms

### GEO-FIELD-001 — The Chebyshev distance to the nearest solid cell, on both backends

- **Statement:** For random grids from one cell to `20 × 14 × 9`, densities from none to all, caps from 1 to 255, `chebyshev3` equals the brute-force minimum over the solid cells of the largest axis difference, capped, on the scalar two-pass chamfer and on the eight-lane relaxation; nothing past the grid is written.
- **Contract:** exact.
- **Level:** Tested against brute force.
- **Check:** `checkFdChebyshev`.

### GEO-FIELD-002 — The layout, the cap and the degenerate grids

- **Statement:** Cell `(x, y, z)` is at `x + nx (y + ny z)`; one solid corner of a `16³` section gives `min(max(x, y, z), cap)`; no solid cell gives `cap` everywhere, all solid gives `0`; a cap of `0` acts as `1` and a huge one as `255`; arrays too short or a size that is not positive write nothing.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkFdHand`.

### GEO-FIELD-003 — The city-block distance

- **Statement:** `manhattan3` equals the brute-force minimum over solid cells of the sum of the axis differences, capped.
- **Contract:** exact.
- **Level:** Tested against brute force.
- **Check:** `checkFdManhattan`.

### GEO-FIELD-004 — The squared Euclidean distance of a 2-D grid

- **Statement:** `euclideanSquared2` equals the brute-force minimum of `dx² + dy²` over the non-zero cells (exact in f32 for these sizes), and `1e20` everywhere for a grid with none.
- **Contract:** exact.
- **Level:** Tested against brute force.
- **Check:** `checkFdEuclid`.

## Swept boxes

### GEO-SWEPT-001 — The first contact of a moving box with a box

- **Statement:** `sweepAabbVsAabb` gives `t` as the fraction of the velocity at which the boxes first touch, the axis of the face and which way it faces: `0.5` for a box two away moving two, `0.4` for a fast box and a thin wall (no tunnelling). Wherever it claims a contact, the boxes touch there (depth within `1e-4` of zero on the axis named, not apart on the others) and did not overlap `0.002` earlier; wherever it claims a miss, no sample of the path overlaps by a clear margin.
- **Contract:** as stated; `EPSILON = 1e-7` (f32), `1e-14` (f64).
- **Level:** Tested on 6,000 random boxes and moves.
- **Check:** `checkSwHand32`, `checkSwRandom32`, `checkSwHand64`, `checkSwRandom64`.

### GEO-SWEPT-002 — Resting contact, overlap, zero velocity and NaN; the nearest in a list

- **Statement:** Moving into a face one rests against is a hit at `0`; along it or away from it is not; a move that ends exactly touching is a hit at `1`; a box already overlapping another is a hit at `0` with no axis; a zero velocity separated is a miss; a NaN anywhere is a miss. `sweepAgainstList` gives the smallest `t`, the lowest index among equals, `-1` for a miss, and limits `count` to the array.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkSwHand32`, `checkSwList32`, `checkSwHand64`, `checkSwList64`.

### GEO-SWEPT-003 — Slide and collide

- **Statement:** `moveAndCollide` moves a box by `delta` one axis at a time (`y`, then `x`, then `z`), stopping each at the first box in the way: a fall onto a floor from two above moves `-2` and blocks `y`; a fall with a sideways move lands then slides; a wall blocks `x`; a fast box stops at a thin wall; moving away from a face is free; a NaN move does nothing. After any random move the box overlaps no box it did not overlap before, moved the way it was asked and no farther, blocked axes moved less than asked and free ones exactly, and a single-axis move crosses no box on its path.
- **Contract:** as stated.
- **Level:** Tested on 2,500 random worlds.
- **Check:** `checkSwMove32`, `checkSwMoveRandom32`, `checkSwMove64`, `checkSwMoveRandom64`.

### GEO-SWEPT-004 — Stepping up a ledge

- **Statement:** `stepUp` with a blocked horizontal move, an `onGround` box and room to rise puts the box over a half-high step (raised `0.5`, onto its top); a step height that is too small, an airborne box or a ceiling in the way gives the plain, blocked move; an unblocked move is the plain move.
- **Contract:** exact in the horizontal distance, 4 ulp in the height.
- **Level:** Tested
- **Check:** `checkSwStep32`, `checkSwStep64`.

## Reach

### SIMD-REACH-001 — A point is within a sphere exactly when `distance² <= r²`

- **Statement:** `Reach32::spheres` and `Reach32::points` write `1` for the pairs with `dx² + dy² + dz² <= r²` and `0` otherwise on both backends, for every length from 0 to 79; a point on the surface is inside, a negative squared radius reaches nothing (a negative zero reaches only a coincident point), a NaN is outside; nothing past `n` is written, and short arrays are left alone.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkRcSpheres`, `checkRcPoints`, `checkRcHand`.

### SIMD-REACH-002 — The compaction lists the set entries in order

- **Statement:** `compactIndices` writes the positions of the non-zero entries of a mask, in increasing order, and returns how many, on both backends (masks of `0`, `1` and other non-zero values, lengths from 0 to 119); with an output exactly as long as the count it fits; one entry short it writes nothing and returns `-1`; a mask shorter than `n` gives `0`.
- **Contract:** exact.
- **Level:** Tested
- **Check:** `checkRcCompact`.
