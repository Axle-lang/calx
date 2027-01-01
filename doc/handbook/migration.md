# Migration

Every name and signature that changed, old to new, so that a program written for an earlier version can be moved by search
and replace. The compiler finds every call that is left: a removed method is the error `E0015`.

The rules behind the new names are in `CONVENTIONS.md` §2. In one line: an operation is a verb and answers a new value (`add`,
`mul`, `normalize`), the form that changes its receiver ends in `In` (`addIn`), and lanes end in `X8`.

## Vectors, matrices, rotations, transforms

| Before | Now | Types |
|---|---|---|
| `act` | `rotate` | So3 |
| `act` | `transformPoint` | Se3 |
| `actDirection` | `transformDirection` | Se3 |
| `addf` | `addF32` | QuatMean |
| `apply` | `mulVec` | Mat2d, Mat2f, Mat3d, Mat3f, Mat4d, Mat4f |
| `arrive` | `arriveVelocity` | Kinematics3d, Kinematics3f |
| `clamped` | `clamp` | Vec2d, Vec2f, Vec3d, Vec3f, Vec4d, Vec4f |
| `clampedLength` | `clampLength` | Kinematics3d, Kinematics3f |
| `compose` | `mul` | Se3, So3 |
| `depthReversed` | `reverseDepth` | Mat4d, Mat4f |
| `divided` | `div` | Vec2d, Vec2f, Vec3d, Vec3f, Vec4d, Vec4f |
| `flippedY` | `flipY` | Mat4d, Mat4f |
| `inverseTransposed` | `inverseTranspose` | Mat3d, Mat3f |
| `maxWith` | `max` | Vec2d, Vec2f, Vec2i, Vec3d, Vec3f, Vec3i, Vec4d, Vec4f |
| `meanf` | `meanF32` | QuatMean |
| `minWith` | `min` | Vec2d, Vec2f, Vec2i, Vec3d, Vec3f, Vec3i, Vec4d, Vec4f |
| `minus` | `sub` | Vec2d, Vec2f, Vec2i, Vec3d, Vec3f, Vec3i, Vec4d, Vec4f, VectorOps |
| `multiply` | `product` | Mat2x3d, Mat2x3f, Mat4x3d, Mat4x3f |
| `negated` | `neg` | Quatd, Quatf, Vec2d, Vec2f, Vec2i, Vec3d, Vec3f, Vec3i, Vec4d, Vec4f |
| `normalized` | `normalize` | DualQuatd, DualQuatf, Quatd, Quatf, Vec2d, Vec2f, Vec3d, Vec3f, Vec4d, Vec4f |
| `normalizedChecked` | `normalizeChecked` | DualQuatd, DualQuatf, Quatd, Quatf, Vec2d, Vec2f, Vec3d, Vec3f, Vec4d, Vec4f |
| `normalizedOr` | `normalizeOr` | Vec2d, Vec2f, Vec3d, Vec3f, Vec4d, Vec4f |
| `normalizedOrIdentity` | `normalizeOrIdentity` | DualQuatd, DualQuatf, Quatd, Quatf |
| `normalizedOrZero` | `normalizeOrZero` | Vec2d, Vec2f, Vec3d, Vec3f, Vec4d, Vec4f |
| `plus` | `add` | Quatd, Quatf, Vec2d, Vec2f, Vec2i, Vec3d, Vec3f, Vec3i, Vec4d, Vec4f, VectorOps |
| `projectedOnto` | `projectOnto` | Vec2d, Vec2f, Vec3d, Vec3f |
| `reflected` | `reflect` | Vec2d, Vec2f, Vec3d, Vec3f |
| `refracted` | `refract` | Vec2d, Vec2f, Vec3d, Vec3f |
| `rejectedFrom` | `rejectFrom` | Vec2d, Vec2f, Vec3d, Vec3f |
| `renormalizedNearUnit` | `renormalizeNearUnit` | Quatd, Quatf |
| `rotated` | `rotate` | Vec2d, Vec2f |
| `saturated` | `saturate` | Vec2d, Vec2f, Vec3d, Vec3f, Vec4d, Vec4f |
| `scaled` | `scale` | Mat2d, Mat2f, Mat2x3d, Mat2x3f, Mat3d, Mat3f, Mat3x2d, Mat3x2f, Mat3x4d, Mat3x4f, Mat4d, Mat4f, Mat4x3d, Mat4x3f, Quatd, Quatf, Vec2d, Vec2f, Vec2i, Vec3d, Vec3f, Vec3i, Vec4d, Vec4f, VectorOps |
| `seek` | `seekVelocity` | Kinematics3d, Kinematics3f |
| `separation` | `separationVelocity` | Kinematics3f |
| `steer` | `steerForce` | Kinematics3f |
| `times` | `mul` | DualQuatd, DualQuatf, Mat2d, Mat2f, Mat2x3d, Mat2x3f, Mat3d, Mat3f, Mat3x2d, Mat3x2f, Mat3x4d, Mat3x4f, Mat4d, Mat4f, Mat4x3d, Mat4x3f, Quatd, Quatf, Vec2d, Vec2f, Vec2i, Vec3d, Vec3f, Vec3i, Vec4d, Vec4f |
| `timesAffine` | `mulAffine` | Mat4d, Mat4f |
| `timesVector` | `mulVec` | Mat2x3d, Mat2x3f, Mat3x2d, Mat3x2f, Mat3x4d, Mat3x4f, Mat4x3d, Mat4x3f |
| `transposed` | `transpose` | Mat2d, Mat2f, Mat2x3d, Mat2x3f, Mat3d, Mat3f, Mat4d, Mat4f, Mat4x3d, Mat4x3f |

## Geometry

| Before | Now | Types |
|---|---|---|
| `boundingBox` | `enclosingAabb` | Sphere3d, Sphere3f |
| `closestHit8` | `closestHitX8` | Bvh |
| `dist2` | `distanceSquared` | KdTree |
| `edge4` | `edgeX4` | Barycentric2d |
| `edge8` | `edgeX8` | Barycentric2f |
| `expandedBy` | `expandBy` | Aabb2d, Aabb2f, Aabb3d, Aabb3f, IBox3, IRect |
| `expandedToInclude` | `expandToInclude` | Aabb2d, Aabb2f, Aabb3d, Aabb3f |
| `extents` | `halfExtents` | Aabb3d, Aabb3f |
| `flipped` | `flip` | Plane3d, Plane3f |
| `fromCenterExtents` | `fromCenterHalfExtents` | Aabb2d, Aabb2f, Aabb3d, Aabb3f |
| `intersect` | `intersection` | IBox3, IRect |
| `minus` | `sub` | MassProps3d |
| `moved` | `transform` | Convex3d, MassProps3d |
| `normalized` | `normalize` | Ray3d, Ray3f |
| `overlaps` | `intersects` | IBox3, IRect |
| `perspectiveInterpolate4` | `perspectiveInterpolateX4` | Barycentric2d |
| `perspectiveInterpolate8` | `perspectiveInterpolateX8` | Barycentric2f |
| `plus` | `add` | MassProps3d |
| `query` | `queryBox` | BoxGrid, DynamicTree |
| `radius` | `queryRadius` | KdTree |
| `transformed` | `transform` | Aabb3d, Aabb3f, Sphere3d, Sphere3f |
| `translated` | `translate` | IBox3, IRect |
| `unionWith` | `union` | Aabb2d, Aabb2f, Aabb3d, Aabb3f, IBox3, IRect |
| `weights4` | `weightsX4` | Barycentric2d |
| `weights8` | `weightsX8` | Barycentric2f |

## Linear algebra

| Before | Now | Types |
|---|---|---|
| `defaultRank` | `rank` | Svd |
| `factorize` | `refactor` | SparseCholesky |
| `len` | `count` | SparseSet |
| `minus` | `sub` | Matrix |
| `minusChecked` | `subChecked` | Matrix |
| `mulTransposeVector` | `mulTransposeVec` | Small3 |
| `mulVector` | `mulVec` | Small3, Small6 |
| `multiply` | `mulVecInto` | SchurSystem |
| `nnz` | `entryCount` | Csr64 |
| `plus` | `add` | Matrix |
| `plusChecked` | `addChecked` | Matrix |
| `rank` | `rankWith` | QrDecomposition, Svd |
| `scaled` | `scale` | Matrix |
| `solve` | `solveWith` | Svd |
| `times` | `mul` | Matrix, Matrix32 |
| `timesChecked` | `mulChecked` | Matrix |
| `timesTransposeVectorInto` | `mulTransposeVecInto` | Csr64 |
| `timesVector` | `mulVec` | BlockSparseSpd, Csr64, Matrix, Matrix32 |
| `timesVectorAdd` | `mulVecAdd` | Csr64 |
| `timesVectorChecked` | `mulVecChecked` | Matrix |
| `timesVectorInto` | `mulVecInto` | BlockSparseSpd, Csr64, Matrix32 |
| `timesVectorScalarInto` | `mulVecScalarInto` | Csr64, Matrix32 |
| `transposed` | `transpose` | Csr64, Matrix, Matrix32 |

## Noise and interpolation

| Before | Now | Types |
|---|---|---|
| `eval` | `evaluate` | Spline1 |
| `evalF64` | `evaluateF64` | Spline1 |
| `evalMany` | `evaluateMany` | Spline1 |
| `fbm2` | `fbmPerlin2` | TileNoise32 |
| `fbm2` | `fbmSimplex2` | Noise64 |
| `fbm2` | `fbmValue2` | Noise32 |
| `fbm2X16` | `fbmValue2X16` | Noise32X16 |
| `fbm2X8` | `fbmPerlin2X8` | TileNoise32 |
| `fbm2X8` | `fbmValue2X8` | Noise32 |
| `fbm2Xz` | `fbmValue2Xz` | LatticeNoise32 |
| `fbm2XzFiltered` | `fbmValue2XzFiltered` | LatticeNoise32 |
| `fbm2XzFilteredGrad` | `fbmValue2XzFilteredGrad` | LatticeNoise32 |
| `fbm2XzFilteredX8` | `fbmValue2XzFilteredX8` | LatticeNoise32 |
| `fbm3` | `fbmSimplex3` | Noise64 |
| `interp` | `interpolate` | CatmullRom |
| `mix` | `blend` | Trilinear, Trilinear64 |
| `mixX8` | `blendX8` | Trilinear |
| `valueFbm2` | `fbmValue2` | Noise64 |
| `weights8` | `weightsX8` | CatmullRom |

## Shading, colour, physics

| Before | Now | Types |
|---|---|---|
| `attenuationSmooth8` | `attenuationSmoothX8` | Shading8 |
| `backfaceOne` | `isBackface` | Cull32 |
| `d` | `distribution` | Brdf32 |
| `dAniso` | `distributionAnisotropic` | Lobes32 |
| `dAnisoX8` | `distributionAnisotropicX8` | Lobes32 |
| `dCharlie` | `distributionCharlie` | Lobes32 |
| `dCharlieX8` | `distributionCharlieX8` | Lobes32 |
| `dFromSin2` | `distributionFromSin2` | Brdf32 |
| `dNaive` | `distributionNaive` | Brdf32 |
| `dX8` | `distributionX8` | Brdf32 |
| `g` | `maskingShadowing` | Brdf32 |
| `g1` | `masking` | Vndf32 |
| `g2` | `maskingShadowing` | Vndf32 |
| `gerstner8` | `gerstnerX8` | Waves32 |
| `idealGas` | `idealGasPressure` | Sph32, Sph64 |
| `jonswapPeakOmega` | `jonswapPeakFrequency` | Spectra64 |
| `k` | `f32Of` | ToneMap32 |
| `lambert8` | `lambertX8` | Shading8 |
| `omega` | `angularFrequency` | Waves32, Waves64 |
| `omegaCapillary` | `angularFrequencyCapillary` | Waves32, Waves64 |
| `optimalOmega` | `optimalRelaxation` | GridFlow32, GridFlow64 |
| `peakOmegaPm` | `peakFrequencyPiersonMoskowitz` | Spectra64 |
| `perspectiveInterpRow` | `perspectiveInterpolateRow` | Raster32 |
| `scalar` | `quantizeOne` | Quant16 |
| `sphereCd` | `sphereDragCoefficient` | FluidProps32, FluidProps64 |
| `tait` | `taitPressure` | Sph32, Sph64 |
| `triBounds` | `triangleBounds` | Raster32 |
| `triLod` | `triangleLod` | Raster32 |
| `v` | `visibility` | Brdf32 |
| `vAniso` | `visibilityAnisotropic` | Lobes32 |
| `vAnisoX8` | `visibilityAnisotropicX8` | Lobes32 |
| `vKelemen` | `visibilityKelemen` | Lobes32 |
| `vNeubelt` | `visibilityNeubelt` | Lobes32 |
| `vX8` | `visibilityX8` | Brdf32 |

## Fourier transforms

| Before | Now | Types |
|---|---|---|
| `forward3d` | `forward` | Fft3d32 |
| `inverse` | `inverseUnscaled` | Bluestein32, Fft32, Rfft32 |
| `inverse2d` | `inverse2dUnscaled` | Fft32, Rfft32 |
| `inverse3d` | `inverseUnscaled` | Fft3d32 |
| `transform` | `forward` | Fft32 |

## Numbers, lanes, bits, collections

| Before | Now | Types |
|---|---|---|
| `andInPlace` | `andIn` | BitSet |
| `andNotInPlace` | `andNotIn` | BitSet |
| `catmullRomWeights8` | `catmullRomWeightsX8` | Filter32 |
| `ceilToInt` | `ceilF64ToI32` | IntMath |
| `ceilToInt32` | `ceilF32ToI32` | IntMath |
| `chained` | `chain` | Dual2d, Dual2f, Dual2fX8, Dual3d, Dual3f, Dual3fX8 |
| `clamp` | `clampFast` | FastLanes32, FastLanes32X16 |
| `clampI` | `clampI32` | IntMath |
| `clamped` | `clamp` | Dual2d, Dual2f, Dual3d, Dual3f |
| `divided` | `div` | Complexd, Complexf, Dual2d, Dual2f, Dual3d, Dual3f, IntervalDirected64, Intervald, Intervalf, Trackedd, Trackedf |
| `eval` | `evaluate` | Cubic |
| `fitsKey3` | `fits3` | PackKey |
| `floor` | `floorFast` | FastLanes32, FastLanes32X16 |
| `floorToInt` | `floorF64ToI32` | IntMath |
| `floorToInt32` | `floorF32ToI32` | IntMath |
| `floorToInt64` | `floorF64ToI64` | IntMath |
| `fract` | `fractFast` | FastLanes32, FastLanes32X16 |
| `maxWith` | `max` | Dual2d, Dual2f, Dual3d, Dual3f |
| `minWith` | `min` | Dual2d, Dual2f, Dual3d, Dual3f |
| `minus` | `sub` | Complexd, Complexf, Dual2d, Dual2f, Dual3d, Dual3f, IntervalDirected64, Intervald, Intervalf, Trackedd, Trackedf |
| `mixedWith` | `mix` | Dual2d, Dual2f, Dual3d, Dual3f |
| `multiply` | `mul` | Sh9Ops |
| `negated` | `neg` | Complexd, Complexf, Dual2d, Dual2f, Dual3d, Dual3f, IntervalDirected64, Intervald, Intervalf |
| `octDecode` | `decodeOctahedral` | Pack32 |
| `octEncode` | `encodeOctahedral` | Pack32 |
| `orInPlace` | `orIn` | BitSet |
| `packKey3` | `pack3` | PackKey |
| `plus` | `add` | Complexd, Complexf, Dual2d, Dual2f, Dual2fX8, Dual3d, Dual3f, Dual3fX8, IntervalDirected64, Intervald, Intervalf, Trackedd, Trackedf |
| `rcp` | `rcpFast` | FastLanes32, FastLanes32X16 |
| `rgb8Pack` | `packRgb8` | Pack32 |
| `rgb8SatX16` | `packRgb8X16` | Pack32X16 |
| `rgb8SatX8` | `packRgb8X8` | Pack32 |
| `rsqrt` | `rsqrtFast` | FastLanes32, FastLanes32X16 |
| `scaled` | `scale` | Complexd, Complexf, Dual2d, Dual2f, Dual2fX8, Dual3d, Dual3f, Dual3fX8, Trackedd, Trackedf |
| `size` | `capacity` | StampSet |
| `size` | `count` | UnionFind |
| `smoothstepped` | `smoothstep` | Dual2d, Dual2f, Dual3d, Dual3f |
| `snorm16` | `packSnorm16` | Pack32 |
| `snorm8` | `packSnorm8` | Pack32 |
| `sort` | `order` | TopoOrder |
| `sqr` | `square` | Intervald, Intervalf |
| `squared` | `square` | Dual2d, Dual2f, Dual3d, Dual3f |
| `times` | `mul` | Complexd, Complexf, Dual2d, Dual2f, Dual3d, Dual3f, IntervalDirected64, Intervald, Intervalf, Trackedd, Trackedf |
| `unorm8` | `packUnorm8` | Pack32 |
| `unorm8X16` | `packUnorm8X16` | Pack32X16 |
| `unorm8X8` | `packUnorm8X8` | Pack32 |
| `unorm8x4Pack` | `packUnorm8x4` | Pack32 |
| `unpackKey3` | `unpack3` | PackKey |
| `xorInPlace` | `xorIn` | BitSet |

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
| `FftPlan::make(n)`, `RfftPlan`, `BluesteinPlan`, `Fft3dPlan` answered a plan with `isValid() == false` | they answer `null` |
| the last argument `fused` of the 2-D, 3-D, real and any-length transforms | gone: the plan decides (`FftPlan.usesRadix4`, set by `make` or `calibrate`); the bits are the same |
| `plan.fused` | `plan.usesRadix4` |
| `Fft32::forward` always ran two stages per pass | it follows the plan; `forwardRadix4` and `forwardRadix2` name a form |
| the transforms did nothing, silently, when an array was too short | they answer `false` |
| the batch kernels (`Transform32`, `ArrayOps32`, `Cull32`, `Particles32`, … ) refused short arrays in silence | they answer `false`, and still write nothing |
| `Vec3Soa.set` and `Vec3Aosoa8.set` left `count` alone | `count` grows to include the index; `push(v)` adds one |
| `Biquad::lowPass(fraction, q)` and the other designs, `magnitudeAt(fraction)`, `phaseAt(fraction)` | `lowPass(hz, sampleRate, q)`, `magnitudeAt(hz, sampleRate)`, …; a rate of `1.0` takes a fraction as before |
| `Trilinear::mix(t, a, b)`, `mixX8`, `Trilinear64::mix` | `blend(a, b, t)`, `blendX8`: **the order changed with the name** |
| `LatticeNoise32::fbm2Xz(x, z, octaves, seed)` and its forms | `fbmValue2Xz(x, z, seed, octaves)`: **the order changed with the name**, as in every other noise |
| `Noise64::octaves3(perm, count, lacunarity, persistence, x, y, z)`, `octaves3Multi` | `(perm, x, y, z, count, lacunarity, persistence)` |
| `Dir3`, `Dir3F` | `Vec3d`, `Vec3f` |
| `State2f`, `State2d` (one coordinate and its velocity) | `State1f`, `State1d` |
| `Funnel::pull`, `Funnel::cross` | `PortalPath2f::shortest`, `PortalPath2f::cross`: the same function |
| `Mat4f::perspective`, `perspectiveGl` | `Projectionf::perspective(ClipSpace::OpenGl, …)`; the same for `orthographic` and the `Checked` forms, and for `Mat4d` with `Projectiond` |
| `Mat4f::perspectiveZo` | `Projectionf::perspective(ClipSpace::Direct3d, …)` |
| `Mat4f::perspectiveZoFlipY` | `Projectionf::perspective(ClipSpace::Vulkan, …)` |
| `Mat4f::perspectiveZoReversed`, `perspectiveZoFlipYReversed` | `ClipSpace::Direct3dReversed`, `ClipSpace::VulkanReversed` |
| `Mat4f::perspectiveReverseZInfinite`, `…FlipY` | `Projectionf::perspectiveInfinite(ClipSpace::Direct3dReversed, …)`, `ClipSpace::VulkanReversed` |
| `Mat4f::orthoFitToFrustum(points, lightDir, size)` | `Projectionf::fitToPoints(ClipSpace::Direct3d, points, direction, size)` |
| `Mat4f::unprojectPoint(x, y, depth, inverse)` | `Projectionf::unproject(Vec3f { x, y, z: depth }, inverse)` |
| `Mat4f::isValidFrustum`, `isValidInfiniteFrustum`, `isValidOrthographic` | the `Checked` form answers `null` |
| `Frustumf::fromViewProjection(m)`, `…Zo(m)`, `…ReversedZo(m)` | `fromViewProjection(clip, m)`; with `y` down, `top` and `bottom` are now the world's |
| `Frustumf::corners(inverse, zo)`, `cornersAtDepths` | `corners(clip, inverse)` |
| `Ray3f::fromPixel(px, py, w, h, inverse, zo, yDown)`, `fromPixelDepths` | `fromPixel(clip, pixel, w, h, inverse)` with a `Vec2f` |
| `Mat4f.decomposeTrsChecked()`, `Trsf`, `Trsd` | `Transformf::fromMat4Checked(m)`, `Transformf`, `Transformd` |
| `Newton64::solve(f, df, x0, lo, hi, …)`, `Halley64::solve(f, df, ddf, x0, lo, hi, …)` | `(f, df, lo, hi, x0, …)`, as in `Brent64` and `Bisection64`: **same types, new order** |
| `IntMath::fract32`, `IntMath::fract` | `F32::fract`, `F64::fract` |
| `SchurSystem.solveFor(bc, bp)` | `solveFactored(bc, bp)` |
| `BlockCholesky.solveInto(rhs, work, x)` | `solveInto(rhs, x)`: the factor holds its workspace, one factor per concurrent caller |
| `BlockSparseSpd.mulVecInto`, `SchurSystem.mulVecInto` read past a short array | they answer `false` |
| `Waves32::gerstner(x, z, t, amp, dirX, dirZ, k, omega, phase, steep, count)` and its `X8` and f64 forms | `gerstner(x, z, t, waves)` with a `GerstnerWave32[]` or `GerstnerWave64[]`; every wave of the array counts |
| `sample.px`, `py`, `pz`, `nx`, `ny`, `nz` of `GerstnerSample32`, `GerstnerSample64` | `sample.position`, `sample.normal`, as vectors |
| `GerstnerLanes32` | `GerstnerSample32X8`, with `x`, `y`, `z`, `normalX`, `normalY`, `normalZ` |
| `Skin32::blendPoints`, `blendNormals`, `blendPointsDq` set `output.count` to 0 when an array was too short | they answer `false` and leave the output alone |
| `Rgba8::box2x2LinearU8`, `box2x2LinearU8Exact` did nothing, silently, on a wrong size | they answer `false` |
| `KdTree.nearest(backend, ws, x, y, z)` answered the index, the squared distance being left in `ws.bestD2` | `nearest(backend, ws, point)` answers a `KdNeighbor { id, distanceSquared }` |
| `KdTree.kNearest`, `queryRadius` and `KdTree::distanceSquared` took loose coordinates | they take `Vec3f` points |
| the fields of `KdWorkspace` | private, except `capacity` |
| `Ycc8::rgb`, `bgr`, `rgbx`, `bgrx` `(backend, src, width, height, firstRow, rows, outWidth, y, cb, cr)` | `Ycc8::convert(backend, layout, src, part, y, cb, cr)`, with a `PixelLayout` and a `YccRows` (`YccRows::all(width, height)` for a whole image); answers `false` when refused |
| `Ycc8::rgbShifted`, `bgrShifted`, `rgbxShifted`, `bgrxShifted` | `Ycc8::convertShifted`, same parameters |
| `Ycc8::gray`, `grayShifted` took five sizes | they take a `YccRows` |
| `Ycc8Pairs` was exported | private |
| `Barycentric2f` / `2d`: `edge(ax, ay, bx, by, px, py)`, and `edgeRebased`, `signedArea2`, `ownsEdge`, `contains`, `weights` alike | the same names take `Vec2f` / `Vec2d` points: `edge(a, b, p)` |
| `weightsX8`, `edgeX8` (`X4` in f64) took loose vertex coordinates | they take the vertices as points, then the lanes `px`, `py` |
| `perspectiveInterpolate(w0, w1, w2, a0, a1, a2, invW0, invW1, invW2)` | `perspectiveInterpolate(weights, values, inverseW)`: a `Weights3f`, then one component per vertex |
| `Weights8f`, `Weights4d` | `Weights3fX8`, `Weights3dX4` |
| `Rgb8` (eight `f32` colours) and `Rgb8X8` | one type, `Rgb3X8`, with `weighted(red, green, blue)` for a row of a colour matrix |
| `Rgb8X16` | `Rgb3X16` |
| `Bvh.closestHit(stack, ox, oy, oz, dx, dy, dz, tmax)`, `occluded` alike | `closestHit(stack, ray, tmax)`, `occluded(stack, ray, tmax)`, with a `Ray3f` |
| `Bvh.queryBox(stack, x0, y0, z0, x1, y1, z1, …)` | `queryBox(stack, box, …)`, with an `Aabb3f` |
| `Bvh.triangleAt`, `Bvh.enter`, `Bvh::storeBounds` | private |
| `NeighborGrid.queryRadius(backend, cx, cy, cz, r, out)` | `queryRadius(backend, center, r, out)` |
| `HashGrid3.insert(id, x, y, z)`, `move`; `x(id)`, `y(id)`, `z(id)` | `insert(id, point)`, `move(id, point)`; `position(id)` |
| `HashGrid3.queryRadius(cx, cy, cz, r, …)`, `queryBox(minX, …, maxZ, …)` | `queryRadius(center, r, …)`, `queryBox(box, …)` |
| `HashGrid3.nearest(cx, cy, cz, maxDist, ws)`, the distance left in `ws.bestD2` | `nearest(center, maxDist)` answers a `HashGridNeighbor { id, distanceSquared }` and needs no workspace |
| `VoxelWalker32::start(ox, oy, oz, dx, dy, dz, ax, ay, az, tie, maxSteps)`, and in f64 | `start(ray, ax, ay, az, tie, maxSteps)` |
| `VoxelRay32::TIE_LOW`, `TIE_HIGH`, `TIE_DIAGONAL`, and in f64 | the enum `VoxelTie`: `Low`, `High`, `Diagonal` |
| `Hash64::usable`, `XxHash::usable`, `Murmur3::usable` | removed: every hash already clamps the length it is given |
| `Bvh.closestHitX8(stack, maskStack, ox, oy, oz, dx, dy, dz, base, …)` | `closestHitX8(stack, maskStack, origins, directions, base, …)`, with `Vec3Soa` batches |
| `Particles32::integrate(backend, px, py, pz, vx, vy, vz, ax, ay, az, dt, drag, n)` | `integrate(backend, positions, velocities, acceleration, dt, drag)`, with `Vec3Soa` batches; `count` is the number of particles |
| `Particles32::collideBox(backend, px, …, vz, n, minx, …, maxz, restitution)` answered `true` after a partial write when the x or y arrays were short | `collideBox(backend, positions, velocities, box, restitution)` with an `Aabb3f`; it answers `false` and writes nothing |
| `Particles32::wobble(backend, vx, vy, vz, n, frame, seed, amplitude)` | `wobble(backend, velocities, frame, seed, amplitude)` |
| `Raster32::perspectiveDepthRow`, `perspectiveInterpolateRow`, `triangleLod` took `iw0, iw1, iw2`, `a0, a1, a2`, … | one `Vec3f` per quantity, with a component per vertex: `inverseW`, `values`, `us`, `vs` |
| `Cull32::isBackface(x0, y0, w0, x1, …, w2, frontCcw)` | `isBackface(a, b, c, frontCcw)`, the clip `w` in `z` |
| `PortalPath2f` / `2d` `::shortest(lx, ly, rx, ry, m, sx, sy, gx, gy, outX, outY)` | `shortest(lefts, rights, m, start, goal, corners)`, with `Vec2f` / `Vec2d` |
| `Steering::avoidObstacles(pos, vel, cx, cy, cz, radius, count, lookAhead, maxForce)` | `avoidObstacles(pos, vel, obstacles, lookAhead, maxForce)`, with a `Sphere3f[]` |
| `NoiseBake32::volume(spec, out, w, h, d, x0, y0, z0, step)`, `plane` alike | `volume(spec, out, w, h, d, origin, step)`, `plane(spec, out, w, h, origin, step)` |
| `Biquad.process(x, frames)`, `Dct8::stripLoad16(…, soa)`, `Dct8::islowBatch16(soa)`, `EntropyScan::lanes(…, scratch)`, `VoxelMask16::visibleFacesX16(…, out)` | the buffer they write is `mut` at the call: `process(mut x, frames)` |
| `Pure32::sqrtX8`, `Pure32X16::sqrtX16`, `FastMath32B::sqrtBlock` were approximate | the correctly rounded root; the last bits change |
