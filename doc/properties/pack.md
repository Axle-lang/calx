# Properties — packing numbers into bytes, half floats, sort keys and exact byte arithmetic

`Pack32`, `SortKey32`, and `Srgb32::encodeTable4096`: unorm and snorm bytes, octahedral normals, half floats, integer logarithms, the float
sort key and its radix sort. f32 and integers. Format: [README](README.md).

Checks are in `tests/src/numerics/pack_suite.axle`, `tests/src/numerics/applied_suite.axle` and `tests/src/simd/sortkey_suite.axle`. The integer
functions are checked **at every input of their domain** where the domain is small enough (the half float at all 65,536 codes and at the
midpoint of every pair of adjacent halves), and against a formula written out independently in the test where it is not.

### NUM-SRGB-004 — The 4096-entry encode table is within one code of `encodeByte`

- **Statement:** `Srgb32::encodeTable4096()` has 4096 entries, `0` first and `255` last, non-decreasing, and `table[round(4095 l)]` is within one code of `encodeByte(l)` for 100,001 values of `l` in `[0, 1]`.
- **Domain:** `l` in `[0, 1]`.
- **Contract:** One code.
- **Level:** Tested
- **Check:** `checkApSrgbTable`.
