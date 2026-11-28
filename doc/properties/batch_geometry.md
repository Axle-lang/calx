# Properties — box, clip-space and back-face culling kernels, clip-space vertex transforms and index addressing

The box, outcode and back-face kernels of `Cull32`, `Transform32::pointsClip` and `normals`, and `Addressing32` (wrap, clamp and mirror of integer
indices, floor and fraction on eight lanes, mip level and integer logarithm). f32. Format: [README](README.md). Checks are in
`tests/src/simd/cullclip_suite.axle` and `tests/src/numerics/addressing_suite.axle`.

The reference for addressing is the mathematical floor modulus; for culling, the signed distance of the corner of the box furthest along the plane normal.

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
