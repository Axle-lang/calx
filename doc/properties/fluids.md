# Properties of the fluid formulas

Formulas of water and other fluids that are functions of a few numbers: the dispersion of surface waves and the Gerstner surface, ocean spectra and their statistics, differential
operators on height fields and velocity fields, optics at the surface of water, smoothing kernels and equations of state of particle methods, fluxes of the shallow-water equations,
advection and projection helpers, and dimensionless numbers and material properties. The format is explained in [README](README.md).

## Surface waves (`Waves32`, `Waves64`)

Checks are in `tests/src/numerics/waves_suite.axle`.

### FLU-WAVE-001 — The dispersion relation `omega^2 = g k tanh(k h)`, its inverse and the speeds

- **Statement:** `wavenumber(omega, depth, g)` inverts `omega(k, depth, g)`: over six decades of `y = omega^2 h / g` and depths from 0.1 m to 4 km the round trip is within `5e-14` relative (f64) and `1e-5` (f32).
  A depth that is not positive or infinite is deep water, `k = omega^2 / g`; in shallow water `k = omega / sqrt(g h)` (to `1e-6`); `wavenumber(0) = 0`; a negative argument or `g` gives a NaN. The phase speed is `g / omega` in
  deep water and the group speed half of it, both `sqrt(g h)` in shallow water; the group speed is `d omega / d k` (to `1e-7`); `phaseSpeed(0)` in finite depth is `sqrt(g h)`.
- **Domain:** `omega, k >= 0`, `g > 0`.
- **Contract:** the round trip above.
- **Level:** Tested (substitution back into the relation, the limits, a central difference).
- **Check:** `checkWaveDispersion64`, `checkWaveDispersion32`, `checkWaveSpeeds64`.

### FLU-WAVE-002 — Capillary-gravity waves

- **Statement:** With `omega^2 = (g k + sigma k^3 / rho) tanh(k h)` the deep-water phase speed has its minimum `(4 g sigma / rho)^(1/4)` (0.2312 m/s for water) at `k = sqrt(rho g / sigma)`, to `1e-13` relative, and every other
  wavenumber over a grid of 2,000 is faster; `wavenumberCapillary` inverts the relation within `1e-12` relative for depths of 1 cm, 0.5 m and 100 m up to `omega = 4,000` rad/s (Newton from the smaller of the
  gravity and capillary upper bounds); with `sigma = 0` it is the gravity relation.
- **Domain:** `sigma >= 0`, `rho > 0`.
- **Contract:** as above.
- **Level:** Tested.
- **Check:** `checkWaveCapillary64`.

### FLU-WAVE-003 — The steepness limit keeps the Gerstner surface from folding

- **Statement:** `maxSteepness(k, A, n) = min(1, 1 / (n k A))` (1 for no wave or no amplitude). With the steepness of each of four random waves at most that limit, the Jacobian of the horizontal map `(x, z) -> (x', z')`
  stays above `-1e-7` at 2,000 random points (no folding) and the height never exceeds the sum of the amplitudes.
- **Domain:** `k, A >= 0`.
- **Contract:** no fold below the limit.
- **Level:** Tested.
- **Check:** `checkWaveGerstner64`, `checkWaveSpeeds64`.

### FLU-WAVE-004 — The Gerstner normal is the true normal; the eight-lane form equals the scalar one

- **Statement:** The unit normal equals the normalised cross product of central differences of the displaced surface (step `1e-5`) to `1e-9` (f64) over 2,000 random points and times; it has unit length to `1e-12` and positive `y`; with
  no wave the surface is the rest plane and the normal vertical; just before the crest of a wave at the limit (`Q k A = 1`) the normal is nearly horizontal and leans back. The f32 surface is within `2e-5` of the f64 one, and
  `gerstner8` is within `5e-6` of the scalar form lane by lane over 800 points.
- **Domain:** unit directions; angles below `1e5` radians in the lane form (below `1e6` in the scalar form).
- **Contract:** as above.
- **Level:** Tested against finite differences.
- **Check:** `checkWaveGerstner64`, `checkWaveGerstner32`, `checkWaveLanes32`.
