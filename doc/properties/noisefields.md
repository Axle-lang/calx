# Noise fields

The frozen lattice noise, gradients, cellular, tiled and shaped noise, curl, and the baker. Errors are the worst of x86-64-v2 and x86-64-v3. The format and the levels are in [README.md](README.md).

### NOISE-LATTICE-001 — frozen bits

- **Statement:** `corner`, `value2Xz`, `value3`, `fbmValue2Xz`, `fbmValue2XzFiltered` and `value2Grad` give the bits of the noise functions of the engine they were taken from, compiled at x86-64-v2, and the same bits at x86-64-v3 (every function is `@float(strict)`).
- **Domain:** 4,000 samples of each, coordinates in `[-137, 137]`, seeds -3 to 3, folded into one 64-bit value per function; two corners by value.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNfGolden` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-LATTICE-002 — the gradient of the lattice noise

- **Statement:** `value2Grad` and `value3Grad` agree with an f64 evaluation of the blend and with its central differences; no slope exceeds 1.5.
- **Domain:** `abs(coordinate) <= 40`, 6,000 points each.
- **Contract:** Bounded error, measured: value 1.3e-7, slope 2.6e-7; steepest slope 1.44 in the plane, 1.36 in space.
- **Level:** Empirical (the bound 1.5 is Derived: the steepest slope of the cubic fade times a corner difference below 1)
- **Check:** `checkNfGradients` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-LATTICE-003 — the footprint rule

- **Statement:** `footprintKeep` is 1 from a wavelength of twice the footprint, 0 from the footprint down, linear between. A footprint of 1 gives 1/2; none gives `fbmValue2Xz` bit for bit; the form with a gradient has the same value. **It is a band limit, not a mean**: the rms distance to the true mean over a square footprint is, filtered against unfiltered, 0.010 / 0.006 at a footprint of 0.1, 0.019 / 0.012 at 0.2, 0.041 / 0.025 at 0.4, 0.074 / 0.046 at 0.8, and only at 1.6 is the filtered sum the closer, 0.068 / 0.083.
- **Domain:** Six octaves, 400 points per footprint.
- **Contract:** Exact for the rule; the distances are Empirical.
- **Level:** Tested
- **Check:** `checkNfFootprint` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-LATTICE-004 — lanes of the lattice noise

- **Statement:** Every lane of `cornerX8`, `value2X8`, `value2XzX8`, `value3X8` and `fbmValue2XzFilteredX8` has the bits of the scalar form.
- **Domain:** Any corner coordinates in i32; points in `[-900, 900]`, 12,000 of each.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNfLatticeLanes` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-GRAD-001 — value and gradient of the hashed noises

- **Statement:** `value2`, `value3`, `perlin2` and `perlin3` of `NoiseGrad32` agree with an f64 noise written from the definition and with its central differences. Steepest slopes seen: 3.59, 3.40, 2.45, 2.43.
- **Domain:** `abs(coordinate) <= 40`, 6,000 points each.
- **Contract:** Bounded error, measured: value 1.5e-6 (the error `Noise32` itself has, from the cancellation of the quintic fade near 1), slope 3.4e-6.
- **Level:** Empirical
- **Check:** `checkNfGradients` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-GRAD-002 — the value is that of `Noise32`

- **Statement:** The `value` of `value2`, `perlin2` and `perlin3` equals `Noise32`'s within 3e-7.
- **Domain:** `abs(coordinate) <= 400`, 3,000 points.
- **Contract:** Bounded error.
- **Level:** Tested
- **Check:** `checkNfGradients` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-GRAD-003 — fractal sums with gradient and footprint

- **Statement:** `fbmValue2`, `fbmValue3`, `fbmPerlin2` and `fbmPerlin3` agree with the f64 sum of the octaves, each weighted by the footprint rule, and with its central differences; everything too fine gives zero, and so do no octaves.
- **Domain:** `abs(coordinate) <= 20`, four octaves, footprint 0 and 0.3, 1,500 points.
- **Contract:** Bounded error, measured: 1.6e-6.
- **Level:** Empirical
- **Check:** `checkNfFbmGradients` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-GRAD-004 — lanes of the gradient noises

- **Statement:** The lanes agree with the scalar forms: no difference at x86-64-v2, 3.6e-7 at x86-64-v3 (sums included), where the compiler fuses the two differently.
- **Domain:** `abs(coordinate) <= 300`, 12,000 points.
- **Contract:** Bounded error.
- **Level:** Empirical
- **Check:** `checkNfGradLanes`, `checkNfRest` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-WORLEY-001 — the two nearest feature points

- **Statement:** `worley2` and `worley3` give the distances found by a brute search over three rings of cells in f64, and `id` is the hash of the cell of the nearest point. A search of 3 x 3 cells would have been wrong once for `f2` and never for `f1` on the 18,000 points of the plane.
- **Domain:** `abs(coordinate) <= 60`, 18,000 points of the plane and 2,000 of space.
- **Contract:** Bounded error, measured: 1.2e-7. That two rings suffice is Derived: outside them every point is at 2 or more, and two points always lie within `sqrt(2.5)` and `sqrt(3)`.
- **Level:** Tested
- **Check:** `checkNfWorley` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-WORLEY-002 — lanes of the cellular noise

- **Statement:** The lanes give the same `id` and the same distances, to 1.2e-7 at x86-64-v3 and exactly at x86-64-v2.
- **Domain:** `abs(coordinate) <= 200`, 9,600 points each.
- **Contract:** Bounded error.
- **Level:** Empirical
- **Check:** `checkNfWorleyLanes` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-WORLEY-003 — tiled cellular noise

- **Statement:** `worley2Tiled` repeats bit for bit after a period, and is `worley2` two cells inside the tile.
- **Domain:** Coordinates multiple of 1/256, a tile of 5 by 7.
- **Contract:** Exact repetition on the tested points; 1e-6 against `worley2`.
- **Level:** Tested
- **Check:** `checkNfWorleyTiled` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-TILE-001 — tiled value and Perlin noise

- **Statement:** `value2`, `perlin2`, `perlin3` and `fbmPerlin2` repeat after their periods, and are the noise of `Noise32` inside the first period short of its last cell.
- **Domain:** Coordinates multiple of 1/256 in `[-16, 32]`, periods 1 to 9 by 1 to 300, shifts of up to three periods, 12,000 points.
- **Contract:** Bounded error, measured: 0 at x86-64-v2, 7.8e-8 at x86-64-v3; 3e-7 against `Noise32`.
- **Level:** Empirical
- **Check:** `checkNfTile` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-TILE-002 — lanes of the tiled noise

- **Statement:** `perlin2X8` and `fbmPerlin2X8` agree with the scalar forms, zero for amplitudes that cancel included.
- **Domain:** As above.
- **Contract:** Bounded error: 6e-7 required, no difference measured.
- **Level:** Tested
- **Check:** `checkNfTile` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-FRACTAL-001 — ridged, billowed, warp

- **Statement:** `ridged3` and `billowed3` are the normalised sums of `(1 - abs(n))^2` and `abs(n)`; so are `ridged2` and `billowed2`, against f64, and all stayed in `[0, 1]`; `warp2` and `warp3` displace by `strength` times `perlin2` / `perlin3` at the stated seeds. Amplitudes that add up to zero (a `gain` of -1 over two octaves) give zero, not NaN, in the scalar and the lane forms.
- **Domain:** `abs(coordinate) <= 100`, 12,000 points, four octaves.
- **Contract:** Bounded error, measured: 1.5e-7 against the f64 sum of `Noise32`, 1.1e-6 against an f64 noise.
- **Level:** Tested
- **Check:** `checkNfFractal`, `checkNfRest`, `checkCancelledAmplitudes` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-FRACTAL-002 — lanes of the shaped sums

- **Statement:** The lanes agree with the scalar forms: exactly at x86-64-v2, within 3.9e-7 at x86-64-v3 (the warps weighted by 1/20 for the size of their coordinates).
- **Domain:** As above.
- **Contract:** Bounded error.
- **Level:** Empirical
- **Check:** `checkNfFractal` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-CURL-001 — the curl

- **Statement:** `curl2`, `curl3`, `fbmCurl2` and `fbmCurl3` are the curls of the stated Perlin potentials, against f64 central differences. The divergence of `fbmCurl3`, by differences over 1/64 of a cell, is 7.8e-4 of its slopes (rms).
- **Domain:** `abs(coordinate) <= 60`, 3,200 points.
- **Contract:** Bounded error, measured: 3.0e-6 per component. Zero divergence is Derived (the divergence of a curl).
- **Level:** Empirical
- **Check:** `checkNfCurl`, `checkNfRest` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-CURL-002 — lanes of the curl

- **Statement:** `curl2X8`, `curl3X8`, `fbmCurl2X8` and `fbmCurl3X8` agree with the scalar forms: exactly at x86-64-v2, within 3.6e-7 at x86-64-v3.
- **Domain:** As above.
- **Contract:** Bounded error.
- **Level:** Empirical
- **Check:** `checkNfCurl`, `checkNfRest` in `tests/src/numerics/noisefields_suite.axle`.

### NOISE-BAKE-001 — the baker

- **Statement:** `volume`, `plane` and `row` hold the noise of the spec at `x0 + i dx` with x fastest, then y, then z; a sample has the same bits whatever the length of its row; nothing is written outside the range, and nothing at all when it does not fit.
- **Domain:** The eight kinds, a 13 by 5 by 4 volume, rows of 1 to 19 against a row of 40.
- **Contract:** Exact for the independence of the length; within 1.2e-7 of the scalar noise.
- **Level:** Tested
- **Check:** `checkNfBake` in `tests/src/numerics/noisefields_suite.axle`.
