# Properties — byte hashes, checksums, four-lane 64-bit hashes and chunk keys

FNV-1a on byte buffers (64 and 32 bits), a word-at-a-time variant, the engine's hash combiner, a 128-bit fingerprint, CRC-32 and Adler-32,
the 64-bit lattice hashes on four lanes with the engine's 24-bit voxel hash, the 21-bits-per-axis chunk key, and the golden checks that pin the
constants of every hash in calx. Format: [README](README.md).

Checks are in `tests/src/numerics/hash64_suite.axle`, `crc32_suite.axle`, `hashx4_suite.axle`, `hashgolden_suite.axle` and
`tests/src/scalar/packkey_suite.axle`; the buffers they share are in `tests/src/support/hashdata.axle`. Every reference value was computed outside the
library: published vectors where there are some (FNV: `""`, `"a"`, `"foobar"`; CRC-32 `"123456789"`; Adler-32 `"Wikipedia"`), Python's `zlib` for the
checksums, and a Python transcription of each other algorithm that was first checked against values the library or the engine already committed.

---

### HASH64-FNV-001 — `fnv1a64` and `fnv1a32` are the published FNV-1a functions

- **Statement:** `fnv1a64("")` is `0xCBF29CE484222325`, `"a"` is `0xAF63DC4C8601EC8C`, `"foobar"` is `0x85944171F73967E8`; `fnv1a32("")` is `0x811C9DC5`, `"a"` is `0xE40C292C`, `"foobar"` is `0xBF9CF968`. Equal to a reference transcription for the patterned buffers of 0 to 40 bytes and for random buffers of 1,000, 4,096 and 10,001 bytes. `fnv1a64Update` continues a hash: every split of a buffer gives the whole hash. A length beyond the buffer is clamped, a negative one is the empty buffer, a start outside the buffer reads nothing.
- **Domain:** any byte buffer and any length.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFnvVectors`, `checkFnvTables`, `checkFnvUpdate`.

### HASH64-WORDS-001 — `fnv1a64Words` is the documented word-at-a-time function, and not FNV-1a

- **Statement:** For a buffer of `n` bytes, eight bytes at a time as little-endian words (`h = (h ^ word) * 0x9E3779B97F4A7C15; h ^= h >> 32`), then the remaining bytes by the FNV-1a step, from the FNV offset basis: equal to a reference transcription for 0 to 40 bytes and three long random buffers. Below eight bytes it equals `fnv1a64`; from eight bytes on it differs from it. The empty buffer gives the offset basis.
- **Domain:** any byte buffer and any length (clamped).
- **Contract:** Exact (its own definition; it is not claimed to match any published hash).
- **Level:** Tested
- **Check:** `checkWords`.

### HASH64-WORDS-002 — `fnv1a64Words` diffuses a single flipped input bit

- **Statement:** Over 300 random 24-byte messages and every one of their 192 input bits, the mean number of output bits that flip is between 26 and 35 of 64 (a Python transcription measured 29.1), and no single flip leaves the output unchanged. The mean is below the ideal 32: this is a fast buffer hash, not a finaliser.
- **Domain:** whole-word messages (24 bytes).
- **Contract:** Empirical (measured over the sample; no bound for other lengths).
- **Level:** Empirical
- **Check:** `checkWordsAvalanche`.

### HASH64-COMBINE-001 — `combine` is the engine's `hashCombine`, bit for bit

- **Statement:** `combine(h, v) = mix64((h ^ (v + GAMMA + (h << 6) + (h >> 2))) + GAMMA)` with `GAMMA = 0x9E3779B97F4A7C15`, wrapping, logical shift: equal to the engine's signed `hashCombine` (its source was compiled and run, and a transcription agrees on six pairs and a chain of ten), order-dependent, and `combine(0, 0) = mix64(2 GAMMA)`.
- **Domain:** every pair of `u64`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCombine`.

### HASH64-FP-001 — `Fingerprint128` gives the reference 128 bits

- **Statement:** For eight fed sequences (empty with seed 0, two words in both orders, extreme words under another seed, bytes `"foobar"`, a 37-byte buffer, the bits of `1.0` and `-0.0`, a negative integer), `hex()` equals the reference transcription of the stated algorithm; `hex()` is 32 lowercase digits, `hex64` pads to 16.
- **Domain:** any sequence of words and byte buffers.
- **Contract:** Exact (its own definition).
- **Level:** Tested
- **Check:** `checkFingerprint`.

### HASH64-FP-002 — a fingerprint tells values, order, lengths and seeds apart

- **Statement:** `0.0` and `-0.0` differ; feeding `"ab"` then `"c"` differs from `"abc"`; two seeds differ; reading does not change the state, and feeding on after a read equals a fresh run; 20,000 one-word fingerprints show no repeat of the high half within a window of 40 neighbours, and each of the 64 bit positions of the high half is set in 40% to 60% of them; buffers of 16 and 17 bytes differ. This is a fingerprint for comparing states, not a cryptographic hash.
- **Domain:** as above.
- **Contract:** Empirical on the listed samples.
- **Level:** Tested
- **Check:** `checkFingerprint`.

### HASH64-CRC-001 — `Crc32` is the CRC-32 of zlib

- **Statement:** The CRC-32 (reflected, polynomial `0xEDB88320`, initial and final xor `0xFFFFFFFF`) of `"123456789"` is `0xCBF43926`, of `""` is `0`, of `"a"` is `0xE8B7BE43`; the table has the published first entries; equal to `zlib.crc32` for patterned buffers of 0 to 69 bytes, random buffers of 1,000, 5,552, 5,553, 11,104, 65,536 and 100,000 bytes, runs of zeros and a run of 100,000 `0xFF`. `update(update(0, a), b)` is the checksum of `a` followed by `b` for every split of a 70-byte buffer; an empty update leaves the checksum unchanged.
- **Domain:** any buffer and length (clamped).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCrcVectors`, `checkCrcTables`, `checkCrcIncremental`.

### HASH64-CRC-002 — slicing-by-8 is bit-identical to the table form

- **Statement:** `updateSlice8(crc, bytes, len) = update(crc, bytes, len)` for every length 0 to 40 with five starting values, on 4,000 random buffers (length below 300) with random starting values, and on the reference buffers of HASH64-CRC-001.
- **Domain:** any buffer, length and starting checksum.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkCrcSlice8`, `checkCrcTables`.

### HASH64-ADLER-001 — `Adler32` is the Adler-32 of zlib

- **Statement:** `adler32("Wikipedia")` is `0x11E60398`, `""` is `1`, `"a"` is `0x00620062`, `"123456789"` is `0x091E01DE`; equal to `zlib.adler32` for patterned buffers of 0 to 69 bytes, random buffers on both sides of zlib's 5,552-byte modulo interval, and 100,000 bytes of `0xFF`; `update` continues a checksum split anywhere (including at 5,551, 5,552 and 5,553).
- **Domain:** any buffer and length (clamped).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkAdler`.

### HASH-X4-001 — the four-lane 64-bit hashes are bit-identical to the scalar ones

- **Statement:** `mix64X4`, `hash2X4` and `hash3X4` equal `Hash::mix64`, `hash2i` and `hash3i` on every lane, over 12,000 lane results of random full-width and small signed inputs and over eight edge inputs, with reference values for the edges.
- **Domain:** every `u64` lane (coordinates as two's-complement bits) and every seed.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMix`, `checkLanesAgainstScalar`.

### HASH-X4-002 — the lattice hash is the engine's, scalar and four lanes

- **Statement:** `lattice24(x, y, z, seed)` is `mix64(x 73856093 ^ y 19349663 ^ z 83492791 ^ seed 2654435761) >> 40` on sign-extended 64-bit values, in `[0, 2^24)`; `lattice24Gamma` mixes `h + GAMMA` instead and equals the engine's voxel hash (8288347, 15483769 and 14819496 at `(1, 2, 3, 4)`, `(-5, 100000, -77, 123456)`, `(0, 0, 0, 0)`, produced by compiling the engine's source). Both equal a reference transcription at eight points, and the four-lane forms equal the scalar ones on 16,000 lane results; the top six bits of those results fill 64 buckets within 25% of the mean.
- **Domain:** every `i32` coordinate and seed.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLattice`, `checkLatticeLanes`.

### INT-PACKKEY-001 — `packKey3` and `unpackKey3` are inverse on the whole range

- **Statement:** For every value of `[-2^20, 2^20)` on every axis (2,097,152 keys with the other axes running in other orders), against the extremes of the other axes on each of the three axes, and for five other biases (`0`, `1000`, `2^21`, `2^20 - 1`, `2^31 - 1`) on their ranges `[-bias, 2^21 - bias)`, `unpackKey3(packKey3(x, y, z, bias), bias) = (x, y, z)`; the key is non-negative, `x` is in bits 0 to 20, `y` in 21 to 41, `z` in 42 to 62; reference keys at eleven points. Outside the range a coordinate wraps modulo `2^21`.
- **Domain:** `-bias <= c < 2^21 - bias` on each axis for the exact round trip.
- **Contract:** Exact.
- **Level:** Tested (exhaustive over each axis, not over the cube)
- **Check:** `checkKeys`, `checkRoundTrip`, `checkBiases`.

### INT-PACKKEY-002 — `fitsKey3` says whether the round trip is exact

- **Statement:** `fitsKey3` is true exactly for coordinates in `[-bias, 2^21 - bias)` on all three axes, at the edges and beyond them (`i32` extremes included), and agrees with whether the coordinate comes back from the round trip.
- **Domain:** every `i32`.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFits`.

### HASH-GOLDEN-001 — the committed constants of the 32-bit scalar hashes

- **Statement:** `lowbias32`, `hash2i32` and `hash3i32` equal a Python transcription of their formulas at eight inputs each, so a changed multiplier, offset or shift fails.
- **Domain:** the eight listed inputs (edges included).
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkScalarConstants`.

### HASH-GOLDEN-002 — the eight- and sixteen-lane forms equal each other and the scalar functions

- **Statement:** `lowbias32X8`, `hash2X8`, `hash3X8`, `unitX8`, `signedUnitX8` equal `lowbias32X16`, `hash2X16`, `hash3X16`, `unitX16`, `signedUnitX16` lane by lane and the scalar `lowbias32`, `hash2i32`, `hash3i32`, `unit32` (floats bit for bit), over 2,000 random rounds and the edges; `unit` is in `[0, 1)` and `0` maps to `0`.
- **Domain:** every `i32` lane and seed.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkLanes`, `checkEdges`.

### HASH-GOLDEN-003 — the 64-bit combiners and the scramble seed constant are pinned

- **Statement:** `Hash::hash2i` and `Hash::hash3i` equal a reference at eight points; the y coordinates of `Sobol2::pointScrambled` at eight `(n, seed)` pairs equal a Python transcription of the Sobol direction numbers and Burley's Owen scramble with the scramble seed `lowbias32(seed ^ 0xC2B2AE35)`. The same references computed with `0xC2B2AE3D` differ at all eight points, so a change of that constant fails the check.
- **Domain:** the listed points.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkHash64Constants`, `checkScrambleConstant`.

## Properties — xxHash and MurmurHash3

`XxHash` (`src/numerics/random/xxhash.axle`) and `Murmur3`, `Hash128` (`src/numerics/random/murmur.axle`): the published hashes, bit for bit. Format: [README](README.md).

Checks are in `tests/src/numerics/xxhash_suite.axle` and `murmur_suite.axle`; the buffers they share are in `tests/src/support/hashdata.axle` (`pattern(n)`, byte `i` = `(37 i + 11) mod 256`, and `randomBytes(seed, n)`). Every reference value was computed **outside the library** by
the reference implementations' Python bindings (`xxhash` 3.x for xxHash32 and xxHash64, `mmh3` 4.x for MurmurHash3), after checking those bindings against the published vectors:
xxHash32 of `""` is `0x02CC5D05`, of `"a"` `0x550D7456`, of `"abc"` `0x32D153FF`, of the pangram `"The quick brown fox jumps over the lazy dog"` `0xE85EA4DE`; xxHash64 of `""` is `0xEF46DB3751D8E999`, of `"a"` `0xD24EC4F1A98C6E5B`,
of `"abc"` `0x44BC2CF5AD770999`, of the pangram `0x0B242D361FDA71BC`; MurmurHash3 x86_32 of `""` is `0` (seed 0), `0x514E28B7` (seed 1), `0x81F16F39` (seed `0xFFFFFFFF`), of `"hello"` `0x248BFA47`, of the pangram under seed `0x9747B28C`
`0x2FA826CD`; MurmurHash3 x64_128 of `""` under seed 0 is zero in both halves.

What is **not** here: a streaming interface (one call hashes one buffer), the xxHash3 and XXH128 families, MurmurHash3 x86_128, a seeded `Murmur3` of 64 bits (the reference takes a 32-bit seed), and any claim of cryptographic strength. Measured speed against `Hash64::fnv1a64Words` is in `benchmarks/src/scenarios_hashgrid.axle`.

---

### HASH-XXH-001 — `xxh32` is the reference XXH32

- **Statement:** equal to the reference for the published strings above, for `pattern(n)` with `n` from 0 to 70 under seed 0 (every code path: the 16-byte stripes, the 4-byte and 1-byte tails), for 14 lengths from 0 to 100 under the seeds `0`, `1`, `0x9E3779B1`, `0xFFFFFFFF`, and for random buffers of 1,000, 4,096 and 10,001 bytes under seed 5. A length beyond the buffer is clamped to it and a negative one is the empty buffer; a different seed or one byte fewer gives another value.
- **Domain:** any buffer, any length, any `u32` seed.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkXxhPublished`, `checkXxh32Table`, `checkXxhSeeds`, `checkXxhLong`, `checkXxhClamp`.

### HASH-XXH-002 — `xxh64` is the reference XXH64

- **Statement:** as HASH-XXH-001 for XXH64: the published strings, `pattern(n)` for `n` from 0 to 70 (the 32-byte stripes with their merge rounds, the 8-, 4- and 1-byte tails), the 14 lengths under the seeds `0`, `1`, `0x9E3779B185EBCA87`, `0xFFFFFFFFFFFFFFFF`, and the three long random buffers under seed 5.
- **Domain:** any buffer, any length, any `u64` seed.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkXxhPublished`, `checkXxh64Table`, `checkXxhSeeds`, `checkXxhLong`, `checkXxhClamp`.

### HASH-XXH-003 — The word forms are the hash of the little-endian bytes of the words

- **Statement:** `xxh64Words(w, n, s)` equals `xxh64` of the `8 n` little-endian bytes of the first `n` words (and the reference value for them), `xxh32Words(w, n, s)` equals `xxh32` of the `4 n` bytes, for `n` from 0 to 11 under seed 3; `xxh64OfU64(v, s)` and `xxh32OfU32(v, s)` equal the one-word forms and the byte forms of the eight and four bytes of `v`. A count beyond the array is clamped and a negative one is empty.
- **Domain:** any array, any count.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkXxhWords`, `checkXxhClamp`.

### HASH-MUR-001 — `x86_32` is the reference MurmurHash3_x86_32

- **Statement:** equal to the reference for the published vectors above, `pattern(n)` for `n` from 0 to 40 under seed 0 (the 4-byte blocks and the 1-, 2- and 3-byte tails), 14 lengths from 0 to 100 under the seeds `1`, `0x9747B28C`, `0xFFFFFFFF`, and random buffers of 1,000, 4,096 and 10,001 bytes under seed 5; `x86_32OfU32` is the hash of the four little-endian bytes; `fmix32` fixes 0 and is a bijection on the sample. A length beyond the buffer is clamped.
- **Domain:** any buffer, any length, any `u32` seed.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMurPublished`, `checkMur32Table`, `checkMurSeeds`, `checkMurLong`, `checkMurMisc`.

### HASH-MUR-002 — `x64_128` is the reference MurmurHash3_x64_128

- **Statement:** `lo` and `hi` equal the reference's `h1` and `h2` for the empty buffer (zero), the pangram (`hex()` is `6c1b07bc7bbc4be347939ac4a93c437a`, the 16 bytes the reference writes), `pattern(n)` for `n` from 0 to 40 (the 16-byte blocks and the 1 to 15 byte tails), 14 lengths under three seeds, and the three long random buffers; `fmix64` fixes 0; `hex()` is `lo` then `hi`, each least significant byte first.
- **Domain:** any buffer, any length, any `u32` seed.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkMurPublished`, `checkMur128Table`, `checkMurSeeds`, `checkMurLong`, `checkMurMisc`.

### HASH64-CRC-003 — the CRC of a range is the CRC of its copy

- **Statement:** `crcRange(b, from, to)` and `updateRange` equal `crc` and `update` of a copy of `b[from..to]` for 400 random ranges (one in eight reaching outside the buffer or reversed, and clamped), and a buffer cut in two anywhere sums to the whole.
- **Domain:** any buffer and range.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFndRanges` in `tests/src/numerics/foundations_suite.axle`.

### HASH64-ADLER-002 — `Adler32::updateRange` is the Adler-32 of the range

- **Statement:** As above, against `adler32` of the copy; an empty range returns the running value.
- **Domain:** any buffer and range.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFndRanges` in `tests/src/numerics/foundations_suite.axle`.

### HASH64-RANGE-001 — the FNV forms of a range

- **Statement:** `fnv1a64Range`, `fnv1a32Range` and `fnv1a64WordsRange` equal the prefix forms on a copy of the range, whatever the alignment of `from`.
- **Domain:** any buffer and range.
- **Contract:** Exact.
- **Level:** Tested
- **Check:** `checkFndRanges` in `tests/src/numerics/foundations_suite.axle`.
