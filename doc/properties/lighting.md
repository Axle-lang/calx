# Properties — microfacet lobes, area lights, colour, image filters

`Lobes32`, `Vndf32`, `MultiScatter32`, `DfgQuad`, `AreaLight32` / `AreaLight64`, `Photometry32`, `Sh9Ops`, `ColorSpace32`, `Gamut64`, `ToneCurve32`, `Histogram32`, `Wavelet32`, `HistoryClip32`,
`MipChain32`, `ColorRows32` and `Footprint32`. Format: [README](README.md).

Checks are in `tests/src/numerics/lobes_suite.axle`, `arealight_suite.axle`, `colorspace_suite.axle` and `tests/src/simd/imagefilter_suite.axle`. The references are f64 formulas written in the tests, integrals by a rule
that shares nothing with the function under test, seeded Monte Carlo with its own standard error, published matrices and white points, and the bits of the table of the engine `DfgQuad` comes from.
The measured numbers are the worst over the x86-64-v2 and x86-64-v3 builds.

---

### SHADE-LOBE-001 — anisotropic GGX: the terms, the normalisation, the isotropic case

- **Statement:** `dAniso` and `vAniso` are their f64 formulas within `6e-7` and `2e-7` relative over 20,000 draws; `integral D n.h dh = 1` within `4e-8` for four pairs of widths; with equal widths above 0.1 they are `Brdf32::d` and `Brdf32::v` within `9e-6`; `anisotropicWidths(0.4, 0.5)` is `(0.6, 0.2)` and an anisotropy beyond one is clamped.
- **Domain:** widths in `[0.01, 1]`, unit directions with `z >= 0.001`.
- **Contract:** relative `1e-6`.
- **Level:** Empirical and Tested
- **Check:** `checkLobeAniso`.

### SHADE-LOBE-002 — anisotropic GGX on eight lanes

- **Statement:** `dAnisoX8` and `vAnisoX8` are the scalar forms within `1.4e-5` and `7e-6` relative over the same draws.
- **Domain:** as SHADE-LOBE-001.
- **Contract:** relative `2e-5` (the Newton reciprocal, squared).
- **Level:** Empirical
- **Check:** `checkLobeAniso`.

### SHADE-LOBE-003 — clear coat

- **Statement:** `f0UnderCoat` is the Fresnel reflectance against an index of 1.5 within `3.7e-7`, zero at `f0 = 0.04` and one at `f0 = 1`; `coatTransmission(0, F) = 1` and `coatTransmission(1, 0.04) = 0.9216`; a coat (Kelemen visibility, `f0 = 0.04`) over a white layer returns at most 0.960, 0.953 and 0.944 for widths 0.1, 0.3 and 0.6 at `n.v = 0.05, 0.10 .. 1`.
- **Domain:** `f0` in `[0, 1]`.
- **Contract:** absolute `5e-7` for `f0UnderCoat`. The energy balance is measured, not guaranteed: the visibility has no masking term.
- **Level:** Empirical and Tested
- **Check:** `checkLobeCoat`.

### SHADE-LOBE-004 — cloth

- **Statement:** `dCharlie` integrates to one within `1e-7` for six widths from 0.05 to 1, and is its f64 formula within `2.3e-6` relative; `dCharlieX8` follows it within `2e-7`; with `vNeubelt` the albedo of the lobe is at most 0.855 for a roughness of 0.25 to 1 (width `roughness^2`) and `n.v >= 0.1`.
- **Domain:** `alpha` in `[0.05, 1]`, results above `1e-20`.
- **Contract:** relative `5e-6` (scalar), `1e-6` between the forms.
- **Level:** Empirical and Tested
- **Check:** `checkLobeCloth`.

### SHADE-VNDF-001 — the two maskings and the sample weight

- **Statement:** `g1`, `g2` and `weight = g2 / g1` are their f64 formulas within `3.1e-7` relative; `0 <= weight <= 1` and `G2(l, v) <= G1(l)` up to `1e-6`; a direction below the surface gives `0`.
- **Domain:** widths in `[0.01, 1]`, directions with `z >= 0.001`.
- **Contract:** relative `5e-7` for `g1`.
- **Level:** Empirical and Tested
- **Check:** `checkVndfTerms`.

### SHADE-VNDF-002 — the densities integrate to one

- **Statement:** `integral pdf dh = 1` and `integral pdfReflected 4 (v.h) dh = 1` within `1.5e-6` for `n.v` in `{0.1, 0.35, 0.7, 0.98}` and widths `(0.3, 0.6)`.
- **Domain:** the listed views.
- **Contract:** the residue is the quadrature's (128 polar nodes, 512 azimuths) across the kink of `max(0, v.h)`.
- **Level:** Tested
- **Check:** `checkVndfTerms`.

### SHADE-VNDF-003 — `sample` draws from `pdf`

- **Statement:** over 200,000 samples for each of three views, the means of `h.x`, `h.y`, `h.z` and `h.x h.y` are the integrals of those functions under `pdf` within 4.5 standard errors plus `1e-4`; the mean of `weight` is `scale + bias` of `DfgQuad::integrate`, another method, within 4.5 standard errors; every sample is unit within `4e-7`, has `z >= 0` and faces the view.
- **Domain:** `n.v` in `{0.15, 0.6, 1}`, widths `(0.35, 0.7)` and `(0.5, 0.5)`.
- **Contract:** statistical.
- **Level:** Tested
- **Check:** `checkVndfSamples`.

### SHADE-VNDF-004 — `sampleX8` is `sample`

- **Statement:** each component is within `1.9e-5` over 40,000 draws.
- **Domain:** `|v.xy| >= 0.01`, widths in `[0.05, 1]`. Nearer the normal the azimuth of the view is ill-conditioned.
- **Contract:** absolute `4e-5`.
- **Level:** Empirical
- **Check:** `checkVndfLanes`.

### SHADE-MS-001 — the compensation closes the white furnace

- **Statement:** `compensatedAlbedo(1, scale, bias) = 1` within `6e-8` for widths 0.1, 0.3, 0.6 and 1 and `n.v = 0.1 .. 1`, where the single-bounce lobe returns 0.969, 0.822, 0.643 and 0.451 at `n.v = 0.5`; `compensation` is exactly 1 for `f0 = 0` or `e = 1` and finite for `e = 0`.
- **Domain:** `f0`, `e` in `[0, 1]`.
- **Contract:** an identity in exact arithmetic for `f0 = 1`; for a coloured metal the factor is the usual approximation, and the lobe is not reciprocal.
- **Level:** Derived and Tested
- **Check:** `checkMultiScatter`.

### SHADE-MS-002 — the Kulla-Conty lobe closes the white furnace

- **Statement:** `E(v) + 2 pi integral kullaConty mu dmu = 1` within `5.2e-8` for the same widths and views; `averageFresnel(0.3)` is the integral within `1e-7`; `bounceFresnel(1, e) = 1`; the lobe is `0` when nothing is lost.
- **Domain:** `f0`, albedos in `[0, 1]`.
- **Contract:** an identity in exact arithmetic for a reflectance of one.
- **Level:** Derived and Tested
- **Check:** `checkMultiScatter`.

### SHADE-DFGQ-001 — the albedo quadrature converges, and where slowly

- **Statement:** over an 8 by 8 table, against 200 nodes: 32 nodes are within `4.9e-4`, 96 within `6.1e-5`; for `n.v >= 0.3` and a width of 0.36 or more 32 nodes give the same f32 as 200. Against an integral over the light's direction (128 by 2048 points) `scale + bias` is within `2.1e-7` for `n.v > 0.05` and widths above 0.15.
- **Domain:** `n.v` in `[0.001, 1]`, widths in `[0.045, 1]`.
- **Contract:** as measured. The large errors are at the grazing column and, for the smoothest widths, at the normal, where the integrand is nearly singular.
- **Level:** Empirical
- **Check:** `checkDfgQuad`.

### SHADE-DFGQ-002 — the table has the bits of the engine's

- **Statement:** the 128 entries of an 8 by 8 table of order 24 equal, bit for bit, those of `LightDfgTable` of ludax, run on its own; so does a hash of the 2,048 entries of its 32 by 32 table of order 32 (on both targets).
- **Domain:** those two tables.
- **Contract:** exact. The nodes come from `GaussRule`, whose last bits differ from the engine's rule; the rounding to f32 absorbs it for these two tables, and no claim is made for others.
- **Level:** Tested
- **Check:** `checkDfgQuad`.

### SHADE-DFGQ-003 — the lookup

- **Statement:** `lookup` in a 32 by 32 table is within `5.7e-3` of the integral at 400 random points; the corners read their own entries; arguments outside `[0, 1]` are clamped and a NaN reads the first entry.
- **Domain:** `n.v` in `[0.002, 1]`, roughness in `[0, 1]`.
- **Contract:** absolute `6e-3`: the bilinear interpolation, not the entries.
- **Level:** Empirical
- **Check:** `checkDfgQuad`.

### LIGHT-AREA-001 — the irradiance of a sphere, horizon included

- **Statement:** `sphere` is the integral of the clamped cosine over the cap within `2.7e-15` (f64) and `4.6e-7` (f32) at 6,000 draws, half of them with the horizon across the cap; `0` once the cap has set; continuous where the formula changes.
- **Domain:** half-angles from 0.001 to 1.5 rad, `c` in `[-1, 1]`.
- **Contract:** absolute `1e-13` (f64), `2e-6` (f32), for a radiance of one.
- **Level:** Derived (Snyder 1996) and Tested
- **Check:** `checkSphere`.

### LIGHT-AREA-002 — a sun of finite size

- **Statement:** a sun facing the surface gives its own irradiance within `1e-12`; one of no size gives the plain cosine; with its centre on the horizon a small one gives `2 sin(sigma) / (3 pi)` within `1e-6`.
- **Domain:** `sin2` in `[0, 1)`.
- **Contract:** as LIGHT-AREA-001, relative to `pi sin2`.
- **Level:** Tested
- **Check:** `checkSun`.

### LIGHT-AREA-003 — the irradiance of a disc at any place and tilt

- **Statement:** wholly above the horizon, `disc` is the integral over the disc's area within `1e-14`; cut by the horizon (67 cases) within `7.9e-5`, the error of that reference across the kink. A rule of 32 nodes is within `4.9e-9` (f64) and `2.6e-7` (f32) of one of 128 at a radius or more from the edge, `7.4e-5` at half a radius. On the axis it is `discOnAxis` within `1e-13`; `0` behind the disc; a disc on edge centred on the horizon gives the same above and below within `1e-13`.
- **Domain:** 400 random discs of radius 0.2 to 2, the receiver at least half a radius from the edge.
- **Contract:** absolute `1e-8` (f64) and `2e-6` (f32) at a radius or more from the edge, `8e-5` at half a radius, with 32 nodes.
- **Level:** Derived (Lambert's contour integral) and Tested
- **Check:** `checkDisc`.

### LIGHT-PHOTO-001 — exposure values

- **Statement:** f/16 at 1/100 s and ISO 100 is `log2(25600)`, f/1 at 1 s and ISO 100 is 0 and at ISO 200 is -1; 0.125 cd/m^2 meters at 0; `exposure(0) = 1 / 1.2`; the two round trips return the EV within `4.8e-7`.
- **Domain:** EV in `[-10, 25]`.
- **Contract:** absolute `3e-6` EV.
- **Level:** Tested
- **Check:** `checkPhotometry`.

### LIGHT-PHOTO-002 — photometric units

- **Statement:** 1,000 lm is `1000 / (4 pi)` cd from a point, the same from a spot open to the whole sphere, twice that from a half-sphere; the luminance of a Lambertian sphere times its projected area is the intensity of the point; 100 cd at 2 m and a cosine of 0.5 is 12.5 lx, and `0` from behind.
- **Domain:** positive arguments.
- **Contract:** a few ulp.
- **Level:** Tested
- **Check:** `checkPhotometry`.

### NUM-SH9OPS-001 — rotation of nine coefficients

- **Statement:** `rotate(R, c)` evaluated at `R d` is `c` evaluated at `d` within `2.1e-6`, over 2,000 random rotations and coefficient sets and 8 directions each; it works in place; short arrays are left alone.
- **Domain:** rotations; coefficients in `[-1, 1]`.
- **Contract:** absolute `3e-6`.
- **Level:** Derived (band 2 is a symmetric traceless matrix) and Tested
- **Check:** `checkShRotate`.

### NUM-SH9OPS-002 — product of two sets

- **Statement:** `multiply` is the projection of the product computed by a rule exact to its degree within `1.1e-7`; symmetric within `5e-7`; the constant one returns the other factor within `3e-7`.
- **Domain:** coefficients in `[-1, 1]`.
- **Contract:** absolute `1e-6`.
- **Level:** Derived and Tested
- **Check:** `checkShProduct`.

### NUM-SH9OPS-003 — windows

- **Statement:** the Hann weights at width 3 are 1, 0.75, 0.25, the Lanczos weight of band 1 at width 2 is `2 / pi`, the Laplacian weight of band 2 at 0.01 is `1 / 1.36`; under a Hann window of 3 the negative lobe of a point light goes from -0.143 to -0.024.
- **Domain:** `w > 0`.
- **Contract:** `2e-7`.
- **Level:** Tested
- **Check:** `checkShWindow`.

### NUM-SH9OPS-004 — a disc of light in closed form

- **Statement:** `addCap` is the numerical projection of the cap within `4.3e-7` of its mean, for half-angles from 0.004 to 1.57 rad; the irradiance facing a source of no size is `17/16` of the true one, which is what nine coefficients can hold.
- **Domain:** half-angles up to a right angle.
- **Contract:** `1e-6` relative.
- **Level:** Derived (Funk-Hecke) and Tested
- **Check:** `checkShCap`.
