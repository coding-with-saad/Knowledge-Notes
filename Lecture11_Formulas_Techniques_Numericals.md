# Lecture 11 -- Formulas, Techniques, and Cache Numericals

## 1. Important Units and Powers of 2

  Quantity                                                  Value
  ------------------------------------ --------------------------
  1 byte                                                   8 bits
  1 word (in these lecture examples)                      4 bytes
  1 KB                                   1024 bytes = 2\^10 bytes
  1 MB                                      1024 KB = 2\^20 bytes
  1 GB                                                2\^30 bytes

Convert KB/MB into bytes before calculating cache lines or block size.
Check whether the question uses byte-addressable or word-addressable
memory.

## 2. Address Breakdown: Tag, Index, and Offset

For byte-addressable memory:

-   `Address Bits = log2(Main Memory Size in Bytes)`
-   `Offset Bits = log2(Block Size in Bytes)`
-   Direct-mapped: `Index Bits = log2(Number of Cache Lines)`
-   Set-associative: `Index Bits = log2(Number of Sets)`
-   `Tag Bits = Address Bits − Index Bits − Offset Bits`

For an A-way set-associative cache:

-   `Number of Cache Lines = Cache Data Size / Block Size`
-   `Number of Sets = Number of Cache Lines / A`

**Remember:** Associativity does not directly determine index bits.
First calculate the number of sets.

### Solved Example A -- Address Field Calculation

**Question:** Main memory is 1 MB and byte-addressable. Cache data size
is 8 KB, block size is 16 bytes, and cache is 4-way set associative.
Find address bits, cache lines, sets, tag/index/offset bits, and
comparators.

1.  `1 MB = 2^20 bytes`, so address bits = **20**.
2.  `8 KB = 8192 bytes`.
3.  `Cache lines = 8192 / 16 = 512 lines`.
4.  `Sets = 512 / 4 = 128 sets`.
5.  `Offset = log2(16) = 4 bits`.
6.  `Index = log2(128) = 7 bits`.
7.  `Tag = 20 − 7 − 4 = 9 bits`.
8.  A 4-way set has four tags to check in parallel, so it needs **4 tag
    comparators**.

**Final answer:** Address = 20 bits; lines = 512; sets = 128; Tag = 9
bits; Index = 7 bits; Offset = 4 bits; comparators = 4.

## 3. Convert a Hexadecimal Address into Tag, Index, and Offset

Use the field sizes from the question. Convert the address into binary,
then split from the right:

`[ TAG | INDEX | OFFSET ]`

### Solved Example B -- Address A7B3C

Use the previous example: Tag = 9 bits, Index = 7 bits, Offset = 4 bits.

Hex address: `A7B3C`

Binary (5 hex digits = 20 bits): `1010 0111 1011 0011 1100`

Split into 9 \| 7 \| 4 bits:

-   Tag: `101001111` = 335 decimal = `14F` hex.
-   Index: `0110011` = 51 decimal = `33` hex.
-   Offset: `1100` = 12 decimal = `C` hex.

**Answer:** Tag = 14F (335), Set = 33 (51), Offset = C (12).

**Common mistake:** Do not split the address into equal parts. Use the
calculated field widths exactly.

## 4. Find the Main-Memory Block Number

`Block Number = Floor(Byte Address / Block Size in Bytes)`

For address `A7B3C`:

-   Address in decimal = 686,908.
-   Block size = 16 bytes.
-   Block number = `floor(686,908 / 16) = 42,931`.
-   Offset = remainder = 12.

This agrees with the 4-bit offset `1100`.

## 5. Direct-Mapped Cache Numerical

**Rule:** `Cache Line = Block Number mod Number of Cache Lines`

Every memory block has exactly one possible cache line.

### Solved Example C

**Question:** A direct-mapped cache has 8 lines. Where will memory
blocks 13, 21, and 6 map?

-   Block 13: `13 mod 8 = 5` → line 5.
-   Block 21: `21 mod 8 = 5` → line 5.
-   Block 6: `6 mod 8 = 6` → line 6.

Blocks 13 and 21 compete for line 5. If block 21 is loaded after block
13, it replaces block 13 in that line.

**How to solve a direct-mapped hit/miss sequence:** 1. Calculate the
block number from the byte address. 2. Calculate the line using block
number modulo cache lines. 3. Read the stored tag and valid bit at that
line. 4. If valid = 1 and tag matches, record Hit. 5. Otherwise record
Miss, replace the line with the requested tag, and set valid = 1.

## 6. Fully Associative Cache Numerical

A block can be placed in **any cache line**. There is no index/set field
to choose a fixed location.

-   `Offset Bits = log2(Block Size in Bytes)`
-   `Tag Bits = Address Bits − Offset Bits`

**How to solve a fully associative hit/miss sequence:** 1. Calculate the
block number and offset. 2. Search the tags of all cache lines. 3. If a
valid line has the requested tag, record Hit. 4. Otherwise record Miss.
5. If an empty line exists, place the block there. 6. If all lines are
full, apply the given replacement policy, such as LRU or Random.

**Important:** Every cache entry is a possible destination for a block.

## 7. Set-Associative Cache Numerical

**Rules:**

-   `Lines = Cache Data Size / Block Size`
-   `Sets = Lines / Ways`
-   `Set Number = Block Number mod Number of Sets`
-   `Index Bits = log2(Sets)`
-   `Offset Bits = log2(Block Size in Bytes)`
-   `Tag Bits = Address Bits − Index Bits − Offset Bits`
-   Parallel tag comparisons = number of ways.

### Solved Example D

**Question:** A 2-way set-associative cache has 64 sets and 4 words per
block. A word is 4 bytes. Address size is 32 bits.

1.  Block size = `4 words × 4 bytes = 16 bytes`.
2.  Offset bits = `log2(16) = 4`.
3.  Index bits = `log2(64) = 6`.
4.  Tag bits = `32 − 6 − 4 = 22`.
5.  Two ways mean two tag comparators in the selected set.

**Answer:** Tag = 22 bits, Index = 6 bits, Offset = 4 bits, Comparators
= 2.

### Solved Example E -- Map Blocks to Sets

A 4-way cache has 128 sets. Find the set for block numbers 51, 179, and
307.

-   `51 mod 128 = 51`
-   `179 mod 128 = 51`
-   `307 mod 128 = 51`

All three blocks map to **set 51**, but can occupy different ways in
that set. If all four ways are occupied, the replacement policy decides
which block to remove.

## 8. How to Solve a Cache Reference Table (Hit/Miss)

Use columns such as:

`Address | Block Number | Tag | Set/Line | Offset | Hit/Miss`

Follow this order:

1.  Calculate block number: `Address // Block Size`.
2.  Calculate offset: `Address mod Block Size`.
3.  For direct mapping, line = block number mod number of lines.
4.  For set associativity, set = block number mod number of sets.
5.  Compare requested tag with valid tag(s) in the selected line or set.
6.  Match + valid = Hit. No match or invalid = Miss.
7.  On a miss, load the block into the permitted line/set.
8.  If the set is full, use the stated replacement policy, such as LRU.
9.  Update the cache table before processing the next reference.

**Do not confuse an address with a block number.** First divide the byte
address by block size.

## 9. Replacement Policy Technique

### Random

Choose a block randomly from the full set. If the question does not
specify which block was selected, do not invent a deterministic order.

### LRU

Replace the block that has not been accessed for the longest time.

**LRU method:** - After every Hit, mark that block as most recently
used. - After every Miss, if the set is full, remove the least recently
used block. - Insert the new block as most recently used.

## 10. Write Policy Numericals: What Changes?

First identify whether the operation is Read (`R`) or Write (`W`).

  -----------------------------------------------------------------------
  Situation               Write-Through +         Write-Back +
                          No-Write-Allocate       Write-Allocate
  ----------------------- ----------------------- -----------------------
  Read hit                Hit; no memory write    Hit; no memory write

  Read miss               Fetch block into cache  Fetch block into cache

  Write hit               Update cache and lower  Update cache; mark
                          memory                  dirty

  Write miss              Update lower memory; do Fetch block, update
                          not load block          cache, mark dirty

  Dirty block replaced    Not applicable to this  Write dirty block to
                          pairing                 lower memory
  -----------------------------------------------------------------------

-   **Write-through:** Cache and lower memory are both updated on a
    write hit.
-   **Write-back:** Cache is updated first. A dirty block is written to
    lower memory only when replaced.
-   **Write allocate:** On a write miss, bring the block into cache.
-   **No-write allocate:** On a write miss, do not bring the block into
    cache.

**Exam method:** Keep a cache table for each set. After every reference,
update tags, valid bits, and (for write-back) dirty bits. Use the
updated cache state for the next reference.

## 11. Average Memory Access Time (AMAT)

### Single-Level Cache

`AMAT = Hit Time + (Miss Rate × Miss Penalty)`

**Solved Example F:** Hit time = 1 cycle, miss rate = 0.10, miss penalty
= 10 cycles.

`AMAT = 1 + (0.10 × 10) = 2 cycles`

### Two-Level Cache

`L1 Miss Penalty = L2 Hit Time + (L2 Local Miss Rate × L2 Miss Penalty)`

`AMAT = L1 Hit Time + (L1 Miss Rate × L1 Miss Penalty)`

**Solved Example G:**

-   L1 hit time = 1 cycle.
-   L1 miss rate = 0.05.
-   L2 hit time = 4 cycles.
-   L2 local miss rate = 0.25.
-   L2 miss penalty = 50 cycles.

`L1 Miss Penalty = 4 + (0.25 × 50) = 16.5 cycles`

`AMAT = 1 + (0.05 × 16.5) = 1.825 cycles`

**Important:** Use the L2 local miss rate in this nested formula. Do not
add L1 and L2 miss rates directly.

## 12. Hit Rate, Miss Rate, Local and Global Miss Rate

-   `Hit Rate = Hits / Total Accesses`
-   `Miss Rate = Misses / Total Accesses`
-   `Hit Rate + Miss Rate = 1`
-   `L2 Local Miss Rate = L2 Misses / L2 Accesses`
-   `Global Miss Rate = L1 Miss Rate × L2 Local Miss Rate`

**Example:** L1 miss rate = 10%, L2 local miss rate = 20%.

`Global Miss Rate = 0.10 × 0.20 = 0.02 = 2%`

## 13. Cache Performance Improvement Techniques

  -----------------------------------------------------------------------
  Performance target      Technique               Why it helps
  ----------------------- ----------------------- -----------------------
  Reduce miss rate        Increase associativity  Reduces conflict misses

  Reduce miss rate        Suitable larger block   Uses spatial locality

  Reduce miss penalty     Critical Word First     Fetches requested word
                                                  first

  Reduce miss penalty     Early Restart           Restarts when requested
                                                  word arrives

  Reduce miss penalty     Multilevel cache        Checks lower cache
                                                  before RAM

  Reduce hit time         Small, simple L1        Keeps first lookup fast
  -----------------------------------------------------------------------

Increasing block size or associativity has trade-offs. Bigger blocks can
reduce the number of blocks in a fixed cache, and higher associativity
can increase hit time and replacement complexity.

------------------------------------------------------------------------

# 14. Complete Mapping Comparison Numerical -- Direct, Fully Associative, and Set Associative

## Question

A byte-addressable main memory uses **8-bit addresses**. A cache has **4
lines**, and each block contains **4 bytes**. The memory block
references are:

`Block 0, Block 4, Block 1, Block 5, Block 0`

Assume the cache starts empty. For set-associative mapping, use **2-way
set associativity**. Use LRU if replacement is needed.

Find the address fields, placement, and Hit/Miss result for each mapping
technique.

### Step A -- Common information

-   Address bits = 8.
-   Block size = 4 bytes.
-   Offset bits = `log2(4) = 2`.
-   Cache lines = 4.
-   Cache data capacity = `4 × 4 = 16 bytes`.

The given values are **block numbers**, not byte addresses. Their
corresponding starting byte addresses are:

    Block number   First byte address
  -------------- --------------------
               0                    0
               4                   16
               1                    4
               5                   20

### Step B -- Direct-Mapped Cache

-   Lines = 4.
-   Index bits = `log2(4) = 2`.
-   Tag bits = `8 − 2 − 2 = 4`.
-   Fields: **Tag 4 \| Index 2 \| Offset 2**.
-   Mapping: `Line = Block Number mod 4`.

    Reference block   Tag (block // 4)   Line (block mod 4) Result
  ----------------- ------------------ -------------------- --------------------------
                  0                  0                    0 Miss
                  4                  1                    0 Miss -- replaces block 0
                  1                  0                    1 Miss
                  5                  1                    1 Miss
                  0                  0                    0 Miss -- replaces block 4

**Explanation:** Blocks 0 and 4 both map to line 0. Blocks 1 and 5 both
map to line 1. Each competing block replaces the old one, so all five
references are misses.

### Step C -- Fully Associative Cache

-   There is no index field because a block can use any line.
-   Offset bits = 2.
-   Tag bits = `8 − 2 = 6`.
-   Fields: **Tag 6 \| Offset 2**.
-   Any block can occupy any of the 4 lines.

    Reference block Placement                    Result
  ----------------- ---------------------------- --------
                  0 Any free line, e.g. line 0   Miss
                  4 Any free line, e.g. line 1   Miss
                  1 Any free line, e.g. line 2   Miss
                  5 Any free line, e.g. line 3   Miss
                  0 Found in line 0              Hit

**Explanation:** The first four different blocks fill the four cache
lines. When block 0 is requested again, it is still in the cache, so the
final reference is a hit.

### Step D -- 2-Way Set-Associative Cache

-   Total lines = 4.
-   Ways = 2.
-   Sets = `4 / 2 = 2`.
-   Index bits = `log2(2) = 1`.
-   Offset bits = 2.
-   Tag bits = `8 − 1 − 2 = 5`.
-   Fields: **Tag 5 \| Set Index 1 \| Offset 2**.
-   Set formula: `Set = Block Number mod 2`.

    Reference block   Tag (block // 2)   Set (block mod 2) Result
  ----------------- ------------------ ------------------- --------
                  0                  0                   0 Miss
                  4                  2                   0 Miss
                  1                  0                   1 Miss
                  5                  2                   1 Miss
                  0                  0                   0 Hit

**Explanation:** Set 0 holds blocks 0 and 4 in its two ways. Set 1 holds
blocks 1 and 5 in its two ways. Block 0 remains in set 0, so the final
reference is a hit.

### Step E -- Final Comparison

  Mapping                   Tag bits   Index bits   Offset bits   Hits   Misses
  ----------------------- ---------- ------------ ------------- ------ --------
  Direct-mapped                    4            2             2      0        5
  Fully associative                6            0             2      1        4
  2-way set-associative            5            1             2      1        4

**What this numerical teaches:** 1. Direct mapping gives each block one
fixed line. 2. Fully associative mapping allows any block to use any
cache line. 3. Set-associative mapping gives each block one fixed set,
but any way within that set. 4. Tag bits depend on the number of index
and offset bits. 5. In this sequence, fully associative and 2-way
set-associative caches retain all four distinct blocks, so the final
reference is a hit. 6. A different sequence or smaller cache can produce
different results.

------------------------------------------------------------------------

# 15. Your Practice Question -- Solve It Yourself

**Try this yourself before checking with me.**

A byte-addressable main memory has **10-bit addresses**. A cache has **8
lines**, and each block contains **4 bytes**. The cache starts empty.
The memory block reference sequence is:

`Block 0, Block 8, Block 1, Block 9, Block 0`

Assume: - Direct-mapped cache has 8 lines. - Fully associative cache has
8 lines and uses LRU if replacement is required. - Set-associative cache
is 2-way, so it has 4 sets. - Use LRU for set-associative replacement if
required.

### Questions

**(a)** Calculate the number of offset bits.

**(b)** For direct mapping, calculate index bits and tag bits.

**(c)** For fully associative mapping, calculate tag bits and explain
why there are no index bits.

**(d)** For 2-way set-associative mapping, calculate the number of sets,
index bits, and tag bits.

**(e)** For each mapping technique, calculate the cache line or set for
every block reference.

**(f)** Fill in Hit/Miss for all five references for each mapping
technique.

**(g)** Explain in one or two sentences why the results differ.

### Answer table to fill

  -----------------------------------------------------------------------------
      Reference   Direct line Direct H/M Fully             2-way set 2-way H/M
                                         associative                 
                                         H/M                         
  ------------- ------------- ---------- ------------- ------------- ----------
              0                                                      

              8                                                      

              1                                                      

              9                                                      

              0                                                      
  -----------------------------------------------------------------------------

**Final check:** A hit is possible only if the requested block is
already present in a valid cache entry. For set-associative mapping,
check only the selected set, not the whole cache.
