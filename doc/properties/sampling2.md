# Tables, spaced points and shapes

Weighted draws, Poisson-disc points, the triangle, the ball and the cone, turned fans, blue noise. The statistics have fixed seeds. The format and the levels are in [README.md](README.md).

### RAND-ALIAS-001 — the table holds the weights

- **Statement:** The probability of each choice, summed from the columns, is `weight / sum`; a zero weight has probability zero exactly; negative, infinite and NaN weights count as zero; an empty table answers -1.
- **Domain:** 200 tables of 1 to 60 weights over seven decades, a fifth of them zero.
- **Contract:** Bounded error, measured: 4.8e-16.
- **Level:** Tested
- **Check:** `checkS2Alias`, `checkS2AliasEdges` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-ALIAS-002 — draws follow the table

- **Statement:** Eight runs of a million draws over ten choices: chi-square 87.1 in total for 72 degrees of freedom (99.9 % below 114.8).
- **Domain:** Eleven weights, one of them zero and never drawn.
- **Contract:** Statistical.
- **Level:** Tested
- **Check:** `checkS2Alias` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-RESERVOIR-001 — the choice is proportional to the weight

- **Statement:** One stream of six weights, and the same stream cut in two and merged, both pass a chi-square (3.6 and 6.7 for 4 degrees); `seen` and `weightSum` are those of the whole; a zero or NaN weight is never chosen.
- **Domain:** 200,000 trials.
- **Contract:** Statistical.
- **Level:** Tested
- **Check:** `checkS2Reservoir` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-RESERVOIR-002 — the contribution weight is unbiased

- **Statement:** The integral of `x^2` over `[0, 1]`, resampled from eight uniform candidates towards the target `x`, has mean 0.33366 with a standard error of 0.00034.
- **Domain:** 200,000 trials.
- **Contract:** Statistical: within 4 standard errors.
- **Level:** Tested
- **Check:** `checkS2Reservoir` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-POISSON-001 — a rectangle of spaced points

- **Statement:** No two points are closer than the radius, all are inside, and no hole reaches two radii; the same arguments give the same points.
- **Domain:** 40 by 25 radii, 30 tries, one seed: 646 points, the closest pair at 1.00004, the largest hole 1.24 on a grid of 1/4. The bound of two radii is not guaranteed: the tries are random.
- **Contract:** Exact for the distance; the coverage is Empirical.
- **Level:** Tested
- **Check:** `checkS2Rectangle` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-POISSON-002 — one point per cell

- **Statement:** `jittered` keeps half a radius from the borders of its cell, so the points of any two cells are a radius apart; no room, no point.
- **Domain:** 6,400 cells of 1.5 radii, all pairs.
- **Contract:** Exact up to the rounding of the coordinates (1e-13).
- **Level:** Tested
- **Check:** `checkS2Jittered` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-POISSON-003 — the hard-core lattice

- **Statement:** The points `hardCore` keeps are a radius apart, whatever the size of the cell.
- **Domain:** 6,400 cells of 0.35, 0.5, 0.75, 1 and 1.5 radii, all pairs; density 0.32, 0.32, 0.33, 0.36 and 0.31 points per squared radius.
- **Contract:** Exact for the distance; the densities are Empirical.
- **Level:** Tested
- **Check:** `checkS2HardCore` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-SHAPE-001 — the triangle

- **Statement:** Coordinates non-negative and of sum one; the moments of a stratified square are those of the uniform triangle (1/3, 1/6, 1/12) within 1e-4.
- **Domain:** 128 by 128 strata (dyadic, so exact in f32 too: the f32 form showed no difference).
- **Contract:** Bounded error: sum within 3e-16.
- **Level:** Tested
- **Check:** `checkS2Triangle` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-SHAPE-002 — the ball

- **Statement:** The moments of the image of a stratified cube are those of the uniform ball (`x^2` 1/5, `r` 3/4, `x^2 z^2` 1/35) within 4e-4, and no point is outside.
- **Domain:** 40 by 40 by 160 strata.
- **Contract:** Bounded error.
- **Level:** Tested
- **Check:** `checkS2Ball` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-SHAPE-003 — the cone

- **Statement:** Directions are unit vectors inside the cone and reach its edge, their height has the mean `1 - versine / 2` of a uniform cap; `about` keeps the length and the angle to the axis, for any axis.
- **Domain:** Half-angles of 0.00465 (the sun), 0.3, a right angle and the whole sphere.
- **Contract:** Bounded error, measured: length 4.5e-16; f32 3.5e-7 of the half-angle; `about` 7.8e-16.
- **Level:** Empirical
- **Check:** `checkS2Cone` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-FAN-001 — the turned fan

- **Statement:** Point `i` lies at radius `sqrt((i + 1/2) / n)`, the hemisphere's are unit vectors, copy `c` is copy 0 turned by `c / copies` of a turn, and the bits are the same at x86-64-v2 and v3. Five directions agree with an existing engine's fan within 4e-15; the bits do not, since that one uses another sine.
- **Domain:** 24 points, 16 copies.
- **Contract:** Bounded error, measured: 3.5e-15; exact between targets.
- **Level:** Tested
- **Check:** `checkS2Fan` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-FAN-002 — the copy of a place

- **Statement:** `copyFor` picks the copies the same engine picks, and spreads 8,000 neighbouring places evenly over 16 copies (chi-square 14.0 for 15 degrees).
- **Domain:** 500 places with negative coordinates included.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkS2Fan` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-BLUE-001 — every rank once

- **Statement:** `mask` is a permutation of `0 .. size^2 - 1`, fixed by the size and the seed; `threshold` wraps.
- **Domain:** Sizes 5, 16 and 64.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkS2Blue` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-BLUE-002 — the power is in the high frequencies

- **Statement:** Below 8 cycles per tile of 64, the thresholds hold at most 3.6e-4 of the power of white noise; the dots of a dither at a level of 0.5, 2.1 %, at 0.1 and 0.9, 6.2 %.
- **Domain:** Three tiles of 64, by the direct Fourier sum.
- **Contract:** Bounded: 0.1 % and 10 % required.
- **Level:** Empirical
- **Check:** `checkS2Blue` in `tests/src/numerics/sampling2_suite.axle`.

### RAND-BLUE-003 — frames spread evenly

- **Statement:** The first `m` values of `atFrame` are in `[0, 1)` and leave no gap longer than `1.9 / m`.
- **Domain:** `m` from 2 to 199, three starting values.
- **Contract:** Bounded, measured: 1.89.
- **Level:** Empirical
- **Check:** `checkS2Frames` in `tests/src/numerics/sampling2_suite.axle`.
