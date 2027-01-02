# Lecture 11 -- Memory Hierarchy: Short Questions

**Each answer is 3--4 concise lines for exam preparation.**

### Q1. What is memory hierarchy?

Memory hierarchy arranges memory into levels according to speed, cost,
and capacity. Its main levels are registers, cache, RAM, and secondary
storage. It balances fast access with large storage capacity.

### Q2. Differentiate SRAM and DRAM.

SRAM is faster, more expensive, and does not need periodic refresh; it
is commonly used in cache. DRAM is cheaper and denser but needs refresh
to retain data; it is commonly used as main memory.

### Q3. What is ROM?

ROM is non-volatile memory that retains its contents when power is off.
It stores permanent or semi-permanent information. It is not normally
used as temporary working memory.

### Q4. What is temporal locality?

Temporal locality means recently accessed data or instructions are
likely to be accessed again soon. A loop repeatedly using the same
variable is a common example.

### Q5. What is spatial locality?

Spatial locality means locations near a recently accessed address are
likely to be accessed soon. Accessing consecutive array elements such as
`A[0]`, `A[1]`, and `A[2]` is an example.

### Q6. What is sequential locality?

Sequential locality is the tendency of a program to access instructions
in sequence. After one instruction, the processor commonly fetches the
next instruction.

### Q7. What is cache memory?

Cache is a small, fast memory close to the CPU. It stores copies of
recently or frequently used data and instructions to reduce average
access time.

### Q8. Define cache hit and cache miss.

A cache hit occurs when requested data is found in the cache. A cache
miss occurs when requested data is not found and must be obtained from a
lower memory level.

### Q9. Define hit time and miss penalty.

Hit time is the time needed to access the cache and determine whether
the request is a hit or miss. Miss penalty is the additional time needed
to obtain the missing block from a lower level.

### Q10. Define hit rate and miss rate.

Hit rate is the fraction of total accesses found in the cache. Miss rate
is the fraction not found. Their sum is always 1, or 100%.

### Q11. What is a cache block or line?

A block is a fixed-size unit of data transferred between two levels of
memory hierarchy. When a memory block is loaded into cache, it occupies
a cache line.

### Q12. What is direct-mapped cache?

In direct mapping, each main-memory block can be placed in exactly one
fixed cache line. The line is found using
`Block Number mod Number of Cache Lines`. It is simple but can have
conflict misses.

### Q13. What is fully associative cache?

In fully associative mapping, a memory block can be placed in any cache
line. It offers flexible placement but requires comparing the requested
tag with all cache entries.

### Q14. What is set-associative cache?

A set-associative cache is divided into sets, each containing multiple
lines called ways. A block maps to one set but can be placed in any way
within that set.

### Q15. What is a tag?

A tag is the upper address field stored with a cache entry. It
identifies which main-memory block is stored in the selected line or set
and is compared during lookup.

### Q16. What is an index?

An index is the address field used to select a cache line in direct
mapping or a set in set-associative mapping.

### Q17. What is an offset?

An offset identifies the required byte or word inside a cache block. For
byte-addressable memory, its bit count is `log2(block size in bytes)`.

### Q18. What is a valid bit?

A valid bit indicates whether a cache entry contains meaningful data. A
hit requires the valid bit to be set and the tag to match the requested
tag.

### Q19. What is a dirty bit?

A dirty bit indicates whether a cache block has been modified since it
was loaded. In write-back caching, a dirty block must be written to
lower memory when replaced.

### Q20. What is LRU replacement?

Least Recently Used (LRU) replaces the block that has not been accessed
for the longest time. It can reduce misses but requires tracking recent
access history.

### Q21. What is random replacement?

Random replacement chooses a cache block randomly when replacement is
required. It is simple but does not use recent access history.

### Q22. What is write-through?

Write-through updates both the cache and the next lower memory level on
every write. It keeps the two levels consistent but can increase memory
traffic.

### Q23. What is write-back?

Write-back updates the cache first and writes the modified block to
lower memory when the block is replaced. A dirty bit identifies whether
the block needs write-back.

### Q24. What is write allocate?

On a write miss, write allocate brings the missed block into cache and
then updates it. It is commonly used with write-back.

### Q25. What is no-write allocate?

On a write miss, no-write allocate does not bring the block into cache.
The write is sent to the next lower memory level and this policy is
commonly paired with write-through.

### Q26. What is a compulsory miss?

A compulsory miss occurs when a block is accessed for the first time and
has not yet been loaded into cache. It is also called a cold-start miss.

### Q27. What is a capacity miss?

A capacity miss occurs because the cache cannot hold all blocks needed
by a program. Increasing cache capacity can reduce these misses.

### Q28. What is a conflict miss?

A conflict miss occurs when multiple memory blocks compete for the same
cache line or set. Increasing associativity can reduce conflict misses.

### Q29. What is Critical Word First?

Critical Word First requests the word needed by the processor before the
remaining words of a missed block. The processor can continue when that
word arrives while the rest is fetched.

### Q30. What is Early Restart?

Early Restart fetches a block in its normal order but allows the
processor to resume as soon as the requested word arrives. It reduces
processor waiting time.

### Q31. What is a multilevel cache?

A multilevel cache uses levels such as L1, L2, and L3. L1 is usually the
smallest and fastest, while lower levels are larger and slower and help
satisfy L1 misses.

### Q32. What is local miss rate?

Local miss rate is the number of misses at a particular cache level
divided by the number of accesses to that level. L2 local miss rate uses
L2 accesses as its denominator.

### Q33. What is global miss rate?

Global miss rate is the fraction of original CPU memory requests that
miss through all cache levels. For two levels, it is
`L1 miss rate × L2 local miss rate`.

### Q34. How can cache performance be improved?

Miss rate can be reduced by increasing associativity or using a suitable
block size. Miss penalty can be reduced with multilevel caches, Critical
Word First, and Early Restart. A small, simple L1 helps reduce hit time.

### Q35. What is virtual memory?

Virtual memory uses secondary storage to extend the address space
available to programs beyond physical RAM. It provides more apparent
memory capacity, while cache mainly improves access speed.

### Q36. Why is cache smaller than main memory?

Fast memory is more expensive per bit than slower memory. Therefore,
cache is kept small and fast, while RAM provides larger capacity at a
lower cost per bit.

### Q37. Why are instruction and data caches separated in some processors?

Separate instruction and data caches can allow instruction fetching and
data access in the same cycle. This helps avoid a structural hazard
caused by competing for one memory port.

### Q38. What is a write buffer?

A write buffer temporarily holds data waiting to be written to lower
memory. It can allow the processor to continue instead of waiting for
every write-through operation to finish.

### Q39. What is the relationship between hit rate and miss rate?

Hit rate is `Hits / Total Accesses`, and miss rate is
`Misses / Total Accesses`. Since every access is either a hit or a miss,
`Hit Rate + Miss Rate = 1`.

### Q40. What is the main goal of cache memory?

The main goal is to reduce the average time needed to access
instructions and data. It keeps likely-to-be-used blocks in a small,
fast memory close to the CPU.
