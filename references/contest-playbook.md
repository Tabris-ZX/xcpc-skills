# Contest Playbook

## Modeling Checklist

- Determine whether the task is decision, optimization, counting, construction, or online.
- Write down the exact object being optimized or counted.
- Identify what changes between test cases and what remains fixed.
- Convert narrative wording into variables, equations, and graph or sequence structures.
- Use constraints to eliminate impossible method classes early.
- Separate constraints on `n`, value magnitude, number of edges, and total input size.
- Check whether the answer depends on order, multiset counts, graph connectivity, or parity.
- Look for monotonicity if the output is a minimum possible maximum or maximum possible minimum.
- For constructive tasks, decide whether the first step is proving existence or building directly.

## Constraint-to-Method Guide

- `n <= 15` to `25`: bitmask DP, brute force with pruning, meet-in-the-middle.
- `n <= 80` to `500`: interval DP, cubic DP, Floyd-Warshall, min-cost flow only with care.
- `n <= 2000` to `5000`: quadratic DP, pair enumeration, bitset optimization.
- `n <= 2e5` to `1e6`: sorting, greedy, prefix sums, DSU, Fenwick, segment tree, linear graph algorithms.
- `value <= 1e6` to `1e7`: sieve, frequency arrays, divisor enumeration.
- `value <= 1e18`: gcd, factorization ideas, binary search, digit DP, avoid value-sized arrays.
- `sum n` bounded across tests: total complexity may be global; per-test allocation still matters.

## Proof Checklist

- State the invariant or monotonic property explicitly.
- Explain why every valid solution is covered by the algorithm.
- Explain why the algorithm never accepts an invalid state.
- Justify every pruning or greedy choice.
- Confirm boundary cases: empty, singleton, all equal, strictly monotone, extreme values.
- For DP, prove state meaning before transitions and final answer extraction.
- For binary search, prove the predicate is monotone and define the returned boundary.
- For graph algorithms, state what is true after each traversal, relaxation, or merge.
- For constructive algorithms, prove all required constraints are satisfied by the output.

## Complexity Checklist

- Compute worst-case per test case and total across all test cases.
- Include hidden factors such as sorting, map operations, and repeated clears.
- Check memory against judge limits, especially `vector<vector<int>>`, bitsets, and large DP tables.
- Watch for accidental `O(n^2 log n)` from nested loops plus ordered maps or sets.
- Count total pushes, pops, pointer moves, and DSU operations for amortized algorithms.
- Avoid clearing large arrays per test if the sum of value ranges is not bounded.
- Include recursion stack depth in memory and runtime risk.

## Bug-Hunting Checklist

- `n = 1`, `n = 2`, smallest legal input
- all values equal
- already sorted or reverse sorted
- duplicates around comparison boundaries
- negative values or zero if allowed
- maximum values causing overflow
- disconnected graph, isolated node, multi-edge, self-loop if graph task
- one-based versus zero-based indexing
- forgetting to reset global state between test cases
- no solution, exactly one solution, and many equivalent solutions
- answer equals `0`, `1`, `MOD - 1`, or a negative value before normalization
- binary search boundaries where the answer is the smallest or largest candidate
- priority queue entries that become stale after distance or value updates
- comparator violates strict weak ordering

## Common Failure Patterns

- Greedy chosen by intuition but missing an exchange argument.
- DP transition misses the option of taking nothing or ending a segment.
- Prefix sums use the wrong half-open or closed interval convention.
- Dijkstra is used with negative edges.
- BFS level marking happens after pop instead of when pushing, causing duplicates.
- DSU is reused across test cases without reinitializing parent and size arrays.
- Modular subtraction is printed before adding `MOD`.
- Multiplication overflows before being assigned to `long long` or modulo reduced.
- Sorting changes required original indices without storing them.
- Interactive code forgets to flush or continues after an invalid judge response.

## Stress Testing Pattern

For an optimized solution candidate:

1. Build a brute-force solver for small sizes.
2. Build a random generator biased toward edge structures.
3. Compare outputs over many cases.
4. Print the first mismatch with full input and both outputs.
5. Minimize the failing case if the mismatch is noisy.

Useful generator biases:

- duplicate-heavy arrays
- already sorted and reverse sorted arrays
- random small graphs with optional self-loops and multi-edges
- trees shaped as chains, stars, and random parents
- values near `0`, `1`, maximum bound, and powers of two
- cases where constraints are tight but the answer is simple

## Brute Force Design

- Prefer exhaustive enumeration over cleverness for tiny constraints.
- Keep the brute solver independent from the optimized idea.
- If the output is constructive, write a verifier and compare validity instead of exact output.
- If multiple correct answers exist, compare normalized forms or only compare objective values.
- For floating-point answers, compare with the required tolerance.

## Interactive Checklist

- Print exactly the query format and nothing else.
- Flush after every query.
- Stop immediately after receiving an error sentinel such as `-1`.
- Count queries and assert the strategy stays within the limit.
- Do not use stress-test debug output in interactive submissions.

## C++ Contest Conventions

- Prefer `ios::sync_with_stdio(false); cin.tie(nullptr);`
- Use `long long` for sums, products, distances, and combinatorics unless proven safe
- Avoid `endl`
- Reserve vector capacity when repeated growth is significant
- Prefer iterative traversals when recursion depth can exceed platform limits
- Keep template code minimal; unused template clutter hides bugs
- Use `__int128` for products of two values near `1e18`.
- Use `long double` or integer comparisons for precision-sensitive geometry.
- Avoid custom comparators that depend on mutable external state.
- Store graph edges in compact vectors when memory is tight.
- Rebuild only the state touched in the current test case when clearing is expensive.

## Response Modes

- Full solve: algorithm, proof, complexity, final code
- Hint mode: next idea only, no full derivation
- Review mode: findings first, then fixes
- Recovery mode: counterexample first, then patch
- Contest mode: shortest accepted route, implementation traps, final code
- Teaching mode: intuition, why alternatives fail, and common mistakes
