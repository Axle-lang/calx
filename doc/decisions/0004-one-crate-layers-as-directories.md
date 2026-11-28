# ADR 0004 — One crate; layers are directories

Status: accepted, 2026-11-27. Supersedes the first draft of the plan, which made each layer its own crate.

## Context

The specification asks that a user can depend only on the level they need, and that lower layers never depend on
higher ones. The first design made every layer a crate in a `crates/` directory behind a facade, so the compiler
would enforce the direction. Probe P3 showed that this works in Axle 0.23.0: path dependencies, `pub use`
re-export through a facade, and one LLVM unit, so inlining crosses the crates.

## Decision

calx is **one crate**. Everything is under `src/`, as in ludax and smalt: `src/lib.axle` and then
`src/<layer>/<area>/<concept>.axle`. `tools/check_layers.sh` enforces the direction.

## Why

- It is how the ecosystem is written. ludax's `src/core/math/…` and smalt's `src/math/…` are one crate with
  directories, and a library that is organised differently from the libraries that consume it is a tax on every
  reader.
- A crate boundary also changes visibility: `pub(crate)` stops at it (probe P8), so every helper a neighbouring
  layer needs becomes public API, and the public surface grows with the internal structure.
- A lib crate is not checked on its own by this compiler (probe P7); a consumer is. One library and one test
  consumer is the simplest thing that checks everything.
- Compile-time selection is not lost: a layer's files are pulled in by `lib.axle`, and a file the build does not
  reach costs nothing.

## Consequence

The direction is a rule held by a script, not by the compiler. The script has a self-test that plants a violation
of each kind and requires it to be rejected, which is the discipline smalt's `check_seam.sh` uses for the same
reason. If the script ever proves insufficient, splitting a layer into a crate is mechanical: the directories
already are the boundaries.
