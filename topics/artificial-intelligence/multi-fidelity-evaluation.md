# Multi-fidelity evaluation

**Multi-fidelity evaluation** is an engineering technique in which candidate solutions are evaluated using progressively more expensive, comprehensive, and accurate verification mechanisms.

Instead of allocating the same evaluation resources to every candidate, inexpensive evaluations eliminate weak candidates, while expensive evaluations are reserved for promising or uncertain candidates.

The fundamental objective is to **maximize the probability of discovering a high-quality solution under a finite evaluation budget.**

## 1. The problem from first principles

Engineering can be understood as a search process.

Given an objective, there are potentially thousands of ways to modify a system to achieve it.

Consider optimizing the throughput of a distributed query engine. An AI agent could generate multiple implementation strategies:

```text
 Objective: Increase query throughput
                  |
                  v
         Candidate generation
                  |
     +------------+------------+
     |            |            |
     v            v            v
   Reduce      Improve      Increase
allocations    locality   parallelism
     |            |            |
     v            v            v
  Patch A      Patch B      Patch C
```

However, generating a plausible implementation does not establish that the implementation is correct or that it improves performance.

Each candidate must be evaluated.

A comprehensive evaluation might require compiling the implementation, running correctness tests, provisioning a distributed cluster, executing representative workloads, collecting performance measurements, and investigating regressions.

As AI agents become increasingly capable of generating implementations, an important asymmetry emerges:

```text
       Candidate generation
Cheap, fast, highly parallelizable
                |
                v
    +-----------------------+
    | Candidate backlog     |
    | A B C D E F G H I ... |
    +-----------+-----------+
                |
                v
       Candidate evaluation
        Expensive and slow
```

**Verification becomes the bottleneck rather than implementation.**

The engineering problem becomes one of resource allocation: which candidates deserve additional computational resources, experimentation time, and verification effort?

Multi-fidelity evaluation addresses this problem.

## 2. What is fidelity?

**Fidelity** describes how accurately an evaluation represents the actual objective or behavior of interest.

Suppose the objective is to maximize production throughput while preserving correctness and predictable tail latency.

Different evaluation mechanisms provide different amounts and kinds of information about that objective.

| Evaluation mechanism   | Relative cost | What it establishes               |
| ---------------------- | ------------- | --------------------------------- |
| Static analysis        | Very low      | Structural properties             |
| Compilation            | Very low      | Language and type correctness     |
| Unit tests             | Low           | Individual correctness properties |
| Microbenchmarks        | Low           | Isolated component performance    |
| Integration tests      | Medium        | Component interactions            |
| Distributed load tests | High          | System-level behavior             |
| Production canary      | Very high     | Real-world operational behavior   |

```text
Low fidelity                                  High fidelity
     |                                              |
     v                                              v
   Static -->  Unit -->   Micro -->  System --> Production
   checks      tests      bench      tests      canary

--------------------------------------------------------->
                Evaluation cost increases

--------------------------------------------------------->
              Operational realism increases
```

Fidelity is not necessarily a single-dimensional property.

A unit test might establish a particular correctness invariant with absolute certainty while providing no meaningful information about production latency.

A production canary might provide excellent information about operational performance while failing to exercise rare correctness edge cases.

Therefore, higher operational fidelity does not make lower-cost verification mechanisms obsolete. **Different evaluators provide complementary evidence.**

## 3. The multi-fidelity evaluation funnel

The central idea is to organize evaluation into multiple stages, where each successive stage requires more resources but provides stronger evidence about the engineering objective.

```text
Generate 100 candidates
           |
           v
+---------------------+
| Static verification |
+----------+----------+
           |
     40 candidates
           |
           v
+---------------------+
| Correctness tests   |
+----------+----------+
           |
     20 candidates
           |
           v
+---------------------+
| Microbenchmarks     |
+----------+----------+
           |
      5 candidates
           |
           v
+---------------------+
| System benchmarks   |
+----------+----------+
           |
      2 candidates
           |
           v
+---------------------+
| Production-like     |
| verification        |
+----------+----------+
           |
           v
   Verified solution
```

Each stage attempts to answer a different question:

- **Static verification:** Is this implementation structurally valid?
- **Correctness tests:** Does it preserve the required behavior?
- **Microbenchmarks:** Is there evidence of a performance improvement?
- **System benchmarks:** Does the local improvement translate into a system-wide improvement?
- **Production-like verification:** Does the improvement survive realistic operational conditions?

The evaluation funnel progressively concentrates resources on implementations that justify further investigation.

The underlying principle is that **not every candidate needs to be evaluated with the same degree of rigor, but every accepted solution must satisfy the required verification criteria.**

## 4. The economics of multi-fidelity evaluation

Consider an agent generating 100 candidate implementations.

A comprehensive evaluation requires 20 minutes per candidate, while an inexpensive screening evaluation requires only 30 seconds.

Exhaustively evaluating all candidates requires:

```text
C_exhaustive = 100 * 20
```

```text
C_exhaustive = 2,000 minutes
```

However, screening all candidates and promoting only 10 requires:

```text
C_staged = 100 * 0.5 + 10 * 20
```

```text
C_staged = 250 minutes
```

**The evaluation expenditure decreases by a factor of eight.**

## 5. The fundamental assumption: predictive power

Multi-fidelity evaluation depends on an important assumption:

**Inexpensive evaluations provide useful information about the results of expensive evaluations.**

Consider three candidate implementations:

| Candidate | Microbenchmark improvement | System throughput improvement |
| --------- | -------------------------- | ----------------------------- |
| A         | +30%                       | +18%                          |
| B         | +15%                       | +12%                          |
| C         | +2%                        | +1%                           |

In this hypothetical scenario, the microbenchmark provides a useful signal about system performance.

But consider another scenario:

| Candidate | Microbenchmark improvement | System throughput improvement |
| --------- | -------------------------- | ----------------------------- |
| A         | +40%                       | -15%                          |
| B         | +20%                       | +8%                           |
| C         | +5%                        | +35%                          |

Candidate C is the best implementation, but an aggressive screening mechanism might eliminate it.

The inexpensive evaluator is not required to perfectly predict the final result. However, it must preserve enough valuable candidates to justify its use.

**An evaluator with poor predictive power can make the search process cheaper while making its results worse.**

## 6. Proxy metrics and Goodhart's law

A low-fidelity evaluator frequently measures a **proxy metric** rather than the actual engineering objective.

For example:

```text
Actual objective:
    Increase production throughput

Proxy metric:
    Reduce memory allocation rate

Underlying hypothesis:
       Fewer allocations
               |
               v
    Less garbage collection
               |
               v
       More CPU available
               |
               v
       Higher throughput
```

This hypothesis might be reasonable, but the relationship is not guaranteed.

An agent could introduce a shared object pool to eliminate allocations.

```text
         Shared object pool
                 |
         +-------+-------+
         |      Lock     |
         +-------+-------+
                 |
   +-------------+-------------+
   |             |             |
Thread A      Thread B      Thread C
```

The resulting implementation might exhibit:

- Lower allocation rates.
- Higher lock contention.
- Increased cache coherence traffic.
- Reduced parallelism.
- Worse tail latency.
- Lower overall throughput.

The proxy metric improves while the actual objective deteriorates.

This illustrates **Goodhart's law**: optimizing a measure can undermine its usefulness as an indicator of the intended objective.

AI agents are particularly susceptible to this problem because they can repeatedly optimize whatever measurable signal the evaluation harness exposes.

**The proxy should guide exploration, not determine final acceptance.**

## 7. False positives and false negatives

A screening evaluator acts as a classification mechanism.

It attempts to distinguish promising candidates from unpromising candidates without performing comprehensive verification.

```text
            Candidate
                |
                v
       Screening evaluator
                |
       +--------+--------+
       |                 |
    Promote            Reject
       |                 |
Full evaluation         Stop
```

There are two important failure modes.

| Classification error | Consequence                                     |
| -------------------- | ----------------------------------------------- |
| **False positive**   | A weak candidate receives expensive evaluation. |
| **False negative**   | A valuable candidate is eliminated prematurely. |

Suppose 100 candidates contain 10 genuinely valuable implementations.

The screening mechanism promotes 20 candidates, including eight valuable ones.

| Outcome                   | Value | Meaning                               |
| ------------------------- | ----- | ------------------------------------- |
| Promoted and valuable     | 8     | True positives                        |
| Promoted but not valuable | 12    | False positives                       |
| Rejected but valuable     | 2     | False negatives                       |
| Correctly rejected        | 78    | True negatives                        |
| Screening recall          | 80%   | Valuable candidates preserved         |
| Screening precision       | 40%   | Promoted candidates actually valuable |

During exploratory engineering, recall is often more important than precision.

A false positive wastes computational resources. **A false negative can eliminate an important engineering discovery entirely.**

A useful mitigation is to periodically perform high-fidelity evaluations on a sample of rejected candidates.

This evaluates not only the candidates but also the effectiveness of the screening mechanism itself.

## 8. Adaptive resource allocation

A naive evaluation funnel establishes fixed promotion thresholds.

For example, evaluate 100 candidates, promote the best 10, and discard the remaining 90.

A more sophisticated mechanism considers uncertainty.

```text
                Candidate
                    |
                    v
             Cheap evaluation
                    |
     +--------------+--------------+
     |              |              |
     v              v              v
Clearly bad     Uncertain      Promising
     |              |              |
     v              v              |
   Reject      Collect more        |
                 evidence          |
                    |              |
                    +------+-------+
                           |
                           v
                  Expensive evaluation
```

**An uncertain candidate is not necessarily a bad candidate.**

It might exhibit noisy measurements, improve an uncommon workload, or introduce an architectural change that cannot be meaningfully evaluated using a microbenchmark.

This leads to several related techniques.

| Technique                | Fundamental idea                                                                          |
| ------------------------ | ----------------------------------------------------------------------------------------- |
| Successive halving       | Progressively eliminate candidates while increasing the resources allocated to survivors. |
| Early stopping           | Terminate evaluations when sufficient negative evidence exists.                           |
| Adaptive sampling        | Collect additional measurements when uncertainty is high.                                 |
| Exploration–exploitation | Balance investigating unknown strategies against refining promising ones.                 |

The central resource allocation question becomes:

> Where will the next unit of evaluation expenditure produce the most valuable information?

This connects multi-fidelity evaluation with experimental design, optimization theory, and decision theory.

## 9. Multi-fidelity evaluation in agentic engineering

A conventional coding agent frequently operates as a sequential feedback loop.

```text
Generate implementation
           |
           v
       Run tests
           |
           v
    Analyze results
           |
           v
 Modify implementation
           |
           +-----------> Repeat
```

This approach works well when the search space is small and evaluation is inexpensive.

However, a multi-fidelity agentic system can investigate multiple competing hypotheses.

```text
+-------------------------------------------+
| Engineering objective                     |
|                                           |
| Maximize throughput                       |
| Preserve correctness                      |
| Maintain p99 latency below threshold      |
+---------------------+---------------------+
                      |
                      v
+-------------------------------------------+
| Candidate generation agents               |
+-------------------------------------------+
     |          |           |          |
     v          v           v          v
  Patch A    Patch B     Patch C    Patch D
     |          |           |          |
     +----------+-----+-----+----------+
                      |
                      v
+-------------------------------------------+
| Evaluation controller                     |
|                                           |
| - Schedule evaluations                    |
| - Enforce invariants                      |
| - Track evaluation budgets                |
| - Estimate uncertainty                    |
| - Promote or reject candidates            |
+---------------------+---------------------+
                      |
                      v
+-------------------------------------------+
| Evaluation infrastructure                 |
|                                           |
| L0: Compilation and static analysis       |
| L1: Focused correctness tests             |
| L2: Microbenchmarks                       |
| L3: Integration and system tests          |
| L4: Representative full-scale workloads   |
+---------------------+---------------------+
                      |
                      v
+-------------------------------------------+
| Independent authoritative verification    |
+---------------------+---------------------+
                      |
                      v
              Verified solution
```

Three responsibilities are separated.

**The agent** generates hypotheses, proposes implementations, and investigates engineering mechanisms.

**The evaluation controller** allocates computational resources, manages uncertainty, and decides which experiments deserve further investment.

**The authoritative evaluator** determines whether a candidate satisfies the actual engineering objective.

**This separation prevents the candidate-generating agent from being the sole judge of its own implementation.**

## 10. Relationship to hill climbing

Hill climbing attempts to progressively improve a candidate by exploring neighboring solutions.

Multi-fidelity evaluation determines how much effort should be spent evaluating those solutions.

The two techniques are complementary.

```text
         Current solution
                |
       Generate variations
                |
    +-----------+-----------+
    |           |           |
Variant A   Variant B   Variant C
    |           |           |
    +-----------+-----------+
                |
         Cheap screening
                |
         +------+------+
         |             |
     Variant A     Variant C
         |             |
         +------+------+
                |
         Full evaluation
                |
                v
         Better solution
                |
                +---------> Repeat
```

Hill climbing defines the **search strategy**.

Multi-fidelity evaluation defines the **evaluation resource allocation strategy**.

An agentic engineering system can combine both to search a large solution space without exhaustively benchmarking every modification.

## 11. Engineering trade-offs and best practices

| Failure mode                         | Mitigation                                                        |
| ------------------------------------ | ----------------------------------------------------------------- |
| **Proxy optimization**               | Require independent final verification.                           |
| **Premature candidate elimination**  | Audit randomly selected rejected candidates.                      |
| **Benchmark overfitting**            | Maintain held-out workloads.                                      |
| **Measurement noise**                | Repeat experiments and quantify uncertainty.                      |
| **Premature convergence**            | Preserve diverse implementation strategies.                       |
| **Uncontrolled evaluation costs**    | Establish explicit resource budgets.                              |
| **Local optimization**               | Evaluate end-to-end system behavior.                              |
| **Unreproducible results**           | Version implementations, workloads, and environments.             |
| **Agent manipulation of evaluators** | Protect verification infrastructure from candidate modifications. |

A mature evaluation harness must optimize not only the cost of evaluating implementations but also the reliability of the decisions made using those evaluations.

## 12. The deeper engineering principle

Multi-fidelity evaluation is fundamentally about **the economics of acquiring information**.

Every evaluation consumes resources in exchange for evidence. Some evidence is inexpensive but incomplete. Other evidence is expensive but much more conclusive.

```text
Generate hypotheses cheaply
             |
             v
 Eliminate obvious failures
             |
             v
  Investigate uncertainty
             |
             v
Concentrate scarce resources
             |
             v
Independently verify results
```

The goal is not to minimize verification indiscriminately. It is to maximize the amount of useful engineering discovery obtained from a limited verification budget.

**Multi-fidelity evaluation does not replace rigorous verification. It makes rigorous verification selective, scalable, and economically sustainable.**
