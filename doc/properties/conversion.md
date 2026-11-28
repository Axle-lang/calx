# Properties — conversions

The explicit conversions of `scalar::conversion::Convert`. Format and checker: [README](README.md).
Checks are in `tests/src/scalar/convert_suite.axle`.

### CONV-WIDTH-001 — Widening is exact

- **Statement:** `toF64(x)` is the f64 with the value of the f32 `x`.
- **Level:** Derived (every binary32 value is a binary64 value).
- **Check:** `checkWidths`.

### CONV-WIDTH-002 — Narrowing rounds to nearest even

- **Statement:** `toF32(x)` is the f32 nearest `x`; a magnitude past the range becomes an infinity.
- **Level:** Tested, against the language's own cast.
- **Check:** `checkWidths`.

### CONV-WIDTH-003 — `toF32Checked` refuses an overflow and a NaN

- **Statement:** `null` for a NaN and for a finite value that rounds to an infinity; an infinity passes through.
- **Level:** Tested.
- **Check:** `checkWidths`.

### CONV-WIDTH-004 — `toF32Exact` refuses any loss

- **Statement:** `null` unless the f32 is the same number as the f64.
- **Level:** Tested.
- **Check:** `checkWidths`.

### CONV-INT-001 — Saturating conversions clamp and drop the fraction toward zero

- **Statement:** into the target's range; a NaN is zero.
- **Level:** Tested.
- **Check:** `checkI32`, `checkI64`, `checkUnsigned`.

### CONV-INT-002 — Checked conversions answer `null` outside the range

- **Statement:** after truncation toward zero the value must lie in the target's range; a NaN or infinity is
  `null`. `-0.5` truncates to `0` and is accepted for an unsigned target.
- **Level:** Tested at the bounds of every target.
- **Check:** `checkI32`, `checkI64`, `checkUnsigned`.

### CONV-INT-003 — Exact conversions answer `null` unless the value is a whole number in range

- **Level:** Tested.
- **Check:** `checkI32`, `checkI64`, `checkUnsigned`.
