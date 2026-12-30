# Properties — box, clip-space and back-face culling kernels, clip-space vertex transforms and index addressing

The box, outcode and back-face kernels of `Cull32`, `Transform32::pointsClip` and `normals`, and `Addressing32` (wrap, clamp and mirror of integer
indices, floor and fraction on eight lanes, mip level and integer logarithm). f32. Format: [README](README.md). Checks are in
`tests/src/simd/cullclip_suite.axle` and `tests/src/numerics/addressing_suite.axle`.

The reference for addressing is the mathematical floor modulus; for culling, the signed distance of the corner of the box furthest along the plane normal.

### SIMD-CULL-006 — A box is culled exactly when its positive vertex is behind a plane

- **Statement:** `Cull32::boxes` on both backends marks the same boxes, and they are the boxes `Frustumf::classifyAabb` does not call `Outside`, at sizes 0 to 333 (tails included, a sentinel after the count untouched); every box whose bounding sphere is culled is culled, and boxes exist that the box test culls and the sphere test keeps. A short output writes nothing.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCullBoxes`.

### SIMD-CULL-004 — Clip-space outcodes

- **Statement:** The outcode of a vertex has bit 0 for `x < -w`, bit 1 for `x > w`, bit 2 for `y < -w`, bit 3 for `y > w`, bit 4 for a depth in front of the near plane (`z < -w`, or `z < 0` for zero-to-one depth), bit 5 for `z > w`; it is zero exactly when the vertex satisfies the six inequalities (a vertex exactly on a plane is inside); the two backends agree; all six bits occur in the test data. `triangleStatus` is 0 (reject) when the AND of the three codes is not zero, 1 (accept) when the OR is zero, 2 otherwise. A NaN sets no bit.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCullOutcodes`.

### SIMD-CULL-005 — Back faces from clip coordinates, before the divide

- **Statement:** For triangles with every `w > 0` and a screen area above `1e-3`, `backfaceMask` agrees with the sign of the area after the perspective divide (in f64), for either winding convention, on both backends; a triangle with any `w <= 0` is never reported back-facing (it belongs to the clipper); a zero-area triangle is back-facing; a NaN determinant is not.
- **Contract:** Exact (outside the `1e-3` margin).
- **Level:** Derived (the determinant of `(x, y, w)` is the screen orientation times the sign of `w0 w1 w2`), Tested
- **Check:** `checkCullBackface`.

### SIMD-TRANSFORM-006 — `pointsClip` is the matrix applied to `(p, 1)`

- **Statement:** At sizes 0 to 40 the four arrays hold `m * (x, y, z, 1)` within `1e-4` relative of `Mat4f::timesVector`, on both backends; the returned count is the input count, and `0` (nothing written) for a short output array; a sentinel after the count is untouched.
- **Contract:** `1e-4` relative (a product of several terms).
- **Level:** Tested
- **Check:** `checkPointsClip`.

### SIMD-TRANSFORM-007 — `normals` applies the normal matrix

- **Statement:** At sizes 0 to 40 the output is `Mat3f::timesVector` of each input within `1e-5`, on both backends; under a non-uniform scale the transformed normal stays perpendicular to the transformed tangent; too small an output gives count 0.
- **Contract:** `1e-5` relative.
- **Level:** Tested
- **Check:** `checkNormalsKernel`.

### SIMD-ADDRESS-001 — `repeat` is the floor modulus, for every index

- **Statement:** For every size from 1 to 130 and every index from -70,000 to 70,000 (18,200,130 pairs), and for sizes up to `2^30` and `i32` extremes and the neighbours of their multiples, and 200,000 random pairs, `Addressing32::repeat` and `wrapRepeat` equal `((i mod n) + n) mod n`; a size below one is one texel.
- **Contract:** Exact.
- **Level:** Tested exhaustively over the stated range; Derived for the rest (the quotient estimate is off by at most one, and one compare each way repairs it)
- **Check:** `checkWrapRepeat`.

### SIMD-ADDRESS-002 — Clamp and mirror

- **Statement:** For sizes 1 to 69 and indices -400 to 400, `wrapClamp` is the index limited to `[0, n-1]` and `mirror` / `wrapMirror` is the reflection of period `2 n` (`0 1 2 3 3 2 1 0 0 1 ..` for 4).
- **Contract:** Exact.
- **Level:** Tested exhaustively over the range
- **Check:** `checkWrapClampMirror`.

### SIMD-ADDRESS-003 — Floor and fraction on eight lanes

- **Statement:** For 160,000 coordinates (small, hundreds, millions up to `4e6`, exact integers, halves), `floorToI32X8` is `floor` and `fractX8` is `x - floor(x)` bit for bit, in `[0, 1)`; a tiny negative gives -1 (and its fraction is `0.99999994`, never `1.0`: `fract(-1e-9)` and `fract(-3e-8)`), minus zero gives 0; a NaN lane stays a NaN.
- **Domain:** `|x| < 2^22`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFloorFract`.

### SIMD-ADDRESS-004 — The mip level and the integer logarithm

- **Statement:** `mipLevelFromDerivatives` is `0.5 log2` of the longer footprint within `1e-5` over 20,000 random derivative sets (one texel per pixel is exactly 0, two is 1, a quarter is -2; zero derivatives give `-infinity`; a NaN in any of the four derivatives gives a NaN); `ilog2` is exact for every power of two and the number below it; `mipLevels(w, h)` is `ilog2(max) + 1`, `0` for a non-positive side, and `ilog2(x)` is `-1` for `x <= 0` (the same conventions as `Pack32`, which owns them).
- **Contract:** `1e-5` absolute (the level); exact (the integers).
- **Level:** Tested
- **Check:** `checkMipLevel`.
