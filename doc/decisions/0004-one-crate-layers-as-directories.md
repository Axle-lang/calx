# ADR 0004 — One crate; layers are directories

Status: accepted, 2026-11-27. Supersedes the first draft of the plan, which made each layer its own crate.

## Context

The specification asks that a user can depend only on the level they need, and that lower layers never depend on
higher ones. One design makes every layer a crate in a `crates/` directory behind a facade, so the compiler
enforces the direction. Probe P3 showed that this works in Axle 0.23.0: path dependencies, `pub use`
re-export through a facade, and one LLVM unit, so inlining crosses the crates.

## Decision

calx is **one crate**. Everything is under `src/`: `src/lib.axle` and then `src/<layer>/<area>/<concept>.axle`. The
direction is a convention (a `grep 'use crate::'` per layer reproduces the check).

The units, by level (`CONVENTIONS.md` §1 holds the table with what each contains):

| Level | Unit | May import |
|---|---|---|
| 0 | `scalar` | nothing |
| 1 | `core`, `simd/backend` | scalar (backend: nothing) |
| 2 | `numerics`, `simd/layout` | scalar, core, simd/backend |
| 3 | `geometry` | scalar, core, numerics, simd/backend, simd/layout |
| 3 | `interpolation`, `linalg` | scalar, core |
| 4 | `simd/kernel` | every unit above |

`simd` is split by what it holds because `geometry` and `numerics` use `Backend` and `Vec3Soa` while the kernels
(`Cull32`, `AngleBatch32`) use `geometry`: a single top `simd` layer would make `geometry` and `simd` import each other. A unit
imports only a lower level. All `use crate::` edges of `src/` respect this table, and there is no cycle between files.

## Why

- It is how the surrounding Axle libraries are written: one crate with directories, and a library that is organised
  differently from the libraries that consume it is a tax on every reader.
- A crate boundary also changes visibility: `pub(crate)` stops at it (probe P8), so every helper a neighbouring
  layer needs becomes public API, and the public surface grows with the internal structure.
- A lib crate is not checked on its own by this compiler (probe P7); a consumer is. One library and one test
  consumer is the simplest thing that checks everything.
- Compile-time selection is not lost: a layer's files are pulled in by `lib.axle`, and a file the build does not
  reach costs nothing.

## Consequence

The direction is a rule held by convention, not by the compiler. If the rule ever proves insufficient, splitting a
layer into a crate is mechanical: the directories already are the boundaries. The picture `doc/img/layers.png` shows a
single top `simd` layer, a simplification of the table above.
