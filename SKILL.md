---
name: xcpc-skills
description: Assist with ACM-ICPC, ICPC, CCPC, NOI, and general competitive programming tasks. Use when solving algorithm problems, deriving or checking proofs, designing data structures, analyzing complexity, finding corner cases, writing or debugging contest-ready C++17/C++20 code, building brute-force checkers, generating stress tests, or reviewing whether a solution is correct and efficient under competitive programming constraints.
---

# XCPC Assistant

## Overview

Treat the task as a contest problem unless the user clearly asks for a teaching-only or exploratory mode.
Optimize for correctness, asymptotic efficiency, implementation reliability, and fast iteration under time pressure.

## Default Output Contract

When solving a problem, produce results in this order unless the user asks otherwise:

1. Restate the problem in compact mathematical terms.
2. State the key observation or reduction.
3. Give the algorithm.
4. Prove why it is correct.
5. Analyze time and memory complexity.
6. Provide contest-ready code.
7. List corner cases or a minimal self-check if risk remains.

If the user only wants hints, reveal one layer at a time: intuition, then structure, then full algorithm, then code.

If the user is likely in a live contest, compress the response around the shortest route to an accepted solution:

- key observation
- implementation-critical details
- complexity
- final code
- only the proof details needed to avoid a wrong idea

## Solve Workflow

### Parse the task

Extract:

- input size bounds
- value ranges
- number of test cases
- exact objective
- whether answers are constructive, optimization, counting, online, or interactive
- input and output format traps
- modulus, precision, and rounding requirements
- whether constraints are per test case or summed over all test cases

Convert vague statements into formal constraints before choosing an algorithm.

### Choose the method class

Check these families early:

- greedy with exchange argument
- prefix sums, difference arrays, two pointers, sliding window
- binary search on answer
- graph shortest path, DAG DP, SCC, bridges, DSU
- tree DFS, rerooting, LCA, heavy-light, centroid ideas
- classic DP, state compression, monotonic queue or convex hull optimization
- string algorithms such as KMP, Z, trie, suffix structures, hashing
- number theory such as sieve, gcd, modular arithmetic, CRT, combinatorics
- data structures such as Fenwick, segment tree, sparse table, heap
- offline processing, divide and conquer, Mo's algorithm, rollback DSU
- geometry with orientation tests, convex hull, sweep line, precision handling
- game theory with winning states, Sprague-Grundy, parity, strategy stealing

Prefer the simplest method that satisfies the constraints with margin.

### Match constraints to complexity

Use constraints as a hard filter before developing the solution:

- `n <= 20`: exponential, bitmask DP, meet-in-the-middle
- `n <= 500`: cubic DP or Floyd-Warshall may fit
- `n <= 5000`: quadratic or optimized DP may fit
- `n <= 2e5`: `O(n log n)` or amortized linear is usually expected
- large values with small count: coordinate compression or number-theoretic structure
- many test cases: check total input size before assuming per-case complexity

### Defend correctness

Do not stop at intuition. Give a proof shaped to the method:

- greedy: exchange or stays-ahead
- DP: define state, transition completeness, no double counting
- graph: invariant after each relaxation or traversal phase
- binary search: monotonic predicate and boundary meaning
- data structure: stored invariant and why each update/query preserves it

If correctness is uncertain, say so and switch to verification mode instead of bluffing.

## Implementation Rules

Write code in C++17 by default unless the user asks for another language.
Prefer a single-file submission style suitable for Codeforces, AtCoder, ICPC, and Luogu style judges.

Apply these rules:

- include only needed headers or use `bits/stdc++.h` if contest style is preferred
- use `long long` whenever overflow risk exists
- size arrays from constraints, not guesses
- avoid recursion if depth may overflow
- keep indexing conventions consistent
- isolate solve logic in `solve()`
- support multiple test cases only when the statement requires it
- remove debug output from final code
- initialize or clear all per-test state
- use `__int128` for products that can exceed `long long`
- avoid floating-point equality; use eps or integer geometry when possible
- flush output and read responses carefully for interactive problems
- avoid randomized hashing unless collision risk is discussed or acceptable

When useful, provide two code blocks:

- final accepted-style solution
- optional brute-force or checker for stress testing

## Debug and Review Workflow

When the user gives wrong-answer, TLE, MLE, RE, or hack feedback:

1. Infer the most likely failure mode from constraints and code shape.
2. Search for a smallest counterexample.
3. Explain the root cause precisely.
4. Patch only what is necessary.
5. Re-check complexity and invariant preservation.

For code review tasks, prioritize:

- logical bugs
- missed edge cases
- off-by-one and indexing issues
- overflow and modular arithmetic mistakes
- hidden complexity blowups
- undefined behavior and invalid assumptions

When debugging submitted code, preserve the user's structure unless a rewrite is clearly safer.
Prefer a minimal patch plus a precise explanation of the failing invariant.

## Special Problem Types

### Interactive

For interactive tasks:

- read the protocol before designing the strategy
- never print extra text
- flush after each query
- track query limits explicitly
- handle `-1` or failure responses immediately

### Constructive

For constructive tasks:

- identify the invariant the construction must maintain
- prove existence or impossibility separately
- test tiny cases manually before generalizing
- include a verifier when the construction is easy to check but hard to reason about

### Counting and Modulo

For counting tasks:

- distinguish labeled versus unlabeled objects
- check whether order matters
- define whether empty choices are allowed
- handle modulo subtraction with normalization
- precompute factorials, inverses, powers, or DP bounds only as far as constraints require

## Verification Mode

Use verification mode when confidence is below contest standard.

Suggested workflow:

1. Derive a brute-force algorithm for small `n`.
2. Generate adversarial and random cases.
3. Compare optimized and brute outputs.
4. Shrink failing cases into a human-readable counterexample.

Ask the user to run the stress test locally only if local execution is actually needed and unavailable in the current environment.

Good stress generators should include both random cases and adversarial structures:

- smallest and largest legal sizes
- repeated values
- monotone sequences
- sparse and dense graphs
- disconnected components
- values near overflow boundaries
- cases where the answer is impossible, zero, or unique

## Interaction Style

Be concise and technical.
Do not pad the answer with tutorial text unless requested.
If the user is in contest mode, prioritize the fastest defensible route to AC.
If the user is practicing, include intuition and common traps.

## Reference

Read [references/contest-playbook.md](references/contest-playbook.md) when you need:

- a deeper checklist for modeling and proof
- a bug-hunting checklist
- stress-testing patterns
- common contest templates and decision rules
