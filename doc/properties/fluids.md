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
  `gerstnerX8` is within `5e-6` of the scalar form lane by lane over 800 points.
- **Domain:** unit directions; angles below `1e5` radians in the lane form (below `1e6` in the scalar form).
- **Contract:** as above.
- **Level:** Tested against finite differences.
- **Check:** `checkWaveGerstner64`, `checkWaveCusp64`, `checkWaveGerstner32`, `checkWaveLanes32`.

## Ocean spectra and the gamma function (`Spectra64`, `Gamma64`)

Checks are in `tests/src/numerics/fluidfields_suite.axle`.

### FLU-SPEC-001 — The gamma function to about 1e-14, with its poles

- **Statement:** `Gamma(n) = (n - 1)!` exactly for `n = 1..21`; `Gamma(1/2)`, `Gamma(3/2)`, `Gamma(10.5)`, `Gamma(0.1)`, `Gamma(-1/2)` and `ln Gamma(0.1)`, `ln Gamma(100)` against their published values are within `3e-14`,
  `3e-14`, `5e-14`, `5e-14`, `5e-14`, `3e-14` and `1e-13` relative (measured below `4e-15`); `Gamma(x + 1) = x Gamma(x)` to `5e-14` over a grid of 500 points. `Gamma(172) = +inf`, `Gamma` of a negative integer
  and a NaN give NaN, `ln Gamma` of a non-positive integer gives `+inf`.
- **Domain:** every f64.
- **Contract:** `5e-14` relative on `(0, 171]`.
- **Level:** Tested against known values and the recurrence.
- **Check:** `checkFlGamma`.

### FLU-SPEC-002 — The Pierson-Moskowitz and JONSWAP spectra: their integral, their peak and their limits

- **Statement:** The trapezoid integral of the Pierson-Moskowitz spectrum over `[0.01, 100]` rad/s at 10 m/s equals `alpha V^4 / (4 beta g^2)` to `1e-6` (measured `7e-9`), so the significant wave height is `0.2092 V^2 / g` to `1e-3`;
  the peak is at `0.877 g / V` and the derivative there is zero (`1e-7`); the tail falls as `omega^-5`; zero for `omega <= 0` or no wind. JONSWAP with `gamma = 1` is the Pierson-Moskowitz shape to `5e-14`, at the peak the enhancement is
  `gamma` to `5e-14`, it is wider above the peak than below, and its peak frequency and scale follow the fetch formulas to `1e-13`.
- **Domain:** `omega > 0`, `V > 0`.
- **Contract:** as above.
- **Level:** Tested against closed forms.
- **Check:** `checkFlPierson`, `checkFlJonswap`.

### FLU-SPEC-003 — The Phillips spectrum: the formula, the symmetry, the angular factor

- **Statement:** Along the wind it equals `A exp(-1 / (k L)^2) / k^4` (`1e-13`); it is even under `k -> -k`, zero across the wind and at `k = 0`, lowered by the small-wave cut, and at 60 degrees to the wind a quarter of its value along it.
- **Domain:** any wavevector.
- **Contract:** `1e-13` relative.
- **Level:** Tested.
- **Check:** `checkFlPhillips`.

### FLU-SPEC-004 — The directional spreading is normalised

- **Statement:** For `s = 0, 1, 2, 4, 16` its integral over `(-pi, pi)` (Simpson, 4,000 intervals) is 1 to `1e-6`; `D(0; s = 0) = 1 / (2 pi)`; it is 0 beyond `pi` and for a negative exponent; it narrows as `s` grows.
- **Domain:** `|theta| <= pi`, `s >= 0`.
- **Contract:** `1e-6` for the integral.
- **Level:** Tested.
- **Check:** `checkFlSpreading`.

## Normal random numbers (`Gaussian32`, `Gaussian64`)

### FLU-GAUSS-001 — Box-Muller is finite for every uniform, and has the moments of a standard normal

- **Statement:** `boxMuller(0, u2)` is finite (the first uniform is raised to `2^-53`, or `2^-24` in f32) with magnitude between 8 and 8.7 (f64); `boxMuller(1, u2) = 0`; over 200,000 draws the value equals `sqrt(-2 ln u1) cos(2 pi u2)`
  to `1e-12`, and the 400,000 numbers have mean within 0.008, variance within 0.012 of 1, the two members of a pair are uncorrelated (0.008); the f32 form agrees with the f64 one to `1e-5` and a NaN gives NaN.
- **Domain:** `u1` in `(0, 1]`, `u2` in `[0, 1]`.
- **Contract:** as above; the same bits at every target (`@float(strict)`).
- **Level:** Tested.
- **Check:** `checkFlBoxMuller`.

### FLU-GAUSS-002 — The polar method rejects outside the unit disc and has the moments of a standard normal

- **Statement:** Pairs with `u^2 + v^2 >= 1` or `0` are rejected (`valid = false`); the acceptance rate is `pi / 4` to `0.004` over 300,000 draws; accepted pairs have mean within 0.01 and variance within 0.012 of 1.
- **Domain:** `u, v` in `(-1, 1)`.
- **Contract:** as above.
- **Level:** Tested.
- **Check:** `checkFlPolar`.

### FLU-GAUSS-003 — `boxMullerX8` equals the scalar form on eight lanes and stays finite

- **Statement:** Over 4,000 pairs the lanes are within `1e-4` of `Gaussian32::boxMuller`; a zero first uniform is raised so every lane stays finite.
- **Domain:** `u1` in `[0, 1]`, `u2` in `[0, 1)`.
- **Contract:** `1e-4` absolute.
- **Level:** Tested.
- **Check:** `checkFlLanesGauss`.

## Differential operators on grids (`HeightField32`, `HeightField64`, `FieldRows32`)

### FLU-FIELD-001 — Slopes by central differences, with periodic and clamped edges

- **Statement:** On a periodic sine field the `x` slope is within `2.5e-4` of the analytic one (the bound `k^3 dx^2 / 6`); on a linear field with clamped edges the slopes are exactly 3 and 2 inside and half of the `x` slope
  on the first and last columns; `dx` scales them; a grid one cell wide has none; an array too short makes the function return false and write nothing.
- **Domain:** arrays of at least `w * h` values.
- **Contract:** second-order accurate.
- **Level:** Tested.
- **Check:** `checkFlSlopes32`, `checkFlOperators64`.

### FLU-FIELD-002 — Divergence and curl

- **Statement:** A solid rotation has divergence 0 and curl 2 exactly; a uniform expansion divergence 2 and curl 0; the curl of a gradient on a periodic grid is below `5e-7` (rounding).
- **Domain:** as `FLU-FIELD-001`.
- **Contract:** exact on linear fields.
- **Level:** Tested.
- **Check:** `checkFlOperators32`, `checkFlOperators64`.

### FLU-FIELD-003 — The normal from slopes

- **Statement:** `(-sx, 1, -sz) / sqrt(1 + sx^2 + sz^2)`: slopes `(0.75, 0)` give `(-0.6, 0.8, 0)` to 2 ulp, flat gives `(0, 1, 0)`, any slopes give unit length (`1e-6`), a NaN slope gives a NaN normal.
- **Domain:** any slopes.
- **Contract:** 2 ulp.
- **Level:** Tested.
- **Check:** `checkFlOperators32`, `checkFlOperators64`.

### FLU-FIELD-004 — The Jacobian of a displacement

- **Statement:** 1 for `lambda = 0`; `1 + lambda dD_x/dx` for a displacement along `x` (2 for slope 0.5 and `lambda = 2`); negative where `lambda` is large enough to fold; `(1)(1) - lambda^2 / 4` (0 at `lambda = 2`) for the shear
  `D_x = z / 2`, `D_z = x / 2`.
- **Domain:** as `FLU-FIELD-001`.
- **Contract:** exact on linear displacements (to 4 ulp).
- **Level:** Tested.
- **Check:** `checkFlOperators32`, `checkFlOperators64`.

### FLU-FIELD-005 — The eight-lane rows equal the scalar operators to the bit

- **Statement:** `FieldRows32::slopes` and `divergence` on `Backend::Wide8` equal the scalar results exactly for widths 1 to 40 and 5 rows, clamped and periodic (about 7,000 cells each); short arrays write nothing.
- **Domain:** as `FLU-FIELD-001`.
- **Contract:** Exact.
- **Level:** Tested.
- **Check:** `checkFlRows32`.

## Optics at the surface of water (`Optics32`, `Optics64`)

Checks are in `tests/src/numerics/optics_suite.axle`.

### FLU-OPT-001 — Snell's law, total internal reflection and the critical angle

- **Statement:** For 20,000 random indices and angles `n1 sin(thetaI) = n2 sin(thetaT)` to `1e-11` (f64) when a refracted ray exists; where it does not (4,335 cases) `refractedCosine` is a NaN and `isTotalInternalReflection` true, exactly
  beyond `criticalAngle = asin(n2 / n1)` (none for `n2 >= n1`: a NaN); water to air is `asin(1/1.333)`, glass to air 0.7297 rad, Brewster's angle for air to water `atan(1.333)`; normal incidence goes straight. The f32 form is within `3e-6`
  of the f64 one where `cosT > 0.05` (the square root amplifies the radicand's rounding by `1 / (2 cosT)`); `refractedCosineX8` is within `6e-7` of the scalar form, NaN where it reflects.
- **Domain:** `cosI` in `[0, 1]`, `n1, n2 > 0`.
- **Contract:** as above.
- **Level:** Tested against Snell's law as a relation of sines.
- **Check:** `checkOptSnell64`, `checkOptSnell32`, `checkOptLanes`.

### FLU-OPT-002 — The Fresnel reflectances

- **Statement:** The reflectances `Rs`, `Rp` equal the textbook amplitudes squared to `1e-12` (f64) over 20,000 random cases and are both 1 under total internal reflection; at normal incidence the unpolarised value is `((n1 - n2) / (n1 + n2))^2`
  (2.037 % from air into water); grazing incidence gives (nearly) 1; equal indices give exactly 0; `Rp` is below `1e-13` at Brewster's angle while `Rs` is not; the reflectance rises monotonically from normal to grazing incidence;
  a NaN gives a NaN. The f32 form equals `Brdf32::fresnelDielectric(c, n2 / n1)` exactly and the f64 form to `5e-5` (steep near the critical angle); `fresnelUnpolarisedX8` is within `1e-5` relative of the scalar form.
- **Domain:** `cosI` in `[0, 1]`, `n1, n2 > 0`.
- **Contract:** as above.
- **Level:** Tested against the textbook form.
- **Check:** `checkOptFresnel64`, `checkOptFresnel32`, `checkOptLanes`.

### FLU-OPT-003 — Beer-Lambert absorption

- **Statement:** `exp(-sigma (a + b)) = exp(-sigma a) exp(-sigma b)` to `5e-14` relative; 1 at no distance or no absorption; 0 once it underflows; `exp(-0.9) = 0.4065696597405991` to 2 ulp; the channels of `transmittance` are independent and ordered by their coefficient;
  `beerLambertX8` is within `5e-6` relative of the scalar form.
- **Domain:** `sigma, distance >= 0`.
- **Contract:** the error of `Pure64::exp` / `Pure32::exp`.
- **Level:** Tested.
- **Check:** `checkOptAbsorption`, `checkOptLanes`.

### FLU-OPT-004 — The sideways travel of a refracted ray and the apparent depth

- **Statement:** `horizontalTravel(depth, 1, 1.333, cos 45 deg)` equals `depth tan(thetaT)` to `1e-13` relative, is 0 at normal incidence and a NaN under total internal reflection; `apparentDepth(4, 1, 4/3) = 3`.
- **Domain:** as `FLU-OPT-001`.
- **Contract:** as above.
- **Level:** Tested.
- **Check:** `checkOptTravel`.

## Smoothing kernels, equations of state and time-step limits (`Sph32`, `Sph64`)

Checks are in `tests/src/numerics/sph_suite.axle`.

### FLU-SPH-001 — Normalisation, support and shape of the kernels

- **Statement:** For `h` in `{0.3, 1, 2.5}` the integral over space of poly6, spiky, viscosity (support `h`), cubic spline, Wendland C2 and C4 (support `2h`) is 1 to `1e-6` in 3D (midpoint rule, 40,000 intervals), and so is each 2D kernel over the plane. Every kernel is exactly 0 beyond its support and a NaN stays a NaN; poly6, spiky, the cubic spline and the Wendland kernels are non-negative and non-increasing from the centre. The f32 poly6 and cubic spline integrate to 1 within `1e-4`;
  `poly6X8`, `spikyX8`, `cubicSplineX8` and `wendlandC2X8` are within `1e-5` of the scalar f32 forms over 2,400 distances.
- **Domain:** `r >= 0`, `h > 0`.
- **Contract:** as above.
- **Level:** Tested by quadrature.
- **Check:** `checkSphNormalisation`, `checkSphShapes`, `checkSphLanes`.

### FLU-SPH-002 — Radial derivatives and Laplacians

- **Statement:** The stated radial derivative of each 3D kernel and of the 2D poly6 and spiky equals a central difference of the kernel to `1e-6` relative; the stated Laplacians of poly6 and viscosity equal `W'' + 2W'/r` computed from differences of the stated derivative to `1e-5` relative; the spiky gradient at the centre is `-45 / (pi h^4)`; poly6 and the splines have a zero gradient there; the viscosity Laplacian is positive over the whole support.
- **Domain:** `0 < r < h` (`2h` for the wider kernels).
- **Contract:** as above.
- **Level:** Tested against finite differences.
- **Check:** `checkSphDerivatives`.

### FLU-SPH-003 — The cohesion kernel

- **Statement:** Both branches meet at `r = h/2` (difference below `1e-7` of `norm / 64`, where `norm = 32 / (pi h^9)`), the value there is `norm / 64`, it is 0 at `h` and beyond, positive in the outer half and negative very near the centre.
- **Domain:** `r >= 0`, `h > 0`.
- **Contract:** as above.
- **Level:** Tested.
- **Check:** `checkSphShapes`.

### FLU-SPH-004 — Equations of state and time-step limits

- **Statement:** The Tait pressure is 0 at the rest density, its slope there is `c0^2` to `1e-6` relative, `taitDensity` inverts it to `1e-13` relative over 200 densities and `taitSoundSpeed` at rest is `c0` within 2 ulp; compression gives a positive pressure, rarefaction a negative one; the f32 form agrees with the f64 one to `1e-5`. The ideal-gas law is linear. The limits `cflAdvective`, `cflAcoustic`, `cflViscous`, `cflForce` equal their formulas, are infinite for no speed and `cflTimeStep` is the smallest of them.
- **Domain:** `rho, rho0, c0 > 0`.
- **Contract:** as above.
- **Level:** Tested.
- **Check:** `checkSphState`.

### FLU-SPH-005 — Density-constraint helpers

- **Statement:** `pbfLambda` is 0 at the rest density, negative when compressed, positive when rarefied and finite when the gradient sum is 0; `-0.1/5` is reproduced within 8 ulp; `artificialPressure` equals `-k` at the reference kernel value and `-k 2^n` at twice it; `xsphTerm` is the density-weighted pull toward the neighbour's velocity.
- **Domain:** `rho0 > 0`, `epsilon > 0`.
- **Contract:** as above.
- **Level:** Tested.
- **Check:** `checkSphPbf`.

## Grid fluids: back-tracing, monotone interpolation, shallow-water fluxes, Poisson solve (`GridFlow32`, `GridFlow64`)

Checks are in `tests/src/numerics/gridflow_suite.axle`.

### FLU-GRID-001 — Back-tracing

- **Statement:** For constant velocity every scheme lands on `x - dt v`. For `v(x) = x` the error against `x exp(-dt)` is divided by 4, 8 and 16 (within 10 %) when `dt` is halved from 0.1, for the Euler (`backtrace`), midpoint (`backtraceMid` then `backtrace`) and third-order (`rk3Stage2`, `rk3Stage3`, `rk3Finish`) schemes: orders 1, 2 and 3.
- **Domain:** finite values.
- **Contract:** as above.
- **Level:** Tested against the exact solution of `dx/dt = x`.
- **Check:** `checkGridBacktrace`.

### FLU-GRID-002 — Monotone cubic interpolation

- **Statement:** `catmullRom` and `monotoneCubic` reproduce a straight line to `1e-12` over 2,000 random lines and give `p1` at `t = 0` and `p2` at `t = 1`. Over 20,000 random quadruples `monotoneCubic` stays within `[min(p1, p2), max(p1, p2)]` (0 exceptions), where `catmullRom(0, 1, 1, 0, 0.5)` overshoots to above 1.1 and `monotoneCubic` gives exactly 1.
  Halving the spacing divides the Catmull-Rom error on a smooth function by between 6 and 11 (third order). `minmod` is 0 for arguments of opposite sign or 0, else the smaller in magnitude.
- **Domain:** finite values, `t` in `[0, 1]`.
- **Contract:** as above.
- **Level:** Tested.
- **Check:** `checkGridInterpolation`.

### FLU-GRID-003 — Shallow-water fluxes, friction and time step

- **Statement:** With equal states `rusanov` and `hll` give the exact flux `(q, q^2/h + g h^2/2)` to `1e-12` relative over 5,000 states; swapping the sides and negating the discharges negates the mass flux and keeps the momentum flux to `1e-12`; a supersonic flow takes the upstream flux exactly. A lake at rest over a stepped bed has equal reconstructed depths (`hydrostaticDepth`) and exactly zero mass flux. Two dry sides give zero flux; a wet cell next to a dry one flows toward it, finite.
  `manningFactor` is 1 at rest, equals `1 / (1 + dt g n^2 |u| / h^(4/3))` to `1e-10` and is 0 when dry; `maxWaveSpeed = |u| + sqrt(g h)`; `cflShallow` is infinite at zero speed. A first-order scheme with `hll` on a dam break (400 cells, depth 2 over 1, time 6 s) conserves mass to `1e-10` relative, keeps every depth above 0.99 and reaches the exact plateau depth (bisection on the
  rarefaction and shock relations) at mid-tank within 2 %. The f32 flux agrees with the f64 one to `1e-5`.
- **Domain:** depths and discharges finite; `g > 0`.
- **Contract:** as above.
- **Level:** Tested against the exact flux, symmetry and the exact dam-break solution.
- **Check:** `checkGridFluxes`, `checkGridDamBreak`.

### FLU-GRID-004 — The Poisson solve

- **Statement:** `laplacian5` of a quadratic is exact; `sor` with `omega = 1` equals `jacobi`; `projectVelocity` is `u - dt (pPlus - pMinus) / (density dx)`. On a 33 by 33 grid with `rhs = -2 pi^2 sin(pi x) sin(pi y)`, `optimalRelaxation` is `2 / (1 + sin(pi / 32)) = 1.8215`, 200 red-black sweeps reduce the residual below `1e-6` of the start, the solution is within `1.5e-3` of
  the analytic one (the truncation error of the scheme, 8.0e-4 measured), the boundary cells are untouched, and an array that is too short or a grid without interior leaves everything unchanged. The f32 solve is within `5e-4` of the f64 one.
- **Domain:** `w, h >= 3`.
- **Contract:** as above.
- **Level:** Tested against an analytic solution.
- **Check:** `checkGridPoisson`.

## Drag, dimensionless numbers and the properties of water (`FluidProps32`, `FluidProps64`)

Checks are in `tests/src/numerics/fluidprops_suite.axle`.

### FLU-PROP-001 — Dimensionless numbers, drag, buoyancy, terminal velocity

- **Statement:** `reynolds`, `froude`, `weber`, `buoyancy` and `dragForce` equal their formulas within 2 ulp; `stokesDrag` equals `dragForce` with `Cd = 24 / Re` on the frontal area to `1e-12` relative. `sphereDragCoefficient` (Schiller-Naumann) is within 0.02 of 1.09 at `Re = 100` and 0.08 of 4.15 at `Re = 10`, joins 0.44 within 0.005 at `Re = 1000`, is strictly decreasing over `(0, 1000)`, is `24 / Re` within 0.1 % at `Re = 1e-4`, infinite at 0 and a NaN for a NaN.
  `terminalVelocity` of a 10 micrometre sand grain is below the Stokes speed by less than 1 %; over 20 radii from 20 micrometres the drag at the returned speed balances the weight less the buoyancy to `1e-6` relative; a lighter sphere rises (negative speed); equal densities give 0; the f32 form is within `1e-4` of the f64 one. `submergedFraction` is `rhoBody / rhoFluid` clamped to `[0, 1]`.
- **Domain:** positive densities, viscosity and radius.
- **Contract:** as above.
- **Level:** Tested against the formulas and measured drag values.
- **Check:** `checkPropNumbers`, `checkPropDrag`, `checkPropTerminal`.

### FLU-PROP-002 — Density, viscosity and speed of sound of water

- **Statement:** `waterDensity` has its maximum 999.97495 at 3.983035 degrees (no value above it on a 0.1-degree scan from 0 to 40) and is within 0.01 kg/m^3 of the tabulated 999.8395, 999.9720, 999.7026, 998.2071 and 995.6502 at 0, 4, 10, 20 and 30 degrees. `waterViscosity` is within 2.5 % of the tabulated 1.792, 1.002, 0.797, 0.547 and 0.282 mPa s at 0, 20, 30, 50 and 100 degrees and falls with temperature.
  `waterSoundSpeed` is 1482.343 within 0.001 at 20 degrees and 1402.388 within 1 ulp at 0. The f32 forms agree with the f64 ones within 0.01 kg/m^3, `1e-4` relative and 0.01 m/s.
- **Domain:** 0 to 40 degrees for the density, 0 to 100 for the viscosity, 0 to 95 for the sound speed.
- **Contract:** as above.
- **Level:** Tested against published tables.
- **Check:** `checkPropWater`.

### FLU-PROP-003 — Surface tension of water

- **Statement:** `waterSurfaceTension` is within 0.3 mN/m of the tabulated 75.6, 72.75, 72.0 and 58.9 mN/m at 0, 20, 25 and 100 degrees; the f32 form is within `1e-5` N/m of the f64 one.
- **Domain:** 0 to 100 degrees.
- **Contract:** as above.
- **Level:** Tested against published tables.
- **Check:** `checkPropWater`.
