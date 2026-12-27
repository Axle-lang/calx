# Cells, bits, water, light in media, sun and moon

Sheets of the integer vectors and boxes, the packed runs and bit streams, the disjoint sets, topological order and sparse set, the
assembled shallow-water face, caustics, phase functions, media, the Earth's air, and the places of sun and moon. The figures are
the worst measured at x86-64-v2 and x86-64-v3.

## Integer vectors and boxes

### VECI-ARITH-001 — integer vector arithmetic

- **Statement:** `plus`, `minus`, `times`, `scaled`, `negated`, `minWith`, `maxWith` act component by component; `dot`, `manhattanTo` and `chebyshevTo` are computed in 64 bits.
- **Domain:** every `i32`; the component arithmetic wraps modulo 2^32. `dot` of a `Vec3i` can wrap when all components are at `MIN`.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClVectors` in `cells_suite.axle`

### VECI-FLOOR-001 — the cell of a point

- **Statement:** `floorOf(p)` is `floor` of each component; `cellOf(p, s)` is `floor(p / s)` of the rounded quotient.
- **Domain:** every float; saturated beyond the `i32` range, 0 for a NaN; `s > 0`.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClVectors` in `cells_suite.axle`

### VECI-CHUNK-001 — chunk and place in the chunk

- **Statement:** `chunkJoin(chunkOf(b), localOf(b), b)` is the cell, `chunkOf` is `floorDiv(2^b)` and `localOf` is `floorMod(2^b)`.
- **Domain:** `0 <= b <= 30`; checked for `b` 0 to 8 on 2,000 cells within ±100,000.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClVectors` in `cells_suite.axle`

### IBOX-SET-001 — boxes of cells as sets

- **Statement:** `contains`, `intersect`, `overlaps` and `count` agree with a count of the cells one by one; `unionWith` contains both.
- **Domain:** every box, empty ones included; `count` saturates at the largest `i64`.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClBoxes` in `cells_suite.axle` (300 pairs of small boxes, and the box of the whole `i32` range)

### IBOX-INDEX-001 — numbering the cells of a box

- **Statement:** `indexOf(cellOf(i)) = i` for `0 <= i < count()`; both numberings give -1 outside; `indexOfYzx` stays in range and its ranks sum to `n (n - 1) / 2`.
- **Domain:** non-empty boxes whose `count` fits an `i64`.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClBoxes` in `cells_suite.axle`

## Bits

### BITS-PACKED-001 — packed runs

- **Statement:** entry `i` is the bits `(i mod per) * bits` up of word `i / per`, `per = 64 / bits`; `pack`, `set` and `setIn` write the same words, `unpack`, `get` and `getIn` read the values back; words outside the run are untouched.
- **Domain:** widths 1 to 32; checked on 211 entries of each.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClPacked` in `cells_suite.axle`

### BITS-PACKED-002 — a division by multiplication

- **Statement:** `(i * magic) >> 32 = i / perWord` for `i < 2^26`; the division is used from there on.
- **Domain:** every width 1 to 32; checked at the first and last entry of every word (of every third word for widths up to 8).
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClPackedMagic` in `cells_suite.axle`

### BITS-STREAM-001 — bit streams round trip

- **Statement:** `BitReader` returns the numbers that `BitWriter` wrote, and each bit lies where the order says: compared with a list of single bits.
- **Domain:** numbers of 0 to 32 bits, both orders; 40 streams of 600 numbers.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClStreams` in `cells_suite.axle`

### BITS-STREAM-002 — known streams and byte alignment

- **Statement:** the header of an empty zlib stream read low bit first gives BFINAL 1, BTYPE 1; a JPEG marker and length read high bit first; `alignToByte` moves to the next byte and pads with zeros.
- **Domain:** the listed streams.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClKnownStreams` in `cells_suite.axle`

### BITS-STREAM-003 — reading past the end

- **Statement:** bits past the range are zeros, `overrun` becomes true and stays so, the position stops at the end.
- **Domain:** every read or skip.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClStreams`, `checkClKnownStreams` in `cells_suite.axle`

## Sets and orders

### STRUCT-UNION-001 — the lowest member names its set

- **Statement:** after any sequence of joins, `find(i)` is the smallest element reachable from `i`; it does not depend on the order of the joins; `labels` numbers the sets by their smallest member.
- **Domain:** indices in range; 60 random graphs of 60 nodes, joined forward and backward.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClUnion` in `cells_suite.axle`

### STRUCT-TOPO-001 — a stable topological order

- **Statement:** `sort` places, again and again, the lowest node whose predecessors are all placed; it returns fewer than `n` when there is a cycle.
- **Domain:** edges between nodes of the graph (else -1); 400 random graphs of up to 40 nodes against the definition.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClTopo` in `cells_suite.axle`

### STRUCT-TOPO-002 — a cycle is named

- **Statement:** `cycle` returns distinct nodes joined by edges in order, the last to the first, and nothing exactly when the graph has no cycle.
- **Domain:** as STRUCT-TOPO-001.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClTopo` in `cells_suite.axle`

### STRUCT-SPARSE-001 — the sparse set

- **Statement:** the members are those of a table of booleans after any sequence of inserts and removals; a removal fills the hole with the last member, so parallel arrays can follow.
- **Domain:** keys 0 and up; 20,000 random operations on 500 keys.
- **Contract:** exact
- **Level:** Tested
- **Check:** `checkClSparse` in `cells_suite.axle`
