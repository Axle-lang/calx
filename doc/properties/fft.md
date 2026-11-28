# Properties of the fast Fourier transform

The properties of `FftPlan` and `Fft32`: a plan for a power of two, the forward and inverse transforms on planar arrays, and the two-dimensional
transform. The format is explained in [README](README.md). The tests are in `tests/src/numerics/fft_suite.axle`.

### NUM-FFT-001 — A plan is valid for powers of two, and the transform equals the definition

- **Statement:** `FftPlan::make(n)` is valid exactly for powers of two from 1 to `2^24` (the bit reversal is an involution, the twiddles are the nearest f32 to `exp(-2 pi i j / L)`, exactly `1` and `-i` at the quarter turns and exactly symmetric about the quarter); an invalid plan and arrays that are too short do nothing. For sizes 1 to 4096 both `forward` (two stages per pass) and `forwardRadix2` equal the f64 DFT within `1.6e-6` of the rms of the spectrum (measured worst `3.95e-7`), and give the same bits as each other, at an offset inside a larger array without touching the rest; an impulse is flat, a constant is `n` at DC, a pure tone is two spikes.
- **Contract:** relative to the rms of the spectrum: `1.6e-6` per component for sizes up to 4096 (measured worst `3.95e-7`); a pure tone of `2^20` points is one spike with the rest within `2e-5` of `n`.
- **Level:** Tested against a f64 DFT with exact index reduction.
- **Check:** `checkFfPlan`, `checkFfDefinition`, `checkFfShapes`, `checkFfTable`.

### NUM-FFT-002 — The inverse restores the input times n, and the transform keeps energy

- **Statement:** `inverse(forward(x)) = n x` within `1e-5` after division by `n`, for sizes 2 to 4096; Parseval: `sum |X|² = n sum |x|²` within `2e-5` relative; the inverse of a single bin is the exponential of the other sign.
- **Contract:** `1e-5` absolute on unit-scale data after the division.
- **Level:** Tested
- **Check:** `checkFfDefinition`, `checkFfInverse`.

### NUM-FFT-003 — The 2-D transform is the separable one, and both column passes agree

- **Statement:** For sizes 8, 16, 64 in every combination (non-square), `forward2d` equals the DFT of every row then of every column within `6e-6` of the rms; `inverse2d` restores the input times `w h` within `2e-5`; a plane wave is a single spike for both the fused and the one-stage variant; invalid plans and short arrays do nothing.
- **Contract:** `6e-6` relative to the rms of the spectrum.
- **Level:** Tested
- **Check:** `checkFf2d`.

## Navigation

