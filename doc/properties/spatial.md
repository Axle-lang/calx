# Properties — k-d tree, incircle / insphere, voxel layer masks

`KdTree` and `KdWorkspace` (`src/geometry/spatial/kdtree.axle`), `Incircle64` and `Incircle32` (`src/geometry/predicate/incircle.axle`),
`VoxelMask16` (`src/geometry/voxel/maskkernels.axle`). Format: [README](README.md).

Checks are in `tests/src/geometry/kdtree_suite.axle`, `incircle_suite.axle`, `golden_incircle.axle` and `voxelmask_suite.axle`. Every check of the
tree and of the masks compares the kernel with a loop over every point (every cell) that has no cleverness to share a mistake with; the predicates are
compared with an integer oracle (`i64` determinants of integer points), with exact rational arithmetic computed outside the library (Python
`fractions`), and with their own exact path.

---

### GEO-KDTREE-001 — The tree is a deterministic permutation of the input

- **Statement:** `build` keeps every input index exactly once in `ids`, building twice gives the same arrays, and an empty cloud, one point, a cloud of identical points and fewer points than a leaf all build.
- **Domain:** finite coordinates; leaf size clamped to 1..32.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkKdNearest`, `checkKdEdges`.

### GEO-KDTREE-002 — `nearest` is the brute-force nearest, ties to the smallest index

- **Statement:** On uniform, clustered, lattice (exact ties), duplicated, collinear, planar and slab clouds, at leaf sizes 1, 4, 8, 32 and on both backends, the index and the bits of the squared distance equal those of a loop over every point that uses `KdTree::distanceSquared` and keeps the first minimum. A query far outside the cloud, and an empty tree (`-1`), are handled.
- **Domain:** finite coordinates of magnitude at most `1e18`.
- **Contract:** Exact (the distance is `@float(strict)` so that the scalar leaf, the lane leaf and the oracle agree at every target).
- **Level:** Tested (1,680 queries on each backend per run, plus the edge cases)
- **Check:** `checkKdNearest`, `checkKdEdges`.

### GEO-KDTREE-003 — `kNearest` is the first `k` of the brute-force order by (squared distance, index)

- **Statement:** For `k` in 1, 2, 5, 8, 17, 40 over the same clouds, the ids and the distance bits written equal the first `k` entries of repeated brute-force selection; the count is `min(k, n, workspace capacity, output lengths)`; identical points come back in index order.
- **Contract:** Exact.
- **Level:** Tested (2,016 queries on each backend per run)
- **Check:** `checkKdKnn`, `checkKdEdges`.

### GEO-KDTREE-004 — `radius` is the brute-force set, and agrees with `NeighborGrid` and `Bvh`

- **Statement:** The hits of `distance² <= r²` (the surface counts) equal, as a set, those of a loop, including lattice points exactly on the sphere; the total is returned when the output is too small; a negative, NaN or infinite radius finds nothing. On random clouds the count equals that of `NeighborGrid::queryRadius` and the set equals that of `Bvh::queryBox` over zero-size boxes followed by the distance test.
- **Contract:** Exact.
- **Level:** Tested (504 loop comparisons on each backend and 100 grid / bvh comparisons per run)
- **Check:** `checkKdRadius`, `checkKdEdges`, `checkKdOthers`.

### GEO-INCIRCLE-001 — `incircleSign` is the exact sign of the incircle determinant

- **Statement:** On 450 f64 and 250 f32 golden rows (exact lattice circles scaled by powers of two from 2^-60 to 2^70, the same with the last point moved by whole floats, rounded points of real circles, centres 1e6 to 1e12 from the origin, the unit circle scaled by 2^-95 to 2^95, collinear and repeated points, well-separated points), against exact rational arithmetic; on 3,000 integer cases (exactly cocircular, moved by one unit, random) against an `i64` oracle, with the same cases translated by a large exact offset and scaled by a power of two, and through f32; the exact path alone gives the same sign; a swap of two defining points flips it, a cyclic rotation of `a, b, c` and a half-turn of the plane keep it. A 14,000-row stress outside the repository (6,000 f64 and 3,000 f32 2D rows, 3,000 f64 and 2,000 f32 3D rows, another seed) found no disagreement at the baseline and at `x86-64-v3`.
- **Domain:** `Incircle64`: magnitudes in `[2^-90, 2^100]` or zero. `Incircle32`: every finite f32.
- **Contract:** Exact.
- **Level:** Derived (Shewchuk, 1997: the filter's error bound is a proved constant times the permanent, then the exact expansion) and Tested against exact arithmetic
- **Check:** `goldenIncircle2d64`, `goldenIncircle2d32` (`golden_incircle.axle`), `checkIcKnown`, `checkIcInteger2d`, `checkIcInvariance`, `checkIcFilter`.

### GEO-INCIRCLE-002 — `insphereSign` is the exact sign of the insphere determinant

- **Statement:** As GEO-INCIRCLE-001 for the five-point determinant: 250 f64 and 150 f32 golden rows (lattice spheres, moved by whole floats, rounded points of real spheres, huge offsets, the unit sphere scaled by 2^-70 to 2^70 and, in f32, by 2^-90 to 2^90), 1,400 integer cases against an `i64` oracle, the swap / rotation invariances and the point reflection of space (the sign flips), and the filter's decision: well-separated input decides in the filter in more than 99 % of draws, exactly cospherical input never does and answers zero. The positively oriented tetrahedron has its centroid inside and its vertices on the sphere.
- **Domain:** as GEO-INCIRCLE-001.
- **Contract:** Exact.
- **Level:** Derived (Shewchuk, 1997) and Tested against exact arithmetic
- **Check:** `goldenInsphere3d64`, `goldenInsphere3d32` (`golden_incircle.axle`), `checkIcKnown`, `checkIcInteger3d`, `checkIcInvariance`, `checkIcFilter`.

### GEO-VMASK-001 — The visible-face masks are `solid & ~neighbour`

- **Statement:** For 3,000 random layer pairs (density 1/16 to 15/16, stripes, checkerboards, nested rectangles) `visibleFaces` and the `i32x16` form `visibleFacesX16` agree with a cell-by-cell loop, upper bits of the input words are ignored and those of the output are zero; `visibleToPosA`, `visibleToNegA`, `visibleToPosB`, `visibleToNegB` agree with the cell loop for random edge cells and rows. An array shorter than 16 words is refused and nothing is written.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVmVisible`, `checkVmEdges`.

### GEO-VMASK-002 — `countFaces` is the number of set cells

- **Statement:** The sum of 16 population counts equals the cell count, which equals the area of the rectangles of the greedy cover.
- **Contract:** Exact.
- **Level:** Tested (6,000 layers)
- **Check:** `checkVmGreedy`, `checkVmEdges`.

### GEO-VMASK-003 — `greedy` is the cell-by-cell greedy, covers exactly and never overlaps

- **Statement:** The heuristic is documented in the file header (row-major scan, widest run, then the rows that hold the whole run). On 6,000 layers, the rectangle list equals that of the cell-by-cell oracle (same count, same `x, y, w, h` in the same order), every rectangle lies inside the layer, the union of the rectangles is exactly the set cells and no cell is covered twice. The empty layer gives 0, the full layer one 16 x 16 rectangle, a checkerboard 128 (the maximum seen is 128); an output too small still returns the total. The cover is **not** claimed minimal.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVmGreedy`, `checkVmEdges`.

### GEO-VMASK-004 — `maskOfEqual` is the mask of the cells that hold an id

- **Statement:** On 800 random id layers (alphabets of 1 to 6 ids, including negative ids) the lane form (one `i32x16` compare and one `movemask` per row) equals the scalar form and the cell loop, and the masks of every id of the alphabet partition the layer.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkVmIds`, `checkVmEdges`.

## Properties — the sparse spatial hash grid

`HashGrid3` and `HashGridWorkspace` (`src/geometry/spatial/hashgrid3.axle`): a grid of cells for an unbounded world, keyed by `PackKey` into an `I64Map`, with insert, move, remove, O(1) clear and radius, box and nearest queries. Format: [README](README.md).

Checks are in `tests/src/geometry/hashgrid_suite.axle`. The oracle is a table indexed by id (alive flag, position, the cell the point arrived in, a sequence number taken when it arrived
there) queried by a loop over every id and sorted by (cell z, cell y, cell x, sequence): it shares no code with the grid. The random runs mix insert, move (inside a cell and across cells),
remove, clear, radius, box and nearest operations on three cell sizes (0.5, 4 and 64, all powers of two so that the oracle's division and the grid's multiplication by the inverse are the
same number), with positions near the origin, a million units out, at the cell limit of `±2^20` cells, at 1e18 and at 1e300, and radii from 0 to 1e19. Names in the suite carry `hg`.

What is **not** here: a claim that the grid is faster than the dense `NeighborGrid` (it is not: `doc/handbook/performance.md` and `benchmarks/src/scenarios_hashgrid.axle` measure it slower on queries, faster only
where the dense grid has to be rebuilt to take a change), a `f32` form, thread safety, and positions with an infinite or NaN coordinate (refused).

---

### GEO-HGRID-001 — Insert, move, remove, `has`, `count` and `clear` follow a table of points

- **Statement:** after any sequence of `insert` (refused when the id is present or negative or a coordinate is NaN or infinite, and then nothing changes), `move` (refused when the id is absent or a coordinate is not finite), `remove` and `clear`, `has(id)` and `count` equal the table's, every return value is `true` exactly when the table changed, `x/y/z(id)` are the stored position (NaN for an absent id), a removed id can be inserted again and a freed slot is reused. `cellCoord` is `floor(v / size)` for negative values too (`-0.1` is cell `-1`, `-1.0` is cell `-1`, `-1.0000000001` is cell `-2`), clamped into `[-2^20, 2^20)`; a size that is not positive and finite is taken as 1. `clear` leaves the grid empty (no point found by any query, `liveCells() == 0`) in O(1), 300 rounds of 20 inserts and a clear included, and ids come back anywhere.
- **Domain:** any id, finite positions, any sequence of operations.
- **Contract:** Exact.
- **Level:** Tested (three runs of 7,000, 4,000 and 4,000 random operations, with the table compared every 50 operations over all 500 ids; the hand cases).
- **Check:** `checkHgRandom`, `checkHgBasics`, `checkHgCoords`, `checkHgClear`.

### GEO-HGRID-002 — `queryRadius` is the loop over every point, in the promised order

- **Statement:** for a finite centre and a finite `r >= 0`, the ids written and the total equal those of the loop `dx² + dy² + dz² <= r²` over every live point, in the same order (cells ascending by key, that is by `z`, then `y`, then `x`; inside a cell the order of arrival). A point on the surface is a hit, one ulp outside is not. An output that is too short gets the front of the answer and the complete total. A negative, NaN or infinite radius and a NaN centre find nothing. Points beyond the cell limit and at 1e300 are found by queries around them, and two points clamped into the same outermost cell do not answer for each other. A query that covers more cells than the grid holds takes the cells that exist, sorted by key, and gives the same answer as a walk would.
- **Domain:** finite centre, finite `r >= 0`; the squared distance overflows only beyond 1e154 (such points are then not hits).
- **Contract:** Exact, with the rounding of the squared distance in `f64` the same as the oracle's.
- **Level:** Tested (about 1,000 radius queries per run, each also with a 5-entry output; hits and empty answers both required in numbers).
- **Check:** `checkHgRandom`, `checkHgBasics`, `checkHgCoords`, `checkHgOrder`.

### GEO-HGRID-003 — `queryBox` is the loop over every point, in the promised order

- **Statement:** for finite corners with `min <= max`, the ids and the total equal those of the loop `min <= p <= max` on every axis (the box is closed), in the order of GEO-HGRID-002. A box with `min > max` on any axis, or a NaN corner, finds nothing. A box that spans the whole range of an axis finds every point, one that starts at 1e299 finds the point at 1e300 only.
- **Domain:** finite corners.
- **Contract:** Exact.
- **Level:** Tested (about 900 box queries per run, radii as in GEO-HGRID-002, around live points half the time).
- **Check:** `checkHgRandom`, `checkHgBasics`, `checkHgCoords`.

### GEO-HGRID-004 — `nearest` is the loop's nearest, the smaller id on a tie, with an inclusive cutoff

- **Statement:** `nearest(c, maxDist)` returns the id of the live point minimising the squared distance among those with `d² <= maxDist²` (the smaller id on a tie), or `-1` when there is none, the grid is empty, `maxDist` is negative or NaN, or the centre is not finite; `ws.bestD2` is the squared distance of the answer. `maxDist = infinity` is allowed. The answer does not depend on whether the shells of cells were walked or every point was scanned: ties on an integer lattice (512 cells, 600 queries, the walk taken) and a single point three million cells away (the scan taken) both agree with the loop. A centre beyond the cell limit finds the point in the outermost cell.
- **Domain:** finite centre, `maxDist >= 0` or `+inf`.
- **Contract:** Exact.
- **Level:** Tested (about 100 nearest queries per random run with `maxDist` from 0 to 1e19 and infinity; the lattice run; the hand cases).
- **Check:** `checkHgRandom`, `checkHgNearest`, `checkHgClear`.

### GEO-HGRID-005 — The order of an answer is a function of the operations

- **Statement:** points inserted in one cell come back in the order they were inserted; removing one leaves the others in order; a `move` inside the cell keeps the place, a `move` to another cell and back puts the point last; cells come back in the order `z`, `y`, `x` whatever the order of insertion, through the walk and through the sorted cells of a wide query alike; asking twice gives the same answer (a query changes nothing).
- **Domain:** any sequence of operations.
- **Contract:** Exact.
- **Level:** Tested (hand cases, and every random comparison of GEO-HGRID-002/003 which compares the order).
- **Check:** `checkHgOrder`.

### GEO-HGRID-006 — On a bounded world the answers are the dense grid's, as sets

- **Statement:** on 1,500 points with coordinates that are multiples of 1/8 (so that the `f32` squared distances of `NeighborGrid` and the `f64` ones of `HashGrid3` are the same numbers), 300 radius queries give the same hits as `NeighborGrid::queryRadius`, as sets (the two grids order their cells differently), and the same count.
- **Domain:** points and radii that are multiples of 1/8 in a box of side 100.
- **Contract:** Exact (set equality).
- **Level:** Tested.
- **Check:** `checkHgBounded`.

## Properties — bounding volume hierarchy (`Bvh`)

Checks are in `tests/src/geometry/bvh_suite.axle`. The oracle is a loop over every primitive with the same Moller-Trumbore arithmetic and the tie rule "smallest `t`, then smallest input index".

### GEO-BVH-001 — the build is deterministic, stores every primitive once and bounds its leaves

- **Statement:** Two builds over the same 1,000 random triangles give the same `order` array, the same node count and the same `info` array (`2 * nodes` entries). Every input primitive appears exactly once in `order`; every leaf holds at most 4 primitives and its box contains the vertices of each of its triangles; the number of leaves is the number of inner nodes plus one. An empty input gives 0 nodes and a one-triangle input gives 1 node.
- **Domain:** triangle soups; the empty and one-triangle inputs.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkBvStructure`, `checkBvDegenerate`.

### GEO-BVH-002 — `closestHit` and `occluded` return what a loop over all triangles returns

- **Statement:** On soups of 1, 2, 3, 5, 9, 37, 150, 600 and 2,000 triangles, 400 random rays each with `tmax` 1000 and then 6 (7,200 rays, more than 300 hits), `closestHit` returns the same primitive as the brute-force loop and, on a hit, the same `t` bit for bit. The same holds on a grid of 100 triangles for rays along the axes with zero direction components (12 of 16 axis rays through the grid hit) and for rays along `x` and `y`. Among duplicated triangles the smallest index wins (from above the hit is primitive 6 at `t = 8`, from below it is primitive 0); a NaN direction and a zero direction hit nothing (`prim = -1`); an empty tree misses and `occluded` is false; a one-triangle tree hits it (primitive 0) and misses a ray beside it. On 600 random rays with `tmax` in `[0.5, 20]` over 500 triangles, `occluded` equals "the brute force found a hit" every time (between 40 and 560 of them blocked).
- **Domain:** finite origins; any direction (a non-finite or zero one misses); distances below `1e30`.
- **Contract:** Exact (bit for bit at the test target; the library notes that where a multiply-add is fused differently in two walks the last bit of `t` can differ).
- **Level:** Tested
- **Check:** `checkBvSoups`, `checkBvAxes`, `checkBvDegenerate`, `checkBvOcclusion`.

### GEO-BVH-003 — the eight-ray packet walk and the refit give the same answers

- **Statement:** For every full block of eight rays of the suites above, `closestHit8` gives the primitive of the brute force and the `t`, `u` and `v` bit for bit as the scalar `closestHit`. In a packet with one NaN-direction lane, that lane misses (`-1`) and the others still hit primitive 6. A packet read at base 8 of 16 identical rays gives the lanes of the packet at base 0. After every one of 700 triangles is moved by its own offset in `[-2, 2]` per axis and the tree is refitted, the scalar and packet answers equal the oracle on the moved triangles, and the hit count equals that of a fresh build (more than 30 hits). A packet with fewer than `base + 8` rays (base 12 of 16, base -1), an output array of 10 entries, or a stack of 10 entries (either stack) writes nothing (outputs keep their sentinels); a `refit` with a second array of `n - 1` triangles or a third of `n + 1` leaves the tree as it was (the same closest hit before and after).
- **Domain:** as `GEO-BVH-002`; stacks of at least 64 entries.
- **Contract:** Exact (bit for bit at the test target).
- **Level:** Tested
- **Check:** `checkBvSoups`, `checkBvDegenerate`, `checkBvRefit`, `checkBvSizes`.

### GEO-BVH-004 — the box tree lists the overlapping boxes in index order

- **Statement:** For box sets of 1, 131, 261, 391, 521 and 651 random boxes and 30 random query boxes each, `queryBox` returns the same count and the same indices, in the same (increasing) order, as the all-pairs overlap loop; after every box is moved and `refitBoxes` is called the counts again equal the loop's. With an output of 3, 1 or 0 entries the total is still reported, and the three written indices are increasing and each overlaps the query on `x`. A `refitBoxes` whose `maxs` holds `n - 5` boxes is refused (the tree is unchanged: a query over the old boxes still returns its one hit).
- **Domain:** finite boxes with `min <= max`; stacks of at least 64 entries.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkBvBoxes`, `checkBvSizes`.

## Properties — neighbour grid and sweep and prune

Checks are in `tests/src/geometry/neighborgrid_suite.axle` and `tests/src/geometry/sap_suite.axle`.

### GEO-NGRID-001 — the grid is built over every point, and degrades to a coarser grid instead of failing

- **Statement:** For 24 random clouds the grid holds `n` points and the last entry of `starts` is `n`. An empty cloud answers 0 hits; a one-point cloud finds the point from `(-3, 2, 0)` with radius 1 and finds nothing from `(3, 2, 0)`; 40 points in a 0.4-long run with a cell of 5 give one cell and a radius-1 query returns 40. A cell of 0.0001 over a cloud 2,000 wide is raised (`cell > 0.0001`) and a radius-1 query at the origin still finds its one point. Points near `+-3e38` give one cell of exactly `3.4028235e38` (finite), no hit from the origin and one hit from `(-3e38, 0, 0)`.
- **Domain:** finite coordinates.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNgQueries`, `checkNgEdges`.

### GEO-NGRID-002 — `queryRadius` returns exactly the points within the radius

- **Statement:** On 24 random clouds, 12 queries each (288 queries, centres up to 1.3 times the cloud's span, radius from 0 up to 0.8 of it, more than 2,000 hits in all), on `Scalar` and `Wide8`, the number of hits and the sorted set of indices equal the brute-force loop (`dx^2 + dy^2 + dz^2 <= r^2`). On a 5 by 5 by 5 integer lattice with cells of 1: radius 1 from the origin finds 7 points (the centre and its six neighbours on the sphere, boundary included), a centre far outside finds 0, radius 50 finds 125, radius 0 at a lattice point finds that point, a negative radius finds 0, and an output of 3 entries still reports 7. The cell of a negative coordinate is the floor: `cellOf(0, -0.5) = 1` and `cellOf(0, -1.5) = 0` on that lattice.
- **Domain:** finite coordinates; any radius (a negative one finds nothing).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNgQueries`, `checkNgEdges`.

### GEO-NGRID-003 — `pairsWithin` returns each close pair once

- **Statement:** On 12 random clouds (`n = 5 + 37 k`) with a radius in `[0.5, 3]` and cell equal to the radius, on both backends, the count equals the brute-force count of pairs `i < j` with squared distance at most `r^2`; every reported pair has `i < j`, is within the radius and appears once (more than 300 pairs in all). On 300 points with radius 1.7 and cells of 0.3, 0.9, 1.7, 5 and 40, both backends give the same total (more than 200 pairs); with room to spare nothing past the total is written; with outputs of 50 and 80 entries the total is still reported, the first 50 pairs equal those of the full run and the entries 50 to 79 of the longer output are untouched.
- **Domain:** finite coordinates; any positive cell size.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNgPairs`.

### GEO-SAP-001 — sweep and prune reports exactly the overlapping pairs

- **Statement:** On 14 random box sets (`n = 0, 29, ..., 377`, the odd rounds with the lower `x` edges snapped to integers so that many are equal), the number of pairs reported equals the all-pairs count (closed overlap), every pair reported is one of them, none is repeated and each is `(smaller index, larger index)`; more than 300 pairs in all. Touching boxes overlap, a box nested in another overlaps it, boxes 0.001 apart in `x` do not (2 pairs in the four-box case); 0 and 1 boxes give 0 pairs; an output of one entry still reports the total (2); 20,000 disjoint boxes give 0 pairs. More boxes than the capacity (6 boxes, capacity 3) give 0 pairs, write nothing, and `sort` returns false (true for 3 boxes); a `maxs` batch holding fewer than `n` boxes is refused (0 pairs).
- **Domain:** no NaN bound; `n` at most the capacity.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSpPairs`, `checkSpEdges`, `checkSpTeleport`, `checkSpCapacity`.

### GEO-SAP-002 — the remembered order is the total order `(lower x, index)` however it was reached

- **Statement:** After every update in the suites, the remembered order is strictly increasing under `(lower x, index)`. Over eight coherent frames of 300 drifting boxes the insertion pass moves fewer than `8 * 300 / 2` boxes in all; after three incoherent frames (every box redrawn) `moved = n`; a change of count re-sorts. With 8 boxes whose lower `x` edges alternate `+0.0` and `-0.0` the order is `0, 1, ..., 7` on the radix path (`fullSorted` true) and, with the signs swapped, on the insertion path (`fullSorted` false); two boxes with lower edges `+0.0`, `-0.0` are ordered `0, 1`. When 4,999 of 20,000 boxes jump far to the left, `sort` returns true, uses the radix fallback (`fullSorted`, `2n < shifts <= 3n`) and gives the same order as a fresh sort; the next coherent frame is an insertion pass again (`fullSorted` false, `shifts < n / 4`).
- **Domain:** no NaN lower edge.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkSpFrames`, `checkSpZeros`, `checkSpTeleport`; the order test is in `spCheck`, called by `checkSpPairs`, `checkSpFrames`, `checkSpEdges`, `checkSpZeros`.

## Properties — navigation (`MinHeap`, `AStar`, `Funnel`, `Steering`)

Checks are in `tests/src/geometry/nav_suite.axle`.

### GEO-NAV-001 — `MinHeap` pops the least `(priority, push number)`

- **Statement:** Over 3,000 random pushes and pops (priorities drawn from `0..5` so that ties are everywhere), every pop returns the key and `lastPriority` of the naive minimum of `(priority, push number)` (more than 800 pops). With keys `0..9` pushed at priority 1.0 and then key 99 at priority 0.5, the pops are 99, then `0..9` in push order, then `-1`. A NaN priority is refused (`push` returns false); a full heap (capacity 2) refuses a push and keeps `count = 2`; `clear` sets `count` to 0 and `peekPriority` of the empty heap exceeds `1e38`.
- **Domain:** non-NaN priorities; capacity fixed at construction.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkNvHeap`.

### GEO-NAV-002 — `AStar` returns a valid path of the optimal cost, and says so when it cannot

- **Statement:** On 24 random grids (12 to 24 wide, 10 to 22 high, 18 to 42 percent walls, diagonals on alternate grids), 12 queries each (more than 100 searches, more than 80 reachable), the reported cost equals that of an O(V^2) Dijkstra within `1e-4` relative, and an unreachable goal gives length 0. Every returned path starts at the start, ends at the goal, follows edges between free cells, and its edge costs sum to the reported cost within `1e-3` relative. Start equal to goal is one node of cost 0; an output of 2 entries for a longer path gives `-1`; a start or goal outside the graph gives 0; a NaN heuristic weight gives `-1`. On an open 4 by 4 grid the diagonal costs `3 * 1.4142135` within `1e-5` and at least `3 * sqrt 2` (an f64), and without diagonals the corner to corner cost is exactly 6. A diagonal never cuts a blocked corner (a wall at `(1, 0)` and `(0, 1)` isolates `(0, 0)` from `(1, 1)`). A `blocked` array shorter than `w * h`, or `w = 0`, gives the empty graph (`n = 0`) on which a search finds nothing.
- **Domain:** grid graphs from `GridGraph::build`, heuristic weight 1 for the optimality claim.
- **Contract:** Cost within `1e-4` relative of the Dijkstra cost (f32 edge costs).
- **Level:** Tested
- **Check:** `checkNvAStar`.

### GEO-NAV-003 — the search is repeatable and a weighted search is bounded

- **Statement:** On the same reachable queries as `GEO-NAV-002`, repeating a search on the same workspace gives the same path (same length, same nodes). With heuristic weight 2, the path found has cost at most `2 * optimal + 1e-3`. Only repetition on one workspace and one machine is checked.
- **Domain:** reachable queries on grids from `GridGraph::build`.
- **Contract:** Exact (repeatability); a factor of the weight (bound).
- **Level:** Tested
- **Check:** `checkNvAStar`.

### GEO-NAV-004 — `Funnel::pull` returns a taut path from the start to the goal through every portal

- **Statement:** On 60 random corridors of 1 to 12 horizontal portals, the result has at least 2 corners, begins at exactly the start and ends at exactly the goal, crosses every portal (the polyline meets each portal segment, tested with a tolerance of `1e-5`), and is no longer than the polyline through the portal midpoints (plus `1e-4`). A straight two-portal corridor gives 2 corners and a corridor of no portals gives 2 (start to goal). Outputs holding fewer than `m + 2` entries give `-1`. Of 1,500 random slanted corridors, those that meet the precondition (more than 400) give a length within a relative `1e-5` of the minimum over the crossing points (a coordinate descent with a golden-section line search). A start equal to the goal with no portals gives 1 corner, that point; the goal one unit away gives 2.
- **Domain:** corridors whose portals are crossed transversally and in order (the precondition of the header).
- **Contract:** Length within a relative `1e-5` of the oracle.
- **Level:** Tested
- **Check:** `checkNvFunnel`, `checkNvFunnelSlanted`.

### GEO-NAV-005 — the funnel path is the shortest path, and a degenerate portal is a corner

- **Statement:** On the 60 corridors of `GEO-NAV-004`, the path length equals that of an exhaustive shortest path over the visibility between the portal ends within `1e-3` relative, for every corridor, and more than 15 of the corridors have a path of more than 2 corners. A degenerate portal (both ends equal, at `(2, 1)`) with start `(0, 0)` and goal `(0, 2)` gives 3 corners, the middle one exactly `(2, 1)`.
- **Domain:** corridors that meet the precondition of `GEO-NAV-004`.
- **Contract:** Length within `1e-3` relative of the exhaustive search.
- **Level:** Tested
- **Check:** `checkNvFunnel`.

### GEO-NAV-006 — `seek`, `flee`, `arrive` and `clampLength` are the textbook forces and never NaN

- **Statement:** From rest toward `(10, 0, 0)` with max speed 4, `seek` is `(4, 0, 0)` exactly; with a max force of 1.5 its length is 1.5 within `1e-6` and `x > 0`; at the desired velocity the force has length below `1e-6`; on the target its length is exactly 0; `flee` from rest has `x = -4`. `arrive` at `(9, 0, 0)` with slow radius 10 has `x` within `1e-5` of 0.4, from the origin with slow radius 5 it is `x = 4`, and on the target with velocity `(1, 0, 0)` it is `x = -1`. A non-finite body gives a force of length 0. `clampLength((3, 4, 0), 2.5)` is `(1.5, 2.0)` within `1e-6`; `(1e20, 0, 0)` clamped to 10 has `x` within 2 ulp of 10 and `y = 0`; `(3e38, 3e38, 3e38)` clamped to 10 has each component within 4 ulp of `5.7735026`; `(1e-30, 0, 0)` is unchanged; a max length of 0 gives length 0. `seek` with a velocity of `1e30` and max force 3 has length 3 within 4 ulp.
- **Domain:** finite parameters (a non-finite body gives the zero force).
- **Contract:** As stated (exact where `expectSame` is used, a few ulp elsewhere).
- **Level:** Tested
- **Check:** `checkNvSteering`.

### GEO-NAV-007 — `separation`, `alignment`, `cohesion` and `avoidObstacles` push the right way, are limited, and are zero when there is nothing to do

- **Statement:** `separation` of a body at the origin among neighbours at `(1, 0, 0)`, `(0, 3, 0)`, `(50, 0, 0)` and `(0, 0, 0)` with radius 5 has `x` within `1e-5` of -1 and `y` within `1e-5` of `-1/3` (the neighbour at 50 and the coincident one do not push); no neighbours give length 0; a max force of 0.25 gives length 0.25 within `1e-6`; a radius of -5 gives the same force as 5, bit for bit. `alignment` toward the neighbour velocities `(2, 0, 0)` and `(0, 2, 0)` has `x = 1` and `y = 1` exactly; `cohesion` toward neighbours at the same two points with max speed 1 has `x > 0`, `y > 0`, equal components within `1e-6` and length 1 within `1e-5`; both are 0 with no neighbours. `avoidObstacles` with a sphere of radius 2 at `(5, 0.5, 0)` ahead of a body heading `+x` (look-ahead 10, max force 3) has `y < 0` and length 3 within `1e-5`; a look-ahead of 2, a zero velocity, or a heading away from the sphere gives length 0; a radius of -2 gives the same `y` as 2, bit for bit.
- **Domain:** finite positions and velocities.
- **Contract:** As stated (exact where `expectSame` is used, `1e-5` elsewhere).
- **Level:** Tested
- **Check:** `checkNvSteering`.
