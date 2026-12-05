# Properties — bit counting, bit sets, prefix sums and hash structures

`Popcount`, `BitSet`, `PrefixSum`, `I64Map`, `StampSet`, `SlotCache`. Integer and `f32` code, in `src/numerics/bits/` and `src/numerics/collections/`. Format: [README](README.md).

Checks are in `tests/src/numerics/popcount_suite.axle`, `bitset_suite.axle` and `i64map_suite.axle`. Every property here is checked against an oracle that shares no code with the
library: a loop over the 64 bits for the counts, a plain double loop for the matcher, an array of flags for the bit set, parallel arrays searched linearly for the map and
the stamp set, a list in recency order for the cache. The constants (counts of fixed words, a prefix sum of ten numbers) were computed outside the library.

What is **not** here: a lane form of the integer prefix sums (written, measured slower than the scalar scan, removed), a lane form of the matcher (the `i64x4` popcount
ties the scalar `popcnt` at `x86-64-v3` and loses by 1.2x at the baseline; `hamming256Lanes` and `BitSet::countLanes` are kept as differential tests), a map with `string` or
`f32` keys, and thread safety (none of these structures is shared between threads).

---

### BITS-POP-001 — The bit counts are exact

- **Statement:** `Popcount::count` (the hardware count through `std::core::bits`) and `Popcount::swar` (the parallel-bits reduction, no intrinsic) both equal the number of set bits of the 64-bit pattern; `trailingZeros` and `leadingZeros` equal the index of the lowest set bit and `63 -` the index of the highest (64 for zero); `lowestBit(x)` keeps only the lowest set bit and `clearLowest(x)` removes it (both 0 for 0), so `while (w != 0) { ...trailingZeros(w)...; w = clearLowest(w); }` visits every set bit once, lowest first.
- **Domain:** every `i64` (the sign is bit 63).
- **Contract:** Exact.
- **Level:** Tested (11 words with counts computed outside the library, the 64 single-bit and 64 single-hole words, 20,000 random words of seven densities against a loop over the bits).
- **Check:** `checkPcCount`, `checkPcScan`.

### BITS-POP-002 — `hamming256` is the popcount of the xor of four words

- **Statement:** `hamming256(a, aOff, b, bOff)` is the number of bits in which the 256-bit descriptors at word offsets `aOff` and `bOff` differ; `hamming256Lanes` gives the same value; zero against all ones is 256, a descriptor against itself 0, one flipped bit at any of the 256 positions 1; it is symmetric and obeys the triangle inequality; a descriptor that does not lie inside its array gives `-1`.
- **Domain:** any offsets (out of range is `-1`).
- **Contract:** Exact.
- **Level:** Tested (the 256 one-bit cases, about 740 random pairs at unaligned offsets against a loop over the bits, 400 triples).
- **Check:** `checkPcHamming`.

### BITS-POP-003 — The batch matcher is the plain double loop

- **Statement:** `nearest2Hamming256` and `nearestHamming256` write, for each of the first `nq` queries, the index of the nearest of the first `nb` base descriptors (**the lowest index on a tie**) and its distance; `nearest2Hamming256` also writes the second-smallest distance over the base (a duplicate of the best counts, so a tie gives `second == best`; `Popcount::NONE`, 1000, when the base has fewer than two). An empty base gives index `-1` and distance `NONE`. An array too short for the counts gives `false` and nothing is written; nothing past `nq` is written.
- **Domain:** `nq`, `nb` from 0, any contents.
- **Contract:** Exact (the answer of the plain double loop).
- **Level:** Tested (every `nq` 0 to 11 against every `nb` 0 to 9, six draws each, on bases of five descriptor patterns with duplicates and near-duplicates so that ties are everywhere (over 300 queries tied for first and second); one run of 203 queries against 517; hand cases; the sentinel after the last output).
- **Check:** `checkPcNearest`, `checkPcRefusal`.

### BITS-POP-004 — The gated matcher applies a ceiling and Lowe's ratio test

- **Statement:** `nearestHamming256Gated(..., maxDist, ratio, ...)` keeps the nearest descriptor of a query only when `best <= maxDist` and `best < ratio * second` (a single-descriptor base has `second = NONE`); a query that fails gets index `-1`; `outDist` is the nearest distance either way. The comparison is strict (`10 < 0.5 * 20` is false), a ceiling equal to the distance passes and one less fails, two equal nearest descriptors fail any ratio of 1 or less. A NaN ratio or a short array gives `false` and nothing is written.
- **Domain:** any `maxDist`, any non-NaN `ratio`.
- **Contract:** Exact (integer distances; the ratio product is one `f32` multiplication).
- **Level:** Tested (hand cases at the boundaries; 60 random sweeps against the oracle with both outcomes well represented).
- **Check:** `checkPcGated`, `checkPcRefusal`.

### BITS-SET-001 — Membership of a bit set follows an array of flags

- **Statement:** after any sequence of `set`, `clear`, `flip`, `setAll`, `invert`, `clearAll` (indices outside `0 .. nbits` included: they change nothing), `test(i)` equals the flag of `i` for every index and is `false` outside the range; bits at or beyond `nbits` in the last word are always zero (a full set of `n` bits has exactly `n` members, its complement none).
- **Domain:** any `nbits >= 0` (a negative size is an empty set), any index.
- **Contract:** Exact.
- **Level:** Tested (sizes 0, 1, 2, 7, 63, 64, 65, 127, 128, 129, 200, 257; 300 random operations each, compared in full every 25).
- **Check:** `checkBsBasic`, `checkBsRandom`.

### BITS-SET-002 — Counts and set operations are exact

- **Statement:** `count` and `countLanes` equal the number of members; `isEmpty` agrees; `andInPlace`, `orInPlace`, `andNotInPlace`, `xorInPlace` give the intersection, union, difference and symmetric difference (and keep the last-word invariant); `andCount(b)` is the size of the intersection without building it; between sets of different `nbits` the operations do nothing and return `false` (`andCount` returns `-1`).
- **Domain:** sets of equal `nbits`.
- **Contract:** Exact.
- **Level:** Tested (seven sizes, eight random pairs each, every operation compared with the flags in full).
- **Check:** `checkBsBinary`, `checkBsRandom`.

### BITS-SET-003 — `nextSet` and `nextClear` find the next member and the next gap

- **Statement:** `nextSet(from)` is the smallest member `>= from` (`-1` if none), `nextClear(from)` the smallest index `>= from` and `< nbits` that is not a member (`-1` if none); a negative `from` is 0; walking `i = nextSet(0); while (i >= 0) { ...; i = nextSet(i + 1); }` visits every member once, in increasing order.
- **Domain:** any `from`.
- **Contract:** Exact.
- **Level:** Tested (every start of every random set, a lone member at each of 700 indices, members on the sign bit of a word).
- **Check:** `checkBsRandom`, `checkBsBoundaries`.

### BITS-SCAN-001 — The `i32` prefix sums are the running totals, wrapping

- **Statement:** `exclusiveI32` gives `dst[i] = src[0] + ... + src[i - 1]`, `inclusiveI32` the sum through `i`, both return the total of the first `n`; the in-place forms give the same numbers over the array; the sums wrap in two's complement; nothing past `n` is written; an array shorter than `n` (or a negative `n`) gives 0 and writes nothing.
- **Domain:** any `n >= 0` inside the arrays.
- **Contract:** Exact.
- **Level:** Tested (every length 0 to 70, 127, 128, 129, 1000 and 4097, with values that overflow, against a sum in `i64` reduced to 32 bits; a hand case of ten numbers computed outside).
- **Check:** `checkBsPrefixInt`, `checkBsPrefixRefusal`.

### BITS-SCAN-002 — The `i64` prefix sums are the running totals, wrapping

- **Statement:** as `BITS-SCAN-001` for `i64`.
- **Domain:** any `n >= 0` inside the arrays.
- **Contract:** Exact.
- **Level:** Tested (the same lengths, values up to `i64::MAX` so the sums wrap).
- **Check:** `checkBsPrefixInt`, `checkBsPrefixRefusal`.

### BITS-SCAN-003 — The `f32` prefix sums are exact on exact data and within the summation bound otherwise

- **Statement:** on small integers (every partial sum exactly representable) both backends give the exact running totals bit for bit; on real numbers each output is within `4 (n + 1) eps (sum |a| + 1)` of the `f64` sum (`eps = 2^-24`), on both backends (`Wide8` adds in a different order from the scalar scan); an in-place scan equals the out-of-place scan on the same backend bit for bit; an array shorter than `n` gives 0 and writes nothing.
- **Domain:** finite `f32`.
- **Contract:** `4 (n + 1) eps (sum |a| + 1)`.
- **Level:** Tested.
- **Check:** `checkBsPrefixFloat`, `checkBsPrefixRefusal`.

### STRUCT-MAP-001 — `I64Map` is a map

- **Statement:** after any sequence of `put`, `remove`, `clear`, `getOr(key, d)` is the last value put for `key` since it was last removed or cleared, and `d` when there is none; `has` agrees; `count` is the number of entries; `put` returns `true` for a new key and `false` when it replaces; walking `slotUsed` / `slotKey` / `slotValue` visits exactly the entries. Every `i64` is a valid key: both signs, `i64::MIN`, `i64::MAX`, powers of two, keys differing only in high bits.
- **Domain:** any `i64` key, any `i32` value.
- **Contract:** Exact.
- **Level:** Tested (about 40,000 mixed operations in six runs against parallel arrays: a pool of the extreme keys plus random ones with and without `clear`, a dense range of 500 consecutive keys, keys that are multiples of 2^40; the whole table compared every 100 to 1,000 operations and at the end).
- **Check:** `checkStBasic`, `checkStMapRandom`.

### STRUCT-MAP-002 — `remove` leaves no tombstone and loses no entry

- **Statement:** `remove(key)` returns whether the key was present; every other entry is still found (the entries behind the removed one that probed past it are shifted back), including across the wrap of the table from its last slot to its first; the table never needs a rebuild after any number of removals.
- **Domain:** any key.
- **Contract:** Exact.
- **Level:** Tested (keys **forced to collide** by searching `Hash::mix64` for keys with the same home slot: at the first, a middle and the last slot of an 8- and a 16-slot table, and in the low ten bits so that the collisions survive growth; clusters of 5 to 24 colliding keys; 20,000 keys inserted and every other one removed, the rest all found).
- **Check:** `checkStMapCollisions`, `checkStMapGrowthAndClear`.

### STRUCT-MAP-003 — Growth and `clear`

- **Statement:** the slot count is a power of two (at least 8) with the load at most 3/4, and the map grows when it would pass that without losing an entry (20,000 keys inserted from an empty map are all found); `clear()` empties the map in O(1) (a generation counter; the slot count is kept), the map is usable at once, and no entry of an earlier generation comes back, **including when the 31-bit generation wraps** (the stamps are then swept once; reached in the test with `debugSetGeneration`).
- **Domain:** any number of clears.
- **Contract:** Exact (the cost claim, O(1), is measured in `benchmarks/src/scenarios_structs.axle`).
- **Level:** Tested (3,000 clears in a row, each followed by a fill and a check that a key of the previous round is gone).
- **Check:** `checkStBasic`, `checkStMapGrowthAndClear`.

### STRUCT-STAMP-001 — `StampSet` is a set of indices with an O(1) clear

- **Statement:** `add(i)` returns `true` when `i` was not a member (and is in `0 .. n`), `remove(i)` when it was, `has(i)` agrees with an array of flags, `count` is the number of members, an index outside the range is never a member; `clear()` empties the set in O(1) and no member of an earlier generation comes back, including across the wrap of the generation counter.
- **Domain:** any `i64` index, any `n >= 0`.
- **Contract:** Exact.
- **Level:** Tested (sizes 0, 1, 5, 64, 1000, 4,000 random operations each with `clear` among them; the generation wrap).
- **Check:** `checkStStampSet`.

### STRUCT-LRU-001 — `SlotCache` finds, promotes and keeps slots stable

- **Statement:** `find(key)` returns the slot of a resident key (`-1` otherwise) without changing the recency order; `get(key)` also makes a hit the most recently used; `insert(key)` returns the key's slot, making it the most recently used (a resident key keeps its slot); a key keeps its slot as long as it is resident; the slots in use are distinct and inside `0 .. capacity`; the recency list (`mruSlot`, `olderThan`, `lruSlot`) holds exactly the resident keys in the order of the oracle; a capacity of 0 refuses everything (`-1`).
- **Domain:** any `i64` key, any capacity `>= 0`.
- **Contract:** Exact.
- **Level:** Tested (capacities 1, 2, 3, 8, 17 and 64 with a key pool three times the capacity, extremes included; 6,000 mixed operations each; the whole recency order compared every step for small capacities).
- **Check:** `checkStCacheBasic`, `checkStCacheRandom`.

### STRUCT-LRU-002 — Eviction takes the least recently used entry; `remove` and `clear` free slots

- **Statement:** when the cache is full `insert` of a new key evicts the least recently used entry, reuses its slot and reports it (`evicted`, `evictedKey`); when it is not full nothing is evicted; `remove(key)` frees its slot for the next `insert` (no eviction) and returns whether it was there; `clear()` forgets every entry in O(1) and hands the slots out again.
- **Domain:** as `STRUCT-LRU-001`.
- **Contract:** Exact.
- **Level:** Tested (more than 1,000 evictions, each compared with the key the oracle names).
- **Check:** `checkStCacheBasic`, `checkStCacheRandom`.
