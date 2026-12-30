# Migration

Every name and signature that changed, old to new, so that a program written for an earlier version can be moved by search
and replace. The compiler finds every call that is left: a removed method is the error `E0015`.

## Vectors, matrices, transforms

| Type | Before | Now |
|---|---|---|
| `IBox3`, `IRect` | `intersect` | `intersection` |
| `IBox3`, `IRect` | `overlaps` | `intersects` |
| `Kinematics3f` | `arrive` | `arriveVelocity` |
| `Kinematics3f` | `seek` | `seekVelocity` |
| `Kinematics3f` | `separation` | `separationVelocity` |
| `Kinematics3f` | `steer` | `steerForce` |
| `Mat2f`, `Mat2d`, `Mat3f`, `Mat3d`, `Mat4f`, `Mat4d` | `apply` | `timesVector` |
| `QuatMean` | `addf` | `addF32` |
| `QuatMean` | `meanf` | `meanF32` |
| `Se3` | `act` | `transformPoint` |
| `Se3` | `actDirection` | `transformDirection` |
| `So3` | `act` | `rotate` |
| `So3`, `Se3` | `compose` | `times` |
| `Transformf`, `Transformd` | `mul` | `times` |
| `Transformf`, `Transformd` | `mulAffine` | `timesAffine` |

## Geometry

| Type | Before | Now |
|---|---|---|
| `Aabb3f`, `Aabb3d` | `extents` | `halfExtents` |
| `Aabb3f`, `Aabb3d` | `fromCenterExtents` | `fromCenterHalfExtents` |
| `BoxGrid`, `DynamicTree` | `query` | `queryBox` |
| `KdTree` | `radius` | `queryRadius` |
| `Sphere3f`, `Sphere3d` | `boundingBox` | `enclosingAabb` |

## Linear algebra

| Type | Before | Now |
|---|---|---|
| `SparseCholesky` | `factorize` | `refactor` |
| `Svd` | `defaultRank` | `rank` |
| `Svd`, `QrDecomposition` | `rank(tolerance)` | `rankWith(tolerance)` |
| `Svd` | `solve(b, tolerance)` | `solveWith(b, tolerance)` |

## Noise, signals

| Type | Before | Now |
|---|---|---|
| `Fft3d32` | `forward3d` | `forward` |
| `Fft3d32` | `inverse3d` | `inverse` |
| `Noise32` | `fbm2` | `fbmValue2` |
| `Noise32` | `fbm2X8` | `fbmValue2X8` |
| `Noise64` | `fbm2` | `fbmSimplex2` |
| `Noise64` | `fbm3` | `fbmSimplex3` |
| `Noise64` | `valueFbm2` | `fbmValue2` |
| `TileNoise32` | `fbm2` | `fbmPerlin2` |
| `TileNoise32` | `fbm2X8` | `fbmPerlin2X8` |

## Scalars, lanes, bits, sets

| Type | Before | Now |
|---|---|---|
| `BitSet` | `andInPlace` | `andIn` |
| `BitSet` | `andNotInPlace` | `andNotIn` |
| `BitSet` | `orInPlace` | `orIn` |
| `BitSet` | `xorInPlace` | `xorIn` |
| `FastLanes32` | `clamp` | `clampFast` |
| `FastLanes32` | `floor` | `floorFast` |
| `FastLanes32` | `fract` | `fractFast` |
| `FastLanes32` | `rcp` | `rcpFast` |
| `FastLanes32` | `rsqrt` | `rsqrtFast` |
| `IntMath` | `floorToInt` | `floorF64ToI32` |
| `IntMath` | `floorToInt32` | `floorF32ToI32` |
| `IntMath` | `floorToInt64` | `floorF64ToI64` |
| `SparseSet` | `len` | `count` |
| `StampSet` | `size` | `capacity` |
| `TopoOrder` | `sort` | `order` |
| `UnionFind` | `size` | `count` |

## Changed behaviour

These need a look, not only a new name.

| Before | Now |
|---|---|
| `LuDecomposition::factor(a)` and `LuDecomposition32::factor(a)` answered an object with a `singular` flag | they answer `null` for a singular or non-square matrix |
| `lu.isSingular()`, `lu.singular` | `LuDecomposition::factor(a) == null` |
| `lu.solveChecked(b)` | `lu.solve(b)`: a factorisation in hand can always be solved with |
| `LuDecomposition::factor(a).determinant()` | `LuDecomposition::determinantOf(a)`, zero for a singular matrix |
| `lu.inverse()` answered `Matrix \| null` | it answers `Matrix` |
| `QrDecomposition::factorChecked(a)` | `QrDecomposition::factor(a)`, which answers `null` for a wide matrix |
| `qr.solveLeastSquares(b)` gave infinities or NaNs for dependent columns | it answers `null` when a diagonal entry of `R` is exactly zero |
| `svd.solve(b, tolerance)` | `svd.solveWith(b, tolerance)`; `svd.solve(b)` uses the usual tolerance |
| `Matrix.times`, `plus`, `minus`, `timesVector`, and the direct solves read the wrong entries when the sizes disagreed | they stop the program; the `Checked` forms still answer `null` |
