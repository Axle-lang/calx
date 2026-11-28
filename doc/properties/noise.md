# Properties — noise, hashes, random numbers, low-discrepancy sequences, exact integers and splines

Procedural noise and what it is built from: gradient and value noise in f64 (with a Java-exact permutation) and f32 (with eight
lanes), integer hashes and the generators `java.util.Random` and its relatives, low-discrepancy points for
sampling, trilinear and cubic interpolation, and the integer arithmetic (floor division, chunk coordinates, z-order keys) that
truncating division gets wrong at the first negative number. Format: [README](README.md).

Checks are in `tests/src/scalar/intmath_suite.axle`, `tests/src/numerics/random_suite.axle`, `tests/src/numerics/noise_suite.axle`,
`tests/src/numerics/interp_suite.axle` and `tests/src/numerics/lowdiscrepancy_suite.axle`. The integer functions are checked
over a whole range against the mathematical definition (floor division at 96,000 pairs, z-order keys at every point of a 256 by
256 square and a 32 by 32 by 32 cube), the generators against the outputs their authors publish, the hashes by measuring how many
output bits flip when one input bit does, and every eight-lane form against its scalar form, bit for bit where the arithmetic
is the same.

---

### INT-FLOORDIV-001 — `floorDiv` and `floorMod` are the mathematical floor division, for negatives too

- **Statement:** For every `a` and every non-zero `b` of a range (`a` in `[-600, 600]`, `b` in `[-40, 40]`), `a = floorDiv(a, b) b + floorMod(a, b)`, the remainder lies in `[0, b)` for a positive `b` and in `(b, 0]` for a negative one, and the quotient equals `floor(a / b)` computed in f64; the 64-bit forms agree with the 32-bit ones and give the right answer at the extremes of the dividend. `floorDiv(-7, 4) = -2` and `floorMod(-7, 4) = 1`, where `/` and `%` give `-1` and `-3`.
- **Domain:** a non-zero divisor, and not `MIN / -1`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkIntFloorDiv`.

### INT-SLOT-001 — `slotOf` is the modulo in `[0, side)` with one division

- **Statement:** For `c` in `[-1000, 1000]` and every `side` from 1 to 39, `slotOf(c, side)` equals `floorMod(c, side)` and lies in `[0, side)`; in a ring of 33, consecutive coordinates are consecutive slots modulo 33.
- **Domain:** `side > 0`, any value (odd included).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkIntSlotChunk`.

### INT-CHUNK-001 — `chunkSplit` is the floor division by `2^bits` and the matching remainder

- **Statement:** For `x` in `[-2000, 2000]` and `bits` from 0 to 8, `chunkSplit(x, bits)` has `chunk = floorDiv(x, 2^bits)` and `local = floorMod(x, 2^bits)`, and `chunkJoin` restores `x`; `-1` is chunk `-1` local `15` in chunks of 16, `-16` is chunk `-1`, `-17` is chunk `-2`.
- **Domain:** `0 <= bits <= 30`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkIntSlotChunk`.

### INT-FLOOR-001 — `floorToInt` and `ceilToInt` are the floor and ceiling, with the cast's saturation

- **Statement:** At every multiple of `1/8` in `[-60, 60]` and on 20,000 random draws, the f32 and f64 forms equal the library `floor` / `ceil` as integers; a tiny negative is `-1` for the floor, minus zero is zero, a NaN is zero, and a value beyond the range (an infinity included) saturates to `i32`'s `MIN` or `MAX` (the correction never wraps).
- **Domain:** every float.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkIntFloorToInt`.

### INT-FRACT-001 — `fract` is in `[0, 1)`, never one

- **Statement:** On 20,000 random draws `fract` is in `[0, 1)` and equals `x - floor(x)` within one ulp; for a tiny negative value (`-1e-9` in f32), where `x - floor(x)` rounds to exactly `1`, `fract` is `0.99999994` (the largest f32 below one); a NaN or an infinity gives a NaN.
- **Domain:** every float.
- **Contract:** Exact below one; at most one ulp from `x - floor(x)`.
- **Level:** Tested
- **Check:** `checkIntFract`.

### INT-POW2-001 — The power-of-two toolbox

- **Statement:** `isPow2` is true exactly for `2^k` (`k` from 0 to 61), `ilog2(2^k) = k` and `ilog2(2^k - 1) = k - 1`, `ilog2(0) = -1`, `nextPow2(n)` is the least power of two not below `n` for every `n` from 1 to 3000 (checked against a loop), `nextPow2` of `2^62 + 1` is `0` (not representable), and `clampI` limits to `[lo, hi]`.
- **Domain:** as stated.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkIntPow2`.

### INT-MORTON-001 — The z-order key interleaves the bits and decodes back

- **Statement:** For every `(x, y)` of a 256 by 256 square and 20,000 random 16-bit pairs, and for every `(x, y, z)` of a 32 by 32 by 32 cube and 20,000 random 21-bit triples, decoding the key gives the coordinates back; `x` occupies the bits `2i` (2D) or `3i` (3D), `y` the next, `z` the next; a 3D key has no bit above 62; the eight points of one aligned 2 by 2 by 2 cell have keys within a range of 7.
- **Domain:** non-negative coordinates below `2^16` (2D) or `2^21` (3D); higher bits are dropped.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkIntMorton`.

### INT-RECT-001 — `IRect` is the set algebra of half-open integer rectangles

- **Statement:** For 3,000 random pairs of rectangles on a 16 by 16 grid (empty ones included), `intersect` contains exactly the points in both, `unionWith` contains every point of either, `overlaps` is true exactly when a point is shared (and is symmetric), `isEmpty` is true exactly when no point is inside, `area` counts the points, an empty rectangle is the identity of `unionWith`, and `area` does not overflow at 100,000 by 100,000.
- **Domain:** any 32-bit coordinates.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkIntRect`.

### INT-DIV255-001 — `div255` is `round(x / 255)` exactly

- **Statement:** `(x + 128 + ((x + 128) >> 8)) >> 8` equals `(x + 127) / 255` (integer division) for every `x` in `0..65025`, and `mulDiv255(a, b)` equals `(a b + 127) / 255` for all 65,536 pairs of bytes; `mulDiv255(255, b) = b` and `mulDiv255(0, b) = 0`.
- **Domain:** `0 <= x <= 65025`.
- **Contract:** Exact.
- **Level:** Tested exhaustively
- **Check:** `checkIntDiv255`.

### INT-LERP255-001 — `lerpU8` is the rounded mix of two bytes

- **Statement:** `lerpU8(a, b, 0) = a` and `lerpU8(a, b, 255) = b` for all 65,536 pairs; `lerpU8(a, b, t)` equals `(a (255 - t) + b t + 127) / 255` over 52 `a`, 37 `b` and all 256 `t`.
- **Domain:** bytes `a`, `b`, `t`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkIntLerp255`.
