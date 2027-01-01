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

### INT-FLOOR-001 — `floorF64ToI32` and `ceilF64ToI32` are the floor and ceiling, with the cast's saturation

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

- **Statement:** `isPow2` is true exactly for `2^k` (`k` from 0 to 61), `ilog2(2^k) = k` and `ilog2(2^k - 1) = k - 1`, `ilog2(0) = -1`, `nextPow2(n)` is the least power of two not below `n` for every `n` from 1 to 3000 (checked against a loop), `nextPow2` of `2^62 + 1` is `0` (not representable), and `clampI32` and `clampI64` limit to `[lo, hi]`.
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

- **Statement:** For 3,000 random pairs of rectangles on a 16 by 16 grid (empty ones included), `intersection` contains exactly the points in both, `union` contains every point of either, `intersects` is true exactly when a point is shared (and is symmetric), `isEmpty` is true exactly when no point is inside, `area` counts the points, an empty rectangle is the identity of `union`, and `area` does not overflow at 100,000 by 100,000.
- **Domain:** any 32-bit coordinates.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkIntRect`.

### NOISE-HASH-001 — `mix64` and the 64-bit combiners reproduce their reference outputs

- **Statement:** `mix64(0) = 0`, `mix64(1) = 0x5692161D100B05E5`, `mix64(2) = 0xDBD238973A2B148A`, `mix64(2^64 - 1) = 0xB4D055FCF2CBBD7B` (the SplitMix64 finaliser, which `stafford13` is); `hash3i` and `hash2i` give the reference values for six lattice points; the origin does not hash to zero; `-1` and `4294967295` are different lattice points; swapping coordinates, or changing the seed, changes the hash.
- **Domain:** every 64-bit input.
- **Contract:** Exact.
- **Level:** Tested against values computed outside the library
- **Check:** `checkHashMix`.

### NOISE-HASH-002 — The 32-bit hashes avalanche, and the lane forms equal the scalar forms

- **Statement:** `lowbias32` and the combiners `hash2i32` / `hash3i32` reproduce their reference values; flipping any one bit of any one input of `hash3i32` flips between 15 and 17 of the 32 output bits on average over 1,500 random inputs (all 128 input bits checked), and one bit of `x` in the 64-bit `hash3i` flips between 30 and 34 of 64 on average (all 64 bits checked); `hash2X8`, `hash3X8` and `lowbias32X8` equal the scalar function on each of eight lanes for 400 random vectors.
- **Domain:** every input.
- **Contract:** Exact for the lane equality; the avalanche bounds are those stated.
- **Level:** Tested (an empirical measure of mixing, not a proof)
- **Check:** `checkHashMix`, `checkHashAvalanche`, `checkHashLanes`.

### NOISE-HASH-003 — Hashed bits become floats in `[0, 1)`, never one

- **Statement:** `hashFloat01(2^64 - 1) = 1 - 2^-53`, `hashFloat01F32(2^64 - 1) = 1 - 2^-24`, `unit32(2^32 - 1)` and every lane of `unitX8(-1)` are `1 - 2^-23`; zero maps to zero; `signedUnitX8` maps zero to `-1` and all ones to just below one; over 250,000 hashes every conversion is inside `[0, 1)` and the mean is within 0.003 of one half.
- **Domain:** every bit pattern.
- **Contract:** Exact at the extremes; uniform to the stated mean.
- **Level:** Tested
- **Check:** `checkHashUnit`.

### NOISE-HASH-004 — A lattice hash is a pure function

- **Statement:** The same lattice point and seed give the same 64-bit and 32-bit hash.
- **Domain:** every input.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkHashUnit`.

### NOISE-RNG-001 — `SplitMix64` gives the published sequence

- **Statement:** From seed 0 the first five outputs are `0xE220A8397B1DCDAF`, `0x6E789E6AA1B965F4`, `0x06C45D188009454F`, `0xF88BB8A8724C81EC`, `0x1B39896A51A8749B`; from seed 1234567 the first three are the reference values; 100 outputs equal those of the test suites' own generator.
- **Domain:** every seed.
- **Contract:** Exact.
- **Level:** Tested against the published algorithm
- **Check:** `checkRngSplitMix`.

### NOISE-RNG-002 — `Xoroshiro128pp` gives the published sequence, and four streams on lanes equal four scalar ones

- **Statement:** Seeded through SplitMix64, seed 42 gives `0xE88AF6CAEF1D3C23`, `0x54A303B2A5A54931`, `0xF370812CCD646345`, `0x345839C63F9ABB35`, `0x57C3B20E1A93EB7F`, `0x178A65C896610064` and seed 0 gives `0x6F68E1E7E2646EE1`, `0xBF971B7F454094AD`, `0x48F2DE556F30DE38`; an all-zero state is replaced; `Xoroshiro128ppX4` stream `k` equals the scalar generator seeded with `seed + k` for 500 steps; `fill` writes streams 0, 1, 2, 3, 0, ... and handles a count that is not a multiple of four.
- **Domain:** every seed.
- **Contract:** Exact.
- **Level:** Tested against the published algorithm
- **Check:** `checkRngXoroshiro`.

### NOISE-RNG-003 — `Pcg32` gives the reference outputs of `pcg32_srandom(42, 54)`

- **Statement:** The first six outputs are `0xA15C02B7`, `0x7B47F409`, `0xBA1D3330`, `0x83D2F293`, `0xBFA4784B`, `0xCBED606E`; another stream constant gives a different output from the same state.
- **Domain:** every state and stream.
- **Contract:** Exact.
- **Level:** Tested against the reference implementation
- **Check:** `checkRngPcg`.

### NOISE-RNG-004 — Bounded integers are in range and unbiased

- **Statement:** `reduce(0, n) = 0` and `reduce(2^32 - 1, n) = n - 1`; `threshold(n) = 2^32 mod n` (6 for 10, 0 for 16, 1 for 3); 140,000 draws of `nextBounded(7)` from each of SplitMix64, Xoroshiro128++ and PCG32 fall in `[0, 7)` with every bucket between 19,400 and 20,600 (expected 20,000); a bound of one is always zero.
- **Domain:** `n > 0`.
- **Contract:** Exact range; uniform to the stated bucket bounds.
- **Level:** Tested
- **Check:** `checkRngBounded`.

### NOISE-RNG-005 — Random bits become floats in `[0, 1)`, never one

- **Statement:** `toUnitF64(0) = 0`, `toUnitF64(2^64 - 1) = 1 - 2^-53`, `toUnitF32(0) = 0`, `toUnitF32(2^32 - 1) = 1 - 2^-24`; 200,000 draws of each generator float are in `[0, 1)`.
- **Domain:** every bit pattern.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkRngUnit`.

### NOISE-RNG-006 — `JavaRandom` reproduces `java.util.Random`

- **Statement:** Seed 42 gives `nextInt()` = `-1170105035`, `234785527`, `-1360544799`; `nextInt(100)` = 30, 63, 48, 84, 70, 25; `nextInt(16)` (a power of two) = 11, 0, 10, 0; `nextLong()` = `-5025562857975149833`, `-5843495416241995736`; `nextDouble()` = `0.7275636800328681`, `0.6832234717598454`; `nextFloat()` and `nextBoolean()` the reference values; `nextGaussian()` agrees within 2 ulp (the platform `ln` against fdlibm's); seeds `-1`, 0 and 123456789012345 give their reference `nextInt()` pairs; `setSeed` restarts the stream.
- **Domain:** every seed; `nextInt(bound)` needs `bound > 0`.
- **Contract:** Exact, except `nextGaussian` (2 ulp).
- **Level:** Tested against the algorithm as `java.util.Random` documents it
- **Check:** `checkRngJava`.

### NOISE-PERLIN-001 — A permutation table is a permutation, and the Java shuffle reproduces Java's table

- **Statement:** `identity`, Perlin's reference table, `fromSeed` (60 seeds) and `fromDraws` (draws out of range clamped) all hold each of `0..255` exactly once; `fromDraws` driven by `nextInt(256 - i)` of `java.util.Random(42)` gives the table whose first sixteen entries are `186, 199, 62, 151, 58, 171, 11, 27, 31, 102, 36, 148, 96, 130, 170, 16`, last four `98, 239, 167, 79` and weighted checksum 4355700, and `fromJavaRandom` is the same table; different seeds give different tables; a short draw array gives the identity.
- **Domain:** any draws.
- **Contract:** Exact.
- **Level:** Tested against a reference computed outside the library
- **Check:** `checkPerlinPermutation`.

### NOISE-PERLIN-002 — Improved Perlin noise reproduces the reference values, is zero on the lattice, bounded, smooth and periodic

- **Statement:** With Perlin's reference permutation `perlin3(3.14, 42, 7) = 0.13691995878400012` (the value his reference code prints) and ten further points agree with a reference computed outside the library within `2e-15`, negative coordinates included; the same for three points of the Java-shuffled table; the noise is exactly zero at 2,000 random integer points; over 120,000 random points it stays inside `(-1, 1)` and reaches below `-0.85` and above `0.85`; shifting a coordinate by 256 changes nothing (`1e-9`); a step of `1e-6` in each coordinate moves it by less than `2e-5`; `fade` is 0, 0.5, 1 at 0, 0.5, 1, strictly increasing over 1,000 steps, with slope zero at the ends; `gradient(h)` dotted with a point equals `grad(h, ...)` for 32 selectors.
- **Domain:** every finite coordinate (precision degrades as the coordinate grows: the fraction `x - floor(x)` is exact, so a coordinate of `2^40` has 12 bits of fraction).
- **Contract:** `2e-15` against the reference; bounded by one.
- **Level:** Tested against values computed outside the library
- **Check:** `checkPerlinValues`, `checkPerlinProperties`.

### NOISE-PERLIN-003 — The row kernel equals the scalar function sample for sample

- **Statement:** For 60 random rows (length 1 to 300, steps of either sign and magnitude, 0.01 and 1) `perlinRow3(perm, x0, dx, n, y, z, out)` has `out[i] = perlin3(perm, x0 + i dx, y, z)` exactly (up to the sign of a zero); a row along a lattice line is zero; a row with `out` too short, or `n = 0`, writes nothing.
- **Domain:** any row.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkPerlinRow`.

### NOISE-PERLIN-004 — Octave sums are normalised, the row form equals the scalar sum, one table per octave is the hand sum

- **Statement:** `octaves3` with one octave is `perlin3`; over 20,000 points six octaves stay in `[-1, 1]` and reach beyond `+-0.4`; `octavesRow3` equals `octaves3` sample for sample within `1e-13` (20 rows, 8 octaves); `octaves3Multi` with three separate tables equals `(n0 + n1/2 + n2/4) / 1.75` of the three noises to `1e-14`, and an array too short for the octaves gives zero.
- **Domain:** `count >= 0`.
- **Contract:** Normalised to `[-1, 1]`; the row and multi forms to the stated tolerance.
- **Level:** Tested
- **Check:** `checkPerlinOctaves`.

### NOISE-PERLIN-005 — Simplex noise reproduces the reference values and is bounded and smooth

- **Statement:** `simplex2` and `simplex3` (scaled by 70 and 32) agree with a reference computed outside the library at five and four points within `2e-15`; zero at the origin; over 150,000 points both stay within `+-1.001` and reach beyond `+-0.8`; a step of `1e-6` moves the sum of both by less than `2e-5`.
- **Domain:** every finite coordinate.
- **Contract:** `2e-15` against the reference.
- **Level:** Tested against values computed outside the library
- **Check:** `checkPerlinSimplex`.

### NOISE-PERLIN-006 — Value noise is the lattice hash at lattice points, bounded, continuous, seed dependent

- **Statement:** At 2,000 random lattice points `value2` and `value3` are exactly `hashFloat01(hash) * 2 - 1`, in `[-1, 1)`; over 100,000 points the range is `[-1, 1)` with extremes beyond `+-0.9`, the mean of the sum is within 0.01 of zero, a step of `1e-6` moves the sum by less than `3e-5`, the same call twice gives the same bits, and a different seed gives a different value at more than 99 percent of points.
- **Domain:** every finite coordinate.
- **Contract:** Exact at lattice points.
- **Level:** Tested
- **Check:** `checkPerlinValueNoise`.

### NOISE-PERLIN-007 — Fractal sums are bounded, one octave is the base noise, and warping is bounded and deterministic

- **Statement:** `fbmPerlin2`, `fbmSimplex3` and `fbmValue2` of five octaves are within `[-1, 1]` at 5,000 points; one octave equals the base noise exactly (`fbmSimplex3` equals `octaves3`); no octaves gives zero; `warp2` with zero strength is the identity, with strength `s` moves each coordinate by at most `1.001 s`, and is deterministic; `warp3` likewise; a real strength moves a point.
- **Domain:** `octaves >= 0`.
- **Contract:** Bounded by one; the warp by its strength.
- **Level:** Tested
- **Check:** `checkPerlinFractal`.

### NOISE-N32-001 — The f32 fade is the quintic, and the lane form equals it

- **Statement:** `fadeX8` equals `fade` in each lane (`1e-6`, 4,000 values), `fade` equals the f64 fade rounded (`1e-6`), and `fade(0) = 0`, `fade(1) = 1`, `fade(0.5)` within one ulp of 0.5.
- **Domain:** `[0, 1]`.
- **Contract:** `1e-6`.
- **Level:** Tested
- **Check:** `checkN32Fade`.

### NOISE-N32-002 — `floorX8` and `cellX8` are the floor and its integer, with no float-to-integer conversion

- **Statement:** For every multiple of `1/8` in `[-500, 500]` and 40,000 random values up to `+-4,194,000` (just inside `2^22`), `floorX8` equals the library `floor` bit for bit and `cellX8` equals it as an integer; minus zero, tiny values of both signs and the neighbours of `+-1` are correct.
- **Domain:** every float for `floorX8`, `|x| < 2^22` for `cellX8`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkN32Floor`.

### NOISE-N32-003 — The lane gradient equals the scalar gradient for every selector

- **Statement:** For 16,000 random lanes (random selector bits above bit 4 included) `gradX8` equals `grad3` and `grad2X8` equals `grad2` exactly (up to the sign of a zero); the sixteen 3D selectors agree with the f64 gradient of `Noise64` within `1e-6`.
- **Domain:** every selector, coordinates in `[-1, 1]`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkN32Gradient`.

### NOISE-N32-004 — Hashed gradient noise is zero on the lattice, bounded and smooth, and the lane form equals the scalar form

- **Statement:** `perlin3` and `perlin2` are exactly zero at 2,000 random integer points under random seeds; over 160,000 points (coordinates to `+-1000`) the lane forms equal the scalar forms within `2e-5`, `perlin3` stays inside `(-1, 1)` and beyond `+-0.7`, `perlin2` inside `(-1.2, 1.2)` and beyond `+-0.6`; a step of 0.001 moves `perlin3` by less than 0.004; the same call twice gives the same bits and seeds 1 and 2 differ at more than 99 percent of 1,000 points.
- **Domain:** `|coordinate| < 2^22`.
- **Contract:** `2e-5` between lanes and scalar (a fused multiply-add on one and not the other).
- **Level:** Tested
- **Check:** `checkN32Perlin`.

### NOISE-N32-005 — Hashed value noise and the f32 fractal sums

- **Statement:** `value2X8` equals `value2` within `2e-5` and `fbmValue2X8` / `fbmPerlin3X8` equal `fbmValue2` / `fbmPerlin3` within `4e-5` at 80,000 points; all stay inside `(-1, 1)`; `value2` reaches beyond `+-0.9`; at 1,000 lattice points it is exactly the lattice hash; no octaves gives zero and one octave equals `value2`.
- **Domain:** `|coordinate| < 2^22`.
- **Contract:** `4e-5` between lanes and scalar.
- **Level:** Tested
- **Check:** `checkN32Value`.

### NOISE-INTERP-001 — The trilinear blend is exact at the corners, bounded by them, reproduces affine fields, and the lanes are eight independent cells

- **Statement:** At the eight corners `lerp` returns the corner exactly; for 2,000 random batches the eight-lane `lerpX8` equals the scalar `lerp` of each lane's corners and fractions within `1e-5`, and the blend lies within the range of its eight corners (`1e-5`); for 1,000 random affine fields `a + bx x + by y + bz z` the blend is the field within `2e-5`; the f64 form is exact at a corner and gives 4.5 at the centre of the corners 1 to 8.
- **Domain:** fractions in `[0, 1]`.
- **Contract:** Exact at corners; `1e-5` between lanes and scalar.
- **Level:** Tested
- **Check:** `checkInterpTrilinear`.

### NOISE-INTERP-002 — The eight corner weights are non-negative, sum to one, and their dot product is the blend

- **Statement:** For 2,000 random points `weights8` has eight non-negative lanes that sum to one within `2e-6`, lane 0 is `(1 - tx)(1 - ty)(1 - tz)`, lane 7 is `tx ty tz` and lane 5 is `tx (1 - ty) tz` (`1e-6`); `lerp8` of eight random corners equals `lerp` within `1e-5`; at a corner the vector is a unit vector (lane 5 for `(1, 0, 1)`).
- **Domain:** fractions in `[0, 1]`.
- **Contract:** `1e-5`.
- **Level:** Tested
- **Check:** `checkInterpWeights`.

### NOISE-INTERP-003 — `fillCell` is the trilinear interpolant at every sample of the cell

- **Statement:** For seven cell shapes (4 by 8 by 4, 8 by 4 by 2, 16 by 2 by 3, 5 by 3 by 2, 1 by 1 by 1, 3 by 7 by 4, 12 by 5 by 9; the first dimension a multiple of the vector width or not) and 20 random corner sets each, every sample of `Trilinear::fillCell` (at an offset of three) equals `lerp` at the fractions `(x / nx, y / ny, z / nz)` within `3e-5` and every sample of `Trilinear64::fillCell` within `3e-14`; the guard entries before and after the block are untouched; with an output too short or a size not positive nothing is written; the first sample is the corner `c000`.
- **Domain:** positive sizes; `at + nx ny nz` within the output.
- **Contract:** `3e-5` (f32), `3e-14` (f64).
- **Level:** Tested
- **Check:** `checkInterpFillCell`.

### NOISE-INTERP-004 — The bilinear blend, in lanes and as weights

- **Statement:** `Bilinear::lerp` is exact at the four corners and 2.5 at the centre of 1, 2, 3, 4; `lerpX8` equals `lerp` in each lane (`1e-5`, 500 batches); `weights4` has four weights summing to one (`2e-6`), zeros in lanes 4 to 7, and its dot product with four corners is the blend.
- **Domain:** fractions in `[0, 1]`.
- **Contract:** `1e-5`.
- **Level:** Tested
- **Check:** `checkInterpBilinear`.

### NOISE-INTERP-005 — The Catmull-Rom weights sum to one, pass through the middle points, and reproduce lines

- **Statement:** `weights(0) = (0, 1, 0, 0)` and `weights(1) = (0, 0, 1, 0)` exactly; for 16,000 random parameters the four weights sum to one (`3e-6`), the eight-lane `weights8` equals `weights` in each lane (`2e-6`), and four equally spaced points on a line give the line at `1 + t` (`2e-5`); `interpolate(3, 5, 7, 2, 0)` is 5 and `interpolate(3, 5, 7, 2, 1)` is 7.
- **Domain:** `t` in `[0, 1]`.
- **Contract:** `2e-6` (weights), `2e-5` (lines).
- **Level:** Tested
- **Check:** `checkInterpCatmullRom`.

### NOISE-SPLINE-001 — The Hermite spline table reproduces a multipoint cubic spline

- **Statement:** For the table of locations `-1, -0.3, 0.2, 1`, values `0.1, 0.5, 0.2, 0.9` and slopes `0.5, 2, -1, 0.3`, `evaluate` agrees with a reference computed outside the library at nine points (`2e-6`; the f64 form at four points within `1e-15`); the curve passes through every table point (`1e-6`) with the point's slope on both sides (central differences within 0.01), is linear with the end slopes outside the table (`-3` and `3`), a table of one point is a line, an empty table or arrays shorter than `n` give zero, a NaN gives a NaN, and a table whose values lie on a line with that slope reproduces the line at 2,000 points (`2e-5`).
- **Domain:** increasing locations.
- **Contract:** `2e-6` against the reference.
- **Level:** Tested against values computed outside the library
- **Check:** `checkSplineValues`, `checkSplineProperties`.

### NOISE-SPLINE-002 — `evaluateMany` is `evaluate` over a column

- **Statement:** `evaluateMany` gives, for 50 values, exactly the `evaluate` of each; with arrays shorter than `count` nothing is written.
- **Domain:** any column.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSplineProperties`.

### NOISE-SMOOTH-001 — The smooth steps are clamped, S-shaped and the same in the lanes

- **Statement:** `smoothstep(0, 1, -1) = 0`, `smoothstep(0, 1, 2) = 1`, the midpoint of every edge pair is one half (one ulp), a NaN gives a NaN (scalar and lanes); the eight-lane forms equal the scalar ones within `2e-6` at 8,000 values and stay within `[0, 1.000001]`; `clamp01X8` equals `clamp01` exactly; over 1,000 steps both curves are non-decreasing to `1e-6` (the Horner form can dip by an ulp near one).
- **Domain:** `edge0 < edge1`.
- **Contract:** `2e-6` between lanes and scalar.
- **Level:** Tested
- **Check:** `checkSmoothSteps`.

### NOISE-LDS-001 — The radical inverse mirrors the digits and is stratified

- **Statement:** `radical(0, 2) = 0`, `radical(1..4, 2) = 1/2, 1/4, 3/4, 1/8` exactly; base 3 gives `1/3, 2/3, 1/9, 4/9` and base 5 gives `1/5` and `2/5 + 1/25` (to 3 ulp); `radical2` equals `radical(n, 2)` exactly for 5,000 values; the first 1,024 base-2 points fall exactly one into each interval of width `1/1024`, and the first 729 base-3 points one into each of width `1/729`; 20,000 values of each form and of the Halton point are in `[0, 1)`, and `radical2(2^32 - 1)` is just below one.
- **Domain:** `base >= 2`.
- **Contract:** Exact in base 2; 3 ulp in the others.
- **Level:** Tested
- **Check:** `checkLdsHalton`.

### NOISE-LDS-002 — R2 and the Kronecker sequences stay in `[0, 1)` and are even

- **Statement:** `R2::point(0)` is `(0.5, 0.5)` and `R2::point(1)` is `(0.2548776662466927, 0.0698402909980532)` (`1e-15`); 50,000 points of R2 and of the golden sequence are in `[0, 1)`; at most three of the first 1,024 golden points fall in any interval of width `1/1024`; `step` repeated equals the closed form `offset` (`1e-12`, 2,000 steps), never returns `1.0` (checked at `0.9999999999999999 + 1e-16`), and 50 random per-pixel starts keep at most three of 256 frames in any of 256 bins.
- **Domain:** frames below `2^30`.
- **Contract:** `1e-12` between recurrence and closed form.
- **Level:** Tested
- **Check:** `checkLdsKronecker`.

### NOISE-LDS-003 — The Sobol sequence is a net, in the right order, and the generator is the closed form

- **Statement:** The first four points are `(0, 0), (1/2, 1/2), (3/4, 1/4), (1/4, 3/4)`; the first `2^k` points for `k` = 4, 8, 10 and the aligned blocks starting at `5 * 256` and `13 * 1024` put exactly one point in every aligned elementary rectangle of area `2^-k`, for every one of the `k + 1` shapes; 30,000 points are in `[0, 1)`; `next` returns, for 5,000 steps, exactly the points `point(n)`.
- **Domain:** `n` below `2^32`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLdsSobolNet`, `checkLdsSobolOrder`.

### NOISE-LDS-004 — Owen scrambling keeps the net, changes the points, and is a bijection

- **Statement:** For eight seeds the scrambled first 256 points and the block at `3 * 256` are still a net; two further seeds give points that differ in both coordinates from the unscrambled ones and from each other at more than 190 of 200 indices; `scramble` maps 50,000 pairs of inputs differing in one bit to different outputs; the mean of `x y` over 1,024 scrambled points is within 0.002 of one quarter; the points are in `[0, 1)`.
- **Domain:** every seed.
- **Contract:** Exact for the net.
- **Level:** Tested
- **Check:** `checkLdsScramble`.

### NOISE-LDS-005 — The sequences have a fraction of white noise's discrepancy

- **Statement:** Over 2,048 points and the 576 anchored boxes `[0, a/25) x [0, b/25)`, the largest deviation of a box's point fraction from its area is 0.037 for white noise and 0.0028, 0.0021 and 0.0021 for Halton, R2 and Sobol (each below half the white-noise value and below 0.012); with 1,024 points on a 32 by 32 grid R2 leaves about 20 percent of the cells empty (209) where white noise leaves about 37 percent (378).
- **Domain:** the sizes tested.
- **Contract:** The bounds stated.
- **Level:** Tested (an empirical comparison under fixed seeds)
- **Check:** `checkLdsDiscrepancy`.

### NOISE-LDS-006 — The sampling maps are unit length, in range, and have the stated density

- **Statement:** Over 200,000 points: `cosineHemisphere`, `uniformHemisphere` and `uniformSphere` give unit vectors (`1e-12`) with `z >= 0` for the hemispheres; the mean `z` is `2/3` for the cosine density (`0.004`) and `1/2` for the uniform one, the sphere has mean `x` zero (`0.006`) and `E[z^2] = 1/3`; `concentricDisc` stays inside the unit disc with `z = 0`, has `E[r^2] = 1/2` and a quarter of its points inside the radius `1/2`, and maps the centre to the centre; the f32 forms are unit length (`2e-6`) and agree with the f64 ones; the golden spiral of 4,096 points has unit vectors in the upper hemisphere with the means `1/2` (uniform, `5e-4`) and `2/3` (cosine, `1e-3`), mean `x` zero (`2e-3`), and its first and last slices are near the pole and the horizon.
- **Domain:** `u`, `v` in `[0, 1)`; `0 <= k < n` for the spiral.
- **Contract:** The tolerances stated.
- **Level:** Tested (Monte Carlo under fixed seeds)
- **Check:** `checkLdsMaps`, `checkLdsSpiral`.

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

### NOISE-RNG-007 — the draws of `Pcg32` beyond 32 bits

- **Statement:** `next64` is two draws, the first high (`0xA15C02B77B47F409` for the reference seed 42, stream 54); `nextF64` is in `[0, 1)`; `range(lo, hi)` in `[lo, hi)`, across the whole of `i32` too; `nextBool` is fair within five standard deviations on 20,000 draws; each value of a six-element `permutation` reaches each place equally often within five standard deviations on 36,000 draws.
- **Domain:** as stated.
- **Contract:** Exact for the constructions; statistical for the uniformity.
- **Level:** Tested
- **Check:** `checkFndPcg` in `tests/src/numerics/foundations_suite.axle`.

### NOISE-RNG-008 — `nextBoundedReference` is `pcg32_boundedrand`

- **Statement:** Equal draw for draw to the rejection loop of the reference code for bounds 1 to 97; `0` for a bound of 0. Its numbers differ from those of `nextBounded` (Lemire), which is the faster of the two.
- **Domain:** any bound.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFndPcg` in `tests/src/numerics/foundations_suite.axle`.

### NOISE-RNG-009 — saving, restoring and jumping

- **Statement:** A generator rebuilt from `stateWord` and `streamWord` continues the sequence; `advance(k)` equals `k` calls of `next32` for `k` from 0 to 199, and `advance(0 - k)` goes back.
- **Domain:** any state.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFndPcg` in `tests/src/numerics/foundations_suite.axle`.
