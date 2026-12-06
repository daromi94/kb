# Receive Flow Steering

**Receive Flow Steering (RFS)** is a Linux kernel networking mechanism that steers incoming packet processing toward the CPU on which the application consuming those packets is running.

Its primary objective is to improve **CPU cache locality** between kernel-space network processing and user-space application processing.

RFS extends Receive Packet Steering (RPS). While RPS distributes packet processing across CPUs based on flow hashes, RFS additionally considers where the receiving application is executing.

## 1. The problem: CPU locality in packet processing

When a network packet arrives, several operations must occur before an application can consume its contents:

- The NIC receives the packet and transfers data into main memory using DMA.
- The kernel processes the packet through the network stack.
- The packet is associated with a socket.
- The application reads the data from that socket.

These operations do not necessarily happen on the same CPU.

Consider a four-core system:

```text
      Incoming packet
             |
             v
            NIC
             |
             v
           CPU 0
+-------------------------+
| Network driver          |
| IP processing           |
| TCP processing          |
| Socket queue            |
+-------------------------+
             |
             | Cross-core data access
             v
           CPU 3
+-------------------------+
| Application             |
| recv()                  |
| Process request         |
+-------------------------+
```

CPU 0 processes the packet, but CPU 3 runs the application.

During network processing, CPU 0 accesses or modifies several memory structures, including:

- Socket state.
- TCP connection state.
- Socket buffer metadata.
- Receive queues.
- Packet headers and potentially payload data.

When CPU 3 subsequently accesses these structures, some of the relevant cache lines may reside in CPU 0's caches.

This creates additional cache-coherence traffic, cache misses, and potentially cache-line ownership transfers.

```text
      CPU 0                             CPU 3
+---------------+                 +---------------+
| L1/L2 cache   |                 | L1/L2 cache   |
|               |                 |               |
| Socket data   |<--------------->| Socket data   |
+---------------+    Coherence    +---------------+
        |                                 |
        +----------------+----------------+
                         |
                 +---------------+
                 | Shared LLC    |
                 +---------------+
                         |
                 +---------------+
                 | Main memory   |
                 +---------------+
```

At high packet rates, these costs can become significant.

**Distributing work across CPUs is not sufficient. Where that work executes relative to its consumer also matters.**

## 2. RSS vs. RPS vs. RFS

Three mechanisms exist to distribute incoming network processing across CPUs.

### Receive Side Scaling (RSS)

RSS operates at the NIC hardware level. The NIC computes a flow hash and uses it to select a hardware receive queue.

```text
                  NIC
                   |
                   v
               Flow hash
                   |
     +-------------+-------------+
     |             |             |
     v             v             v
RX Queue 0    RX Queue 1    RX Queue 2
     |             |             |
     v             v             v
   CPU 0         CPU 1         CPU 2
```

RSS distributes packet reception across hardware queues, but has no inherent knowledge of where application threads are running.

### Receive Packet Steering (RPS)

RPS operates in software, allowing the kernel to redirect subsequent network protocol processing to another CPU.

```text
                NIC
                 |
                 v
            RX Queue 0
                 |
                 v
               CPU 0
                 |
                 v
             Flow hash
                 |
   +-------------+-------------+
   |             |             |
   v             v             v
 CPU 1         CPU 2         CPU 3
   |             |             |
   v             v             v
Backlog       Backlog       Backlog
```

RPS distributes protocol-processing work independently of the number of hardware receive queues.

However, its CPU selection is still hash-based.

### Receive Flow Steering (RFS)

RFS introduces application awareness into the CPU-selection mechanism.

```text
           NIC
            |
            v
       RX Queue 0
            |
            v
          CPU 0
            |
            v
       Flow lookup
            |
Where is the application
  consuming this flow?
            |
            v
          CPU 3
 +---------------------+
 | TCP/IP stack        |
 | Socket              |
 | Application         |
 +---------------------+
```

RFS attempts to colocate network protocol processing and application processing.

| Mechanism       | Operates in         | CPU selection        | Primary objective                    |
| --------------- | ------------------- | -------------------- | ------------------------------------ |
| RSS             | Hardware            | Flow hash            | Hardware parallelism                 |
| RPS             | Software            | Flow hash            | Distribute processing                |
| RFS             | Software            | Application locality | Cache efficiency                     |
| Accelerated RFS | Hardware + software | Application locality | Cache efficiency with fewer handoffs |

## 3. How does RFS know where the application is running?

RFS uses feedback from socket operations.

When an application performs certain socket operations, such as `recvmsg()` or `sendmsg()`, the kernel records the CPU executing the operation alongside information derived from the socket's flow hash.

For example, consider a TCP connection:

```text
Source IP:        10.0.0.5
Source port:      52341
Destination IP:   10.0.0.10
Destination port: 8080
```

The connection is associated with a flow hash.

Suppose the receiving application executes on CPU 3.

```text
            CPU 3
+---------------------------+
| Application thread        |
|                           |
| recvmsg(socket)           |
+---------------------------+
              |
              v
       Record flow CPU
              |
              v
+---------------------------+
| Flow hash -> CPU 3        |
+---------------------------+
```

When another packet belonging to this flow arrives, the networking stack consults the recorded information and attempts to steer its processing toward CPU 3.

This creates a **feedback-driven placement mechanism**.

```text
+---------------------------+
| Application execution     |
+---------------------------+
              |
              v
     Record CPU location
              |
              v
+---------------------------+
| Flow lookup table         |
+---------------------------+
              |
              v
         Select CPU
              |
              v
+---------------------------+
| Packet processing         |
+---------------------------+
```

The application does not need to explicitly communicate its CPU affinity to the networking stack.

## 4. Internal data structures

RFS maintains two principal flow tables. Their separation is essential to understanding how RFS works.

### Global socket flow table

`rps_sock_flow_table`

Records the **desired CPU** for a flow, based on recent application activity.

```text
Global socket flow table

+--------+-------------+
| Flow   | Desired CPU |
+--------+-------------+
| Flow A | CPU 3       |
| Flow B | CPU 1       |
| Flow C | CPU 7       |
| Flow D | CPU 3       |
+--------+-------------+
```

### Per-receive-queue flow table

`rps_dev_flow_table`

Records the **current CPU** handling the flow's kernel-side packet processing, along with a queue-position counter.

```text
RX Queue 0 flow table

+--------+-------------+------------+
| Flow   | Current CPU | Last qtail |
+--------+-------------+------------+
| Flow A | CPU 3       | 1058       |
| Flow B | CPU 1       | 2041       |
| Flow C | CPU 5       | 873        |
+--------+-------------+------------+
```

These tables are hash-indexed, bounded data structures rather than exact, unlimited maps of connections.

The distinction is important:

- **Desired CPU:** where packet processing should move.
- **Current CPU:** where packets are currently being directed.

The two values may temporarily differ.

## 5. What happens when an application migrates?

The Linux scheduler may migrate an application thread between CPUs.

Suppose an application initially executes on CPU 2.

```text
         Flow A
            |
            v
          CPU 2
+-----------------------+
| Network processing    |
| Application thread    |
+-----------------------+
```

The scheduler subsequently migrates the application to CPU 5.

```text
          CPU 2                       CPU 5
+-----------------------+   +-----------------------+
| Network processing    |   | Application thread    |
+-----------------------+   +-----------------------+
            |                           ^
            +---------------------------+
```

After a relevant socket operation on CPU 5, RFS learns the new location.

```text
Desired CPU = 5
Current CPU = 2
```

However, immediately redirecting packets to CPU 5 introduces a correctness problem.

### Packet reordering

Suppose CPU 2 still has outstanding packets in its backlog.

```text
CPU 2 backlog

   Head                  Tail
     |                     |
     v                     v
+----------+----------+----------+
| Packet 1 | Packet 2 | Packet 3 |
+----------+----------+----------+
```

A new packet arrives and is immediately redirected to CPU 5.

```text
     CPU 2                      CPU 5

 +----------+               +----------+
 | Packet 1 |               | Packet 4 |
 | Packet 2 |               +----------+
 | Packet 3 |                     |
 +----------+                     v
       |                   Processed first
       v
Processed later
```

Packet 4 could enter the protocol stack before packets 1, 2 and 3.

This creates artificial packet reordering inside the host, even if packets arrived from the network in order.

### The solution: deferred migration

**RFS delays changing the flow's destination CPU until the previous CPU has processed the earlier packets queued through that flow-table entry.**

Each CPU backlog maintains progress counters.

```text
CPU 2 backlog

Processed position: 100
Last enqueue for Flow A: 103

+------------+------------+------------+
| Packet 101 | Packet 102 | Packet 103 |
+------------+------------+------------+
```

RFS records the queue position corresponding to the most recently enqueued packet.

Conceptually, migration becomes safe when:

```text
queue_head >= recorded_last_tail
```

Initially:

```text
Queue head = 100
Last tail  = 103

Migration not allowed.
```

After processing the outstanding packets:

```text
Queue head = 103
Last tail  = 103

Migration allowed.
```

Subsequent packets can be redirected to CPU 5. The entire old backlog does not need to become empty; it only needs to progress past the recorded position.

This logic is implemented in the kernel's `get_rps_cpu()` path. An unset or offline current CPU also permits reassignment.

**RFS prioritizes preserving packet ordering over immediately improving locality.**

## 6. Where RFS operates in the receive path

RFS does not ordinarily change which hardware receive queue receives a packet.

It operates after the NIC and driver have already performed some receive-side work.

```text
         Network
            |
            v
+-----------------------+
| NIC                   |
+-----------------------+
            |
      RSS selection
            |
            v
+-----------------------+
| RX ring               |
+-----------------------+
            |
            v
+-----------------------+
| CPU 0                 |
| IRQ / NAPI            |
| Driver                |
| GRO                   |
+-----------------------+
            |
      get_rps_cpu()
            |
       RFS lookup
            |
            v
+-----------------------+
| CPU 3 backlog         |
+-----------------------+
            |
            v
+-----------------------+
| NET_RX_SOFTIRQ        |
| IP processing         |
| TCP processing        |
+-----------------------+
            |
            v
+-----------------------+
| Socket queue          |
+-----------------------+
            |
            v
+-----------------------+
| Application           |
| CPU 3                 |
+-----------------------+
```

The cross-CPU handoff involves enqueueing an `sk_buff` onto the destination CPU's backlog and potentially notifying that CPU through an interprocessor interrupt (IPI).

**The packet payload does not need to be copied into a new buffer solely because of steering.**

Nevertheless, this handoff has a cost.

## 7. Accelerated Receive Flow Steering (aRFS)

Ordinary RFS has an architectural limitation: a packet may first arrive on a CPU that is different from the desired CPU.

```text
Software RFS

NIC
 |
 v
RX Queue 0
 |
 v
CPU 0
 |
 | Software handoff
 | Backlog enqueue
 | Potential IPI
 v
CPU 3
 |
 v
Application
```

**Accelerated RFS pushes the steering decision into the NIC.**

The kernel communicates the desired hardware receive queue to the driver through the `ndo_rx_flow_steer` callback. A supported NIC can install a flow-specific hardware filter.

```text
Accelerated RFS

NIC
 |
 | Hardware flow filter
 v
RX Queue 3
 |
 v
CPU 3
 |
 +-- Driver
 +-- NAPI
 +-- TCP/IP processing
 +-- Application
```

The target hardware queue is selected using CPU and receive-queue affinity information. It may correspond to the same CPU as the application or a nearby CPU in the cache topology.

This can eliminate the software handoff for subsequent packets.

Accelerated RFS requires compatible NIC hardware, driver support, kernel support, and enabled hardware filtering.

## 8. Performance implications

### Improved cache locality

Socket and protocol state are more likely to remain in caches close to the application.

### Reduced cache-coherence traffic

Fewer cache-line ownership transfers may be required between CPUs processing the same connection.

### Reduced effective memory-access latency

Repeated accesses to hot connection state are more likely to be served by CPU caches rather than more distant caches or main memory.

### Improved CPU efficiency

Reducing memory stalls and coherence overhead can lower the number of CPU cycles consumed per packet or request.

This can translate into:

- Higher packets per second.
- Higher application throughput.
- Lower CPU utilization for equivalent workloads.
- Lower request latency.
- More predictable tail latency.

These are potential improvements, not guaranteed outcomes.

## 9. Trade-offs and limitations

RFS is a locality optimization, not a universal performance optimization.

| Trade-off                 | Explanation                                                                           |
| ------------------------- | ------------------------------------------------------------------------------------- |
| Interprocessor interrupts | Redirecting work introduces cross-CPU notification overhead.                          |
| Queueing overhead         | Packets may encounter an additional software backlog.                                 |
| Load imbalance            | CPU selection follows application locality rather than available processing capacity. |
| CPU contention            | Network softirqs compete with application threads for execution time.                 |
| Flow-table collisions     | Multiple flows may compete for the same hash-table entries.                           |
| Thread migration          | Frequent migration reduces the stability of cache locality.                           |
| NUMA effects              | Steering execution does not necessarily relocate packet buffers to local NUMA memory. |

Consider a heavily utilized application worker.

```text
              CPU 3
+-------------------------------+
| Application processing        |
| TCP/IP processing             |
| Softirq processing            |
| Backlog draining              |
+-------------------------------+
                |
                v
         CPU saturation
                |
                v
         Queueing delay
```

Colocating network and application processing can overload a CPU even when other CPUs have spare capacity.

This exposes a fundamental tension:

```text
Load balancing
^
|
|
|
+--------------------> Cache locality
```

The placement that maximizes locality is not necessarily the placement that maximizes throughput or minimizes tail latency.

For applications that already use carefully configured RSS, IRQ affinity, CPU pinning and per-core workers, software RFS may provide little benefit or even introduce unnecessary overhead.

## 10. Engineering lessons

RFS illustrates several principles applicable beyond Linux networking.

**Consumer-aware scheduling.** Work placement should account for where its results will be consumed, rather than exclusively distributing work uniformly.

**Data locality as a scheduling input.** CPUs are not interchangeable from a performance perspective, even when they have identical computational capacity.

**Safe state migration.** Moving work between execution contexts requires accounting for outstanding operations and ordering constraints.

**Feedback-driven optimization.** Runtime observations can produce better placement decisions than static hashing alone.

**Hardware-software co-design.** Accelerated RFS demonstrates how software can determine an appropriate placement policy while hardware implements it efficiently.

## Summary

```text
RSS:
    Distribute packets across hardware queues.

RPS:
    Distribute protocol processing across CPUs.

RFS:
    Move protocol processing toward the consumer.

Accelerated RFS:
    Move packet reception toward the consumer
    using hardware steering.
```

The fundamental insight behind RFS is that **the cost of processing work depends not only on how much computation is performed, but also on where that computation takes place relative to the data and its consumer.**
