# QuePaxa

QuePaxa is a distributed consensus algorithm designed to combine two properties that have traditionally been difficult to reconcile:

- The performance and communication efficiency of leader-based consensus algorithms such as Raft and Multi-Paxos.
- The resilience of randomized asynchronous consensus algorithms under unpredictable network conditions.

Published at SOSP in 2023, QuePaxa was subsequently selected by Cloudflare as the consensus algorithm behind Meerkat, its experimental global consensus service.

The fundamental architectural idea is:

**Leadership should be a performance optimization, not a prerequisite for progress.**

In Raft, when leadership becomes unavailable, the system must restore leadership before it can resume committing new entries. In QuePaxa, other replicas can continue driving consensus without first replacing the leader.

This changes the failure model from service interruption toward graceful performance degradation.

## 1. The fundamental problem with leader-based consensus

Consider a replicated state machine consisting of five replicas.

Every replica needs to agree on the same sequence of operations:

```text
Replica A: [SET x=10] [SET y=20] [SET x=30]
Replica B: [SET x=10] [SET y=20] [SET x=30]
Replica C: [SET x=10] [SET y=20] [SET x=30]
Replica D: [SET x=10] [SET y=20] [SET x=30]
Replica E: [SET x=10] [SET y=20] [SET x=30]
```

The challenge is establishing this ordering despite concurrent requests, machine failures, network partitions, and unpredictable message delivery.

Raft and Multi-Paxos simplify this problem by centralizing the responsibility for proposing values.

```text
         Clients
            |
            v
      +-----------+
      | Leader A  |
      +-----------+
            |
+-------+---+---+-------+
|       |       |       |
v       v       v       v
B       C       D       E
```

The leader establishes ordering. Other replicas participate in replication and quorum formation.

Under normal conditions, this architecture is extremely efficient:

- Proposers do not compete.
- Ordering is centralized.
- Communication grows linearly with the number of replicas.
- Consensus can be reached in one replication round trip with an established leader.

However, the leader introduces a **logical availability dependency**.

Even when four out of five replicas are healthy, they cannot immediately resume normal operation if the leader disappears.

```text
+-----------+
| Leader A  |  FAILED
+-----------+
      X

B    C    D    E
OK   OK   OK   OK

Healthy majority: YES
Active leader:    NO
Commit progress:   HALTED
```

The system possesses sufficient physical resources to reach consensus, but its coordination protocol temporarily prevents it from doing so.

That is the dependency QuePaxa attempts to remove.

## 2. Destructive interference

Why not simply allow every replica to propose concurrently?

Traditional Paxos illustrates the difficulty.

In simplified form, Paxos has two stages:

```text
Phase 1: Prepare
    Establish a ballot with a quorum.

Phase 2: Accept
    Ask a quorum to accept a value.
```

Every ballot has an ordered identifier. An acceptor that promises to respect a higher ballot cannot subsequently accept a lower one.

Consider two concurrent proposers:

```text
Proposer A                 Acceptors                   Proposer B
Ballot 10                                              Ballot 11

    |                          |                           |
    |------ Prepare(10) ------>|                           |
    |                          |<------ Prepare(11) -------|
    |------- Accept(10) ------>|                           |
    |<--- Rejected: promised ballot 11                     |
```

Proposer A starts another attempt with a higher ballot.

```text
Time      Proposer A       Proposer B
---------------------------------------
t0       Ballot 10
t1                        Ballot 11
t2       Ballot 12
t3                        Ballot 13
t4       Ballot 14
t5                        Ballot 15
```

Each proposer can invalidate the other's ongoing attempt.

**The system remains safe, but progress may stop.**

This is called **destructive interference**: concurrent participants undermine one another's attempts to complete an operation.

Leadership solves this problem by suppressing competing proposers. But it does not fundamentally eliminate interference; it can reappear during leadership recovery.

```text
Leader failure
      |
      v
Multiple candidates <-----+
      |                   |
      v                   |
Competing elections       |
      |                   |
      v                   |
No stable leader          |
      |                   |
      v                   |
New election attempts ----+
```

Under sufficiently adverse conditions, repeated elections can prolong an outage even after the original triggering event has disappeared.

This is a possible form of **metastable failure**.

## 3. The problem with failure detection

A distributed process cannot directly observe whether another process has crashed.

It can only observe messages.

```text
Replica A                     Replica B
    |                             |
    |---------- Request --------->|
    |                             |
    |          No response        |
    |                             |
    ?                             ?
```

Several explanations are possible:

```text
B has crashed.
B is experiencing CPU starvation.
B is overloaded.
B is experiencing a long GC pause.
A network switch is congested.
Packets have been dropped.
The response is simply delayed.
```

**From the perspective of replica A, these situations can be indistinguishable.**

Traditional leader-based consensus uses timeouts to turn this uncertainty into a decision.

```text
No heartbeat for T milliseconds
               |
               v
     Suspect leader failure
               |
               v
         Start election
```

This creates a fundamental tuning trade-off.

| Short election timeout                    | Long election timeout                    |
| ----------------------------------------- | ---------------------------------------- |
| Faster failure detection                  | Slower failure detection                 |
| More false suspicions                     | Fewer false suspicions                   |
| Greater risk of election churn            | Greater stability                        |
| Potentially unstable under latency spikes | Longer interruption after a real failure |

This is particularly problematic in geographically distributed systems, where latency distributions can change substantially over time.

The architectural question behind QuePaxa is not:

_How can failure detection become more accurate?_

It is:

**Can consensus continue without requiring failure detection at all?**

## 4. QuePaxa's fundamental design

QuePaxa replaces exclusive leadership with **cooperative proposal convergence**.

Every replica can participate in driving consensus. **One replica is designated as the preferred proposer, but it does not have exclusive authority.**

```text
Raft / Multi-Paxos

                     Leader
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
        R1             R2             R3

QuePaxa

    Preferred
     proposer       Proposer       Proposer
        A              B              C
        |              |              |
        +--------------+--------------+
                       |
                       v
                Recorder quorum
```

QuePaxa introduces two logical roles:

| Role     | Responsibility                                    |
| -------- | ------------------------------------------------- |
| Proposer | Introduces values and drives consensus forward.   |
| Recorder | Stores and aggregates proposal information.       |
| Leader   | A designated proposer eligible for the fast path. |

A physical replica can implement both proposer and recorder roles.

Instead of trying to obtain exclusive ownership of the consensus process, proposers exchange information indirectly through recorders and progressively converge toward a common value.

This is the transition from **destructive interference to constructive interference**.

## 5. Proposals and priorities

A QuePaxa proposal logically contains three components:

```text
Proposal
+----------------+----------------+----------------+
| Priority       | Proposer ID    | Value          |
+----------------+----------------+----------------+
```

For example:

```text
Proposer A: (priority=81, value=X)
Proposer B: (priority=24, value=Y)
Proposer C: (priority=56, value=Z)
```

Proposers generally generate random priorities. The proposer ID helps resolve priority ties.

**When a proposer discovers a higher-priority proposal through the protocol, it can adopt that proposal rather than continuing to defend its original value.**

```text
Before convergence:

A: X, priority 81
B: Y, priority 24
C: Z, priority 56

After exchanging information:

A: X, priority 81
B: X, priority 81
C: X, priority 81
```

This is fundamentally different from Paxos ballot competition.

```text
Paxos:

      Discover higher ballot
                |
                v
   Current attempt is preempted
                |
                v
 Potentially start another ballot

QuePaxa:

Discover higher-priority proposal
                |
                v
          Adopt proposal
                |
                v
    Continue driving consensus
```

A proposer that abandons its original value does not necessarily abandon its work. It becomes another participant helping the system establish agreement.

**The priorities alone are not sufficient to guarantee safety.** That requires the quorum-based protocol surrounding them.

## 6. How the QuePaxa protocol works

QuePaxa operates through rounds, each containing four phases.

Each phase involves communication between proposers and a majority of recorders.

```text
+------------------------+
| Phase 0                |
| Propose and adopt      |------> DECIDE (fast path)
+------------------------+
            |
            v
+------------------------+
| Phase 1                |
| Spread                 |
+------------------------+
            |
            v
+------------------------+
| Phase 2                |
| Check and decide       |------> DECIDE
+------------------------+
            |
            v
+------------------------+
| Phase 3                |
| Carry forward          |
+------------------------+
            |
            v
        Next round
```

The protocol has three possible execution costs:

| Execution path              | Consensus communication cost |
| --------------------------- | ---------------------------- |
| Successful leader fast path | 1 RTT                        |
| Successful ordinary path    | 3 RTTs                       |
| Unsuccessful round          | 4 RTTs before the next round |

RTT refers to a proposer-to-recorder-quorum round trip, not total end-to-end client latency.

### 6.1. Phase 0: propose and adopt

Consider three recorders:

```text
Recorders: R1, R2, R3
Quorum:    2
```

Two proposers introduce different values.

```text
Proposer A: X, priority 80
Proposer B: Y, priority 30
```

Network scheduling determines which proposals arrive first at each recorder.

```text
                      First proposal received
Proposer A --+------> R1: X(80)
             +------> R2: X(80)

Proposer B ---------> R3: Y(30)
```

Recorders preserve the first proposal they observe for this phase and return that information.

Suppose proposer B receives responses from R2 and R3.

```text
R2 returns X(80)
R3 returns Y(30)

max(X(80), Y(30)) = X(80)
```

Proposer B adopts X.

```text
Before:         After:

A: X(80)        A: X(80)
B: Y(30)        B: X(80)
```

Both proposers can now help establish agreement on X.

However, different proposers may observe different quorums, meaning that convergence is not necessarily complete after this phase.

### 6.2. Phase 1: spread

Proposers disseminate their adopted candidates to recorders.

Suppose network delays prevented complete convergence in Phase 0.

```text
Proposer A: X(80)
Proposer B: Y(30)
```

During dissemination, recorders aggregate the highest-priority proposal observed.

```text
Recorder      Received proposals      Maximum
--------      ------------------      -------
R1            X(80)                   X(80)
R2            X(80), Y(30)            X(80)
R3            Y(30)                   Y(30)
```

X has now been disseminated to a majority.

**Any subsequent majority must intersect the recorders that observed X.**

```text
Majority supporting X:

    {R1, R2}

Possible subsequent majorities:

    {R1, R2}  -> intersects
    {R1, R3}  -> intersects
    {R2, R3}  -> intersects
```

The purpose of this phase is to make information about adopted proposals discoverable by other participants.

### 6.3. Phase 2: check and decide

Each proposer communicates with a quorum again, learning the maximum proposal recorded during Phase 1 while also spreading its current candidate.

Suppose A receives:

```text
R1: X(80)
R2: X(80)

A's candidate:       X(80)
Highest observed:    X(80)

Result:              DECIDE X
```

Meanwhile, B receives:

```text
R2: X(80)
R3: Y(30)

B's candidate:       Y(30)
Highest observed:    X(80)

Result:              CANNOT DECIDE Y
```

A has obtained the necessary evidence to establish a decision. B has discovered evidence that prevents an incompatible decision.

Importantly, B does not need to force A to relinquish any authority. It can continue participating.

### 6.4. Phase 3: carry forward

Proposers that have not decided gather the information disseminated during Phase 2.

```text
Proposer B:

Previous candidate: Y(30)
Best gathered:      X(80)
Next candidate:     X
```

**If another proposer has already decided X, the protocol ensures that participants moving into the next round preserve X.**

Otherwise, the accumulated information helps future rounds converge.

```text
Round 1:

A proposes X
B proposes Y
C proposes Z

      |
      v

Round 2:

A proposes X
B proposes X
C proposes Y

      |
      v

Round 3:

A proposes X
B proposes X
C proposes X
```

These examples simplify the original protocol, which also maintains logical step numbers, prior-step aggregates, per-recorder randomized priorities, and catch-up rules for lagging proposers.

Those details are necessary for implementing the algorithm correctly.

## 7. The leader fast path

Running three network round trips for every operation would make QuePaxa unattractive compared with Raft.

QuePaxa therefore gives a designated leader a special advantage during the first round of each consensus slot.

The leader receives a reserved maximum priority, H.

```text
Leader A:   X, priority H
Proposer B: Y, priority 30
Proposer C: Z, priority 56
```

No ordinary proposer can generate a priority equal to or greater than H.

Suppose the leader reaches two of the three recorders first.

```text
Leader A   --+----> R1: X(H)
             +----> R2: X(H)
Proposer B -------> R3: Y(30)

Quorum responses to Leader A:
R1: X(H)
R2: X(H)

DECIDE X
```

Why is this safe?

Every other majority must intersect the majority containing the leader's first-arrival proposal. Consequently, the highest-priority proposal is guaranteed to be encountered by other proposers completing Phase 0.

They must adopt it.

The leader can therefore decide after just one round trip.

```text
Leader                  Recorder quorum
  |                        |
  |------- Propose ------->|
  |                        |
  |<------- Reply ---------|
  |                        |
DECIDE
```

The unusual property is that the leader achieves this efficiency through proposal priority rather than exclusive permission to propose.

### What happens if the fast path fails?

Suppose another proposer reaches a majority first.

```text
R1: X(H)
R2: Y(30)
R3: Y(30)
```

The leader cannot use the fast path.

Instead of initiating an election, the system continues with the ordinary consensus phases.

```text
Fast path unsuccessful
          |
          v
        Spread
          |
          v
   Check and decide
          |
          v
Continue if necessary
```

After the first round, subsequent rounds no longer give any proposer the reserved leader priority.

The randomized asynchronous protocol takes over.

**Leadership accelerates agreement but is not required to establish it.**

## 8. Hedging instead of failure detection

This is arguably the most important engineering innovation in QuePaxa.

Allowing every proposer to participate immediately would introduce unnecessary computation, network traffic, and contention for the fast path.

QuePaxa addresses this through **hedged execution**.

**Hedging schedules redundant work at staggered intervals rather than waiting for definitive evidence that the original attempt has failed.**

Consider the following illustrative schedule:

```text
Proposer     Activation delay
----------   ----------------
A (leader)       0 ms
B               20 ms
C               40 ms
D               60 ms
E               80 ms
```

Each subsequent proposer activates if sufficient progress has not already been observed.

### When the leader is fast

```text
Time ------------------------------------>

A: [Propose==========Decide]
B: .................... Cancel activation
C: ................................ Cancel
```

Most work is performed by A.

### When the leader is slow

```text
Time ------------------------------------>

A: [Propose.........................]
B:      [Propose======Spread======Decide]
C:           [Propose======Adopt....]
```

Other proposers begin helping without requiring A to stop.

### When the leader crashes

```text
Time ------------------------------------>

A: [X CRASH]
B:      [Propose======Spread======Decide]
C:           [Propose======Adopt....]
```

No election is required before B can participate.

### Election timeout versus hedging delay

Although both mechanisms involve timers, their semantics are fundamentally different.

| Election timeout                           | Hedging delay                                                    |
| ------------------------------------------ | ---------------------------------------------------------------- |
| Suspects an existing leader has failed.    | Activates redundant work.                                        |
| Initiates a leadership transition.         | Preserves ongoing work.                                          |
| Can invalidate previous leadership.        | Allows proposers to cooperate.                                   |
| False triggers may disrupt progress.       | Early triggers primarily increase work and fast-path contention. |
| Essential to conventional leader recovery. | Primarily an efficiency parameter.                               |

Cloudflare's implementation moves the hedging delay to clients to avoid transmitting redundant requests unnecessarily. The research implementation schedules delayed proposer activation at the replicas.

### The latency advantage

Assume a simplified WAN deployment:

```text
Quorum RTT:             100 ms
Raft election timeout:  800 ms
QuePaxa hedge delay:     20 ms
```

An illustrative recovery budget would be:

```text
Raft:

Failure detection        800 ms
Election                 100 ms
Replication              100 ms
                       --------
Total                  1,000 ms

QuePaxa:

Hedge activation          20 ms
Three consensus RTTs     300 ms
                       --------
Total                    320 ms
```

These are hypothetical calculations, not benchmark measurements. Actual recovery depends on failure timing, quorum latency, contention, and the number of consensus rounds.

The essential difference is that QuePaxa does not need to spend hundreds of milliseconds establishing that recovery should begin.

## 9. Randomization and the FLP impossibility theorem

The FLP impossibility theorem establishes that no deterministic consensus algorithm can guarantee termination in a fully asynchronous system where even one process may crash.

Three major properties are involved:

| Property    | Meaning                                                              |
| ----------- | -------------------------------------------------------------------- |
| Agreement   | Participants cannot decide conflicting values.                       |
| Validity    | A decided value must satisfy the protocol's proposal validity rules. |
| Termination | Correct participants eventually decide.                              |

Traditional Raft and Multi-Paxos preserve safety during asynchronous conditions but require suitable eventual timing conditions for guaranteed progress.

QuePaxa takes a different approach: randomization.

Consider a deterministic protocol facing an adversarial message scheduler.

```text
Round 1: Deliver messages to prevent agreement.
Round 2: Deliver messages to prevent agreement.
Round 3: Deliver messages to prevent agreement.
Round 4: Deliver messages to prevent agreement.
```

Random priorities introduce uncertainty that the network scheduler cannot fully exploit under QuePaxa's assumed adversary model.

The paper's leaderless consensus analysis establishes a per-round success probability of at least one-half in its idealized priority model.

The probability of still not deciding after `k` such rounds is consequently bounded by:

```text
P(undecided after k rounds) <= (1/2)^k
```

| Round | Upper bound on probability of remaining undecided |
| ----- | ------------------------------------------------- |
| 1     | 50.00%                                            |
| 2     | 25.00%                                            |
| 3     | 12.50%                                            |
| 4     | 6.25%                                             |
| 5     | 3.13%                                             |
| 8     | 0.39%                                             |
| 10    | 0.10%                                             |

Theoretical bound for randomized leaderless rounds, not measured latency or production performance.

**Eventually, termination occurs with probability 1 under the protocol's assumptions.**

Important distinctions:

- Safety is not probabilistic.
- Termination is probabilistic.
- There is no fixed wall-clock deadline for consensus.
- A live and communicating majority is still required.
- The liveness proof assumes a network adversary that cannot schedule messages based on knowledge of private random priorities.

QuePaxa does not violate FLP. It changes the deterministic assumption behind the impossibility result.

## 10. Separating correctness from optimization

Traditional leader-based consensus couples two responsibilities:

```text
Leadership
    |
    +-- Coordination of progress
    |
    +-- Performance optimization
```

A poorly positioned leader may remain operational but deliver terrible performance.

For example:

```text
Replica      CPU utilization     Network conditions
---------------------------------------------------
A (leader)        95%            Congested
B                 30%            Healthy
C                 25%            Healthy
```

A might still send heartbeats frequently enough to retain leadership.

The cluster remains available, but its performance is constrained by a poor coordinator.

QuePaxa separates these responsibilities.

```text
+-------------------------------------+
| Performance optimization            |
|                                     |
| Leader selection                    |
| Hedging schedule                    |
| Fast-path success rate              |
+-------------------------------------+
                   |
                   v
+-------------------------------------+
| Consensus mechanism                 |
|                                     |
| Randomized convergence              |
| Quorum intersection                 |
| Proposal dissemination              |
+-------------------------------------+
```

This makes leader selection an optimization problem.

The original research uses an exploration/exploitation strategy inspired by **multi-armed bandit algorithms**.

```text
Explore:

    Test leader A -> 90 ms
    Test leader B -> 40 ms
    Test leader C -> 65 ms

Exploit:

    Prefer leader B

If the current leader falls behind the next candidate:

    Explore alternatives again
```

Instead of waiting for a leader to become sufficiently unhealthy to trigger recovery, the system can proactively select a better-performing leader.

This is particularly valuable in environments where performance changes continuously because of workload skew, network congestion, CPU contention, or infrastructure degradation.

## 11. Engineering trade-offs

QuePaxa does not eliminate the cost of consensus. It redistributes that cost.

### 11.1. Communication amplification

Let:

- `n` be the number of recorders.
- `p` be the number of active proposers.

If one proposer communicates with all recorders:

```text
O(n)
```

If multiple proposers communicate with all recorders:

```text
O(p * n)
```

If every replica is actively proposing:

```text
O(n^2)
```

This is the per-phase communication complexity, excluding client traffic and other replication work.

```text
One active proposer:

A --+----> R1
    +----> R2
    +----> R3

Three active proposers:

A -------> R1, R2, R3
B -------> R1, R2, R3
C -------> R1, R2, R3
```

**QuePaxa trades additional network and processing work during adverse conditions for continued progress.**

Hedging exists primarily to control this amplification.

### 11.2. Hedging sensitivity

An aggressive hedging delay activates backup proposers earlier, but potentially interferes with fast-path efficiency.

A conservative hedging delay reduces redundant work but takes longer to compensate for slow proposers.

| Property                       | Short hedge | Long hedge |
| ------------------------------ | ----------- | ---------- |
| Response to slow leader        | Faster      | Slower     |
| Redundant requests             | More        | Fewer      |
| CPU consumption                | Higher      | Lower      |
| Bandwidth consumption          | Higher      | Lower      |
| Leader fast-path opportunities | Fewer       | More       |

Unlike election timeouts, an overly aggressive hedge does not inherently create an endless sequence of leadership transitions.

Nevertheless, it can overload a real implementation if redundant work consumes too many resources.

### 11.3. Latency variability

The protocol can decide after different numbers of network round trips.

```text
Fast path:

[ RTT ] DONE

Ordinary path:

[ RTT ][ RTT ][ RTT ] DONE

Additional round:

[ RTT ][ RTT ][ RTT ][ RTT ]
[ RTT ][ RTT ][ RTT ] DONE
```

Under stable conditions, latency should be dominated by the fast path.

Under adverse conditions, more requests take the slower paths.

An important operational consequence is that the latency distribution may become multimodal, with clusters around different round-trip counts.

This makes p99 and p99.9 latency particularly important metrics.

### 11.4. Overload amplification

Consider a system operating near saturation:

```text
Leader becomes slow
         |
         v
More hedged proposals <--------------+
         |                           |
         v                           |
Higher CPU and network utilization   |
         |                           |
         v                           |
Longer queueing delays --------------+
```

This is a potential positive-feedback loop at the resource-management level.

QuePaxa prevents protocol-level destructive interference, but it cannot eliminate resource contention.

A production implementation still benefits from admission control, bounded queues, controlled hedging budgets, load shedding, and sufficient capacity headroom.

### 11.5. Implementation complexity

QuePaxa introduces additional protocol state and correctness considerations involving phase advancement, proposal adoption, asynchronous catch-up, randomized termination, fast-path eligibility, and durable state.

Raft has a considerable advantage in ecosystem maturity, operational experience, tooling, and implementation availability.

Cloudflare is extending the original crash-stop protocol to support crash recovery, accompanied by formal verification, simulation, and fault-injection testing.

## 12. What happens during a network partition?

**QuePaxa still requires a quorum.**

Consider five replicas partitioned into two groups.

```text
Partition A             Partition B

+---------+             +---------+
| R1      |             | R4      |
| R2      |      X      | R5      |
| R3      |             |         |
+---------+             +---------+

Majority: YES           Majority: NO
Progress: YES*          Progress: NO

* Progress requires a communicating majority.
```

Suppose R4 was previously the designated leader.

Partition A does not contain the preferred proposer, but it contains enough replicas to establish consensus.

It can continue through the asynchronous protocol without electing a replacement first.

Partition B cannot make decisions because it lacks a majority.

If no communicating majority exists, neither side can make progress.

QuePaxa does not circumvent CAP or quorum requirements.

It removes an additional availability dependency that exists even when a sufficient quorum is available.

## 13. QuePaxa vs. Raft vs. Multi-Paxos

| Characteristic                                | Raft                                      | Multi-Paxos                 | QuePaxa                                |
| --------------------------------------------- | ----------------------------------------- | --------------------------- | -------------------------------------- |
| Stable leader required for efficient progress | Yes                                       | Yes                         | No, but preferred                      |
| Concurrent active proposers                   | Normally restricted                       | Can interfere               | Cooperative                            |
| Normal consensus path                         | 1 RTT                                     | 1 RTT                       | 1 RTT                                  |
| Leader failure                                | Election                                  | Leadership establishment    | Ordinary consensus path                |
| Timing assumptions for liveness               | Partial synchrony                         | Typically partial synchrony | Asynchrony with randomized termination |
| Aggressive timer configuration                | Election instability                      | Leadership instability      | Redundant work                         |
| Normal communication complexity               | `O(n)`                                    | `O(n)`                      | `O(n)`                                 |
| Concurrent proposer communication             | Typically `O(n)` during stable leadership | Variable                    | Up to `O(n^2)` per phase               |
| Minority partition can decide                 | No                                        | No                          | No                                     |
| Production maturity                           | High                                      | High                        | Limited                                |

QuePaxa's distinguishing characteristic is not simply that it supports multiple proposers. Other consensus protocols also support concurrent proposals.

Its distinguishing characteristic is the combination of cooperative concurrent proposers, randomized asynchronous progress, optional leadership, and a one-RTT fast path.

## 14. When does QuePaxa make sense?

QuePaxa is particularly attractive for geographically distributed systems where network behavior is difficult to predict and leadership interruptions are expensive.

Examples include global metadata services, distributed control planes, coordination services, globally replicated databases, and infrastructure spanning unreliable network paths.

Raft remains an attractive choice for conventional regional clusters where network conditions are stable, failover times are acceptable, and implementation maturity is a major consideration.

The decision comes down to the relative cost of two failure modes:

```text
Raft:

    Temporary loss of progress
               vs.
    Simpler steady-state coordination

QuePaxa:

    Additional work during degradation
               vs.
    Continued consensus progress
```

## 15. Fundamental engineering lessons

### Make optimization mechanisms optional

**A fast path should accelerate the system rather than determine whether the system can function.**

```text
Fast path available?
         |
         v
   +-----+-----+
   |           |
   v           v
  YES          NO
   |           |
   v           v
  Fast        Slow
   |           |
   +-----+-----+
         |
         v
      Progress
```

This is closely related to the architectural principle of static stability: the loss of an optimization or coordination mechanism should not unnecessarily destroy existing functionality.

### Prefer cooperation over competition

Instead of building increasingly sophisticated mechanisms to suppress competing participants, redesign their interactions so that concurrent work contributes toward a shared result.

### Replace reactive recovery with proactive redundancy

When independent attempts can coexist safely, starting redundant work can be more effective than first trying to establish whether something has failed.

### Separate performance assumptions from correctness assumptions

Stable networks, fast processors, and well-positioned leaders are desirable. Where possible, they should determine how efficiently a system works rather than whether it works at all.

### Design for graceful degradation

```text
                       Healthy     Degraded

Leader-based system:   Fast    --> Unavailable
                                        |
                                     Recovery
                                        |
                                        v
                                       Fast

QuePaxa:               Fast    --> Slower
                                        |
                                   Optimization
                                        |
                                        v
                                       Fast
```

QuePaxa embodies an important distributed systems design philosophy:

**A system should not need to understand why something is failing before it can adapt to the failure.**

By replacing exclusive leadership with cooperative convergence, and reactive failure detection with proactive hedging, QuePaxa makes consensus less dependent on the predictability of its underlying infrastructure.
