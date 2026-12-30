# Properties — microfacet lobes, area lights, colour, image filters

`Lobes32`, `Vndf32`, `MultiScatter32`, `DfgQuad`, `AreaLight32` / `AreaLight64`, `Photometry32`, `Sh9Ops`, `ColorSpace32`, `Gamut64`, `ToneCurve32`, `Histogram32`, `Wavelet32`, `HistoryClip32`,
`MipChain32`, `ColorRows32` and `Footprint32`. Format: [README](README.md).

Checks are in `tests/src/numerics/lobes_suite.axle`, `arealight_suite.axle`, `colorspace_suite.axle` and `tests/src/simd/imagefilter_suite.axle`. The references are f64 formulas written in the tests, integrals by a rule
that shares nothing with the function under test, seeded Monte Carlo with its own standard error, published matrices and white points, and the bits of the table of the engine `DfgQuad` comes from.
The measured numbers are the worst over the x86-64-v2 and x86-64-v3 builds.

---

### SHADE-LOBE-001 — anisotropic GGX: the terms, the normalisation, the isotropic case

- **Statement:** `distributionAnisotropic` and `visibilityAnisotropic` are their f64 formulas within `6e-7` and `2e-7` relative over 20,000 draws; `integral D n.h dh = 1` within `4e-8` for four pairs of widths; with equal widths above 0.1 they are `Brdf32::distribution` and `Brdf32::visibility` within `9e-6`; `anisotropicWidths(0.4, 0.5)` is `(0.6, 0.2)` and an anisotropy beyond one is clamped.
- **Domain:** widths in `[0.01, 1]`, unit directions with `z >= 0.001`.
- **Contract:** relative `1e-6`.
- **Level:** Empirical and Tested
- **Check:** `checkLobeAniso`.

### SHADE-LOBE-002 — anisotropic GGX on eight lanes

- **Statement:** `distributionAnisotropicX8` and `visibilityAnisotropicX8` are the scalar forms within `1.4e-5` and `7e-6` relative over the same draws.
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

- **Statement:** `distributionCharlie` integrates to one within `1e-7` for six widths from 0.05 to 1, and is its f64 formula within `2.3e-6` relative; `distributionCharlieX8` follows it within `2e-7`; with `visibilityNeubelt` the albedo of the lobe is at most 0.855 for a roughness of 0.25 to 1 (width `roughness^2`) and `n.v >= 0.1`.
- **Domain:** `alpha` in `[0.05, 1]`, results above `1e-20`.
- **Contract:** relative `5e-6` (scalar), `1e-6` between the forms.
- **Level:** Empirical and Tested
- **Check:** `checkLobeCloth`.

### SHADE-VNDF-001 — the two maskings and the sample weight

- **Statement:** `masking`, `maskingShadowing` and `weight`, their quotient, are their f64 formulas within `3.1e-7` relative; `0 <= weight <= 1` and `G2(l, v) <= G1(l)` up to `1e-6`; a direction below the surface gives `0`.
- **Domain:** widths in `[0.01, 1]`, directions with `z >= 0.001`.
- **Contract:** relative `5e-7` for `masking`.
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

- **Statement:** `mul` is the projection of the product computed by a rule exact to its degree within `1.1e-7`; symmetric within `5e-7`; the constant one returns the other factor within `3e-7`.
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

### COLOR-SPACE-001 — the f32 matrices

- **Statement:** the six matrices of `ColorSpace32` are those `Gamut64` derives from the primaries within `5e-8`; Rec. 709 to Rec. 2020 and back returns the colour within `2.4e-7`; the lanes agree within `2e-7`.
- **Domain:** channels in `[0, 1]`.
- **Contract:** one rounding of the f64 matrix.
- **Level:** Tested
- **Check:** `checkMatrices`.

### COLOR-SPACE-002 — OkLab

- **Statement:** the four XYZ pairs published with OkLab are met within `4.1e-4` (they have three decimals); white is `(1, 0, 0)` within `1e-6`; the round trip is within `2.3e-6`; negative channels survive it within `1e-5`; black is exactly 0.
- **Domain:** channels in `[0, 1]`, and one colour outside the gamut.
- **Contract:** absolute `5e-6` for the round trip.
- **Level:** Empirical and Tested
- **Check:** `checkOkLab`.

### COLOR-SPACE-003 — OkLab on eight lanes

- **Statement:** `toOkLabX8` and `fromOkLabX8` follow the scalar forms within `5e-7` and `6e-7`; a black lane is exactly 0.
- **Domain:** channels in `[0, 1]`.
- **Contract:** absolute `1e-6` and `3e-6`.
- **Level:** Empirical
- **Check:** `checkOkLab`.

### COLOR-SPACE-004 — YCoCg

- **Statement:** white is exactly `(1, 0, 0)` and red `(0.25, 0.5, -0.25)`; the round trip, scalar and lanes, is within `1.2e-7`.
- **Domain:** channels in `[0, 1]`.
- **Contract:** `2e-7` of the largest channel.
- **Level:** Tested
- **Check:** `checkYCoCg`.

### COLOR-GAMUT-001 — matrices from primaries

- **Statement:** the derived matrices agree with IEC 61966-2-1 (sRGB to XYZ) and BT.2087 (Rec. 709 to Rec. 2020) to their four decimals, and with the luminance row of BT.2020; `(1, 1, 1)` has the chromaticity of the white within `1e-15`.
- **Domain:** Rec. 709, Rec. 2020, Display P3.
- **Contract:** f64 rounding.
- **Level:** Tested
- **Check:** `checkGamut`.

### COLOR-GAMUT-002 — Bradford adaptation

- **Statement:** D65 to D50 is Lindbloom's published matrix within `4.4e-8`; it takes the first white to the second within `1e-14` and its reverse undoes it; `convert` keeps white on white between spaces of different whites.
- **Domain:** the ASTM E308 whites.
- **Contract:** f64 rounding.
- **Level:** Tested
- **Check:** `checkGamut`.

### COLOR-GAMUT-003 — black bodies, daylight and colour temperature

- **Statement:** illuminant A (2855.5 K) is met within `1.2e-3` by `planck` and `4.7e-4` by `planckFast`; the two differ by at most `3.4e-3` below 2222 K and `1.9e-3` above; `daylight` gives D50 and D65 within `2e-4`; `temperature` returns the temperature of `planckFast` within 0.4 % from 2800 to 8000 K and 3.6 % up to 12500 K; `colorOf` has a luminance of one.
- **Domain:** 1667 to 25000 K.
- **Contract:** as measured; the error of `planck` is that of the analytic matching functions.
- **Level:** Empirical
- **Check:** `checkBlackBody`.

### COLOR-TONE-001 — inverse tone curves

- **Statement:** inverse after curve returns `x`: Reinhard and extended Reinhard (white 60) within `1.5e-7 (1 + x)` and `2.4e-7 (1 + x)` relative on `[1e-3, 50]`; Narkowicz within `3.9e-6` on `[1e-3, 5]`; the knee shoulder within `2.4e-7` while `y <= 0.9`. The top of each curve gives a finite value.
- **Domain:** as listed.
- **Contract:** `1e-6 (1 + x)`, `1e-5`, `2e-6` relative.
- **Level:** Empirical
- **Check:** `checkToneInverse`.

### COLOR-TONE-002 — Hable's curve and its inverse

- **Statement:** `hable` is the published quotient within `3.1e-7` relative, exactly 0 at 0, 1 at the white; the inverse returns `x` within `9.1e-7` relative.
- **Domain:** `x` in `[1e-2, 11.2]` for the curve, `[1e-4, 11.2]` for the inverse, white 11.2.
- **Contract:** `6e-7` and `1e-5` relative.
- **Level:** Empirical
- **Check:** `checkHable`.

### COLOR-TONE-003 — tone curves on eight lanes

- **Statement:** `acesNarkowiczInverseX8`, `reinhardExtendedInverseX8` and `hableX8` follow the scalar forms within `6.8e-6` relative.
- **Domain:** `y` in `[5e-4, 1]`, `x` in `[1e-3, 50]`.
- **Contract:** relative `3e-5` (`2e-5` for `hableX8`).
- **Level:** Empirical
- **Check:** `checkToneLanes`.

### STAT-HIST-001 — counting

- **Statement:** both backends give the same counts for 5,003 values in 128 bins; values outside the range, infinities aside, go to the end bins; a NaN is not counted.
- **Domain:** finite values and NaN.
- **Contract:** exact agreement.
- **Level:** Tested
- **Check:** `checkHistogram`.

### STAT-HIST-002 — percentiles and trimmed mean

- **Statement:** against a sort of the same skewed sample, the 99 percentiles are within `0.031` and the mean between the median and the 95th within `0.0028`, for bins `0.094` wide; an empty histogram gives its lower end.
- **Domain:** values inside the range.
- **Contract:** one bin width.
- **Level:** Derived and Tested
- **Check:** `checkHistogram`.

### STAT-HIST-003 — luminances by their logarithm

- **Statement:** the median of `log2` is within `0.003` of the sorted one on both backends; a zero goes to the first bin.
- **Domain:** luminances from `2^-6` to `2^6`, and 0.
- **Contract:** one bin width.
- **Level:** Tested
- **Check:** `checkHistogram`.

### SIMD-WAVELET-001 — the pass is its formula

- **Statement:** the scalar pass is an f64 evaluation of the definition within `2.1e-7`, the wide one within `6.5e-6` of the scalar, for images of 37x23, 8x5, 64x9, 1x1 and 3x30 and steps 1, 2, 4, 8.
- **Domain:** colours in `[0, 1]`.
- **Contract:** `2e-5` of the largest tap between the backends.
- **Level:** Empirical and Tested
- **Check:** `checkWavelet`.

### SIMD-WAVELET-002 — it smooths and does not cross an edge

- **Statement:** on two flat surfaces of 0.2 and 0.8 with uniform noise and different normals, four passes take the deviation from each surface's own value from `0.0574` to `0.0031`.
- **Domain:** a 64x64 image, the normal guide alone.
- **Contract:** a tap beyond the tolerance has a weight of exactly zero.
- **Level:** Derived and Tested
- **Check:** `checkWavelet`.

### SIMD-WAVELET-003 — a flat image is kept

- **Statement:** a constant image comes out within `2e-7`; an output too short is left alone.
- **Domain:** any guides.
- **Contract:** `2e-7` relative (scalar).
- **Level:** Tested
- **Check:** `checkWavelet`.

### SIMD-CLIP-001 — the clip

- **Statement:** over 20,000 draws the clipped colour is in the box within `6.4e-8`, on the segment to the mean within `7e-8`, on the box's surface when it was outside, and the same bits when it was inside; a NaN gives the mean; a channel of no width counts as `1e-6` wide.
- **Domain:** magnitudes up to 2, half-widths from 0.001 to 0.3, and zero.
- **Contract:** `2e-7` of the largest magnitude.
- **Level:** Tested
- **Check:** `checkClip`.

### SIMD-CLIP-002 — the box and the image pass

- **Statement:** the mean and deviation of the 3 by 3 pixels are the f64 ones within `1.6e-7`, exactly zero deviation on a flat neighbourhood of 1000.7; the wide pass is within `2.1e-6` of the scalar for five sizes down to 1x5; a NaN or an infinity in the history is replaced.
- **Domain:** colours in `[0, 1]`, histories up to 2.
- **Contract:** `2e-5` between the backends.
- **Level:** Empirical and Tested
- **Check:** `checkClipImage`.

### SIMD-MIP-001 — the weights

- **Statement:** 8 to 4 by `Box` has the weights 0.5 and 0 only; 5 to 2 has `(0.4, 0.4, 0.2, 0, 0)` and its mirror within `1e-7`; every group sums to one within `3.9e-8` for both filters and ratios from 1 to 27.
- **Domain:** the listed sizes.
- **Contract:** one rounding per weight.
- **Level:** Tested
- **Check:** `checkMipWeights`.

### SIMD-MIP-002 — the box is the area average, at any size

- **Statement:** 37x21 to 16x9 is the integral over the area of each target texel within `1.1e-7`; the mean of the image drifts by `3.1e-8` over the six levels down to 1x1.
- **Domain:** values in `[0, 1]`.
- **Contract:** `4e-7` of the largest magnitude.
- **Level:** Derived and Tested
- **Check:** `checkMipReduce`.

### SIMD-MIP-003 — what the Kaiser filter does

- **Statement:** halving a row, the gain at 0.1, 0.3, 0.7 and 0.9 cycles per target texel is 0.993, 0.982, 0.016 and 0.004, against 0.988, 0.891, 0.454 and 0.156 for the box; a step at 40 positions and ratios from 2 to 2.9 overshoots by at most 7.7 %; a flat border is kept within `1e-6`; the backends agree within `1e-6`.
- **Domain:** a 256-texel row.
- **Contract:** as measured.
- **Level:** Empirical
- **Check:** `checkMipKaiser`.

### SIMD-COLORROW-001 — colour conversions of planes

- **Statement:** for the four conversions and a matrix over 1,003 pixels, the wide backend is the scalar one within `3.2e-8` of the largest value, and the scalar one is the per-pixel function within `1e-6` (not to the bit: at x86-64-v3 the compiler fuses the multiply-adds of the two differently).
- **Domain:** channels in `[0, 1]`.
- **Contract:** `1e-6`.
- **Level:** Tested
- **Check:** `checkColorRows`.

### TEX-FOOTPRINT-001 — the footprint on a plane

- **Statement:** against the exact intersection of the pixel's edge rays, the length is within `2.3e-7` beyond the second-order term, the width within `2e-7`, and the direction is the slope within `1.5e-7 / sin(theta)`; face on, the two widths are equal and the direction is a unit tangent.
- **Domain:** a pixel of 0.001 rad, cosines in `[0.05, 0.999]`.
- **Contract:** relative `(angle tan(theta))^2 / 4`, plus rounding.
- **Level:** Derived and Tested
- **Check:** `checkFootprint`.

### TEX-FOOTPRINT-002 — the texel ellipse and the anisotropic lookup

- **Statement:** the two widths are the singular values of the derivatives within `2e-7` of the wide one, over 3,000 draws; the axis is the one of largest extent; the probes of `plan` span the wide axis end to end within `1e-4`, without a gap, in at most the probes allowed; 4 by 4 is one probe at level 2, 32 by 2 with 4 probes is level 3.
- **Domain:** derivatives in `[-20, 20]`.
- **Contract:** relative `1e-6` for the wide axis.
- **Level:** Derived and Tested
- **Check:** `checkEllipse`.
