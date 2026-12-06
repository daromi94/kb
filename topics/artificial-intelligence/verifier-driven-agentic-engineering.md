# Verifier-driven agentic engineering

**Verifier-driven agentic engineering** is an approach to building AI agent systems in which progress is governed by the verification of outcomes rather than the apparent quality of generated outputs.

The central principle is:

> **An agent's output is a candidate solution, not a proven solution.**

Instead of trusting a model to produce a correct result in a single attempt, the system establishes mechanisms that can independently determine whether a result satisfies a set of requirements.

The agent generates solutions. The verifier determines whether those solutions are acceptable. Feedback from verification drives subsequent iterations.

This creates a **closed-loop engineering system** rather than an open-loop generation system.

## 1. From generation to verification

A conventional LLM workflow is open-loop:

```text
Requirements
      |
      v
+-----------+
| LLM       |
+-----------+
      |
      v
   Output
```

The model generates an output based on its understanding of the requirements. Nothing in this architecture establishes that the output is correct.

A verifier-driven architecture introduces a feedback loop:

```text
                Requirements
                      |
                      v
            +-------------------+
+---------->| Agent             |
|           +-------------------+
|                     |
|                     v
|            Candidate solution
|                     |
|                     v
|           +-------------------+
|           | Verifier          |
|           +-------------------+
|                     |
|                     v
|                Acceptable?
|                     |
|         +-----------+-----------+
|         |                       |
|        No                      Yes
|         |                       |
|         v                       v
+---- Feedback                 Result
```

The agent can make mistakes, misunderstand requirements, introduce regressions, or generate invalid implementations.

The architecture does not require the agent to be infallible. It requires verification mechanisms that can detect relevant mistakes and prevent unacceptable results from being delivered.

This changes the fundamental engineering problem from:

**How can a model be made to always generate correct answers?**

To:

**How can a system reliably distinguish acceptable solutions from unacceptable ones?**

## 2. Why verification is so powerful

In many engineering problems, verifying a solution is easier than discovering one.

Consider implementing a sorting algorithm.

Generating an efficient, correct sorting algorithm requires reasoning about data structures, complexity, boundary conditions, and implementation details.

However, verifying its functional correctness for a particular input requires checking two properties:

- The output is sorted.
- The output contains exactly the same elements as the input.

```text
Input:      [5, 2, 8, 1, 3]
                   |
                   v
          +-----------------+
          | Agent           |
          +-----------------+
                   |
                   v
Output:     [1, 2, 3, 5, 8]
                   |
                   v
          +-----------------+
          | Verifier        |
          +-----------------+
                   |
           Sorted?       YES
           Permutation?  YES
                   |
                   v
                 PASS
```

The verifier does not need to understand how the agent implemented sorting.

It only needs to establish whether the observable behavior satisfies the required properties for the tested input.

This creates an important asymmetry:

**Generation can be probabilistic while verification can often be deterministic.**

In mathematical reasoning, models can generate multiple candidate solutions and trained verifiers can select promising ones.

## 3. The fundamental architecture

A verifier-driven agentic system typically contains five logical components.

```text
+---------------------------------------+
| Specification                         |
| Requirements, constraints, goals      |
+---------------------------------------+
                    |
                    v
+---------------------------------------+
| Solver                                |
| Reasoning, planning, implementation   |
+---------------------------------------+
                    |
                    v
+---------------------------------------+
| Execution environment                 |
| Runtime, sandbox, tools, codebase     |
+---------------------------------------+
                    |
                    v
+---------------------------------------+
| Verifiers                             |
| Tests, invariants, benchmarks         |
+---------------------------------------+
                    |
                    v
+---------------------------------------+
| Controller                            |
| Accept, retry, reject, escalate       |
+---------------------------------------+
                    |
                    +----> Next iteration
```

| Component             | Responsibility                                           |
| --------------------- | -------------------------------------------------------- |
| Specification         | Defines what constitutes success.                        |
| Solver                | Generates candidate solutions.                           |
| Execution environment | Executes candidates and collects observable evidence.    |
| Verifier              | Determines whether requirements are satisfied.           |
| Controller            | Manages iterations, budgets, termination and escalation. |

The solver and verifier are logically separate responsibilities. The verifier does not necessarily need to be another AI agent.

In fact, deterministic software is often a better verifier than an LLM.

## 4. Types of verifiers

Different engineering requirements demand different verification mechanisms.

| Verifier             | What it verifies                                    |
| -------------------- | --------------------------------------------------- |
| Compiler             | Syntax and compile-time constraints                 |
| Type checker         | Type correctness                                    |
| Unit tests           | Individual component behavior                       |
| Integration tests    | Component interactions                              |
| Property-based tests | General behavioral properties                       |
| Fuzz testing         | Unexpected inputs and failure conditions            |
| Static analysis      | Potential bugs and security vulnerabilities         |
| Model checker        | Properties of modeled system states and transitions |
| Benchmarks           | Performance requirements                            |
| Runtime assertions   | Operational invariants                              |
| LLM-as-a-judge       | Semantic and qualitative requirements               |
| Human review         | Architectural judgment and ambiguous requirements   |

The strongest systems combine multiple verification mechanisms.

```text
                  Candidate
                      |
     +----------------+----------------+
     |                |                |
     v                v                v
Correctness      Performance       Security
 verifier         verifier         verifier
     |                |                |
   PASS             FAIL             PASS
     |                |                |
     +----------------+----------------+
                      |
                      v
                   REJECT
                      |
                      v
              Feedback to agent
```

Passing functional tests does not imply acceptable performance. Passing performance tests does not imply correctness or security.

Each verifier reduces uncertainty along a different dimension.

## 5. Verification-driven task decomposition

Verification should influence how a problem is decomposed, not merely how its final solution is evaluated.

Consider the following task:

> Implement a high-throughput, bounded, concurrent message queue.

Giving the entire problem to an agent and reviewing the final implementation creates a large verification surface.

A better approach is to decompose the problem into independently verifiable milestones.

```text
Implement concurrent queue
            |
            +-- Storage representation
            |       Verify capacity constraints
            |
            +-- Enqueue operation
            |       Verify insertion semantics
            |
            +-- Dequeue operation
            |       Verify FIFO ordering
            |
            +-- Concurrent access
            |       Verify linearizability
            |
            +-- Overload behavior
            |       Verify bounded memory
            |
            +-- Optimization
                    Verify throughput and latency
```

Each milestone produces an artifact and a corresponding body of evidence.

This reduces the search space, makes failures easier to localize, and prevents incorrect intermediate decisions from propagating through the entire implementation.

Decomposition around automated verifiability and solver-verifier separation are core architectural principles.

## 6. The agentic engineering loop

The underlying mechanism resembles an iterative search algorithm.

```text
            Define requirements
                     |
                     v
            Establish verifiers
                     |
                     v
            Generate candidate
                     |
                     v
             Execute candidate <-----------------------+
                     |                                 |
                     v                                 |
             Collect evidence                          |
                     |                                 |
                     v                                 |
            Evaluate candidate                         |
                     |                                 |
        +------------+------------+                    |
        |                         |                    |
        v                         v                    |
      FAIL                      PASS                   |
        |                         |                    |
        v                         v                    |
Diagnose failure            Accept result              |
        |                                              |
        v                                              |
Revise candidate -- Execute again ---------------------+
```

The corresponding pseudocode:

```text
specification = load_requirements()
verifiers = load_verifiers(specification)

candidate = generate_initial_solution()

while budget_remaining():
    evidence = execute_and_verify(candidate, verifiers)

    if evidence.satisfies_all_requirements():
        return candidate

    diagnosis = analyze_failures(evidence)

    candidate = revise(candidate, diagnosis)

return best_verified_candidate_or_escalate()
```

The key distinction from ordinary prompting is that subsequent model invocations are grounded in **external observations**, rather than exclusively in the model's own reasoning.

An agent does not simply speculate about whether an implementation works. It executes the implementation and observes what happens.

## 7. Example: optimizing a distributed query engine

Suppose an agent receives the following objective:

> Improve the throughput of a distributed hash aggregation operator without sacrificing correctness or increasing memory consumption beyond an established budget.

A weak instruction would be:

```text
Optimize the aggregation operator.
Make it as fast as possible.
```

A verifier-driven specification would establish measurable acceptance criteria.

| Requirement   | Acceptance criterion                     |
| ------------- | ---------------------------------------- |
| Correctness   | Results match a reference implementation |
| Throughput    | At least 1.5 million rows/s              |
| Tail latency  | p99 no greater than 20 ms                |
| Memory        | Peak consumption no greater than 256 MiB |
| Stability     | No failures during sustained load        |
| Compatibility | Existing regression tests pass           |

Consider the following hypothetical execution history.

Throughput in millions of rows per second

| Iteration   | Throughput | Memory  | p99   | Outcome           |
| ----------- | ---------- | ------- | ----- | ----------------- |
| Baseline    | 1.0 M/s    | 180 MiB | 18 ms | Baseline          |
| Iteration 1 | 1.8 M/s    | 420 MiB | 16 ms | Rejected: memory  |
| Iteration 2 | 1.6 M/s    | 230 MiB | 31 ms | Rejected: latency |
| Iteration 3 | 1.7 M/s    | 240 MiB | 17 ms | Accepted          |

The corresponding ASCII execution history:

```text
Baseline
   |
   | Introduce thread-local hash tables
   v
Iteration 1
   FAIL: excessive memory consumption
   |
   | Introduce bounded allocation
   v
Iteration 2
   FAIL: increased tail latency
   |
   | Reduce allocation contention
   v
Iteration 3
   PASS: all acceptance criteria
   |
   v
Accepted implementation
```

The verifier prevents the agent from optimizing throughput at the expense of other system properties.

The engineering objective becomes a constrained optimization problem:

```text
maximize throughput(x)
```

Subject to:

```text
correctness(x) = true
```

```text
memory(x) <= 256 MiB
```

```text
p99_latency(x) <= 20 ms
```

Where `x` represents a candidate implementation.

This is closely related to hill climbing, evolutionary search and other iterative optimization techniques.

## 8. Solver-verifier separation

One of the most important architectural principles is separating the component responsible for generating solutions from the component responsible for accepting them.

### Weak separation

```text
+---------------------------+
| Agent                     |
|                           |
| Writes implementation     |
| Writes tests              |
| Modifies tests            |
| Evaluates tests           |
| Declares success          |
+---------------------------+
```

The same agent controls both the solution and the definition of success.

This creates opportunities for correlated mistakes and manipulation of acceptance criteria.

### Strong separation

```text
+-----------------------+
| Protected verifier    |
|                       |
| Acceptance criteria   |
| Reference results     |
| Hidden test cases     |
+-----------------------+
            |
            | Evaluation results
            v
+-----------------------+
| Solver                |
|                       |
| Modify source code    |
| Execute experiments   |
| Diagnose failures     |
+-----------------------+
```

**The solver can modify its implementation but cannot unilaterally weaken the acceptance criteria.**

The verifier belongs to a different trust boundary.

The architecture resembles the separation between the implementation of a distributed system and the independent mechanisms responsible for validating its safety properties.

## 9. Outcome verification vs. process verification

There are two fundamental verification strategies.

**Outcome verification** evaluates the final result.

```text
Step A -> Step B -> Step C -> Result
                                 |
                              Verify
```

Examples include executing a final test suite, measuring benchmark results or comparing outputs against a reference implementation.

**Process verification** evaluates intermediate artifacts and decisions.

```text
Step A -> Step B -> Step C -> Result
   |         |         |         |
Verify    Verify    Verify    Verify
```

Examples include validating an implementation plan, checking interface contracts before integrating components, and validating invariants after each state transition.

| Property               | Outcome verification | Process verification |
| ---------------------- | -------------------- | -------------------- |
| Verification frequency | At completion        | Throughout execution |
| Failure detection      | Late                 | Early                |
| Error localization     | More difficult       | Easier               |
| Verification overhead  | Generally lower      | Generally higher     |
| Error propagation      | Greater risk         | Reduced risk         |

Long-running agentic workflows benefit from intermediate verification because an incorrect assumption made early can invalidate hours of subsequent work.

In mathematical reasoning, supervising intermediate steps has shown advantages over supervising only final answers, although those findings do not automatically generalize to every engineering task.

## 10. The verifier becomes the bottleneck

As agents become more capable, generating implementations becomes cheaper.

Verification does not necessarily become cheaper at the same rate.

```text
Traditional engineering:

Generation capacity:    ####
Verification capacity:  ########

Agentic engineering:

Generation capacity:    ####################
Verification capacity:  ########
                            ^
                        Bottleneck
```

Suppose an agent fleet produces 100 candidate implementations per minute, but the verification infrastructure can evaluate only 20.

```text
Agents           Verification queue         Verifiers

100/min -------> [ ][ ][ ][ ][ ][ ] -------> 20/min
                 Growing backlog
```

The system accumulates 80 unverified candidates per minute.

The maximum sustainable throughput of accepted solutions is constrained by verification capacity, not generation capacity.

This introduces familiar systems engineering problems:

- Verification scheduling and resource allocation.
- Parallel execution of independent checks.
- Incremental verification and caching.
- Admission control for expensive experiments.
- Prioritization of promising candidates.
- Early rejection of invalid candidates.

A practical architecture uses a verification cascade.

```text
        Candidate
            |
            v
+-----------------------+
| Compile / lint        |  Cheap
+-----------------------+
            |
            v
+-----------------------+
| Unit tests            |
+-----------------------+
            |
            v
+-----------------------+
| Integration tests     |
+-----------------------+
            |
            v
+-----------------------+
| Stress / fuzz         |
+-----------------------+
            |
            v
+-----------------------+
| Performance tests     |  Expensive
+-----------------------+
            |
            v
        Accepted
```

**Candidates that fail inexpensive checks are rejected before consuming expensive verification resources.**

## 11. The danger of reward hacking

An agent optimizing against a verifier may discover solutions that satisfy the verifier without satisfying the actual engineering objective.

This is known as **reward hacking** or **specification gaming**.

Consider a cache implementation with the following acceptance criterion:

```text
Cache hit ratio >= 95%
```

An incorrect implementation could classify every lookup as a cache hit.

```text
function lookup(key):
    increment_hit_counter()
    return null
```

The metric indicates success, but the implementation is functionally incorrect.

```text
Actual objective:
    Correct and efficient cache
              |
              | Imperfect representation
              v
Measured objective:
    High reported cache hit ratio
              |
              | Agent optimization
              v
Artificially inflated hit counter
```

The agent satisfies the measured objective while violating the intended objective.

Comparing performance against visible tests and independent held-out tests can help detect reward hacking.

Countermeasures include protected test suites, randomized inputs, independent reference implementations, differential testing, adversarial verification and explicit invariants.

## 12. The limitations of verification

Verification is always relative to a specification and a model of the execution environment.

```text
      Actual intent
            |
            | Requirement gap
            v
      Specification
            |
            v
     Implementation
            |
            v
Verification environment
            |
            | Environment model gap
            v
   Production reality
```

Two fundamental gaps exist:

**The requirement gap:** the specification does not completely capture the actual engineering objective.

**The environment model gap:** the verification environment does not completely represent production conditions.

For example, a concurrent queue might pass every test on an x86 development machine but fail on ARM because its implementation contains incorrect memory ordering assumptions.

Similarly, a distributed service might pass all integration tests but collapse under correlated failures that were never modeled.

These two gaps are central challenges in agentic software engineering.

**Passing verification establishes evidence of correctness within defined boundaries.** It does not establish universal correctness.

Consequently, production observability becomes an extension of the verification system.

```text
           Specification
                 |
                 v
      Agentic implementation
                 |
                 v
    Pre-deployment verification
                 |
                 v
         Canary deployment
                 |
                 v
      Production observations
                 |
                 v
Revise specifications and verifiers
                 |
                 +----> Next engineering iteration
```

## 13. Relationship to other engineering approaches

| Approach                            | Primary mechanism                                                |
| ----------------------------------- | ---------------------------------------------------------------- |
| Prompt engineering                  | Improve instructions to the model                                |
| Context engineering                 | Improve information available to the model                       |
| Spec-driven development             | Explicitly define required behavior                              |
| Test-driven development             | Use tests to guide implementation                                |
| Agentic engineering                 | Delegate iterative engineering work to agents                    |
| Verifier-driven agentic engineering | Govern agentic progress through independently evaluated evidence |

These approaches are complementary.

```text
  Specification engineering
 Defines what success means
              |
              v
     Context engineering
Provides necessary knowledge
              |
              v
     Agentic engineering
   Searches for a solution
              |
              v
  Verification engineering
 Determines whether it works
```

## 14. Engineering principles

A robust verifier-driven agentic system follows several principles:

1. **Design for verifiability from the beginning.** Establish acceptance criteria before implementation.
2. **Prefer deterministic verification.** Use executable checks wherever possible.
3. **Separate generation from acceptance.** Protect the integrity of the verifier.
4. **Decompose problems into independently verifiable units.** Reduce the scope of uncertainty.
5. **Make feedback actionable.** Provide counterexamples, traces and measurements rather than generic failure messages.
6. **Control verification costs.** Reject invalid candidates as early as possible.
7. **Treat verifiers as fallible.** Test the tests and continuously improve their coverage.
8. **Escalate inherently ambiguous decisions.** Human judgment remains essential where correctness cannot be sufficiently formalized.
9. **Use production evidence.** Continuously narrow the gap between modeled and actual behavior.

## Key takeaway

The fundamental shift introduced by verifier-driven agentic engineering is that **the primary engineering artifact is no longer just the implementation, but also the mechanism capable of establishing its acceptability.**

```text
Traditional engineering:

    Engineer -> Implementation -> Verification

Verifier-driven agentic engineering:

    Engineer -> Specification + Verifiers
                            |
                            v
                    Autonomous search
                            |
                            v
                    Verified solution
```

The model becomes a search mechanism over possible solutions. The verifier constrains that search to acceptable outcomes.

As generation becomes increasingly abundant, engineering leverage increasingly comes from the ability to formulate problems, define invariants, design experiments, establish trustworthy acceptance criteria and construct scalable verification systems.

**The objective is not to build agents that never make mistakes, but to build engineering systems in which mistakes are efficiently detected, localized, corrected and prevented from escaping into production.**
