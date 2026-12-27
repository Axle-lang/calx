# Audits (2026-12-05)

Three audits shaped the second half of the library. They are summarised here once, with their outcome; the code, the property sheets and `LIMITATIONS.md` carry the details.

## 1. What downstream code needed that the library lacked

Method: semantic search over two downstream code bases (a voxel engine and a 3-D reconstruction pipeline), then the cited files read. The recurring pattern was **re-implementation of things the library already had**, and a short list of real gaps.

| Gap found | Resolution | Measured result |
|---|---|---|
| Several unrelated byte-at-a-time hashes (FNV-1a variants, a lattice hash copied three times, two CRC-32, chunk keys of 21 bits per axis) | `Hash64`, `Fingerprint128`, `Crc32`, `Adler32`, `PackKey`, `HashX4`, `XxHash`, `Murmur3` | word-wise mix 4.1× the byte loop; slicing-by-8 CRC 4.2×; **lane hashes do not pay** (`lattice24X4` 0.8×); `xxh64` ties the word FNV |
| 64-bit popcount and Hamming distance | `Popcount`, `BitSet` | `BitSet::count` 30× | 20×; the lane popcount ties or loses |
| Hash-keyed O(1) lookups, O(1) clear, slot caches | `I64Map`, `StampSet`, `SlotCache` | lookup 1.2 ns against a 12.4 ns scan (64 entries); clear 1.7–3 ns against 260–340 ns |
| Dense normal equations for bundle adjustment | `BlockSparseSpd`, `BlockCholesky`, `SchurSystem`, `BlockOrdering`; then general `Csr64` with `MinDegree`/`Rcm` | Schur 2.5–2.8× (100 cameras) and 14–15× (300, banded); sparse Cholesky 0.22 ms against 93 ms dense |
| Nearest-neighbour search, sweep and prune, BVH, a sparse world | `KdTree`, `NeighborGrid`, `Bvh`, `SweepAndPrune`, `HashGrid3` | kd-tree 8-NN 825 ns against 57,443 ns at 1e5; **radius queries lose to the dense grid** |
| Robust Delaunay predicates | `Incircle64`, `Incircle32` | filter 4.3 ns, exact path about 2.5 µs |
| Lie groups, small blocks without allocation | `So3`, `Se3`, `Small3/4/6` | `Small6` Cholesky 2.5× the generic one |
| Per-texel trigonometry in an ocean update | `Phasor32/64`, `OceanRows32`, `Lut1d32`, `Lut1dBuild` | ocean step 12–14× (`sincosX8`), 39–47× (phasor) |
| Radix keys for 64-bit values | `SortKey64` | 7–8.6× the merge sort at 1e5 keys, 0.9× at 1e3 |
| Bit-mask kernels for voxel rows | `VoxelMask16` | face visibility 2.8 ns against 990 ns; the greedy masks lose at `x86-64-v3` |

Method lessons: allocation per call is the common cost, so the fix is a caller-owned workspace and a generation stamp rather than a faster kernel; without a gather, a table pays only when it replaces a transcendental, never when it replaces arithmetic; a kernel is not kept as a win unless it was measured against the plain loop.

Not done: adoption in the downstream code (no downstream file was edited), and a lane hash that pays.

## 2. Audit of `LIMITATIONS.md` against Axle 0.24.0

One small program per claim, compiled or run with `axle 0.24.0`, plus a search of the library. Verdicts: **true**, **stale** (true on 0.23.0 only), **false**, **possible** (said "cannot", nothing stops it).

- **Confirmed true:** float lanes have no `abs`, `floor`, `sqrt`, per-lane `min`/`max`, float-to-integer conversion or gather; `f32x8.sum()`, `.max()` and `.fma()` are runtime calls; no `static` struct field; lib crates are not checked alone; no `axle test` or `axle doc`.
- **Stale or false, corrected:** the library does have gamma; `AngleBatch32::atan2` is an array kernel; a float literal beside an `f32` takes its width; Axle has function values (`(f32) => f32`, scalar captures only); `pub` methods overload by parameter type; a bit-cast without `unsafe` is possible through lane `reinterpret`.
- **Possible, then written:** root finders, a division-by-constant routine, directed-rounding intervals, real and 3-D FFT, `erf` and Bessel, `acos`/`asin` array kernels, a table built from a function.
- **Wrong in the other direction:** the array swap "not reproduced on 0.24.0" holds for straight-line code only; inside a loop with a body-declared temporary it still corrupts the heap (`LIMITATIONS.md` §5).
- **Cause found:** the `Cholesky` small-order slowdown did not reproduce; the cost is the call overhead of `dotAt` below length 16. `Sphere3f` squaring overflows from radius 2^64 (fixed on 2026-12-27, GEO-SPHERE-OVF-001).

## 3. Block-transform kernels

Plain integer and lane arithmetic that can serve as the building blocks of an image encoder or decoder, in `src/simd/kernel/blockcodec/`; properties in `doc/properties/simd.md`, benchmarks in `scenarios_blockcodec`. Figures are baseline | `x86-64-v3`; the "naive" baselines are oracle loops written for the test and flatter the lanes.

| Kernel | Computes | Exact? | Measured |
|---|---|---|---|
| `Ycc8` | RGB, BGR, RGBX, BGRX or gray bytes to Y/Cb/Cr planes (also level-shifted) | yes, all 2^24 colours | 0.42 / 0.27 ns per pixel, 4.5× / 6.4× a naive loop; about 1 % against a loop that was already fast |
| `Chroma8` | 2:1 and 2×2 averaging of 8-bit planes with alternating rounding bias | yes | 0.04 / 0.03 and 0.06 / 0.04 ns per sample |
| `Dct8` | integer 8×8 forward transform, one block and 16 blocks across lanes | yes | 16.3 / 14.2 ns per block; 19.0 / 10.3 across 16 |
| `Dct8RowsF` | floating-point 8×8 transform | no | 22.9 / 13.8 ns: slower than the integer one |
| `Quant16` | 16-bit multiply-high quantisation, zig-zag fused | yes | 6.2 / 6.2 ns per block against a 32-bit route at 19.1 / 9.3 |
| `EntropyScan`, `EntropyCounter` | non-zero bitmap, magnitude classes, symbol histogram | yes | 1.17 / 0.78 ns per block; 0.21 ns per symbol against 0.63 |
| `HuffGen` | length-limited optimal prefix-code table | yes | 5.4 µs per table against 72 µs for a linear-scan merge |
| `RestartBands` | independent bands with resynchronisation markers | decodes back | no threaded driver |
| `ImageMetrics32` | PSNR and SSIM | SSIM within 5.5e-8 of numpy | SSIM 6.4 / 9.0 ns per pixel, 8× / 11× the f64 definition |

Inside a complete encoder (synthetic 768×512 image, byte-identical output): **+10 % at the baseline, −3 % to −4 % at v3**. After the kernels the entropy coder is 58 %–75 % of the time and none of these kernels speeds up its scalar bit-packing loop.
