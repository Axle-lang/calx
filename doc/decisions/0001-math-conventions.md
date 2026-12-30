# ADR 0001 — Mathematical conventions

Status: accepted, 2026-11-27.

Two libraries that agree on every function and disagree on one convention produce a mirror image and no
error. These are fixed here, once, and a change to any of them is a breaking change and a new ADR.

| Convention | Choice |
|---|---|
| Handedness | Right-handed: +X right, +Y up, +Z toward the viewer; the camera looks down −Z. |
| Matrix storage | Column-major: the four columns of a `Mat4` are contiguous, so a column is a basis vector. |
| Vector kind | Column vectors: `M · v`. |
| Composition | `a.mul(b)` is the transform that applies `b` first, then `a`. `a.mul(b).apply(v)` is `a.apply(b.apply(v))`. |
| Rotation sense | Positive angles are counter-clockwise looking down the axis toward the origin (the right-hand rule). |
| Quaternion | Hamilton, stored `(x, y, z, w)` with `w` the scalar part; `q * v * q⁻¹` rotates `v`; unit quaternions are the rotations, and `q` and `−q` are the same rotation. |
| Euler angles | Named by order and by frame: `Quatf::fromEulerXyz` / `toEulerXyz` are intrinsic X then Y then Z. No unnamed Euler constructor exists. |
| Clip space | Named at every call by a `ClipSpace` (`OpenGl`, `Direct3d`, `Vulkan`, and the two reversed forms); there is no default. |
| Angles | Radians, everywhere. Degrees appear only in `toRadians`/`toDegrees`. |

## Why these

They are the conventions the Axle math code already used, so code that moves onto calx changes its imports and not its
behaviour; the usual OpenGL-convention `Camera` and `Mat4::perspective` are unchanged, and a path that wants a y-down clip space flips it
explicitly. Making the other convention a named function rather than a flag means a reader sees,
at the call, which clip space a matrix is in.

## What is not decided here

Row-major export: a consumer that needs row-major memory (an uploaded uniform, a foreign API) takes it through a
named conversion, not by reinterpreting the columns. Left-handed and Y-down conversions are the same.

The Euler constructors are `Quatf::fromEulerXyz` and `toEulerXyz`.
