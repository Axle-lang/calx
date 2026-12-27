# Cells, bits, water, light in media, sun and moon

Sheets of the integer vectors and boxes, the packed runs and bit streams, the disjoint sets, topological order and sparse set, the
assembled shallow-water face, caustics, phase functions, media, the Earth's air, and the places of sun and moon. The figures are
the worst measured at x86-64-v2 and x86-64-v3.

## Integer vectors and boxes

### VECI-ARITH-001 — integer vector arithmetic

- **Statement:** `plus`, `minus`, `times`, `scaled`, `negated`, `minWith`, `maxWith` act component by component; `dot`, `manhattanTo` and `chebyshevTo` are computed in 64 bits.
- **Domain:** every `i32`; the component arithmetic wraps modulo 2^32. `dot` of a `Vec3i` can wrap when all components are at `MIN`.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClVectors` in `cells_suite.axle`

### VECI-FLOOR-001 — the cell of a point

- **Statement:** `floorOf(p)` is `floor` of each component; `cellOf(p, s)` is `floor(p / s)` of the rounded quotient.
- **Domain:** every float; saturated beyond the `i32` range, 0 for a NaN; `s > 0`.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClVectors` in `cells_suite.axle`

### VECI-CHUNK-001 — chunk and place in the chunk

- **Statement:** `chunkJoin(chunkOf(b), localOf(b), b)` is the cell, `chunkOf` is `floorDiv(2^b)` and `localOf` is `floorMod(2^b)`.
- **Domain:** `0 <= b <= 30`; checked for `b` 0 to 8 on 2,000 cells within ±100,000.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClVectors` in `cells_suite.axle`

### IBOX-SET-001 — boxes of cells as sets

- **Statement:** `contains`, `intersect`, `overlaps` and `count` agree with a count of the cells one by one; `unionWith` contains both.
- **Domain:** every box, empty ones included; `count` saturates at the largest `i64`.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClBoxes` in `cells_suite.axle` (300 pairs of small boxes, and the box of the whole `i32` range)

### IBOX-INDEX-001 — numbering the cells of a box

- **Statement:** `indexOf(cellOf(i)) = i` for `0 <= i < count()`; both numberings give -1 outside; `indexOfYzx` stays in range and its ranks sum to `n (n - 1) / 2`.
- **Domain:** non-empty boxes whose `count` fits an `i64`.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClBoxes` in `cells_suite.axle`

## Bits

### BITS-PACKED-001 — packed runs

- **Statement:** entry `i` is the bits `(i mod per) * bits` up of word `i / per`, `per = 64 / bits`; `pack`, `set` and `setIn` write the same words, `unpack`, `get` and `getIn` read the values back; words outside the run are untouched.
- **Domain:** widths 1 to 32; checked on 211 entries of each.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClPacked` in `cells_suite.axle`

### BITS-PACKED-002 — a division by multiplication

- **Statement:** `(i * magic) >> 32 = i / perWord` for `i < 2^26`; the division is used from there on.
- **Domain:** every width 1 to 32; checked at the first and last entry of every word (of every third word for widths up to 8).
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClPackedMagic` in `cells_suite.axle`

### BITS-STREAM-001 — bit streams round trip

- **Statement:** `BitReader` returns the numbers that `BitWriter` wrote, and each bit lies where the order says: compared with a list of single bits.
- **Domain:** numbers of 0 to 32 bits, both orders; 40 streams of 600 numbers.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClStreams` in `cells_suite.axle`

### BITS-STREAM-002 — known streams and byte alignment

- **Statement:** the header of an empty zlib stream read low bit first gives BFINAL 1, BTYPE 1; a JPEG marker and length read high bit first; `alignToByte` moves to the next byte and pads with zeros.
- **Domain:** the listed streams.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClKnownStreams` in `cells_suite.axle`

### BITS-STREAM-003 — reading past the end

- **Statement:** bits past the range are zeros, `overrun` becomes true and stays so, the position stops at the end.
- **Domain:** every read or skip.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClStreams`, `checkClKnownStreams` in `cells_suite.axle`

## Sets and orders

### STRUCT-UNION-001 — the lowest member names its set

- **Statement:** after any sequence of joins, `find(i)` is the smallest element reachable from `i`; it does not depend on the order of the joins; `labels` numbers the sets by their smallest member.
- **Domain:** indices in range; 60 random graphs of 60 nodes, joined forward and backward.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClUnion` in `cells_suite.axle`

### STRUCT-TOPO-001 — a stable topological order

- **Statement:** `sort` places, again and again, the lowest node whose predecessors are all placed; it returns fewer than `n` when there is a cycle.
- **Domain:** edges between nodes of the graph (else -1); 400 random graphs of up to 40 nodes against the definition.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClTopo` in `cells_suite.axle`

### STRUCT-TOPO-002 — a cycle is named

- **Statement:** `cycle` returns distinct nodes joined by edges in order, the last to the first, and nothing exactly when the graph has no cycle.
- **Domain:** as STRUCT-TOPO-001.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClTopo` in `cells_suite.axle`

### STRUCT-SPARSE-001 — the sparse set

- **Statement:** the members are those of a table of booleans after any sequence of inserts and removals; a removal fills the hole with the last member, so parallel arrays can follow.
- **Domain:** keys 0 and up; 20,000 random operations on 500 keys.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClSparse` in `cells_suite.axle`

## Shallow water

### FLU-FACE-001 — the bits of the reference face

- **Statement:** `ShallowFace32::flux` returns the bits of the function it was lifted from.
- **Domain:** 3,904 faces of a rough field (one cell in eight dry, two nearly dry), strides 1 and 64, two schemes; built at x86-64-v2 and v3.
- **Contract:** same bits
- **Level:** Tested
- **Check:** `checkWtGolden` in `water_suite.axle`: eight faces in full, a 64-bit hash of all seven outputs of the rest

### FLU-FACE-002 — rounding and order

- **Statement:** the f32 flux is within 9e-8 (measured 7.5e-8 mass, 8.1e-8 momentum) of the f64 one, relative to depth times speed (times speed). The mass flux of a smooth flow converges as `dx^2` over a level bed (3.2e-4, 7.7e-5, 1.9e-5 m²/s at dx 0.04, 0.02, 0.01) and only as `dx` over a sloping one (4.0e-3, 1.7e-3, 8.1e-4), the sill being the higher of two cell beds.
- **Domain:** depths to 3 m, speeds to 4 m/s; the asserted rounding bound is 1e-6.
- **Contract:** bounded error
- **Level:** Empirical
- **Check:** `checkWtTwin`, `checkWtOrder` in `water_suite.axle`

### FLU-FACE-003 — the Riemann solver

- **Statement:** equal states give the physical flux (1e-14 relative in f64); mirrored states give the mirrored flux, bit for bit; still water beside a dry bed gives `2/3 h sqrt(g h)` (the exact solution of the equations is 8/27: HLL is diffusive there); two dry states give zero.
- **Domain:** depths 0 to 5 m, speeds to 8 m/s.
- **Contract:** bounded error
- **Level:** Tested
- **Check:** `checkWtRiemann` in `water_suite.axle`

### FLU-FACE-004 — eight faces at once

- **Statement:** each lane of `fluxX8` has the bits of `flux`.
- **Domain:** the field of FLU-FACE-001.
- **Contract:** same bits
- **Level:** Tested
- **Check:** `checkWtLanes` in `water_suite.axle`

### FLU-FACE-005 — the outflow share

- **Statement:** the share is in `[0, 1]`; the outflow scaled by it exceeds what the cell holds by at most 1.9e-7 of the depth in f32 (asserted: 4.8e-7), so a caller clamps that rounding; `outflowShareX8` has the same bits.
- **Domain:** depths to 3 m, fluxes to 20 m²/s, `dt/dx` to 2.
- **Contract:** bounded error
- **Level:** Empirical
- **Check:** `checkWtShares` in `water_suite.axle`

### FLU-FACE-006 — a lake at rest, and a dam break

- **Statement:** over any bed the mass and tangential fluxes of a level lake are exactly zero; the momentum of a cell balances to 2.4e-7 of its pressure, **not to zero**. With momentum under 1e-4 m/s dropped after each step, no depth moves by a bit in 300 steps; without that rule the depths drift by at most 1.2e-6 m. A dam break on a rough bed keeps every depth at 0 or above and its volume to 9.1e-8 relative in 400 steps.
- **Domain:** the exact statement needs `bed + depth` without rounding (beds and level on a 1/256 m grid in the check); a row of 200 to 300 cells.
- **Contract:** exact (mass flux) / bounded error
- **Level:** Tested
- **Check:** `checkWtLake`, `checkWtDamBreak` in `water_suite.axle`

### FLU-CAUSTIC-001 — how far light moves

- **Statement:** `reach` is the derivative, by the slope, of where the light refracted by Snell's law lands per metre of depth: within 3.4e-7.
- **Domain:** slopes in the plane of incidence, `cosI` 0.2 to 1, index 1.333.
- **Contract:** bounded error
- **Level:** Empirical
- **Check:** `checkWtReach` in `water_suite.axle`

### FLU-CAUSTIC-002 — the light under a curved surface

- **Statement:** `density` is one over the area of the image of a small patch of light: 1.4e-7 relative against vertical light traced by Snell's law through waves of slope 0.002 (the error of the map grows as the square of the slope); the rounding is 2.6e-7 of the terms of the determinant; `densityX8` has the same bits.
- **Domain:** before the first fold; one light source; the ceiling caps the rest.
- **Contract:** bounded error
- **Level:** Empirical
- **Check:** `checkWtDensity` in `water_suite.axle`

## Phase functions and media

### LIGHT-PHASE-001 — phase functions integrate to one

- **Statement:** over the sphere, within 1.5e-14; the mean cosines are 0, `g` and `3 g (4 + g^2) / (5 (2 + g^2))`; Cornette-Shanks at `g = 0` is Rayleigh.
- **Domain:** `g` from -0.95 to 0.98.
- **Contract:** bounded error
- **Level:** Tested
- **Check:** `checkLgNorm` in `light_suite.axle` (960-node composite Gauss-Legendre)

### LIGHT-PHASE-002 — rounding of the f32 forms

- **Statement:** within 4.9e-7 relative of the f64 forms, 5.3e-7 on eight lanes; `rayleighX8` has the bits of `rayleigh`.
- **Domain:** `|g| <= 0.99`, half the draws near the peak.
- **Contract:** bounded error
- **Level:** Empirical
- **Check:** `checkLgRounding` in `light_suite.axle`

### LIGHT-PHASE-003 — sampling Rayleigh and Henyey-Greenstein

- **Statement:** the integral of the phase function up to the cosine drawn by `u` is `u`: 4.5e-16 for Rayleigh, 4.8e-14 for Henyey-Greenstein; the f32 cosines are within 3.5e-7 of the f64 ones.
- **Domain:** `u` in `[0, 1]`, `|g| <= 0.95`, through `g = 0`.
- **Contract:** bounded error
- **Level:** Empirical
- **Check:** `checkLgSampling` in `light_suite.axle`

### LIGHT-PHASE-004 — sampling Cornette-Shanks

- **Statement:** `cornetteShanksBelow` is within 8.1e-14 of a quadrature; the probability at a sample is `u` within 5.8e-14; the samples increase with `u`.
- **Domain:** `|g| <= 0.95`, both sides of the switch at 0.1.
- **Contract:** bounded error
- **Level:** Empirical
- **Check:** `checkLgCornette` in `light_suite.axle`

### LIGHT-MEDIUM-001 — a thin medium loses no digit

- **Statement:** `meanDecay(x)` is `(1 - exp(-x)) / x` within 6.7e-16 relative in f64 (against a quadrature) and 1.4e-7 in f32, scalar and lanes; exactly 1 at 0. The f32 series and the quotient are used below and above 0.5: their worst errors per tenth cross between 0.5 and 0.6 (series 1.2e-7 then 2.8e-7, quotient 1.34e-7 then 1.30e-7).
- **Domain:** `x` from 0 to 80.
- **Contract:** bounded error
- **Level:** Empirical
- **Check:** `checkLgDecay` in `light_suite.axle`

### LIGHT-MEDIUM-002 — one segment of medium

- **Statement:** two halves composed give the whole within 3.4e-16; f32 is within 2.6e-7 relative of f64, lanes too; a clear medium changes nothing; a thick one shows the source times the albedo.
- **Domain:** extinctions from 1e-7 to 5 per metre, lengths to 10 m, a uniform source.
- **Contract:** bounded error
- **Level:** Empirical
- **Check:** `checkLgSegment` in `light_suite.axle`

## Air, sun and moon

### ATMO-AIR-001 — densities

- **Statement:** the densities and coefficients are those the file states: exponentials of 8 km and 1.2 km, a tent of ozone from 10 to 40 km.
- **Domain:** heights from 0 up. The coefficients are conventional values for a clear day, not measured here.
- **Contract:** rounded
- **Level:** Tested
- **Check:** `checkLgAir` in `light_suite.axle`

### ATMO-AIR-002 — the column toward space

- **Statement:** `opticalDepth` is within 4.6e-8 relative of a march of 48,000 nodes, `ozoneColumn` within 6.5e-8; `meetsGround` is the test of the lowest point of the ray.
- **Domain:** heights 0 to 45 km, zenith cosines 1 to the grazing ray.
- **Contract:** bounded error
- **Level:** Empirical
- **Check:** `checkLgColumns` in `light_suite.axle`

### ATMO-AIR-003 — the light that arrives

- **Statement:** `transmittance` is `exp(-opticalDepth)`, and zero for a ray that meets the ground.
- **Domain:** as ATMO-AIR-002.
- **Contract:** bounded error
- **Level:** Tested
- **Check:** `checkLgColumns` in `light_suite.axle`

### ATMO-SUN-001 — the Julian day

- **Statement:** the dates of Meeus, chapter 7, and every day from 1890 to 2110 one after the other.
- **Domain:** the Gregorian calendar.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkLgCalendar` in `light_suite.axle`

### ATMO-SUN-002 — the place of the sun

- **Statement:** Meeus, example 25.a (1992 October 13): right ascension within 1e-5 degree and declination within 7e-5 degree of the printed values, distance 0.99766.
- **Domain:** one date; the theory states 0.01 degree from 1900 to 2100.
- **Contract:** bounded error
- **Level:** Tested
- **Check:** `checkLgSun` in `light_suite.axle`

### ATMO-SUN-003 — the sun in the sky

- **Statement:** the worked example of NREL's Solar Position Algorithm (Golden, Colorado, 2003 October 17): zenith within 0.0010 degree, refraction included, azimuth within 0.0056 degree; a constant height over a day at the pole; sunrise in the east at an equinox.
- **Domain:** one almanac position, and the two symmetries.
- **Contract:** bounded error
- **Level:** Tested
- **Check:** `checkLgSky` in `light_suite.axle`

### ATMO-SUN-004 — the phase of the moon

- **Statement:** Meeus, example 48.a: phase angle 68.88 degrees for 69.08, lit fraction 0.6801 for 0.6786; three dated phases (new, full, last quarter) within 0.19 degree; the mean lunation over 81 years. A NaN date gives NaN.
- **Domain:** the dates listed; no topocentric correction.
- **Contract:** bounded error
- **Level:** Tested
- **Check:** `checkLgMoon` in `light_suite.axle`
