# Properties of the fast Fourier transform

The properties of `FftPlan` and `Fft32`: a plan for a power of two, the forward and inverse transforms on planar arrays, and the two-dimensional
transform. The format is explained in [README](README.md). The tests are in `tests/src/numerics/fft_suite.axle`.

### NUM-FFT-001 — A plan exists for powers of two, and the transform equals the definition

- **Statement:** `FftPlan::make(n)` answers a plan exactly for powers of two from 1 to `2^24`, and `null` otherwise (the bit reversal is an involution, the twiddles are the nearest f32 to `exp(-2 pi i j / L)`, exactly `1` and `-i` at the quarter turns and exactly symmetric about the quarter); arrays that are too short are left alone and the transform answers false. For sizes 1 to 4096 both `forward` (two stages per pass) and `forwardRadix2` equal the f64 DFT within `1.6e-6` of the rms of the spectrum (measured worst `3.95e-7`), and give the same bits as each other, at an offset inside a larger array without touching the rest; an impulse is flat, a constant is `n` at DC, a pure tone is two spikes.
- **Contract:** relative to the rms of the spectrum: `1.6e-6` per component for sizes up to 4096 (measured worst `3.95e-7`); a pure tone of `2^20` points is one spike with the rest within `2e-5` of `n`.
- **Level:** Tested against a f64 DFT with exact index reduction.
- **Check:** `checkFfPlan`, `checkFfDefinition`, `checkFfShapes`, `checkFfTable`.

### NUM-FFT-002 — The inverse restores the input times n, and the transform keeps energy

- **Statement:** `inverse(forward(x)) = n x` within `1e-5` after division by `n`, for sizes 2 to 4096; Parseval: `sum |X|² = n sum |x|²` within `2e-5` relative; the inverse of a single bin is the exponential of the other sign.
- **Contract:** `1e-5` absolute on unit-scale data after the division.
- **Level:** Tested
- **Check:** `checkFfDefinition`, `checkFfInverse`.

### NUM-FFT-003 — The 2-D transform is the separable one, and both column passes agree

- **Statement:** For sizes 8, 16, 64 in every combination (non-square), `forward2d` equals the DFT of every row then of every column within `6e-6` of the rms; `inverse2dUnscaled` restores the input times `w h` within `2e-5`; a plane wave is a single spike for both the fused and the one-stage variant; short arrays are left alone and the transform answers false.
- **Contract:** `6e-6` relative to the rms of the spectrum.
- **Level:** Tested
- **Check:** `checkFf2d`.

## Navigation

## Properties of the real, three-dimensional and any-length transforms, and of the function-value tables

The properties of `Rfft32` / `RfftPlan` (a real signal in half the work), `Fft3d32` / `Fft3dPlan` (a volume), `Bluestein32` / `BluesteinPlan` (any length, by the chirp-z
algorithm over `Fft32`) and `Lut1dBuild` (a `Lut1d32` from an `(f32) => f32`). The format is explained in [README](README.md). The tests are in `tests/src/numerics/rfft_suite.axle`,
`fft3d_suite.axle`, `bluestein_suite.axle` and `tests/src/interpolation/lut1dbuild_suite.axle`; the measurements are in `benchmarks/src/scenarios_fft2.axle`. All errors are measured at
`x86-64-v2` and at `x86-64-v3` (both pass the same bounds) against an f64 oracle, relative to the rms of the exact spectrum unless said otherwise.

### NUM-RFFT-001 — The real transform equals the definition and the complex transform

- **Statement:** `RfftPlan::make(n)` answers a plan exactly for powers of two from 2 to `2^24`, and `null` otherwise; arrays that are too short are left alone and the transform answers false. For `n = 2 .. 4096`, in both stage forms and at an offset
  inside larger arrays, the bins `0 ..= n / 2` of `Rfft32::forward` equal the f64 DFT of the samples, and the complex `Fft32::forward` of the same signal with a zero imaginary part, within `1.6e-6`
  (measured worst `4.65e-7` against the DFT, `4.61e-7` against `Fft32`; `4.13e-7` and `4.48e-7` at v3); the imaginary parts of bins `0` and `n / 2` are exactly `0`; cells outside the bins are untouched. An impulse is flat, a constant is `n` at DC, a cosine
  of 5 cycles is `n / 2` in bin 5, the Nyquist alternation is `n` in the last bin.
- **Contract:** `1.6e-6` relative to the rms of the whole spectrum (the Hermitian half counted twice), the bound of `Fft32`.
- **Level:** Tested against a f64 DFT with exact index reduction.
- **Check:** `checkRfPlan`, `checkRfDefinition`, `checkRfShapes`.

### NUM-RFFT-002 — The inverse restores the signal times n, and the transform keeps energy

- **Statement:** `inverse(forward(x)) = n x`: the largest error after the division by `n` is `4.2e-7` on unit-scale data (asserted `2e-6`), sizes 2 to 4096, both stage forms; Parseval over the
  whole spectrum (the half-spectrum with bins `1 .. n/2 - 1` counted twice) holds to `7.3e-8` relative (asserted `4e-7`); the inverse of the single bin 1 is `2 cos(2 pi j / n)` to `5.4e-7`.
- **Contract:** `2e-6` absolute after the division, on unit-scale data.
- **Level:** Tested
- **Check:** `checkRfInverse`.

### NUM-RFFT-003 — The 2-D real transform is the separable one and inverts

- **Statement:** For `w × h` in `2×1`, `8×8`, `16×4`, `64×16`, `4×32` (rows real, columns complex, output `h` rows of `w / 2 + 1` bins) `forward2d` equals the separable f64 DFT within `1.5e-6` (measured `3.7e-7`),
  `inverse2dUnscaled` restores the image times `w h` within `1.5e-6` (measured `3.6e-7`); a plane wave is a spike of `w h / 2`; short arrays are left alone and the transform answers false.
- **Contract:** `1.5e-6` relative to the rms.
- **Level:** Tested
- **Check:** `checkRf2d`.

### NUM-FFT3D-001 — The 3-D transform is the triple-sum definition, separable, and blocking changes no bit

- **Statement:** `Fft3dPlan::make(nx, ny, nz)` answers a plan for three independent powers of two (1 to `2^24`), and `null` otherwise; short arrays are left alone and the transform answers false. `Fft3d32::forward` equals the direct f64 3-D DFT within `1.2e-6`
  (measured `2.9e-7`) on ten shapes (`4×2×8`, `2×16×4`, `8×8×8`, `1×4×4`, `4×1×4`, `4×4×1`, `16×4×2`, `8×2×16`, `2×2×2`, `4×8×4`), in both stage forms. On seven larger shapes up to `32×16×64`, `16×64×4`, `64×4×32`, `2×128×8`
  and `1×8×64` the result is **bit for bit** the one of three 1-D passes done one line at a time with `Fft32` (so the eight-line blocks and their remainders change no bit). The transform of `a[x] b[y] c[z]` is `A[kx] B[ky] C[kz]` within `3.2e-6` (measured `9.0e-7` at v2, `5.9e-7` at v3).
- **Contract:** `1.2e-6` relative to the rms against the definition.
- **Level:** Tested against a direct triple sum in f64, and bitwise against the line-at-a-time reference.
- **Check:** `checkF3Plan`, `checkF3Definition`, `checkF3LineByLine`, `checkF3Separable`.

### NUM-FFT3D-002 — The 3-D inverse restores the volume times nx ny nz

- **Statement:** `inverse3d(forward3d(x)) = nx ny nz x` within `1.6e-6` after the division (measured `4.2e-7`), Parseval `|X|² = nx ny nz |x|²` within `4e-7` (measured `7.6e-8`), on five shapes, both stage forms.
- **Contract:** `1.6e-6` absolute on unit-scale data after the division.
- **Level:** Tested
- **Check:** `checkF3Inverse`.

### NUM-BLUE-001 — The any-length transform equals the definition

- **Statement:** `BluesteinPlan::make(n)` is valid for `n` from 1 to `2^23`; `m` is the power of two at least `2 n - 1`. For `n = 1, 2, 3, 5, 7, 12, 17, 100, 255, 1000` (and 64, 1009, 4099), in both stage forms, `forward` equals the f64 DFT within `2.5e-6`.
  Measured error by `n`: 1: `0`; 2: `4.1e-8`; 3: `2.1e-7`; 5: `1.7e-7`; 7: `1.7e-7`; 12: `2.6e-7`; 17: `2.1e-7`; 100: `5.4e-7`; 255: `5.8e-7`; 1000: `6.6e-7`; 64: `3.0e-7`; 1009: `7.0e-7`; 4099: `6.6e-7`.
  An impulse is flat, a constant is `n` at DC, a pure tone is one spike (n = 12, 100, 255); for a power of two the spectrum equals `Fft32`'s within `2.5e-6`; short arrays are left alone and the transform answers false.
- **Contract:** `2.5e-6` relative to the rms (measured worst `7.0e-7`, about twice the one of `Fft32`: the chirp and the convolution add two transforms).
- **Level:** Tested against a f64 DFT with exact index reduction.
- **Check:** `checkBlPlan`, `checkBlDefinition`, `checkBlShapes`.

### NUM-BLUE-002 — The any-length inverse restores the input times n

- **Statement:** `inverse(forward(x)) = n x` within `3e-6` after the division (measured `7.8e-7`), Parseval within `1e-6` (measured `2.7e-7`), for `n` in 1, 2, 3, 5, 7, 12, 17, 100, 255, 1000.
- **Contract:** `3e-6` absolute on unit-scale data.
- **Level:** Tested
- **Check:** `checkBlInverse`.

### INTERP-LUTB-001 — A table from a function value is the table of that function

- **Statement:** `Lut1dBuild::fromFunction(f, lo, hi, n)` is a uniform `Clamp` table of `n` segments with the knots `f(x_i)`; invalid for `n < 1` or `!(lo < hi)`. Maximum `|table - exact|` over 200,001 points:
  `exp(-x/8)` on `[0, 40]`: linear `7.3e-4` / `4.7e-5` / `2.3e-7`, cubic `2.0e-5` / `3.4e-7` / `7.7e-8` for 64 / 256 / 4096 segments;
  `sin` on `[0, 2 pi]`: linear `1.2e-3` / `7.5e-5` / `5.2e-7`, cubic `3.6e-4` / `2.2e-5` / `4.9e-7`;
  `sqrt` on `[0.01, 4]`: linear `1.9e-2` / `3.5e-3` / `2.8e-5`, cubic `1.1e-2` / `1.3e-3` / `1.6e-6`;
  the tone-mapping curve `x (2.51 x + 0.03) / (x (2.43 x + 0.59) + 0.14)` on `[0, 8]`: linear `2.4e-2` / `3.3e-3` / `1.6e-5`, cubic `2.0e-2` / `1.2e-3` / `1.3e-6`.
  The linear error respects `h² / 8 max|f''| + 1e-6` (the `sqrt` curve is a bad table at its left end where `|f''| = 250`; a uniform grid there is why the adaptive one exists). A scalar capture works; a NaN value is carried.
- **Contract:** the table error of `Lut1d32` (`h² / 8 max|f''|` for linear) plus the f32 rounding of `f`.
- **Level:** Tested against the exact f64 function on a dense sweep.
- **Check:** `checkLbUniform`, `checkLbEdges`.

### INTERP-LUTB-002 — The adaptive table meets its tolerance with fewer knots, and stops at its cap

- **Statement:** `fromFunctionAdaptive(f, lo, hi, tol, cap)` returns an uneven table whose linear error, measured at eight points per segment during the build, is within `tol`; against the dense sweep it is within `1.1e-4` for `tol = 1e-4`
  (measured `1.002e-4`, `9.5e-5`, `9.7e-5`, `1.001e-4`). Segments used against the uniform table that reaches the same error: `exp(-x/8)` 95 against 256; `sin` 224 against 256; `sqrt` on `[0.01, 4]` 112 against 4096; the tone-mapping curve 123 against 2048.
  The segments of `sqrt` are narrower at `0.01` than at 4; the count never exceeds `cap` (a tolerance of `1e-12` on `sin` stops at 500 segments with `cap = 500`; `cap = 1` gives one segment); a straight line stays at the starting 16 segments;
  invalid for `!(lo < hi)` or `!(tol > 0)`. `maxErrorLinear` and `maxErrorCubic` agree with the sweep to the f32 rounding of `f` (`2e-7`).
- **Contract:** linear error `<= tol` up to the sampling of the build (measured 1.002 times at worst), unless `cap` or the f32 grid stops the refinement first.
- **Level:** Tested
- **Check:** `checkLbAdaptive`, `checkLbEdges`.

## Measurements

One machine, a shared Windows host with other builds running at times (the quiet runs reproduce to about 10 %; runs that were visibly disturbed were discarded and the figures below are one quiet run each, `axle run --release`,
median of nine rounds, ns per point / per real sample). `v2` is the default baseline, `v3` is `--target-cpu x86-64-v3`. "One stage" is `forwardRadix2`, "fused" is `forward`.

**Real against complex** (the complex `Fft32` on the same real signal, imaginary part zero), forward, ns per real sample:

| n | v2 complex 1-stage / fused | v2 real 1-stage / fused | v3 complex 1-stage / fused | v3 real 1-stage / fused |
|---|---|---|---|---|
| 1024 | 7.71 / 11.04 | 4.20 / 2.25 | 4.10 / 3.32 | 2.34 / 2.15 |
| 2048 | 6.88 / 3.81 | 4.30 / 5.96 | 3.91 / 3.37 | 2.29 / 2.00 |
| 4096 | 6.98 / 11.23 | 4.37 / 2.34 | 3.98 / 3.32 | 2.32 / 2.08 |
| 8192 | 8.03 / 4.05 | 4.44 / 6.10 | 4.26 / 3.64 | 2.36 / 2.05 |
| 2-D 256² | 16.73 / 23.67 | 8.38 / 8.57 | 9.48 / 8.04 | 5.23 / 4.47 |

- **At v3 the real transform is 1.55x to 1.81x the complex one** in the same stage form (not the 2x of the operation count: the packed transform alone is 1.66 to 1.99 ns, so the deinterleave and the untangle cost 0.3 to 0.4 ns per sample, about a sixth of the time); in 2-D 1.80x to 1.81x.
  The inverse is the same (1.65x to 1.84x).
- **At v2 the ratio against the best variant of each is between 0.89x and 3.1x, and it is dominated by an effect of `Fft32` itself.** `Fft32::forward` (fused) at `x86-64-v2` is 3 times slower when `log2 n` is even (n = 1024: 11.0 ns, 4096: 11.2 ns) than when it is odd (n = 2048: 3.8 ns, 8192: 4.1 ns). The "4.4x" of the fused rows at 1024 and 4096 is the complex fused transform being in its slow case;
  at 2048 and 8192 the real transform's packed half is in the slow case (n/2 = 1024, 4096) and the real fused transform **loses**, 0.64x to 0.68x. Best against best: at n = 2048 the complex fused transform (3.81) beats the best real one (4.30, one stage), 0.89x; at 8192 it ties (4.05 against 4.44, 0.91x);
  at 1024 and 4096 the real one wins, 3.1x (2.25 against 7.71) and 3.0x (2.34 against 6.98). The plan therefore chooses: `make` sets `usesRadix4` from the parity (fused when odd), as measured at v2; at v3 fused is the right choice at every size tried, and `calibrate` finds it.

**3-D** (ns per point; the reference copies one line at a time, element by element, through a buffer and calls `Fft32`):

| volume | v2 line-at-a-time 1-stage / fused | v2 `Fft3d32` 1-stage / fused | v3 line-at-a-time 1-stage / fused | v3 `Fft3d32` 1-stage / fused |
|---|---|---|---|---|
| 32³ | 29.30 / 17.19 | 23.84 / 12.51 | 23.91 / 22.48 | 14.02 / 12.10 |
| 64³ | 38.73 / 49.13 | 25.13 / 34.88 | 27.76 / 25.35 | 14.47 / 11.91 |

  The eight-line blocks win in all eight cases: 1.4x (v2 32³ fused) to 2.1x (v3 64³ fused); at v2 the figures of 32³ (12.5 against 17.2 fused) vary between runs (the fused 32³ rows are bimodal: 12.5 and 24 ns were both seen).

**Any length** (ns per point; the definition is an f32 scalar loop over a table of roots of unity):

| n | definition | Bluestein v2 1-stage / fused | Bluestein v3 1-stage / fused | `Fft32` power of two v2 1-stage / fused | v3 1-stage / fused |
|---|---|---|---|---|---|
| 1000 (m = 2048) | 898 | 30.9 / 16.5 | 16.7 / 14.6 | 6.74 / 10.55 (1024) | 3.81 / 3.22 |
| 4099 (m = 16384) | 3731 | 68.3 / 95.1 | 41.3 / 34.9 | 6.98 / 11.04 (4096) | 4.00 / 3.32 |

  Against the definition Bluestein wins 29x to 108x at these sizes. Against a power of two it **costs 1.6x to 10x per point**, because it does two transforms of `m >= 2 n - 1` points plus about four complex products per sample, and `m` is up to four times `n`:
  n = 1000 pays for a convolution of 2048 (about 1.6x to 4.6x), n = 4099 (a prime just above a power of two) pays for 16384 (8.6x to 10.5x). Choose, when you can, a length just under a power of two over `m/2`.
  At v2 the parity effect of `Fft32` applies to `m`: `m = 2048` (odd) wants fused, `m = 16384` (even) wants one stage.

**What loses.** `Fft32` (fused, even `log2 n`) at v2 loses to its own one-stage form; the real transform with a fused packed half of even `log2 (n/2)` at v2 loses to the complex fused transform of odd `log2 n`; `Fft3d32` at 32³ gains only 1.2x at v2 one-stage; Bluestein costs an order of magnitude more than a power of two for lengths just above one.

## Navigation
