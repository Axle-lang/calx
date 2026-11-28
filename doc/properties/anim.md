# Properties — transforms, animation, deterministic trigonometry and the fast paths of the basic vector functions

The TRS `Transformf` / `Transformd`, the affine matrix product, reverse-Z projections, the quaternion exponential map, Y-X-Z Euler angles,
the deterministic slerp and `PureTrig32` / `PureTrig64`, the camera-relative f64-to-f32 conversion `Relative`, the dual-quaternion blend, the NaN-to-low clamp, and the one-division fast path of `length` / `normalized`.
Format: [README](README.md).

Checks are in `tests/src/anim/anim32_suite.axle` and its hand-kept twin `anim64_suite.axle` (each check runs in both widths; a check
name below is the f32 function and its f64 twin ends in `64`), and in `tests/src/anim/anim_misc_suite.axle` for what has one width
or is shared (`PureTrig`, `Relative`, `F32::clampNumber`).

---

### NUM-PURETRIG-001 — `PureTrig64::sin` and `cos` are within a few ulp of the true values with arithmetic alone

- **Statement:** For `|x| <= 1e6`, `sin` and `cos` are within **2 ulp** of the exact value, **also next to a multiple of PI/2**, where the result is as small as `1e-17` and a reduction that drops the tail of PI/2 loses its digits (the three-slice reduction was 25,533 ulp off at `58 PI / 2` and 6 ulp at PI; the reduction is now five slices, 185 bits): the 178 rows of `golden_puretrig.axle` (the f64 nearest `k PI / 2` and its neighbours up to `k = 636619`, the odd multiples of `PI / 4`, plain values) against 110-digit values. Against the platform's functions on random draws they are within 3 ulp (2 for the function, one for the platform value); `sin² + cos²` is one to `4e-16`. **`sin` is odd and `cos` even bit for bit on every row**, because the magnitude is reduced and the sign applied afterwards (`floor(x 2/PI + 1/2)` is not odd-symmetric at odd multiples of `PI / 4`, which broke it: 1,506 of 36,000 probes differed). `sin(-0.0)` is `-0.0`, `cos(0) = 1`. A NaN, an infinity, or a magnitude above `1e6` gives a NaN; `PureTrig64::wrapAngle` reduces an angle up to `1e15` modulo `2 PI` in f64 for the callers (`Quat::fromRotationVector`, `fromEulerYxz`) that need more. `PureTrig32::sin/cos` are within one f32 ulp of the exact f64 value (faithful).
- **Domain:** `|x| <= 1e6` (a multiple of up to 20 bits in the five-slice Cody-Waite reduction).
- **Contract:** 2 ulp in f64; faithful in f32.
- **Level:** Tested against 110-digit references and the platform as a secondary reference.
- **Check:** `runGoldenPureTrig`, `checkPureTrigSinCos`, `checkPureTrig32`.
