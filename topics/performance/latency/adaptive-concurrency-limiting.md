# Adaptive concurrency limiting

## 1. The fundamental problem

**Every system has a finite capacity to process concurrent work efficiently.**

Increasing concurrency initially improves throughput because resources are utilized more effectively. However, beyond a certain point, additional concurrency primarily increases queueing delay, resource contention, and tail latency.

```text
Throughput (schematic)
^
|                         *___________________
|                     ___/:
|                ____/    :
|           ____/         :
|      ____/              :
|_____/                   :
+-------------------------+-------------------> Concurrency

Latency (schematic)
^
|                         :                 /
|                         :                /
|                         :              _/
|                         :           __/
|                         :       ___/
|                         :______/
|_________________________*
+-------------------------+-------------------> Concurrency
                          ^
                  Saturation region
```

The objective is to operate near the point where resources are efficiently utilized without allowing excessive queueing to develop.

The difficulty is that this point is not static.

Service capacity continuously changes due to CPU contention, garbage collection, workload complexity, downstream degradation, network congestion, resource throttling, and other factors.

A concurrency limit that is safe at one moment may cause overload a few seconds later.

**Adaptive concurrency limiting is a feedback-driven admission control mechanism that continuously adjusts the amount of outstanding work allowed inside a system according to observed performance.**

Latency acts as a signal indicating whether the system is approaching saturation.

## 2. What exactly is being limited?

A concurrency limiter controls the number of requests that have been admitted but have not yet completed.

```text
                      Concurrency limiter
                               |
                               v
Incoming requests ---> [Admission gate]
                               |
                               +----> Rejected
                            Accepted
                               |
                               v
                        +-------------+
                        | J1 J2 J3 J4 |  In-flight requests
                        | J5 J6 J7 J8 |
                        +-------------+
                               |
                               v
                          Completions
```

Suppose the concurrency limit is 8.

When eight requests are outstanding, additional requests cannot enter until an existing request completes. Excess requests may be rejected, deferred in a bounded queue, or subjected to upstream backpressure.

Concurrency is not necessarily equivalent to the number of threads. An outstanding request may be executing on a CPU, waiting for I/O, acquiring a connection, waiting in an executor queue, or communicating with a downstream service.

**The limiter controls the total amount of outstanding work within its protection boundary.**

### Concurrency limiting vs. rate limiting

| Property                                | Rate limiting               | Concurrency limiting                      |
| --------------------------------------- | --------------------------- | ----------------------------------------- |
| Controls                                | Requests per unit of time   | Simultaneous outstanding requests         |
| Example                                 | 10,000 requests/s           | 200 in-flight requests                    |
| Responds naturally to slower completion | No                          | Yes                                       |
| Primary purpose                         | Regulate arrival rate       | Regulate outstanding work                 |
| Typical mechanism                       | Token bucket                | Admission permits                         |
| Protects against                        | Excessive request frequency | Excessive resource occupancy and queueing |

A rate limiter may continue admitting 10,000 requests per second even when a downstream service becomes substantially slower.

**A concurrency limiter naturally reduces the rate at which new requests can enter because existing requests retain their permits for longer.**

## 3. The mathematical foundation: Little's Law

Adaptive concurrency limiting is closely related to Little's Law:

```text
L = X * W
```

Where:

| Parameter | Meaning                                |
| --------- | -------------------------------------- |
| `L`       | Average number of outstanding requests |
| `X`       | Average throughput                     |
| `W`       | Average response time                  |

Rearranging:

```text
X = L / W
```

Consider a system with a fixed concurrency limit of 100, under sustained demand.

| Average latency | Approximate throughput |
| --------------- | ---------------------- |
| 5 ms            | 20,000 req/s           |
| 10 ms           | 10,000 req/s           |
| 20 ms           | 5,000 req/s            |
| 50 ms           | 2,000 req/s            |
| 100 ms          | 1,000 req/s            |
| 500 ms          | 200 req/s              |

These values assume a stable measurement period in which the concurrency limit is fully utilized.

This creates a natural form of flow control: when requests become slower, the rate at which admission permits become available decreases.

However, a fixed concurrency limit still has a significant limitation: **it does not distinguish between productive concurrency and queued concurrency.**

```text
Concurrency = Productive work + Waiting work

Healthy system:

[EEEEEEEEEEEEEEEEEEEE][QQ]
      Executing       Waiting

Saturated system:

[EEEEEEEEEEEEEEEEEEEE][QQQQQQQQQQQQQQQQQQQQQQQQQQ]
      Executing                Waiting
```

Additional outstanding requests beyond the resource's effective processing capacity may contribute almost nothing to throughput.

An adaptive limiter attempts to identify and eliminate this excess concurrency.

## 4. Why latency is a congestion signal

Request latency can be decomposed into two fundamental components:

```text
R = S + W_q
```

Where:

- `R`: observed response time.
- `S`: service time, or more generally the response time without congestion.
- `W_q`: additional queueing delay.

Consider a service with an uncongested response time of 10 ms.

```text
Q = waiting, P = processing (1 ms per character)

Uncongested:
PPPPPPPPPP  10 ms

Moderately congested:
QQQQQPPPPPPPPPP  5 ms + 10 ms = 15 ms

Heavily congested:
QQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQPPPPPPPPPP  40 ms + 10 ms = 50 ms
```

If the underlying workload and processing conditions remain comparable, increasing response time suggests increasing queueing.

This makes latency an indirect measurement of congestion.

Unlike CPU utilization, latency can reflect congestion across multiple resources:

```text
CPU run queue -----------+
                         |
Executor queue ----------+
                         |
Connection pool ---------+
                         |
Lock contention ---------+----> Increased latency
                         |
Network congestion ------+
                         |
Storage contention ------+
                         |
Downstream saturation ---+
```

A latency-based controller does not necessarily need to identify which resource is saturated before responding to congestion.

**However, latency is an imperfect signal.** It can also increase because individual requests become intrinsically more expensive.

## 5. Estimating queue occupancy using latency

One of the most interesting properties of latency feedback is that it can estimate the amount of queued work without directly inspecting internal queues.

This technique is inspired by TCP Vegas congestion control and is used by Netflix's concurrency-limits library.

Assume:

- `R_0`: baseline response time under uncongested conditions.
- `R`: currently observed mean response time.
- `L`: average outstanding concurrency.

From Little's Law:

```text
X = L / R
```

The concurrency required to sustain that throughput without additional queueing is approximately:

```text
L_productive = X * R_0
```

Substituting:

```text
L_productive = (L / R) * R_0
```

Estimated excess concurrency is therefore:

```text
Q_estimated = L - L_productive
```

Which gives:

```text
Q_estimated = L * (1 - R_0 / R)
```

**This is a queue occupancy estimate, not an exact measurement.** Its accuracy depends on the quality of the baseline and the stability of the workload. Practical implementations may substitute the concurrency limit for measured concurrency when the limit is sufficiently utilized.

### Example

Suppose:

```text
L = 100
```

```text
R_0 = 10 ms
```

```text
R = 25 ms
```

Then:

```text
Q_estimated = 100 * (1 - 10 / 25) = 60
```

Approximately 40 requests represent uncongested concurrency, while 60 represent excess concurrency.

```text
100 outstanding requests

Each block represents 10 requests.
[E][E][E][E][Q][Q][Q][Q][Q][Q]
|--- 40 ---||------ 60 ------|
 Productive  Estimated excess
```

The following illustrates how the estimate changes as latency increases while concurrency remains constant at 100.

| Baseline latency | Observed latency | Estimated excess concurrency |
| ---------------- | ---------------- | ---------------------------- |
| 10 ms            | 10 ms            | 0                            |
| 10 ms            | 12.5 ms          | 20                           |
| 10 ms            | 20 ms            | 50                           |
| 10 ms            | 25 ms            | 60                           |
| 10 ms            | 50 ms            | 80                           |
| 10 ms            | 100 ms           | 90                           |

**Latency inflation provides an approximation of how much outstanding work is contributing to congestion rather than productive throughput.**

## 6. The feedback control loop

Adaptive concurrency limiting is fundamentally a closed-loop control system.

```text
                     Concurrency limit
                             |
                             v
Incoming requests ---> Admission gate ---> Service
                             ^                |
                             |             Completions
                             |                |
                             |                v
                         Controller <--- Latency samples
                             ^
                             |
                       Baseline latency
```

The controller continuously performs four operations:

1. Measures request completion latency.
2. Compares current latency against a reference latency.
3. Determines whether congestion is increasing or decreasing.
4. Adjusts the concurrency limit.

This is a form of **negative feedback**.

```text
Concurrency increases
         |
         v
Queueing increases
         |
         v
Latency increases
         |
         v
Controller reduces concurrency
         |
         v
Admission rate decreases
         |
         v
Queues dissipate
         |
         v
Latency decreases
```

The inverse process occurs during recovery.

**When latency remains low and demand is sufficient, the controller gradually increases concurrency to discover whether additional capacity is available.**

## 7. The Vegas concurrency limiting algorithm

The Vegas algorithm attempts to maintain estimated queue occupancy within a small target range.

Two thresholds are defined:

- `alpha`: lower queue occupancy threshold.
- `beta`: upper queue occupancy threshold.

For example:

```text
alpha = 3, beta = 6
```

The controller behaves as follows:

```text
Estimated queue occupancy

0              3               6               N
|--------------|---------------|---------------|
   Increase        Maintain        Decrease
   concurrency     concurrency     concurrency
```

A simplified version of the algorithm:

```text
estimatedQueue = concurrencyLimit * (1 - baselineRTT / observedRTT)

if estimatedQueue < alpha:
    concurrencyLimit += 1

else if estimatedQueue > beta:
    concurrencyLimit -= 1

else:
    maintain concurrencyLimit
```

Netflix's Vegas implementation uses this general queue-estimation approach.

### Why maintain a small queue?

Completely eliminating queueing is not necessarily desirable.

A small backlog can keep resources occupied despite short-term fluctuations in request arrivals and service completions.

```text
No available work:

Server: [Work][Idle][Work][Idle][Work]

Small backlog:

Server: [Work][Work][Work][Work][Work]

Excessive backlog:

Server: [Work][Work][Work][Work][Work]
Queue:  [J6][J7][J8][J9][J10] ...
```

**The objective is to maintain enough outstanding work to avoid unnecessary resource starvation without permitting large queues.**

This is a balance between throughput efficiency and latency predictability.

## 8. Gradient-based concurrency limiting

Another approach adjusts concurrency proportionally to the observed degree of latency inflation.

The fundamental gradient is:

```text
g = R_0 / R
```

Its interpretation is straightforward.

| Baseline latency | Observed latency | Gradient | Interpretation        |
| ---------------- | ---------------- | -------- | --------------------- |
| 10 ms            | 10 ms            | 1.00     | No inflation          |
| 10 ms            | 12 ms            | 0.83     | Mild inflation        |
| 10 ms            | 20 ms            | 0.50     | Significant inflation |
| 10 ms            | 40 ms            | 0.25     | Severe inflation      |
| 10 ms            | 100 ms           | 0.10     | Extreme inflation     |

A simplified gradient-based controller can calculate its next limit as:

```text
C_new = C_old * g + H
```

Where `H` is a probing allowance that permits gradual capacity discovery.

One possible choice is:

```text
H = sqrt(C_old)
```

Assume a current concurrency limit of 100 and a baseline latency of 10 ms.

| Observed latency | Gradient | Illustrative new limit |
| ---------------- | -------- | ---------------------- |
| 10 ms            | 1.00     | 110                    |
| 12 ms            | 0.83     | 93                     |
| 20 ms            | 0.50     | 60                     |
| 40 ms            | 0.25     | 35                     |
| 100 ms           | 0.10     | 20                     |

Unlike a simple additive controller, a gradient-based controller can substantially reduce concurrency when latency increases dramatically.

These equations are deliberately simplified. Production controllers generally incorporate smoothing, tolerances, gradient bounds, and minimum and maximum concurrency limits.

### Why add a probing allowance?

Without it:

```text
C_new = C_old * g
```

When latency equals baseline latency:

```text
g = 1
```

Therefore:

```text
C_new = C_old
```

The controller would have no mechanism to discover additional capacity.

```text
Without probing:

Limit: 20 ---> 20 ---> 20 ---> 20 ---> 20
Capacity may actually be 100.

With probing:

Limit: 20 ---> 24 ---> 29 ---> 34 ---> 40 ---> ...
                                                |
                                       Congestion detected
```

**Probing is essential because available service capacity is initially unknown and changes over time.**

### Envoy's gradient controller

Envoy implements a gradient-based adaptive concurrency controller with a latency tolerance buffer:

```text
g = (R_0 + B) / R
```

```text
B = R_0 * b
```

Where `b` is a configurable buffer percentage.

The buffer prevents ordinary latency fluctuations from being interpreted immediately as meaningful congestion. Envoy also uses a square-root headroom term to encourage capacity discovery.

## 9. Responding to dynamic service capacity

Consider a service with 10 parallel processing slots.

Each request normally requires 10 ms of processing time.

Its idealized maximum throughput is:

```text
mu = 10 / 0.01 = 1000 requests/s
```

Suppose the concurrency limit is 12.

```text
Normal operation:

Processing slots:
[E][E][E][E][E][E][E][E][E][E]

Waiting:
[Q][Q]

Concurrency limit: 12
```

Now suppose resource contention reduces effective processing capacity to five slots.

```text
Degraded operation:

Processing slots:
[E][E][E][E][E]

Waiting:
[Q][Q][Q][Q][Q][Q][Q]

Concurrency limit: 12
```

Maximum throughput falls to approximately 500 requests per second, and more outstanding requests must wait.

A fixed concurrency limiter continues admitting replacements whenever requests complete, maintaining the same excessive outstanding concurrency.

An adaptive limiter observes the latency increase and reduces the limit.

```text
Time   Capacity   Limit  Condition
----   --------   -----  ------------------
T0     10 slots   12     Healthy
T1     5 slots    12     Congestion
T2     5 slots     8     Backing off
T3     5 slots     6     Queue dissipating
T4     5 slots     6     Stable
T5     10 slots    6     Capacity recovered
T6     10 slots    8     Probing
T7     10 slots   10     Probing
T8     10 slots   12     Healthy
```

These values represent an illustrative controller trajectory rather than the output of a particular implementation.

The limiter continuously adapts to effective capacity rather than relying exclusively on statically configured resource limits.

## 10. Discovering baseline latency

A fundamental challenge is determining what constitutes uncongested latency.

Suppose the controller observes:

```text
R = 50 ms
```

There are at least two possible explanations.

```text
Q = waiting, P = service (1 ms per character)

Scenario A: Congestion
QQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQPPPPPPPPPP  40 ms + 10 ms = 50 ms

Scenario B: Expensive work
PPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPP  50 ms
```

**Both produce the same measured response time but represent different conditions.**

Three common approaches address this problem.

### Historical minimum latency

Track the minimum latency observed over a particular period.

```text
Observed samples:

12, 14, 18, 10, 15, 22, 30 ms

Baseline = 10 ms
```

This approach is inexpensive, but historical measurements can become unrepresentative when workload composition or infrastructure changes.

### Periodic low-concurrency measurement

Temporarily reduce admitted concurrency to allow internal queues to dissipate, then measure latency under lighter load.

```text
Concurrency
^
|-----------+             +-------------
|           |             |
|           +-------------+
+--------------------------------------> Time
            |<----------->|
          Baseline measurement
```

Envoy uses periodic low-concurrency measurement windows and randomizes their timing to reduce synchronization across instances. The temporary reduction can itself increase rejected requests.

### Short-term versus long-term latency averages

Maintain two moving averages:

- A short-term average that responds quickly to changes.
- A long-term average that provides a slower-moving reference.

```text
Latency
^
|                      _________ Short-term average
|                   __/
|                __/
|             __/
|____________/__________________ Long-term average
+----------------------------------------> Time

Sustained divergence suggests congestion
```

Netflix's Gradient2 algorithm uses divergence between short-term and long-term exponential averages to detect sustained queueing trends while reducing sensitivity to transient outliers.

The trade-off is that prolonged congestion may eventually influence the long-term reference itself.

## 11. Control loop stability and oscillation

Adaptive concurrency limiting introduces a control theory problem.

A controller that reacts too aggressively can produce oscillation.

```text
Concurrency
^
|    /\        /\        /\        /\
|   /  \      /  \      /  \      /  \
|  /    \    /    \    /    \    /    \
|_/      \__/      \__/      \__/
+----------------------------------------> Time
```

The sequence is:

```text
Increase concurrency too aggressively
        |
        v
Build up queues
        |
        v
Detect high latency
        |
        v
Reduce concurrency excessively
        |
        v
Underutilize resources
        |
        v
Detect low latency
        |
        v
Increase aggressively again
```

Oscillation wastes capacity and produces unpredictable latency.

Several control mechanisms improve stability.

| Mechanism                    | Purpose                                                            |
| ---------------------------- | ------------------------------------------------------------------ |
| Exponential moving average   | Smooth noisy latency measurements                                  |
| Hysteresis                   | Avoid reacting repeatedly to small fluctuations                    |
| Deadband                     | Establish a range in which no adjustment occurs                    |
| Minimum sample count         | Prevent statistically weak adjustments                             |
| Bounded adjustment           | Prevent excessively large limit changes                            |
| Randomized update intervals  | Reduce synchronization across controllers                          |
| Slow increase, fast decrease | Discover capacity conservatively and respond quickly to congestion |

**There is an inherent trade-off between responsiveness and stability.**

```text
Fast controller:
    Quick overload response
    Greater sensitivity to noise

Slow controller:
    More stable decisions
    Longer exposure to overload
```

### Feedback delay

Latency feedback is particularly challenging because observations arrive only after requests complete.

```text
T0: Request admitted
T1: Request begins waiting
T2: Congestion becomes severe
T3: Request executes
T4: Request completes
T5: Controller observes latency
```

By the time congestion is observed, many additional requests may already have been admitted.

During severe overload, successful completions may become scarce precisely when feedback is most needed.

Production controllers should therefore supplement latency measurements with timeout, rejection, and other congestion signals.

## 12. Adaptive concurrency limiting in distributed systems

Adaptive limiters can be placed at multiple architectural boundaries.

```text
         Global limiter
               |
               v
       +---------------+
       | Query gateway |
       +---------------+
               |
       Scheduler limiter
               |
               v
       +---------------+
       | DAG scheduler |
       +---------------+
               |
   +-----------+-----------+
   |           |           |
   v           v           v
Limiter     Limiter     Limiter
   |           |           |
   v           v           v
Worker A    Worker B    Worker C
   |           |           |
   v           v           v
Limiter     Limiter     Limiter
   |           |           |
   v           v           v
Storage     Storage     Storage
```

**Each limiter protects a different resource boundary.**

A global limiter controls overall system demand. Worker-level limiters protect individual execution resources. Downstream limiters prevent localized dependency overload.

### Distributed query engine example

Suppose three workers initially have the following concurrency limits.

| Worker | Baseline latency | Observed latency | Limit |
| ------ | ---------------- | ---------------- | ----- |
| A      | 20 ms            | 22 ms            | 100   |
| B      | 20 ms            | 80 ms            | 100   |
| C      | 20 ms            | 21 ms            | 100   |

Worker B experiences localized congestion due to workload skew, storage contention, or another capacity constraint.

A worker-level adaptive limiter can reduce its admission capacity independently.

```text
Before adaptation:

Scheduler
    |
    +----> Worker A [100 permits]
    +----> Worker B [100 permits] CONGESTED
    +----> Worker C [100 permits]

After adaptation:

Scheduler
    |
    +----> Worker A [100 permits]
    +----> Worker B [ 30 permits]
    +----> Worker C [100 permits]
```

The scheduler can use available permits as an additional placement signal, routing eligible work toward workers with available capacity while respecting data locality and task placement constraints.

This makes concurrency limits useful not only for overload protection but also for capacity-aware scheduling.

### DAG execution

A similar mechanism can protect individual stages of a distributed execution graph.

```text
+--------+       +---------+       +-------------+
| Scan   | ----> | Shuffle | ----> | Aggregation |
+--------+       +---------+       +-------------+
Limit: 100       Limit: 20         Limit: 80
                      |
                      v
                  Congested
```

When the shuffle stage becomes saturated, its adaptive limiter reduces admission.

Upstream production should then be regulated through backpressure or scheduling decisions. Otherwise, the queue simply migrates upstream.

**An adaptive concurrency limiter does not eliminate excess demand. It controls where that demand is allowed to accumulate.**

## 13. Simplified implementation

A concurrency limiter consists of two distinct components: an enforcement mechanism and a feedback controller.

```text
AdaptiveConcurrencyLimiter:

    concurrencyLimit = 20
    inFlight = 0

    function acquire():
        atomically:
            if inFlight >= concurrencyLimit:
                return REJECTED

            inFlight += 1

        return ACCEPTED


    function release(startTime, outcome):
        latency = now() - startTime

        recordSample(latency, outcome)

        atomically:
            inFlight -= 1


    periodically:
        if insufficientSamples:
            return

        if congestionFailureDetected:
            reduceLimit()
            return

        observedLatency = aggregateSamples()

        gradient = baselineLatency / observedLatency

        gradient = clamp(gradient, 0.5, 1.0)

        proposedLimit = concurrencyLimit * gradient + sqrt(concurrencyLimit)

        if demandIsInsufficient:
            proposedLimit = min(proposedLimit, concurrencyLimit)

        concurrencyLimit = clamp(smooth(proposedLimit), minimumLimit, maximumLimit)
```

The numerical values and update rules are illustrative rather than production defaults.

When the limit decreases below current outstanding concurrency, existing requests are not necessarily cancelled.

```text
Before reduction:

In-flight: 100
Limit:     100

After reduction:

In-flight: 100
Limit:      60

Admission: CLOSED

As requests complete:

100 --> 90 --> 80 --> 70 --> 60 --> 59
                                    |
                               Admit again
```

**The limiter stops admitting new requests until outstanding concurrency falls below the new limit.**

This provides controlled contraction without abruptly terminating productive work.

## 14. Important failure modes

| Failure mode                                 | Consequence                                          | Mitigation                                |
| -------------------------------------------- | ---------------------------------------------------- | ----------------------------------------- |
| Stale baseline latency                       | Incorrect congestion estimation                      | Periodic baseline updates                 |
| Workload heterogeneity                       | Expensive requests interpreted as congestion         | Per-workload limiters                     |
| Delayed feedback                             | Excessive backlog before intervention                | Timeout and queue-depth signals           |
| Fast rejected requests included as successes | Artificially low measured latency                    | Separate outcome measurements             |
| Unlimited upstream queue                     | Queueing merely moves elsewhere                      | Bounded queues and backpressure           |
| Unrestricted retries                         | Rejected work amplifies offered load                 | Retry budgets and exponential backoff     |
| Insufficient demand                          | Limit grows without evidence of additional capacity  | Demand-aware probing                      |
| Multiple interacting controllers             | Oscillation or excessive throttling                  | Coordinated scopes and control timescales |
| Unequal request costs                        | Request count poorly represents resource consumption | Weighted concurrency permits              |

### Unequal request costs

Request count is particularly problematic in distributed query engines.

```text
Query A:  1 MB scanned
Query B:  5 MB scanned
Query C: 50 GB scanned
```

A traditional limiter assigns one permit to each query.

However, the resource consumption of these queries differs dramatically.

A weighted concurrency limiter can instead account for estimated resource demand.

```text
sum(w_i, i in in-flight requests) <= C
```

Where `w_i` represents the estimated cost of each admitted request.

This extends adaptive concurrency limiting from request-count admission control toward **resource-aware admission control**.

## 15. Relationship to TCP congestion control

Adaptive concurrency limiting has a strong conceptual relationship with network congestion control.

| TCP congestion control    | Adaptive concurrency limiting          |
| ------------------------- | -------------------------------------- |
| Outstanding network data  | Outstanding application requests       |
| Congestion window         | Concurrency limit                      |
| Acknowledgments           | Request completions                    |
| Network RTT               | Application response time              |
| Network bottleneck queues | Application resource queues            |
| Packet loss               | Overload-related failures and timeouts |
| Bandwidth discovery       | Service capacity discovery             |

Both mechanisms attempt to maximize useful work in flight while preventing excessive queue accumulation.

```text
TCP:

Sender ---> [Network queues] ---> Receiver
   ^                                  |
   +----------------------------------+
                 Feedback

Application:

Admission ---> [Resource queues] ---> Service
    ^                                    |
    +------------------------------------+
                   Feedback
```

The underlying engineering principle is the same: regulate outstanding work according to observed congestion.

## 16. Fundamental engineering lessons

**Concurrency is a control variable, not a performance objective.** More outstanding work does not necessarily produce more throughput.

**Latency inflation provides an early congestion signal.** A service may experience significant internal queueing before it begins rejecting requests or failing outright.

**The optimal concurrency level is dynamic.** Static limits cannot account for every combination of workload variability, downstream degradation, and resource contention.

**Capacity discovery requires continuous probing.** A controller that never increases its limit cannot discover newly available resources.

**Admission control must be connected to backpressure and load shedding.** Otherwise, reducing admitted concurrency merely relocates the backlog.

**Feedback stability matters as much as the limiting algorithm.** An unstable controller can create the very latency variability it is intended to prevent.

## 17. Mental model

**The fundamental objective is to distinguish productive concurrency from congestion-producing concurrency.**

```text
              Outstanding work
                     |
        +------------+------------+
        |                         |
        v                         v
 Productive work             Excess work
        |                         |
        v                         v
    Throughput                 Queueing
                                  |
                                  v
                          Latency inflation
                                  |
                                  v
                         Adaptive concurrency
                              controller
                                  |
                                  v
                           Reduce admission
```

The central mathematical relationship is:

```text
Q_estimated ~= L * (1 - R_0 / R)
```

And the central control principle is:

```text
Low latency         -> Probe for additional capacity
Stable latency      -> Maintain productive concurrency
Increasing latency  -> Reduce outstanding work
Severe congestion   -> Back off aggressively
Recovery            -> Resume gradual capacity discovery
```

**Adaptive concurrency limiting transforms latency from a passive performance metric into an active feedback signal for regulating system load.** Its goal is not to maximize concurrency, but to maximize sustainable useful throughput without allowing queueing delay to amplify near saturation.
