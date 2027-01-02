# Lecture 11 -- Memory Hierarchy: Long Questions

**Exam note:** Answers are in clear English and contain approximately
10--12 concise points/lines. Draw a labelled diagram where relevant.

## Q1. Explain Memory Hierarchy and why it is used.

1.  Memory hierarchy is the arrangement of memory into levels according
    to speed, cost, and capacity.
2.  Its main levels are registers, cache memory, main memory (RAM), and
    secondary storage.
3.  Registers are inside the CPU and provide the fastest access, but
    have very small capacity.
4.  Cache is smaller and faster than RAM and stores recently or
    frequently used data near the CPU.
5.  Main memory (DRAM) stores currently running programs and data.
6.  Secondary storage, such as an SSD or hard disk, provides large
    capacity but is slower than RAM.
7.  Fast memory is expensive per bit, while slower memory is cheaper.
8.  A computer cannot economically use only very large and very fast
    memory.
9.  Memory hierarchy combines small fast memories with large slower
    memories.
10. It balances speed, capacity, and cost.
11. It works effectively because programs show temporal and spatial
    locality.
12. Its goal is to give the processor the appearance of a large memory
    with access speed close to the fastest levels.

## Q2. Explain Temporal, Spatial, and Sequential Locality with examples.

1.  Locality is the tendency of a program to access a relatively small
    part of its address space during a period of time.
2.  Memory hierarchy uses locality to keep likely-to-be-needed data
    close to the processor.
3.  **Temporal locality** means recently accessed data or instructions
    are likely to be accessed again soon.
4.  A variable such as `sum` used repeatedly inside a loop is an example
    of temporal locality.
5.  **Spatial locality** means locations near a recently accessed
    address are likely to be accessed soon.
6.  Accessing `A[0]` followed by `A[1]` and `A[2]` is an example of
    spatial locality.
7.  **Sequential locality** means instructions are commonly accessed in
    their sequential order.
8.  For example, after one instruction, the processor commonly fetches
    the next instruction.
9.  Temporal locality is based on reusing the same location.
10. Spatial locality is based on accessing nearby locations.
11. Sequential locality is commonly observed in normal instruction flow.
12. These properties allow caches to reduce average memory access time.

## Q3. Explain cache memory and hit, miss, hit time, miss penalty, hit rate, and miss rate.

1.  Cache memory is a small, high-speed memory located close to or
    inside the processor.
2.  It stores copies of recently or frequently used blocks from lower
    memory levels.
3.  Its purpose is to reduce the time required to access instructions
    and data.
4.  A **cache hit** occurs when the requested item is found in the
    cache.
5.  A **cache miss** occurs when the requested item is not found in the
    cache.
6.  **Hit time** is the time needed to access the cache and determine
    whether the request is a hit or miss.
7.  **Miss penalty** is the additional time needed to obtain missing
    data from a lower memory level.
8.  **Hit rate** is the fraction of total accesses that are hits.
9.  **Miss rate** is the fraction of total accesses that are misses.
10. Hit rate equals hits divided by total accesses.
11. Miss rate equals misses divided by total accesses; hit rate plus
    miss rate equals one.
12. A high hit rate generally improves performance because fewer
    accesses need slower memory.

## Q4. Explain Direct-Mapped, Fully Associative, and Set-Associative cache mapping.

1.  Cache mapping defines where a main-memory block can be placed in the
    cache.
2.  In a **direct-mapped cache**, each memory block can be placed in
    exactly one fixed cache line.
3.  Its line number is `Block Number mod Number of Cache Lines`.
4.  Direct mapping is simple, inexpensive, and fast to search, but
    blocks may compete for the same line.
5.  In a **fully associative cache**, a memory block can be placed in
    any cache line.
6.  This flexibility reduces fixed-placement conflicts, but the
    requested tag must be compared with all entries.
7.  Therefore, fully associative mapping needs more complex and
    expensive search hardware.
8.  In a **set-associative cache**, the cache is divided into sets, each
    containing a fixed number of lines called ways.
9.  A block maps to one set using `Block Number mod Number of Sets`.
10. Within that set, the block can occupy any available way.
11. Set associativity is a compromise between direct and fully
    associative mapping.
12. Increasing associativity can reduce conflict misses but may increase
    hit time and replacement complexity.

## Q5. Explain Tag, Index, Offset, and the Valid Bit.

1.  A memory address is divided into fields so the cache can locate and
    identify requested data.
2.  The **offset** identifies the required byte or word within a cache
    block.
3.  Offset bits equal `log2(Block Size in Bytes)` for byte-addressable
    memory.
4.  The **index** selects a cache line in direct mapping or a set in
    set-associative mapping.
5.  Direct-mapped index bits equal `log2(Number of Cache Lines)`.
6.  Set-associative index bits equal `log2(Number of Sets)`.
7.  The **tag** identifies which memory block is stored in the selected
    line or set.
8.  Tag bits equal address bits minus index bits minus offset bits.
9.  The requested tag is compared with the stored tag to determine
    whether the block is present.
10. A **valid bit** indicates whether a cache entry contains meaningful,
    usable data.
11. A hit requires a valid entry and a matching tag.
12. If the valid bit is zero or the tag does not match, the access is a
    miss.

## Q6. Explain Random and LRU block replacement strategies.

1.  A replacement policy decides which cache block should be removed
    when a full set needs space.
2.  In a direct-mapped cache, replacement is straightforward because
    each block has only one possible line.
3.  In a set-associative cache, a new block can use any way in its
    selected set.
4.  If all ways in that set are occupied, an existing block must be
    replaced.
5.  **Random replacement** selects a block randomly from the set.
6.  It is simple to implement and needs little replacement information.
7.  **Least Recently Used (LRU)** replaces the block that has not been
    accessed for the longest time.
8.  LRU uses recent access history to estimate which block is less
    likely to be needed soon.
9.  LRU often gives a better miss rate than random replacement.
10. However, tracking access order requires extra hardware and logic.
11. LRU becomes more expensive to implement as associativity increases.
12. Both policies aim to reduce future misses when replacement is
    necessary.

## Q7. Compare Write-Through and Write-Back. Explain Write Allocate and No-Write Allocate.

1.  A write policy determines how a write operation updates the cache
    and lower memory.
2.  In **write-through**, every write updates both the cache and the
    next lower memory level.
3.  This keeps the two levels consistent but can create more memory
    traffic.
4.  A write buffer can help the processor continue while a memory write
    is completed.
5.  In **write-back**, a write initially updates only the cache block.
6.  The modified block is written to lower memory when it is replaced.
7.  A dirty bit indicates whether a block has been modified and must be
    written back.
8.  Write-back can reduce lower-level memory writes but requires
    dirty-bit tracking.
9.  **Write allocate** loads a block into cache on a write miss and then
    updates it.
10. **No-write allocate** does not load the missed block into cache; the
    write goes to lower memory.
11. Write-allocate is commonly paired with write-back, while
    no-write-allocate is commonly paired with write-through.
12. These are common pairings; the selected policy determines how a
    write miss is handled.

## Q8. Explain the three types of cache misses and how they can be reduced.

1.  A cache miss occurs when the requested block is not present in the
    cache.
2.  A **compulsory miss** occurs on the first access to a block that has
    never been loaded before.
3.  Compulsory misses are also called cold-start misses.
4.  A larger block may sometimes reduce compulsory misses by bringing
    nearby data into cache.
5.  A **capacity miss** occurs when the cache cannot hold all blocks
    needed by the program.
6.  Increasing cache capacity can reduce capacity misses.
7.  A **conflict miss** occurs when multiple blocks compete for the same
    cache line or set.
8.  Conflict misses are associated with restricted placement in
    direct-mapped and set-associative caches.
9.  Increasing associativity can reduce conflict misses by allowing more
    placement choices within a set.
10. These miss types have different causes and require different
    improvement techniques.
11. Compulsory misses relate to first access, capacity misses to
    insufficient space, and conflict misses to placement competition.
12. Identifying the miss type helps designers choose an appropriate
    improvement.

## Q9. Explain Critical Word First and Early Restart.

1.  A cache miss may require a complete block to be transferred from a
    lower memory level.
2.  Waiting for the entire block can increase processor stall time.
3.  **Critical Word First** requests the word needed by the processor
    before the remaining words.
4.  When the requested word arrives, the processor may continue while
    the rest of the block is filled.
5.  The remaining words can then be transferred, often using a
    wrap-around order.
6.  **Early Restart** fetches the block in its normal order.
7.  The processor is allowed to resume as soon as the requested word
    arrives.
8.  Both techniques aim to reduce the time the processor waits for the
    requested word.
9.  Critical Word First changes the order of block transfer.
10. Early Restart keeps the normal transfer order but restarts the
    processor early.
11. These methods reduce effective miss penalty rather than necessarily
    reducing the number of misses.
12. They are useful when the processor needs one word before the rest of
    the block.

## Q10. Explain multilevel caches and calculate average access time.

1.  Modern processors commonly use multiple cache levels, such as L1,
    L2, and L3.
2.  L1 is usually the smallest and fastest cache and is closest to the
    processor.
3.  L2 is generally larger and slower than L1, while L3 is often larger
    and slower than L2.
4.  Some systems use separate L1 instruction and data caches and unified
    lower-level caches.
5.  When a request misses in L1, the processor checks the next lower
    level, such as L2.
6.  The miss penalty of an upper cache includes the average time
    required to access the next level.
7.  For one cache, `AMAT = Hit Time + (Miss Rate × Miss Penalty)`.
8.  For two levels,
    `L1 Miss Penalty = L2 Hit Time + (L2 Miss Rate × L2 Miss Penalty)`.
9.  Then `AMAT = L1 Hit Time + (L1 Miss Rate × L1 Miss Penalty)`.
10. If L1 hit time = 1, L1 miss rate = 0.05, L2 hit time = 4, L2 miss
    rate = 0.25, and L2 penalty = 50 cycles, L1 penalty =
    `4 + (0.25 × 50) = 16.5` cycles.
11. AMAT = `1 + (0.05 × 16.5) = 1.825` cycles.
12. Multilevel caches improve average performance by satisfying many
    requests in faster cache levels.

## Q11. Explain how cache performance can be improved.

1.  Cache performance is commonly evaluated by hit time, miss rate, and
    miss penalty.
2.  A high hit rate reduces accesses to slower memory levels.
3.  Increasing associativity can reduce conflict misses by allowing more
    blocks in a set.
4.  Increasing block size can exploit spatial locality by fetching
    nearby data together.
5.  However, a very large block reduces the number of blocks held in a
    fixed-size cache.
6.  Critical Word First can deliver the requested word before the rest
    of a missed block.
7.  Early Restart allows execution to resume when the requested word
    arrives.
8.  Multilevel caches reduce miss cost by checking another cache before
    main memory.
9.  Small and simple L1 caches help reduce hit time.
10. Cache designers balance these techniques because improving one
    measure may affect another.
11. For example, higher associativity may reduce miss rate but increase
    hit time and replacement complexity.
12. The overall goal is to reduce average memory access time.

## Exam diagrams and comparisons to practise

-   Draw the memory hierarchy pyramid and label registers, L1/L2/L3
    cache, RAM, and secondary storage.
-   Draw an address divided into Tag, Index/Set, and Offset.
-   Compare direct-mapped, fully associative, and set-associative
    mapping.
-   Compare write-through with write-back, and write-allocate with
    no-write-allocate.
-   Explain compulsory, capacity, and conflict misses with examples.
