# ADR 0003 — Memory layouts

Status: accepted, 2026-11-27.

| Type | Size | Alignment | Notes |
|---|---|---|---|
| `Vec2f`, `Vec3f`, `Vec4f` | 8, 12, 16 | 4 | fields in declaration order, no padding |
| `Vec2d`, `Vec3d`, `Vec4d` | 16, 24, 32 | 8 | no padding |
| `Mat4f`, `Mat4d` | 64, 128 | 4, 8 | column-major: the fields run `m00 m10 m20 m30 m01 …`, so a column is contiguous |
| `Quatf`, `Quatd` | 16, 32 | 4, 8 | `x y z w` |

`Vec3` is **not** padded to four components. A padded `Vec3f` is 33 % larger, breaks a tightly packed vertex
buffer, and breaks every foreign layout that expects twelve bytes; the aligned form that SIMD wants belongs in the
`simd` layer, as a separate type, after a measurement shows the gain (`Vec3` is vectorised by the compiler as a
`<2 x float>` plus a scalar in the common case, which is exactly what a tight loop gets without a wider type).

Axle's fixed arrays were miscompiled in 0.18, so matrices are named fields and not `f32[16]`. A matrix is read as
columns through `column(i)` (`column(3)` is the translation of an affine matrix) and as a flat sequence through `toColumnMajor(out, at)`.

No size or alignment is promised. Axle 0.23.0 exposes no way to ask for a type's size from a program, so none can be
tested; the fields are plain `f32`/`f64` in declaration order and the type is **not** a stable binary layout. Code
that needs one copies through `toColumnMajor` or the structure-of-arrays types.

Corrected 2026-11-28: the matrix accessor is `column(i)`, not `column0()` to `column3()`; sizes and alignments are **not** tested (no such test existed and the language cannot report a size), and none is promised.
