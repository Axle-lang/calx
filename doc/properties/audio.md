# Properties — audio

Windows, second-order filters, resampling, loudness curves and band-limited waves. Every figure is the worst
seen by `audio_suite` at x86-64-v2 and v3. Nothing here holds a sound, a voice or a mixer. Format:
[README](README.md).

---

### AUDIO-WINDOW-001 — the windows are their formulas

- **Statement:** `hann`, `hamming`, `blackman` and `kaiser` are the published formulas, symmetric (`n - 1`) or
  periodic (`n`); a half-overlapped periodic Hann sums to one; `apply` multiplies in place.
- **Domain:** `n >= 1`; fewer gives an empty array, one sample gives 1.
- **Contract:** bounded error: 6e-8, one rounding to f32.
- **Level:** Tested (sizes 2, 3, 16, 33, 256; `I0` by its power series)
- **Check:** `checkWindowShapes`.

### AUDIO-WINDOW-002 — side lobes, noise bandwidth and Kaiser's fit

- **Statement:** the levels of the table below; `kaiserBeta(A)` gives a windowed-sinc filter a stop band `A` dB
  down.
- **Domain:** table: 64 samples, periodic. Fit: 129 taps, 40 to 100 dB.
- **Contract:** the fit falls short of `A` by at most 0.8 dB.
- **Level:** Empirical
- **Check:** `checkWindowSpectra`.

### AUDIO-BIQUAD-001 — every design is its analogue prototype on a bent axis

- **Statement:** `H(e^{iw}) = Hproto(i tan(w/2) / tan(w0/2))` in magnitude and phase, for the one-pole low and
  high pass, low, high and band pass, notch, peak and both shelves; -3.01 dB, `q`, `db` and `db / 2` at the
  corner where each is due.
- **Domain:** `hz` in 0.0005 to 0.45 of the sample rate, `q` in 0.3 to 12, gains within 24 dB.
- **Contract:** bounded error: 1.6e-11 of the peak gain.
- **Level:** Empirical (400 random settings of nine designs, 199 frequencies each)
- **Check:** `checkBiquadResponse`.

### AUDIO-BIQUAD-002 — every design is stable

- **Statement:** both poles are inside the unit circle, also for a frequency or a `q` out of the domain, which
  are held inside it.
- **Domain:** any `hz` and `q`, NaN included.
- **Contract:** exact test on the coefficients.
- **Level:** Tested
- **Check:** `checkBiquadResponse`.

### AUDIO-BIQUAD-003 — the filter has the response the design states

- **Statement:** the transform of the impulse response of `BiquadFilter` is `magnitudeAt`; blocks of any size
  give the bits of one call while the state stays above 1e-30 (`process` is `@float(strict)`).
- **Domain:** finite input.
- **Contract:** bounded error: 5.9e-8. Blocks: exact.
- **Level:** Tested
- **Check:** `checkBiquadRun`.

### AUDIO-BIQUAD-004 — eight channels in lanes, with an f32 state

- **Statement:** `BiquadBank` is eight `BiquadFilter`s, up to a noise that grows as the corner falls (table
  below).
- **Domain:** interleaved frames of eight.
- **Contract:** empirical noise. **Under about 50 Hz at 48 kHz use `BiquadFilter`.**
- **Level:** Empirical (one second of noise per channel)
- **Check:** `checkBiquadBank`.

### AUDIO-RESAMPLE-001 — a tone in the pass band is itself, one in the stop band is gone

- **Statement:** `sampleAt` reads a sine at any position; when the output is slower, tones over its half rate
  are removed.
- **Domain:** the pass band ends at `1 - (A - 7.95) / (14.36 zeros)` of the lower half rate.
- **Contract:** empirical, table below. The worst error is up to 7.4 dB above the attenuation asked for: ask for
  a little more than needed.
- **Level:** Empirical (six ratios from 0.5 to 3.7, 24 tones each)
- **Check:** `checkResampleTones`.

### AUDIO-RESAMPLE-002 — blocks join and the ends are silence

- **Statement:** a stream cut in blocks is the stream in one call; past the ends the signal reads as zeros; a
  constant stays constant.
- **Domain:** positions within the taps of the signal; anything else, NaN included, is 0.
- **Contract:** bounded error: 1e-6. Where rounding moves a position across a whole sample, one edge of the
  window comes in: 4.5e-5 at 80 dB, under the attenuation asked for.
- **Level:** Tested
- **Check:** `checkResampleBlocks`.

### AUDIO-GAIN-001 — decibels

- **Statement:** `fromDecibels = 10^(db/20)`, `toDecibels = 20 log10`.
- **Domain:** -120 to 40 dB; a gain of 0 is minus infinity, a negative one NaN.
- **Contract:** bounded error: gains 7.6e-7 (f32), 3.8e-15 (f64) relative; levels 1.2e-5 and 4.3e-14 dB.
- **Level:** Empirical (20,000 values)
- **Check:** `checkAudioGains`.

### AUDIO-GAIN-002 — a pan keeps the power

- **Statement:** `left = cos a`, `right = sin a`, `a = (pan + 1) PI / 4`; the squares sum to one.
- **Domain:** `pan` held in `[-1, 1]`; a NaN is the middle.
- **Contract:** bounded error: 1e-15 (f64), 2.4e-7 (f32); power within 3.6e-7 (f32).
- **Level:** Tested (20,000 positions)
- **Check:** `checkAudioGains`.

### AUDIO-GAIN-003 — distance laws and Doppler

- **Statement:** the inverse, linear and exponential clamped laws of OpenAL 1.1, never rising with distance;
  `dopplerRatio = (c - vl) / (c + vs)` with speeds positive moving away and held to 0.9 `c`.
- **Domain:** references held in `[1e-4, 1e6]`.
- **Contract:** bounded error: 4e-16 (inverse, linear), 1e-14 (exponential) in f64; 2.4e-7 and 1e-6 in f32.
- **Level:** Tested
- **Check:** `checkAudioGains`.

### AUDIO-GAIN-004 — the soft limiter

- **Statement:** identity up to the knee, odd, never decreasing, slope one on both sides of the knee, under one
  for inputs up to 4; the lane form agrees with the scalar.
- **Domain:** `0 <= knee < 1`; infinities give one, a NaN zero. Far above the knee the result rounds to one.
- **Contract:** bounded error: 3e-7; lanes within one unit in the last place.
- **Level:** Tested (4,001 values)
- **Check:** `checkSoftLimit`.

### AUDIO-BLEP-001 — less folding than the naive waves

- **Statement:** the energy outside the harmonics falls by the amounts of the table below; away from a jump the
  wave is the naive one.
- **Domain:** `dt` in `(0, 0.5)`; `duty` in `[2 dt, 1 - 2 dt]`.
- **Contract:** empirical: at least 11.7 dB less, 15 to 20 dB for the saw and the square.
- **Level:** Empirical (three notes, whole periods in 16,384 samples)
- **Check:** `checkBlepAliasing`.

### AUDIO-BLEP-002 — the filled rows are the scalar wave

- **Statement:** `fillSaw` and `fillPulse` give the scalar form at phases computed in f64; the phase returned
  continues the note.
- **Domain:** `dt` from 0.002 to 0.24.
- **Contract:** bounded error: 2.3e-7 `/ dt`, the rounding of the phase through the slope of the correction.
- **Level:** Empirical
- **Check:** `checkBlepRows`.

---

## Measured tables

Windows, 64 samples, periodic:

| Window | Highest side lobe (dB) | Noise bandwidth (bins) |
|---|---|---|
| Hann | -31.5 | 1.500 |
| Hamming | -42.4 | 1.363 |
| Blackman | -58.1 | 1.727 |
| Kaiser, beta 8.6 | -63.4 | 1.721 |

Resampler, worst over six ratios:

| Zeros, attenuation asked | Pass band error (dB) | Stop band leak (dB) |
|---|---|---|
| 8, 60 dB | -54.6 | -56.6 |
| 16, 80 dB | -72.7 | -77.3 |
| 32, 100 dB | -96.2 | -98.2 |

Energy that belongs to no harmonic, in dB under the harmonics, at 48 kHz:

| Note | Saw, naive | Saw | Square, naive | Square | Triangle, naive | Triangle |
|---|---|---|---|---|---|---|
| 442 Hz | -19.5 | -35.6 | -21.2 | -37.2 | -59.8 | -72.0 |
| 1,298 Hz | -14.7 | -30.6 | -16.4 | -31.8 | -45.5 | -57.3 |
| 4,427 Hz | -9.1 | -25.1 | -11.4 | -31.0 | -31.4 | -47.7 |

`BiquadBank` (f32 state) against `BiquadFilter` (f64 state), Butterworth low pass at 48 kHz, white noise in:

| Corner (Hz) | 20 | 50 | 100 | 300 | 1,000 | 2,000 | 4,000 | 8,000 |
|---|---|---|---|---|---|---|---|---|
| Noise under the output (dB) | -45 | -66 | -79 | -94 | -114 | -126 | -134 | -142 |
