# Critical stride

**Critical stride is a memory-access pattern that causes multiple memory addresses to compete for the same small portion of a CPU cache, even when most of the cache is empty.**

It arises from the way CPU caches organize memory addresses into cache sets.

The consequence is that a program can suffer continuous cache misses even when its working set is significantly smaller than the cache itself.

## 1. The fundamental problem: accessing memory is expensive

A CPU can execute instructions much faster than it can retrieve data from main memory.

To reduce this difference, processors use a hierarchy of caches.

```text
+---------------+
| CPU Core      |
+---------------+
        |
        v
+---------------+
| L1 Cache      |  Smallest, fastest
+---------------+
        |
        v
+---------------+
| L2 Cache      |
+---------------+
        |
        v
+---------------+
| L3 Cache      |
+---------------+
        |
        v
+---------------+
| DRAM          |  Largest, slowest
+---------------+
```

Whenever the CPU needs to read memory, it checks the cache hierarchy before accessing DRAM.

However, a cache is not simply a pool of memory where any piece of data can be stored anywhere. Its internal organization imposes restrictions on where data can reside.

These restrictions are the origin of the critical stride problem.

## 2. Memory is cached in units of cache lines

Consider an architecture with a 64-byte cache line.

When the CPU reads a single byte from memory, it normally retrieves the entire corresponding 64-byte cache line.

```text
Memory addresses

0x0000 - 0x003F    Cache line 0
0x0040 - 0x007F    Cache line 1
0x0080 - 0x00BF    Cache line 2
0x00C0 - 0x00FF    Cache line 3
```

Reading address `0x0004` brings the cache line containing addresses `0x0000` through `0x003F` into the cache, if it is not already present.

Subsequent accesses to nearby addresses can then benefit from the cached data.

This is the hardware mechanism behind **spatial locality**.

## 3. Why caches are divided into sets

Imagine a 32 KiB L1 data cache with 64-byte cache lines.

The total number of cache lines is:

```text
(32 * 1024) / 64 = 512
```

There are three fundamental ways to organize these 512 cache lines.

### Direct-mapped cache

Each memory address maps to exactly one location in the cache.

```text
Memory                 Cache

Address A -----------> [ Slot 0 ]
Address B -----------> [ Slot 1 ]
Address C -----------> [ Slot 2 ]
Address D -----------> [ Slot 3 ]
Address E -----------> [ Slot 0 ]
```

**Addresses A and E cannot coexist in the cache.**

This design makes lookups inexpensive but introduces considerable contention.

### Fully associative cache

Any memory address can be stored in any cache slot.

```text
Memory                 Cache

                       [ Slot 0 ]
                       [ Slot 1 ]
Address A -----------> [ Slot 2 ]
                       [ Slot 3 ]
                       [ Slot 4 ]
```

This provides maximum placement flexibility, but implementing a fast lookup across hundreds of possible entries requires expensive hardware.

### Set-associative cache

A compromise between the previous two designs.

The cache is divided into sets, each containing a fixed number of slots called **ways**.

Consider an 8-way set-associative cache:

```text
                      Way
         0   1   2   3   4   5   6   7
       +---+---+---+---+---+---+---+---+
Set 0  |   |   |   |   |   |   |   |   |
       +---+---+---+---+---+---+---+---+
Set 1  |   |   |   |   |   |   |   |   |
       +---+---+---+---+---+---+---+---+
Set 2  |   |   |   |   |   |   |   |   |
       +---+---+---+---+---+---+---+---+
       ...
       +---+---+---+---+---+---+---+---+
Set63  |   |   |   |   |   |   |   |   |
       +---+---+---+---+---+---+---+---+
```

Each cell stores one 64-byte cache line.

**A memory address maps to exactly one set, but its cache line can occupy any of the eight ways within that set.**

For the remainder of the explanation, consider the following representative L1 data cache configuration:

| Property          | Value     |
| ----------------- | --------- |
| Cache capacity    | 32 KiB    |
| Cache line size   | 64 bytes  |
| Associativity     | 8 ways    |
| Total cache lines | 512       |
| Number of sets    | 64        |
| Capacity per set  | 512 bytes |

This configuration is found in several CPU microarchitectures, although actual cache geometries vary.

## 4. How a memory address maps to a cache set

For a conventional cache using straightforward bit-based indexing, a memory address is divided into three logical components:

```text
Memory address

+-----------------------+------------+------------+
| Tag                   | Set index  | Offset     |
+-----------------------+------------+------------+
                        | 6 bits     | 6 bits     |
                        +------------+------------+

Tag       : Identifies the memory block
Set index : Selects the cache set
Offset    : Selects a byte within the cache line
```

### Offset

A cache line contains 64 bytes.

```text
64 = 2^6
```

Therefore, six bits are required to identify a byte within a cache line.

### Set index

The cache contains 64 sets.

```text
64 = 2^6
```

Another six bits are required to select a set.

### Tag

The remaining upper address bits distinguish different memory blocks that map to the same set.

The cache lookup conceptually works as follows:

```text
            Memory address
                   |
                   v
           Extract set index
                   |
                   v
         Select one cache set
                   |
                   v
+-------+-------+-------+-----+-------+
| Way 0 | Way 1 | Way 2 | ... | Way 7 |
+-------+-------+-------+-----+-------+
                   |
                   v
             Compare tags
                   |
                   +---- Match ------> Cache hit
                   |
                   +---- No match ---> Cache miss
```

The processor does not need to search all 512 cache entries. It only needs to examine the selected set.

The set index can be expressed mathematically as:

```text
set = floor(address / 64) mod 64
```

This formula is fundamental to understanding critical stride.

## 5. What is a stride?

A **stride** is the distance in memory between consecutive accesses.

Consider an array of 64-bit integers:

```c
uint64_t array[1024];
```

Each element occupies eight bytes.

Sequential access:

```c
for (int i = 0; i < 1024; i++) {
    sum += array[i];
}
```

The stride is eight bytes.

```text
Address:   0    8   16   24   32   40   48
           |    |    |    |    |    |    |
           v    v    v    v    v    v    v
         [A0] [A1] [A2] [A3] [A4] [A5] [A6]
           <---->

           Stride = 8 bytes
```

Alternatively:

```c
for (int i = 0; i < 1024; i += 8) {
    sum += array[i];
}
```

The stride becomes:

```text
8 * 8 = 64 bytes
```

Each access touches a different cache line.

A stride describes the memory-access pattern, independently of the cache organization. A stride becomes problematic when it interacts poorly with that organization.

## 6. Deriving the critical stride

Consider accesses separated by exactly one cache line: 64 bytes.

| Memory address | Cache line number | Cache set |
| -------------- | ----------------- | --------- |
| 0              | 0                 | 0         |
| 64             | 1                 | 1         |
| 128            | 2                 | 2         |
| 192            | 3                 | 3         |
| 256            | 4                 | 4         |
| ...            | ...               | ...       |
| 4032           | 63                | 63        |
| 4096           | 64                | 0         |
| 4160           | 65                | 1         |

After accessing 64 consecutive cache lines, the mapping wraps around to set zero.

```text
Memory address           Cache set

       0 --------------> Set 0
      64 --------------> Set 1
     128 --------------> Set 2
      .
      .
    4032 --------------> Set 63

    4096 --------------> Set 0
    4160 --------------> Set 1
    4224 --------------> Set 2
      .
      .
    8128 --------------> Set 63

    8192 --------------> Set 0
```

The mapping repeats every:

```text
64 sets * 64 bytes = 4096 bytes
```

This is the **critical stride**.

The general formula for a conventionally indexed set-associative cache is:

```text
S_critical = N_sets * L
```

Since:

```text
C = N_sets * A * L
```

It follows that:

```text
S_critical = C / A
```

Where:

- **`C`:** total cache capacity.
- **`A`:** cache associativity.
- **`L`:** cache line size.
- **`N_sets`:** number of cache sets.

For the example L1 cache:

```text
S_critical = 32768 / 8 = 4096 bytes = 4 KiB
```

**Addresses separated by any integer multiple of this distance map to the same set under conventional indexing.**

## 7. Why 4 KiB is problematic at the hardware level

Consider the following memory addresses:

```text
Address       Tag        Set index   Offset

0x0000        0000       000000      000000
0x1000        0001       000000      000000
0x2000        0010       000000      000000
0x3000        0011       000000      000000
0x4000        0100       000000      000000
```

Adding 4096 bytes changes the address bits starting at bit 12.

```text
+------------------+-------------+------------+
| Tag              | Set index   | Offset     |
| Bits 12+         | Bits 11..6  | Bits 5..0  |
+------------------+-------------+------------+
         ^
         |
Adding 4096 changes the upper bits,
but preserves bits 0 through 11.
```

The set index remains unchanged.

Therefore:

```text
Address 0x0000 ----+
                   |
Address 0x1000 ----+
                   |
Address 0x2000 ----+
                   |
Address 0x3000 ----+----> Set 0
                   |
Address 0x4000 ----+
                   |
Address 0x5000 ----+
                   |
Address 0x6000 ----+
                   |
Address 0x7000 ----+
```

Every access targets the same set.

The other 63 sets are available but cannot accommodate these particular cache lines.

## 8. Cache thrashing: when nine cache lines defeat a 32 KiB cache

Consider nine memory addresses separated by 4096 bytes.

```text
A = 0x0000
B = 0x1000
C = 0x2000
D = 0x3000
E = 0x4000
F = 0x5000
G = 0x6000
H = 0x7000
I = 0x8000
```

Accessing the first eight addresses fills set zero.

```text
                      Way
         0   1   2   3   4   5   6   7
       +---+---+---+---+---+---+---+---+
Set 0  | A | B | C | D | E | F | G | H |
       +---+---+---+---+---+---+---+---+
Set 1  |   |   |   |   |   |   |   |   |
       +---+---+---+---+---+---+---+---+
Set 2  |   |   |   |   |   |   |   |   |
       +---+---+---+---+---+---+---+---+
       ...
       +---+---+---+---+---+---+---+---+
Set63  |   |   |   |   |   |   |   |   |
       +---+---+---+---+---+---+---+---+
```

The ninth address, I, must also occupy set zero.

Assuming a least-recently-used replacement policy for illustration, A is evicted.

```text
Access I

       +---+---+---+---+---+---+---+---+
Set 0  | I | B | C | D | E | F | G | H |
       +---+---+---+---+---+---+---+---+

Evicted: A
```

Now access A again.

```text
Access A

       +---+---+---+---+---+---+---+---+
Set 0  | I | A | C | D | E | F | G | H |
       +---+---+---+---+---+---+---+---+

Evicted: B
```

Then access B again.

```text
Access B

       +---+---+---+---+---+---+---+---+
Set 0  | I | A | B | D | E | F | G | H |
       +---+---+---+---+---+---+---+---+

Evicted: C
```

Repeatedly accessing these nine addresses in order results in continuous evictions under LRU.

```text
Access sequence:

A B C D E F G H I A B C D E F G H I ...
                | | | | | | | | | |
                M M M M M M M M M M

M = Cache miss
```

This phenomenon is called **cache thrashing**, and the resulting misses are called **conflict misses**.

The nine touched cache lines occupy:

```text
9 * 64 = 576 bytes
```

Yet they cannot coexist in a 32 KiB cache because they all compete for the same eight ways.

| Capacity                                                           | Value        |
| ------------------------------------------------------------------ | ------------ |
| Nominal cache capacity                                             | 32,768 bytes |
| Effective capacity available to the critical-stride access pattern | 512 bytes    |

Only 1 of 64 cache sets is usable by this access pattern.

The cache has not physically shrunk. The access pattern has made most of its capacity unusable.

**The effective cache capacity is 64 times smaller for this particular stream of addresses.**

Actual processors may use approximate LRU or other replacement policies, so the exact miss rate is hardware-dependent.

## 9. Why power-of-two strides are dangerous

Critical stride is the most extreme case, but smaller strides can also restrict the number of cache sets used.

Consider a stride of 128 bytes.

```text
Address       Cache set

0             0
128           2
256           4
384           6
512           8
...
3968          62
4096          0
```

Only even-numbered sets are visited.

Half of the cache sets remain unused by this stream.

For line-aligned strides, the number of reachable sets is:

```text
N_reachable = N_sets / gcd(N_sets, S / L)
```

Where `S` is the stride in bytes and `L` is the cache line size.

For the example 32 KiB cache:

| Stride    | Sets visited | Effective capacity |
| --------- | ------------ | ------------------ |
| 64 B      | 64           | 32 KiB             |
| 128 B     | 32           | 16 KiB             |
| 256 B     | 16           | 8 KiB              |
| 512 B     | 8            | 4 KiB              |
| 1 KiB     | 4            | 2 KiB              |
| 2 KiB     | 2            | 1 KiB              |
| **4 KiB** | **1**        | **512 B**          |
| 8 KiB     | 1            | 512 B              |
| 4160 B    | 64           | 32 KiB             |

The effective capacities represent the maximum number of bytes belonging to this access stream that the reachable sets can hold, ignoring other competing data.

Because cache set counts are commonly powers of two, power-of-two strides can produce particularly poor distributions.

## 10. A practical example: matrix traversal

Consider a two-dimensional C array:

```c
uint64_t matrix[512][512];
```

C stores multidimensional arrays in row-major order.

Each row occupies:

```text
512 * 8 = 4096 bytes
```

### Row-major traversal

```c
for (int row = 0; row < 512; row++) {
    for (int col = 0; col < 512; col++) {
        sum += matrix[row][col];
    }
}
```

```text
            Columns
       0   1   2   3   4

Row 0 [A] [B] [C] [D] [E] ---->
Row 1 [F] [G] [H] [I] [J] ---->
Row 2 [K] [L] [M] [N] [O] ---->
Row 3 [P] [Q] [R] [S] [T] ---->
```

Stride: 8 bytes.

This provides good spatial locality and makes effective use of the fetched cache lines.

### Column-major traversal

```c
for (int col = 0; col < 512; col++) {
    for (int row = 0; row < 512; row++) {
        sum += matrix[row][col];
    }
}
```

```text
            Columns
       0   1   2   3   4
       |
       v
Row 0 [A] [B] [C] [D] [E]
       |
       v
Row 1 [F] [G] [H] [I] [J]
       |
       v
Row 2 [K] [L] [M] [N] [O]
       |
       v
Row 3 [P] [Q] [R] [S] [T]
```

Stride: 4096 bytes.

For a page-aligned matrix, the first column produces:

```text
matrix[0][0] -> 0x0000 -> Set 0
matrix[1][0] -> 0x1000 -> Set 0
matrix[2][0] -> 0x2000 -> Set 0
matrix[3][0] -> 0x3000 -> Set 0
matrix[4][0] -> 0x4000 -> Set 0
```

This introduces two separate performance problems:

- **Poor spatial locality:** only eight bytes of each fetched 64-byte line are immediately consumed.
- **Cache set contention:** consecutive accesses compete for the same cache set.

By the time traversal returns to the first row to process the next column, its cache line has likely been evicted from L1.

## 11. Breaking the critical stride with padding

Consider adding eight extra elements to each row:

```c
uint64_t matrix[512][520];
```

The logical matrix still contains 512 columns. The remaining eight elements are padding.

The physical row size becomes:

```text
520 * 8 = 4160 bytes
```

Equivalently:

```text
4160 = 4096 + 64
```

The extra cache line changes the set index on every row transition.

```text
Without padding:

Row 0 --------> Set 0
Row 1 --------> Set 0
Row 2 --------> Set 0
Row 3 --------> Set 0

With padding:

Row 0 --------> Set 0
Row 1 --------> Set 1
Row 2 --------> Set 2
Row 3 --------> Set 3
```

The stride is now 65 cache lines instead of 64.

```text
gcd(65, 64) = 1
```

Consequently, all 64 sets are visited before the mapping repeats.

The memory overhead is only:

```text
(8 / 512) * 100 = 1.5625%
```

A small increase in memory consumption can significantly improve cache utilization.

Padding does not solve every locality problem, however. Changing traversal order or using cache-aware tiling may offer greater benefits.

## 12. Relationship with Linux memory pages

The 4 KiB critical stride is particularly interesting because 4 KiB is also a common Linux base page size.

Consider four pages:

```text
Virtual memory

Page 0                    Page 1
+-------------------+     +-------------------+
| Object A          |     | Object B          |
|                   |     |                   |
|                   |     |                   |
+-------------------+     +-------------------+
0x0000                    0x1000

Page 2                    Page 3
+-------------------+     +-------------------+
| Object C          |     | Object D          |
|                   |     |                   |
|                   |     |                   |
+-------------------+     +-------------------+
0x2000                    0x3000
```

Every object starts at the same offset within its respective page.

For a conventional 32 KiB, 8-way L1 cache:

```text
Virtual address

+-----------------------+--------------------------+
| Virtual page number   | Page offset              |
+-----------------------+--------------------------+
                        | Set index  | Line offset |
                        +------------+-------------+
                            6 bits       6 bits
```

The cache set index is entirely contained within the 12-bit page offset.

Address translation preserves the page offset:

```text
Virtual address
+----------------+----------------+
| Virtual page   | Offset         |
+----------------+----------------+
        |                |
        v                |
       MMU               | Unchanged
        |                |
        v                v
+----------------+----------------+
| Physical frame | Offset         |
+----------------+----------------+
```

Consequently, allocating different physical pages does not eliminate this particular L1 cache conflict.

This is relevant to **virtually indexed, physically tagged (VIPT)** L1 caches, where using page-offset bits for indexing allows cache lookup and address translation to proceed in parallel.

Potential sources of critical-stride patterns include page-aligned buffers, fixed-size memory pools, per-page metadata, packet-processing buffers and power-of-two-sized data structures.

Page alignment is not inherently problematic. The problem arises when many frequently accessed cache lines share the same cache set.

## 13. Detecting critical stride on Linux

Linux exposes cache geometry through sysfs.

```sh
cd /sys/devices/system/cpu/cpu0/cache/index0

cat type
cat size
cat coherency_line_size
cat ways_of_associativity
cat number_of_sets
```

Example output:

```text
Data
32K
64
8
64
```

The actual critical stride can then be calculated from the reported geometry, assuming conventional set indexing.

Hardware performance counters can help investigate the resulting cache behavior:

```sh
perf stat \
    -e cycles,instructions,L1-dcache-loads,L1-dcache-load-misses \
    ./benchmark
```

Useful metrics include:

| Metric                 | Purpose                                                  |
| ---------------------- | -------------------------------------------------------- |
| L1 data cache misses   | Detect excessive L1 misses                               |
| Cycles per instruction | Identify execution inefficiency                          |
| L2 cache hits          | Determine whether L1 misses are served by L2             |
| LLC misses             | Investigate traffic reaching beyond the last-level cache |
| dTLB misses            | Separate cache effects from address-translation overhead |

Performance event availability and semantics depend on the processor.

A strong controlled experiment is to compare repeated accesses to nine or more cache lines using two different strides:

```text
Experiment A: 4096-byte stride

Set distribution: 0, 0, 0, 0, 0, ...

Experiment B: 4160-byte stride

Set distribution: 0, 1, 2, 3, 4, ...
```

Both experiments should perform the same amount of useful work. A dependent pointer-chasing benchmark can help isolate access latency by reducing memory-level parallelism and predictable prefetching.

An L1 cache miss does not necessarily imply a DRAM access. The requested data may still reside in L2 or L3.

## 14. Critical stride versus other cache problems

| Problem               | Underlying cause                                               |
| --------------------- | -------------------------------------------------------------- |
| Compulsory miss       | First access to a cache line                                   |
| Capacity miss         | Working set exceeds total cache capacity                       |
| Conflict miss         | Too many cache lines map to the same set                       |
| False sharing         | Different cores modify independent data in the same cache line |
| Poor spatial locality | Nearby data is fetched but not consumed                        |

Critical stride is primarily a **cache placement problem**, rather than a total capacity problem.

## 15. Engineering lessons

Critical stride exposes an important limitation of reasoning about cache performance using capacity alone.

**A data structure can fit entirely within L1 and still perform poorly.**

Cache efficiency depends on three distinct properties:

```text
                   Cache efficiency
                           |
      +--------------------+--------------------+
      |                    |                    |
      v                    v                    v
  Capacity             Locality             Placement
      |                    |                    |
Does it fit?         Is it reused?        Is it evenly
                                          distributed?
```

High-performance software should consider all three.

Common mitigation techniques include:

- Padding data structures to break problematic strides.
- Changing traversal order.
- Using cache-aware blocking or tiling.
- Staggering hot fields across page-aligned buffers.
- Reorganizing data layouts to distribute hot cache lines across sets.
- Measuring cache conflicts before introducing memory overhead.

Cache indexing can differ between processor architectures and cache levels, particularly where physical-address hashing is involved. The 4 KiB critical stride is therefore not a universal hardware constant.

## Key takeaway

The critical stride emerges directly from the finite number of cache sets and the deterministic mapping of memory addresses to those sets.

```text
Critical stride = Cache capacity / Associativity
```

For a conventionally indexed 32 KiB, 8-way L1 cache:

```text
                32 KiB cache
                      |
                      v
         64 sets x 8 ways x 64 bytes
                      |
                      v
            4 KiB critical stride
                      |
                      v
      Repeatedly targeting the same set
                      |
                      v
    Only 512 bytes of effective capacity
                      |
                      v
Conflict misses and potential cache thrashing
```

**The amount of memory accessed is not enough to predict cache performance. The distribution of that memory across cache sets matters just as much.**
