# Queueing delay amplification

## 1. The fundamental problem

**As a system approaches its maximum service capacity, queueing delay grows disproportionately faster than resource utilization.**

Increasing utilization from 50% to 60% may have a relatively small impact on latency. Increasing utilization from 90% to 99%, however, can cause an order-of-magnitude increase in latency.

This phenomenon is known as **queueing delay amplification near saturation**.

```text
Queueing delay (schematic)
  ^
  |                                      |:
  |                                      |:
  |                                      /:
  |                                     / :
  |                                   _/  :
  |                                __/    :
  |                           ____/       :
  |                  ________/            :
  |_________________/                     :
  +---------+---------+---------+---------+--> Utilization
  0%       25%       50%       75%       100%
```

The fundamental reason is that as utilization increases, the system loses its ability to absorb fluctuations in incoming work.

**Even when average demand remains below maximum service capacity, temporary queues can form faster than the system can dissipate them.**

## 2. Mathematical foundations

Consider a single-server queue.

```text
             Queue                Server
             +-----------+        +--------+
Arrivals --> | J4 J3 J2  | -----> |   J1   | ---> Departures
             +-----------+        +--------+

Arrival rate:                     Service rate:
lambda                            mu
```

Three fundamental parameters describe the system:

| Parameter | Meaning                  |
| --------- | ------------------------ |
| `lambda`  | Average arrival rate     |
| `mu`      | Average service capacity |
| `rho`     | Server utilization       |

Utilization is defined as:

```text
rho = lambda / mu
```

For a stable M/M/1 queue:

```text
rho < 1
```

Under the assumptions of Poisson arrivals, exponentially distributed service times, and a single server, the average queueing delay is:

```text
W_q = rho / (mu * (1 - rho))
```

The average total response time, including service time, is:

```text
W = 1 / (mu * (1 - rho))
```

The most important component of both equations is:

```text
1 / (1 - rho)
```

This is a **nonlinear amplification factor**.

**As utilization approaches 100%, the denominator approaches zero, causing expected delay to approach infinity.**

## 3. Quantifying the amplification

Consider a server capable of processing 1,000 requests per second.

```text
mu = 1000 requests/s
```

The average service time is therefore:

```text
S = 1 / mu = 1 ms
```

Under the M/M/1 model:

| Utilization | Arrival rate | Queueing delay | Total latency |
| ----------- | ------------ | -------------- | ------------- |
| 10%         | 100          | 0.11 ms        | 1.11 ms       |
| 50%         | 500          | 1 ms           | 2 ms          |
| 70%         | 700          | 2.33 ms        | 3.33 ms       |
| 80%         | 800          | 4 ms           | 5 ms          |
| 90%         | 900          | 9 ms           | 10 ms         |
| 95%         | 950          | 19 ms          | 20 ms         |
| 98%         | 980          | 49 ms          | 50 ms         |
| 99%         | 990          | 99 ms          | 100 ms        |
| 99.9%       | 999          | 999 ms         | 1,000 ms      |

The average processing time remains constant at 1 millisecond throughout the experiment.

The server does not become slower at executing individual requests. Instead, requests spend increasingly more time waiting to be executed.

```text
Utilization   Queueing    Service    Total
-----------   --------    -------    ------
50%           [  1 ms ] + [ 1 ms ] =   2 ms
90%           [  9 ms ] + [ 1 ms ] =  10 ms
99%           [ 99 ms ] + [ 1 ms ] = 100 ms
```

**Increasing utilization from 90% to 99% increases throughput by only 10%, while increasing average response time by 900%.**

This is one of the fundamental trade-offs in high-performance systems.

## 4. Why does this happen?

### Spare service capacity

The difference between service capacity and arrival rate represents the system's spare capacity.

```text
C_spare = mu - lambda
```

Equivalently:

```text
C_spare = mu * (1 - rho)
```

**Spare capacity is what allows the system to eliminate accumulated backlog while continuing to process incoming requests.**

Consider three systems with identical maximum service capacities.

```text
Service capacity: 1,000 requests/s

50% utilization
[##########----------]
Demand:          500 req/s
Spare capacity:  500 req/s

90% utilization
[##################--]
Demand:          900 req/s
Spare capacity:  100 req/s

99% utilization
[###################-]  (illustrative)
Demand:          990 req/s
Spare capacity:   10 req/s
```

Suppose each system experiences a temporary burst that introduces an additional backlog of 1,000 requests.

Assuming constant arrival and service rates after the burst, the backlog drain time is approximately:

```text
T_drain = B / (mu - lambda)
```

Where `B` is the accumulated backlog.

| Utilization | Net drain rate | Backlog recovery time |
| ----------- | -------------- | --------------------- |
| 50%         | 500 req/s      | 2 seconds             |
| 80%         | 200 req/s      | 5 seconds             |
| 90%         | 100 req/s      | 10 seconds            |
| 95%         | 50 req/s       | 20 seconds            |
| 99%         | 10 req/s       | 100 seconds           |
| 99.9%       | 1 req/s        | 1,000 seconds         |

The same disturbance has radically different consequences depending on available headroom.

```text
Backlog after the burst (requests)

Time after burst  50% utilization  90% utilization  99% utilization
----------------  ---------------  ---------------  ---------------
0 s               1,000            1,000            1,000
2 s               0                800              980
10 s              0                0                900
100 s             0                0                0
```

Near saturation, even a small disturbance can have long-lasting consequences.

**High utilization reduces the system's ability to recover, not merely its ability to accept additional work.**

## 5. The role of variability

Real systems rarely experience perfectly uniform arrivals or deterministic service times.

Requests arrive in bursts. Some requests are more expensive than others. Threads are preempted. Cache misses occur. Garbage collection interrupts execution. Network delays fluctuate.

Consequently, instantaneous demand can exceed capacity even when average demand remains below it.

```text
Arrival
rate
  ^
  |          /\                /\
  |         /  \     /\       /  \
  |--------/----\---/--\-----/----\----- Service capacity
  |      _/      \_/    \___/      \_
  |_____/
  +------------------------------------> Time

Above capacity: Backlog accumulates
Below capacity: Backlog dissipates
```

At low utilization, the periods below capacity are typically sufficient to eliminate the accumulated backlog.

Near saturation, these recovery opportunities become insufficient or infrequent.

```text
LOW UTILIZATION

Backlog
  ^
  |    /\        /\         /\
  |   /  \      /  \       /  \
  |__/    \____/    \_____/    \____
  +----------------------------------> Time

HIGH UTILIZATION

Backlog
  ^
  |                         /\/\
  |                 /\     /    \__
  |        /\      /  \___/
  |    /\ /  \____/
  |___/  V
  +----------------------------------> Time
```

**Successive bursts can arrive before the system has recovered from previous bursts.**

The system effectively carries accumulated work from one disturbance into the next.

## 6. Kingman's formula

The M/M/1 model assumes specific arrival and service-time distributions. Kingman's approximation provides a more general explanation for single-server queues.

For a G/G/1 queue, particularly useful near high utilization:

```text
W_q ~= ((C_a^2 + C_s^2) / 2) * (rho / (1 - rho)) * E[S]
```

Where:

| Parameter | Meaning                                        |
| --------- | ---------------------------------------------- |
| `C_a`     | Coefficient of variation of interarrival times |
| `C_s`     | Coefficient of variation of service times      |
| `rho`     | Utilization                                    |
| `E[S]`    | Mean service time                              |

This is commonly known as the **VUT equation**: variability, utilization, and time.

```text
Arrival variability ----+
                        |
Service variability ----+----> Queueing delay
                        |
Utilization ------------+
                        |
Service time -----------+
```

Consider a system with a mean service time of 1 ms.

| Utilization | Low variability factor (0.5) | Moderate (1) | High (4) |
| ----------- | ---------------------------- | ------------ | -------- |
| 50%         | 0.5 ms                       | 1 ms         | 4 ms     |
| 80%         | 2 ms                         | 4 ms         | 16 ms    |
| 90%         | 4.5 ms                       | 9 ms         | 36 ms    |
| 95%         | 9.5 ms                       | 19 ms        | 76 ms    |
| 99%         | 49.5 ms                      | 99 ms        | 396 ms   |

The equation reveals a critical engineering insight:

**Utilization and variability interact multiplicatively rather than additively.**

A workload with highly variable processing times can experience severe queueing delays at utilization levels that would be acceptable for a more predictable workload.

This explains why reducing service-time variance can significantly improve latency even without increasing maximum throughput.

## 7. Why tail latency becomes particularly problematic

Average latency does not fully describe the consequences of saturation.

Near saturation, requests have an increasing probability of encountering substantial accumulated backlog.

For a stable M/M/1 queue, the total response-time distribution satisfies:

```text
P(W > t) = exp(-(mu - lambda) * t)
```

The response-time percentile is therefore:

```text
W_p = -ln(1 - p) / (mu - lambda)
```

Using the previous server with a capacity of 1,000 requests per second:

| Utilization | Mean latency | P95       | P99       | P99.9     |
| ----------- | ------------ | --------- | --------- | --------- |
| 50%         | 2 ms         | 5.99 ms   | 9.21 ms   | 13.82 ms  |
| 80%         | 5 ms         | 14.98 ms  | 23.03 ms  | 34.54 ms  |
| 90%         | 10 ms        | 29.96 ms  | 46.05 ms  | 69.08 ms  |
| 95%         | 20 ms        | 59.91 ms  | 92.10 ms  | 138.16 ms |
| 99%         | 100 ms       | 299.57 ms | 460.52 ms | 690.78 ms |

These values are specific to the M/M/1 assumptions. Real workloads with heavy-tailed service times, correlated arrivals, or capacity fluctuations can exhibit substantially worse tail latency.

The processing capacity may appear healthy from a throughput perspective while latency-sensitive service-level objectives are already being violated.

## 8. Amplification in distributed systems

Distributed systems typically contain networks of interconnected queues rather than a single queue.

```text
             +-----------------+
Requests --> | Admission queue |
             +-----------------+
                      |
                      v
             +-----------------+
             | Executor queue  |
             +-----------------+
                      |
                      v
             +-----------------+
             | Connection pool |
             +-----------------+
                      |
                      v
             +-----------------+
             | Network queue   |
             +-----------------+
                      |
                      v
             +-----------------+
             | Storage queue   |
             +-----------------+
                      |
                      v
                  Response
```

End-to-end latency includes the waiting and processing time at every stage.

```text
T_total = sum(W_q[i] + S_i, i = 1 to n)
```

**A single near-saturated component can dominate the entire latency budget.**

Consider a distributed query execution pipeline:

| Stage                | Utilization | Mean latency |
| -------------------- | ----------- | ------------ |
| Request parsing      | 30%         | 1 ms         |
| Query planning       | 50%         | 2 ms         |
| Task scheduling      | 60%         | 3 ms         |
| Worker execution     | 99%         | 100 ms       |
| Result serialization | 40%         | 1 ms         |
| **Total**            |             | **107 ms**   |

Optimizing request parsing or serialization provides little benefit because the dominant problem is queueing at the worker execution stage.

The effective performance of the system is determined disproportionately by its most saturated resources.

### Fan-out amplification

Distributed query engines frequently execute multiple tasks in parallel.

```text
                      +--> Worker 1 -->   5 ms --+
                      |                          |
                      +--> Worker 2 -->   7 ms --+
                      |                          |
Query ---> Scheduler -+--> Worker 3 -->   4 ms --+--> Merge
                      |                          |
                      +--> Worker 4 --> 200 ms --+
                      |                          |
                      +--> Worker 5 -->   6 ms --+
```

If all worker results are required:

```text
T_query ~= max(T_1, T_2, ..., T_n)
```

Assuming independent, identically distributed worker latencies, the probability that at least one worker exceeds a latency threshold is:

```text
P(at least one slow worker) = 1 - (1 - p)^n
```

If each worker has a 1% probability of exceeding the threshold:

| Fan-out | Probability of encountering a slow worker |
| ------- | ----------------------------------------- |
| 1       | 1%                                        |
| 10      | 9.56%                                     |
| 50      | 39.50%                                    |
| 100     | 63.40%                                    |
| 500     | 99.34%                                    |

Queueing delay amplification at individual workers combines with **fan-out latency amplification** at the distributed system level.

This is particularly problematic in distributed query engines, search systems, scatter-gather architectures, and DAG-based execution engines.

## 9. From saturation to cascading failures

**Queueing amplification can create positive feedback loops.**

```text
     High utilization <----------+
             |                   |
             v                   |
  Longer queueing delays         |
             |                   |
             v                   |
   Longer response times         |
             |                   |
             v                   |
  More in-flight requests        |
             |                   |
             v                   |
Increased resource pressure      |
             |                   |
             v                   |
Reduced effective capacity ------+
```

Little's Law explains the growth in outstanding work in a stable system:

```text
L = lambda * W
```

At a sustained throughput of 10,000 requests per second:

| Average response time | Average outstanding requests |
| --------------------- | ---------------------------- |
| 10 ms                 | 100                          |
| 50 ms                 | 500                          |
| 100 ms                | 1,000                        |
| 500 ms                | 5,000                        |
| 1 second              | 10,000                       |

**Even without an increase in the incoming request rate, increasing latency increases concurrency.**

This can produce additional resource consumption:

- Memory occupied by outstanding requests.
- Connection pool exhaustion.
- Thread and executor saturation.
- Increased garbage collection pressure.
- Lock contention and context switching.
- Request timeouts and retry traffic.

If these effects reduce effective service capacity or increase incoming work, the system can transition from a stable but slow state into genuine overload.

## 10. The utilization knee

The **utilization knee** is the practical operating region beyond which relatively small throughput gains cause disproportionately large latency increases.

```text
Latency
  ^
  |                                     /
  |                                    /
  |                                   /
  |                                 _/
  |                              __/
  |                          ___/
  |                    _____/
  |___________________/
  +-------------------|------------------> Utilization
                      ^
               Practical knee

    Efficient region     High-delay region
```

**There is no universally correct utilization threshold.**

The appropriate operating point depends on workload variability, concurrency, latency objectives, service-time distributions, resource contention, and recovery requirements.

For the M/M/1 model, the sensitivity of response time to utilization is:

```text
dW / d rho = E[S] / (1 - rho)^2
```

Notice the squared denominator.

As saturation approaches, not only does latency increase, but its **sensitivity to additional utilization** also increases dramatically.

Consequently, running at maximum achievable throughput is not necessarily the same as running at maximum useful throughput.

## 11. Engineering strategies to prevent amplification

| Strategy                    | Underlying mechanism                                       |
| --------------------------- | ---------------------------------------------------------- |
| Capacity headroom           | Preserves backlog-draining capacity                        |
| Admission control           | Prevents excessive work from entering the system           |
| Bounded queues              | Limits queued work and memory usage                        |
| Backpressure                | Regulates upstream production rates                        |
| Load shedding               | Removes excess work during overload                        |
| Faster processing           | Increases service capacity                                 |
| Workload isolation          | Prevents expensive requests from delaying inexpensive ones |
| Load balancing              | Prevents localized saturation                              |
| Traffic shaping             | Reduces arrival variability                                |
| Adaptive concurrency limits | Regulates outstanding work according to system conditions  |
| Early autoscaling           | Adds capacity before sustained saturation                  |
| Deadline-aware scheduling   | Avoids spending resources on work that is no longer useful |

These strategies fundamentally target one or more components of Kingman's equation.

```text
Queueing delay
      |
      +-- Reduce variability
      |      Traffic shaping
      |      Workload isolation
      |
      +-- Reduce utilization
      |      Admission control
      |      Load shedding
      |      Capacity scaling
      |
      +-- Reduce service time
             Algorithm optimization
             Data locality
             Reduced contention
             Efficient I/O
```

## 12. Fundamental engineering lessons

**Spare capacity is a recovery mechanism.** It should not automatically be interpreted as wasted resources. It allows systems to absorb bursts, temporary failures, workload skew, and service-time fluctuations.

**Queue stability does not guarantee acceptable performance.** A system operating at 99% utilization may be mathematically stable while exhibiting unacceptable latency.

**Average utilization can conceal localized saturation.** A cluster operating at 50% average CPU utilization can contain individual saturated workers, shards, executors, or network interfaces.

**Increasing queue capacity does not increase service capacity.** Larger queues allow more work to wait, potentially transforming overload into excessive latency.

**Predictability is as important as processing speed.** Reducing service-time and arrival variability can produce significant latency improvements without changing mean processing capacity.

**Throughput and latency must be optimized together.** A high-performance distributed system maximizes useful throughput while maintaining predictable latency and sufficient recovery capacity.

## Mental model

A queue is a buffer that absorbs temporary differences between demand and service capacity.

Spare capacity is what allows that buffer to recover.

```text
Backlog accumulation = Arrival rate - Service rate
                       (when arrivals exceed service)

Backlog recovery     = Service rate - Arrival rate
                       (when backlog exists)

Near saturation:

Small spare capacity
        |
        v
Slow backlog recovery
        |
        v
Persistent queues
        |
        v
Nonlinear latency amplification
        |
        v
Increased resource pressure
        |
        v
Potential system instability
```

The central relationship to retain is:

```text
W_q ~= Variability * (rho / (1 - rho)) * Service time
```

**Near saturation, small increases in demand can produce enormous increases in waiting time because the system progressively loses its ability to recover from variability.**
