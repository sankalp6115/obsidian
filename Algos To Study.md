Bubble Sort
Selection Sort
Merge Sort
Quick Sort
Heap Sort
Radix Sort
Counting Sort
Bucket Sort



# Design & Analysis of Algorithms: Units 3, 4 and 5 Notes

Covers: Advanced Design Techniques, Graph Algorithms, Selected Topics.

## UNIT 3: Advanced Design and Analysis Techniques

## 3.1 Dynamic Programming (DP)

### Idea

DP solves a problem by breaking it into **overlapping subproblems**, solving each subproblem **once**, and storing the result (a table) so it is never recomputed.

### Two required properties

1. **Optimal substructure**: an optimal solution contains optimal solutions to its subproblems.
2. **Overlapping subproblems**: the same subproblems recur many times (unlike divide and conquer, where subproblems are independent).

### Two implementation styles

- **Top-down (memoization)**: write the recursion, cache results in a table. Computes only the needed subproblems.
- **Bottom-up (tabulation)**: fill a table in an order such that dependencies are ready. No recursion overhead.

### Steps to design a DP

1. Characterize the structure of an optimal solution.
2. Define the value recursively (recurrence).
3. Compute values bottom-up (or memoize).
4. (Optional) Reconstruct the actual solution using a second table or back-pointers.

### Example: Fibonacci

Naive recursion is O(2^n). With DP, F[i] = F[i-1] + F[i-2] gives O(n) time (O(1) space if only the last two values are kept).

### A. Matrix Chain Multiplication

**Problem**: Given matrices A1..An with Ai of size p[i-1] x p[i], find the parenthesization that minimizes scalar multiplications. (Matrix multiplication is associative, but the cost depends on the order.)

**Recurrence**: m[i][j] = minimum cost of computing Ai..Aj

- m[i][i] = 0
- m[i][j] = min over i <= k < j of { m[i][k] + m[k+1][j] + p[i-1]·p[k]·p[j] }

A second table s[i][j] stores the best k for printing the parenthesization.

**Complexity**: O(n^3) time, O(n^2) space. (Number of parenthesizations without DP is exponential: Catalan number.)

### B. Longest Common Subsequence (LCS)

**Problem**: Given sequences X (length m) and Y (length n), find the longest sequence that is a subsequence of both. (Subsequence: order preserved, need not be contiguous.)

**Recurrence**: c[i][j] = length of LCS of X[1..i] and Y[1..j]

- c[i][j] = 0 if i = 0 or j = 0
- c[i][j] = c[i-1][j-1] + 1 if X[i] = Y[j]
- c[i][j] = max(c[i-1][j], c[i][j-1]) otherwise

**Complexity**: O(mn) time and space (O(min(m,n)) space if only the length is needed). Trace back from c[m][n] to print the LCS.

### C. 0/1 Knapsack

**Problem**: n items with weights w[i] and values v[i], capacity W. Each item is taken whole or not at all. Maximize total value.

**Recurrence**: K[i][w] = best value using the first i items with capacity w

- K[0][w] = 0 and K[i][0] = 0
- If w[i] > w: K[i][w] = K[i-1][w]
- Else: K[i][w] = max( K[i-1][w], v[i] + K[i-1][w - w[i]] )

**Complexity**: O(nW). This is **pseudo-polynomial** (polynomial in the numeric value W, not in the input size log W). The 0/1 knapsack is NP-complete.

### D. Other classic DP problems (know the idea)

- **Optimal Binary Search Tree**: choose the BST shape minimizing expected search cost given access probabilities. Recurrence e[i][j] = min over root r of { e[i][r-1] + e[r+1][j] + w(i,j) }. O(n^3).
- **Edit distance**: minimum insert/delete/replace operations to convert one string into another. d[i][j] = min(d[i-1][j]+1, d[i][j-1]+1, d[i-1][j-1] + cost). O(mn).
- **Longest Increasing Subsequence**: O(n^2) DP, O(n log n) with binary search.
- **Coin change**: min coins for amount A. O(nA).
- **Floyd-Warshall** and **Bellman-Ford** are also DP (see Unit 4).

### DP vs Divide and Conquer

|   |   |   |
|---|---|---|
|Aspect|Divide and Conquer|Dynamic Programming|
|Subproblems|Independent|Overlapping|
|Repeated work|Possible only by accident|Avoided by storing results|
|Approach|Usually top-down recursion|Top-down (memo) or bottom-up|
|Examples|Merge sort, quick sort|LCS, knapsack, matrix chain|

## 3.2 Greedy Algorithms

### Idea

Build a solution step by step; at each step pick the choice that looks best **right now** (locally optimal), never reconsidering it, hoping to reach a global optimum.

### Properties needed for correctness

1. **Greedy-choice property**: a globally optimal solution can be reached by making a locally optimal choice.
2. **Optimal substructure**: after the greedy choice, what remains is a smaller instance of the same problem.

### Proof techniques

- **Exchange argument**: take any optimal solution and show it can be transformed, without loss, to include the greedy choice.
- **Greedy stays ahead**: show by induction the greedy solution is at least as good as any other after each step.

### Greedy vs DP

Greedy makes one choice and moves on (fast, simple, but correct only for special problems). DP considers all choices of a step and combines subproblem results (always correct when substructure holds, but slower). Example: fractional knapsack is greedy, 0/1 knapsack needs DP.

### A. Activity Selection Problem

**Problem**: n activities with start s[i] and finish f[i]. Choose the maximum number of non-overlapping activities.

**Greedy rule**: sort by **earliest finish time**; pick the first, then repeatedly pick the next activity whose start >= finish of the last chosen.

**Complexity**: O(n log n) (sorting), O(n) afterward. Correctness by exchange argument.

### B. Fractional Knapsack

Items can be broken. Compute value/weight ratio, sort descending, take whole items while they fit, then a fraction of the next one. O(n log n). Optimal.

### C. Huffman Coding

**Goal**: optimal prefix-free binary codes for data compression; frequent characters get shorter codes.

**Algorithm**:

1. Put each character as a leaf node in a min-priority queue keyed by frequency.
2. Repeat n-1 times: extract the two nodes with the smallest frequencies, create a new internal node whose frequency is their sum, with these two as children; insert it back.
3. The remaining node is the root. Left edge = 0, right edge = 1.

**Complexity**: O(n log n) with a binary heap. Cost of the code = sum of freq(c) × depth(c).

### D. Job Sequencing with Deadlines

Each job has a deadline d[i] and profit p[i], takes 1 unit of time. Maximize total profit.

**Greedy rule**: sort jobs by profit descending; place each job in the latest free slot at or before its deadline; skip it if none is free. O(n^2) simply, O(n log n) with disjoint-set.

### E. Other greedy algorithms (covered in Unit 4)

Kruskal's and Prim's MST, Dijkstra's shortest paths.

### Matroids (awareness)

Greedy is optimal for problems with matroid structure (e.g., MST on a graphic matroid). A matroid gives a formal reason when the greedy method works.

## 3.3 Backtracking

### Idea

Backtracking builds a solution incrementally, one component at a time, and **abandons (backtracks from) a partial solution as soon as it cannot lead to a valid complete solution**. It is a depth-first search of the **state-space tree** with pruning.

### Key terms

- **State-space tree**: tree of all possible partial solutions; root = empty solution.
- **Constraints**: _explicit_ (values each component may take) and _implicit_ (relationships among components).
- **Promising node**: a node that may still lead to a solution. **Non-promising** nodes are pruned.
- **Bounding / feasibility function**: the test that decides promising or not.

### General template

```
Backtrack(partial solution X, k):
    if X is a complete solution: output X
    else for each candidate c for position k:
        if c is feasible with X:
            X[k] = c
            Backtrack(X, k+1)
        (undo choice)
```

Worst case is still exponential, but pruning makes it practical.

### A. N-Queens

Place N queens on an N x N board so no two attack each other (no shared row, column or diagonal).

- Place one queen per row. For row k, try each column c; it is safe if no earlier queen shares the column or either diagonal (|c - x[j]| != |k - j|).
- Solutions: 4-queens has 2, 8-queens has 92 (12 distinct under symmetry).
- Worst case O(N!) though heavy pruning applies.

### B. Subset Sum (Sum of Subsets)

Given weights w[1..n] and target M, find subsets summing to M.

- Sort weights ascending. At each node keep the current sum s and the remaining total r.
- Prune if s + w[next] > M (too heavy), or if s + r < M (cannot reach M).
- Worst case O(2^n).

### C. Graph (m-)Coloring

Color vertices with at most m colors so no adjacent vertices share a color. Assign colors vertex by vertex, check adjacency, backtrack on conflict. Worst case O(m^n). (Planar graphs need at most 4 colors.)

### D. Hamiltonian Cycle

Find a cycle visiting every vertex exactly once. Build the path vertex by vertex, check the candidate is adjacent to the previous and not already used; for the last vertex it must connect back to the start. Worst case O(n!).

### E. Others

Maze/rat-in-a-maze, Sudoku, permutations and combinations generation.

## 3.4 Branch and Bound (B&B)

### Idea

B&B is used for **optimization problems**. It explores the state-space tree but, at each node, computes a **bound** on the best value achievable in that subtree; nodes whose bound is worse than the best solution found so far are **pruned**.

### Components

- **Branching**: split a problem into subproblems (children).
- **Bounding**: a cheap estimate: _upper bound_ for maximization, _lower bound_ for minimization.
- **Pruning**: discard a node if its bound cannot beat the current best (incumbent).
- **Live node**: generated but children not yet expanded. **E-node**: node currently being expanded. **Dead node**: pruned or fully expanded.

### Search strategies

|   |   |   |
|---|---|---|
|Strategy|Live-node structure|Behavior|
|FIFO B&B|Queue|Breadth-first|
|LIFO B&B|Stack|Depth-first|
|**Least-Cost (LC) B&B**|Priority queue by cost/bound|Always expand the most promising node (best-first)|

### A. 0/1 Knapsack by B&B

- Sort items by value/weight descending.
- Upper bound at a node = value so far + fractional-knapsack value of the remaining items (an optimistic estimate).
- Branch: include item i or exclude it. Prune if upper bound <= best known value.

### B. Traveling Salesman Problem by B&B

- Lower bound at a node via a **reduced cost matrix**: subtract the row minimum from each row and the column minimum from each column; the sum of subtracted amounts is a lower bound on the tour cost.
- When extending an edge (i, j): set row i and column j to infinity, set the reverse edge to infinity, reduce again, and add the reduction cost plus matrix[i][j] to get the child's bound.
- Always expand the live node with the lowest bound (LC search).

### C. Others

Assignment problem, job scheduling, 15-puzzle (cost = depth + number of misplaced tiles).

### Backtracking vs Branch and Bound

|   |   |   |
|---|---|---|
|Aspect|Backtracking|Branch and Bound|
|Used for|Decision / enumeration (find all or any solution)|Optimization (best solution)|
|Traversal|DFS|BFS, DFS or best-first|
|Pruning based on|Feasibility (constraints)|Bound vs best-so-far value|
|Bounding function|Not required|Essential|
|Examples|N-Queens, Sudoku, subset sum|TSP, knapsack, assignment|

### Comparison of the four techniques

|   |   |   |   |
|---|---|---|---|
|Technique|Best for|Guarantees optimal?|Typical complexity|
|Dynamic Programming|Overlapping subproblems, optimal substructure|Yes|Polynomial / pseudo-polynomial|
|Greedy|Problems with greedy-choice property|Only when proven|Usually O(n log n)|
|Backtracking|Constraint satisfaction, enumeration|Finds all solutions|Exponential worst case|
|Branch and Bound|Hard optimization problems|Yes|Exponential worst case, good in practice|

## UNIT 4: Graph Algorithms

## 4.1 Elementary Graph Algorithms

### Graph basics

A graph G = (V, E) has |V| = n vertices and |E| = m edges. It may be directed or undirected, weighted or unweighted. A graph is **sparse** if m is about n, **dense** if m is about n^2.

### Representations

|   |   |   |   |   |
|---|---|---|---|---|
|Representation|Space|Edge check (u,v)|List neighbors of u|Best for|
|Adjacency matrix|O(V^2)|O(1)|O(V)|Dense graphs|
|Adjacency list|O(V + E)|O(deg(u))|O(deg(u))|Sparse graphs|

### Breadth-First Search (BFS)

- Explores level by level from a source s using a **queue**.
- Colors/marks vertices (white = undiscovered, gray = discovered, black = finished). Computes distance d[v] (number of edges) and parent π[v].
- **Time**: O(V + E) with adjacency lists.
- **Uses**: shortest paths in unweighted graphs, connected components, bipartite test, level-order.

### Depth-First Search (DFS)

- Goes as deep as possible, then backtracks; uses recursion/**stack**.
- Records **discovery time d[v]** and **finish time f[v]**.
- **Time**: O(V + E).
- **Edge classification** (directed graph): _tree_ edges, _back_ edges (to an ancestor, which means a cycle), _forward_ edges, _cross_ edges. In an undirected graph only tree and back edges occur.
- **Parenthesis theorem**: for any u, v the intervals [d[u], f[u]] and [d[v], f[v]] are either disjoint or one nested inside the other.
- A directed graph is acyclic **iff** DFS finds no back edge.

### Topological Sort

Linear ordering of vertices of a **DAG** such that for every edge (u, v), u comes before v.

- Run DFS and output vertices in **decreasing finish time** (or use Kahn's algorithm: repeatedly remove vertices of in-degree 0).
- **Time**: O(V + E). Applications: task scheduling, build dependencies, course prerequisites.

### Strongly Connected Components (SCC)

A strongly connected component is a maximal set of vertices in which every vertex is reachable from every other. **Kosaraju's algorithm**:

1. Run DFS on G, record finish times.
2. Compute the transpose graph G^T (reverse all edges).
3. Run DFS on G^T, taking vertices in decreasing order of finish time from step 1; each DFS tree is one SCC.

**Time**: O(V + E). (Tarjan's algorithm does it in one DFS pass.)

### Other elementary results

- **Articulation points** (cut vertices) and **bridges**: found with DFS low-link values in O(V + E).
- **Connected components** of an undirected graph: BFS/DFS or disjoint-set union.

## 4.2 Minimum Spanning Trees (MST)

### Definitions

A **spanning tree** of a connected undirected graph is an acyclic subgraph connecting all V vertices (it has exactly V - 1 edges). An **MST** is a spanning tree of minimum total edge weight. If all edge weights are distinct, the MST is unique.

### Generic MST algorithm and the cut property

Grow a set A of edges that is always a subset of some MST. An edge is **safe** if adding it keeps this true.

- **Cut property**: for any cut (S, V - S) that respects A, the **lightest edge crossing the cut** is safe.
- **Cycle property**: the heaviest edge on any cycle is not in any MST (if it is the unique heaviest).

### Kruskal's Algorithm (greedy, edge-based)

1. Sort all edges by weight ascending.
2. Initialize each vertex as its own set (**Union-Find / Disjoint Set**).
3. For each edge (u, v) in order: if Find(u) != Find(v), add the edge to the MST and Union the sets; otherwise skip it (it forms a cycle).
4. Stop when V - 1 edges are chosen.

**Time**: O(E log E) = O(E log V), dominated by sorting. Best for sparse graphs.

### Prim's Algorithm (greedy, vertex-based)

1. Start from any vertex; maintain a key[v] = minimum weight of an edge connecting v to the tree.
2. Repeatedly extract the vertex u with the smallest key (min-priority queue), add it to the tree, then relax keys of u's neighbors still outside the tree.

**Time**: O(E log V) with a binary heap; O(E + V log V) with a Fibonacci heap; O(V^2) with an adjacency matrix and array. Best for dense graphs.

### Kruskal vs Prim

|   |   |   |
|---|---|---|
|Aspect|Kruskal|Prim|
|Grows|A forest that merges into a tree|A single tree|
|Data structure|Union-Find|Priority queue|
|Works on|Needs edge list|Adjacency list or matrix|
|Better for|Sparse graphs|Dense graphs|
|Disconnected graph|Gives a minimum spanning forest|Covers only one component|

## 4.3 Single-Source Shortest Paths (SSSP)

### Problem

Given a weighted directed graph and source s, find the shortest path weight δ(s, v) to every vertex v.

### Core concepts

- **Optimal substructure**: a subpath of a shortest path is itself a shortest path.
- **Initialize**: d[s] = 0, d[v] = infinity, π[v] = NIL.
- **Relaxation of edge (u, v)**: if d[v] > d[u] + w(u, v), set d[v] = d[u] + w(u, v) and π[v] = u.
- **Negative edges** are allowed in some algorithms but a **negative-weight cycle** reachable from s makes shortest paths undefined.
- **Triangle inequality**: δ(s, v) <= δ(s, u) + w(u, v).

### Dijkstra's Algorithm (greedy)

**Requires all edge weights non-negative.**

1. Initialize; put all vertices in a min-priority queue keyed by d.
2. Repeatedly extract u with minimum d[u], mark it final, and relax all edges leaving u.

**Time**: O(V^2) with array; O((V + E) log V) with binary heap; O(E + V log V) with Fibonacci heap. **Fails** with negative edges because a finalized vertex might later be improved.

### Bellman-Ford Algorithm (dynamic programming)

Allows negative edge weights and **detects negative cycles**.

1. Initialize.
2. Repeat V - 1 times: relax **every** edge.
3. One more pass: if any edge can still be relaxed, a negative cycle reachable from s exists (return FALSE).

**Time**: O(VE). Reason: a shortest path has at most V - 1 edges, so V - 1 passes suffice.

### Shortest paths in a DAG

Topologically sort the vertices, then relax the outgoing edges of each vertex in that order. **Time**: O(V + E). Works with negative edges. (Longest path in a DAG: negate the weights, or use max in relaxation; used in critical-path analysis.)

### Comparison

|   |   |   |   |   |
|---|---|---|---|---|
|Algorithm|Negative edges|Negative cycle detection|Time|Technique|
|Dijkstra|No|No|O((V+E) log V)|Greedy|
|Bellman-Ford|Yes|Yes|O(VE)|DP|
|DAG shortest path|Yes|N/A (no cycles)|O(V+E)|Topological order|
|BFS|Only unweighted|N/A|O(V+E)|Queue|

## 4.4 All-Pairs Shortest Paths (APSP)

### Problem

Find the shortest path between **every pair** of vertices. Output is a V x V matrix.

### Naive approaches

- Run Dijkstra from each vertex: O(V (V + E) log V) (non-negative weights only).
- Run Bellman-Ford from each vertex: O(V^2 E), which is O(V^4) for dense graphs.
- **Matrix multiplication / repeated squaring** (min-plus product): O(V^3 log V).

### Floyd-Warshall Algorithm (DP)

Let d_ij^(k) = shortest path weight from i to j using only intermediate vertices from {1..k}.

- d_ij^(0) = w(i, j) (infinity if no edge, 0 if i = j).
- d_ij^(k) = min( d_ij^(k-1), d_ik^(k-1) + d_kj^(k-1) ).

```
for k = 1..n
  for i = 1..n
    for j = 1..n
      d[i][j] = min(d[i][j], d[i][k] + d[k][j])
```

- **Time**: Θ(V^3), **Space**: Θ(V^2) (updated in place).
- Handles negative edges; a negative cycle shows as d[i][i] < 0.
- **Transitive closure** (Warshall): replace min/+ with OR/AND to find reachability.
- Path reconstruction via a predecessor matrix π.

### Johnson's Algorithm (sparse graphs)

Works with negative edges (no negative cycles) and is faster than Floyd-Warshall on sparse graphs.

1. Add a new vertex s with zero-weight edges to every vertex; run **Bellman-Ford** from s to get h(v). (If it reports a negative cycle, stop.)
2. **Reweight**: w'(u, v) = w(u, v) + h(u) - h(v). All w' are >= 0, and shortest paths are preserved.
3. Run **Dijkstra** from every vertex using w'.
4. Convert back: δ(u, v) = δ'(u, v) - h(u) + h(v).

**Time**: O(V^2 log V + VE) with Fibonacci heap, or O(VE log V) with a binary heap.

### Which to use?

|   |   |
|---|---|
|Graph type|Best choice|
|Dense|Floyd-Warshall O(V^3)|
|Sparse, negative edges|Johnson's|
|Sparse, non-negative|Dijkstra from every vertex|

## 4.5 Traveling Salesman Problem (TSP)

### Problem

Given n cities and pairwise distances, find the **shortest tour that visits every city exactly once and returns to the start** (a minimum-weight Hamiltonian cycle). TSP is **NP-hard**; its decision version is NP-complete.

### Approaches

1. **Brute force**: try all (n-1)! tours. O(n!).
2. **Dynamic programming (Held-Karp)**: let C(S, j) = minimum cost of a path starting at city 1, visiting exactly the cities in subset S, and ending at j.
    - C({1}, 1) = 0
    - C(S, j) = min over i in S - {j} of { C(S - {j}, i) + d(i, j) }
    - Answer = min over j of { C(all, j) + d(j, 1) }.
    - **Time** O(n^2 2^n), **Space** O(n 2^n). Far better than n! but still exponential.
3. **Branch and Bound** with reduced cost matrix lower bounds (see Unit 3).
4. **Approximation algorithms** (Unit 5): for _metric_ TSP, MST-based 2-approximation and Christofides' 1.5-approximation.
5. **Heuristics**: nearest neighbor, 2-opt, genetic algorithms, simulated annealing (no guarantees).

### Important facts

- **Metric TSP**: distances satisfy the triangle inequality. Gives constant-factor approximations.
- **General TSP** (no triangle inequality) has **no constant-factor approximation** unless P = NP.

## 4.6 Maximum Flow

### Flow network

A directed graph G = (V, E) with a **source** s, a **sink** t, and a **capacity** c(u, v) >= 0 on each edge. A **flow** f satisfies:

1. **Capacity constraint**: 0 <= f(u, v) <= c(u, v).
2. **Flow conservation**: for every vertex other than s and t, flow in = flow out.

The **value** of a flow |f| is the net flow leaving s. The goal is to find a flow of maximum value.

### Residual graph

For a flow f, the **residual capacity** is c_f(u, v) = c(u, v) - f(u, v) (forward) and f(u, v) on the reverse edge (the ability to cancel flow). The **residual graph** G_f has edges with positive residual capacity. An **augmenting path** is a path from s to t in G_f; its **bottleneck** (minimum residual capacity on it) is the amount we can push.

### Ford-Fulkerson Method

1. Start with f = 0.
2. While there is an augmenting path p in G_f: push the bottleneck amount along p and update residual capacities.
3. Return f.

**Time**: O(E |f*|) for integer capacities, where |f*| is the max-flow value (can be bad when capacities are large; may not terminate for irrational capacities).

### Edmonds-Karp Algorithm

Ford-Fulkerson where the augmenting path is found by **BFS** (shortest path in number of edges).

- **Time**: O(V E^2), independent of capacities.
- Number of augmentations is O(VE).

(Dinic's algorithm improves to O(V^2 E) using level graphs and blocking flows.)

### Cuts and the Max-Flow Min-Cut Theorem

An **s-t cut** (S, T) partitions V with s in S and t in T. Its **capacity** is the sum of capacities of edges from S to T.

**Max-Flow Min-Cut Theorem**: The following are equivalent:

1. f is a maximum flow.
2. The residual graph G_f has no augmenting path.
3. |f| = c(S, T) for some cut (S, T).

Hence the value of the maximum flow equals the capacity of the minimum cut.

### Applications

- **Maximum bipartite matching**: add a source connected to all left vertices and a sink connected from all right vertices, all capacities 1; the max flow is the size of the maximum matching (integrality theorem gives an integer flow).
- Edge-disjoint paths, project selection, image segmentation, airline scheduling, baseball elimination.

## UNIT 5: Selected Topics

## 5.1 Randomized Algorithms

### Idea

A randomized algorithm uses **random numbers** to make decisions during execution. Its behavior depends on both the input and the random choices, so analysis is done on **expected** running time or **probability** of correctness, not on a fixed worst-case input.

### Two types

|   |   |   |   |
|---|---|---|---|
|Type|Output|Running time|Example|
|**Las Vegas**|Always correct|Random (expected time is bounded)|Randomized quicksort|
|**Monte Carlo**|May be wrong with small probability|Deterministic bound|Miller-Rabin primality test, Karger's min-cut|

A Monte Carlo algorithm's error can be reduced by **repeating** it independently k times (error shrinks exponentially, e.g. (1/2)^k).

### Why use randomization?

Simplicity, speed, and defeating adversarial inputs: no fixed input is consistently bad.

### A. Randomized Quicksort

Choose the pivot **uniformly at random**. Expected running time is **O(n log n)** for every input; worst case O(n^2) occurs with very small probability. Analysis: each pair of elements is compared at most once, and elements z_i and z_j are compared with probability 2/(j - i + 1), giving expected comparisons O(n log n) via the harmonic series.

### B. Randomized Selection (Quickselect)

Find the k-th smallest element with a random pivot. **Expected time O(n)**, worst case O(n^2).

### C. Miller-Rabin Primality Test (Monte Carlo)

For odd n, write n - 1 = 2^s · d. For a random base a, n passes if a^d = 1 (mod n) or a^(2^r d) = -1 (mod n) for some r < s. If n is prime it always passes; if n is composite it passes for at most 1/4 of bases. Repeating k times gives error <= 4^(-k). Time O(k log^3 n).

### D. Karger's Min-Cut Algorithm (Monte Carlo)

Repeatedly pick a random edge and **contract** it (merge its endpoints) until two super-vertices remain; the edges between them form a cut. One run finds a specific min-cut with probability at least 2/(n(n-1)); repeat O(n^2 log n) times for high probability of success.

### E. Other examples

Randomly built binary search trees (expected height O(log n)), skip lists, hashing (universal hashing), Freivalds' algorithm to verify matrix multiplication in O(n^2).

### Probabilistic tools used in analysis

Linearity of expectation, indicator random variables, Markov and Chernoff bounds.

## 5.2 String Matching

### Problem

Given a text T[1..n] and a pattern P[1..m], find all **shifts s** (0 <= s <= n - m) such that T[s+1..s+m] = P (a valid shift). Alphabet is Σ.

### A. Naive Algorithm

Try every shift and compare character by character.

- **Time**: O((n - m + 1) m) = O(nm) worst case. No preprocessing.

### B. Rabin-Karp Algorithm

Compare **hash values** first; verify with a character check only when hashes match (to rule out spurious hits).

- Treat strings as numbers in base d, hash = value mod q (q prime).
- **Rolling hash**: t_(s+1) = ( d (t_s - T[s+1] · h) + T[s+m+1] ) mod q, where h = d^(m-1) mod q. Updates the hash in O(1).
- **Time**: preprocessing O(m); matching **O(n + m) expected**, O(nm) worst case (many spurious hits). Good for **multiple pattern** search.

### C. Finite Automaton Matcher

Build a DFA whose state k means the longest prefix of P that is a suffix of the text read so far is of length k. Accepting state m means a match.

- **Preprocessing**: O(m |Σ|) (computing the transition function δ). **Matching**: O(n).

### D. Knuth-Morris-Pratt (KMP)

Avoids re-examining text characters after a mismatch by using the **prefix function (failure function)** π[q] = length of the longest proper prefix of P[1..q] that is also a suffix of P[1..q].

- On mismatch at pattern position q, shift to q = π[q] instead of restarting.
- **Preprocessing**: O(m). **Matching**: O(n). **Total**: O(n + m), worst case. The text pointer never moves backward.

Example: P = "ababaca" gives π = [0, 0, 1, 2, 3, 0, 1].

### E. Boyer-Moore (awareness)

Compares the pattern **right to left**, using the **bad-character rule** and **good-suffix rule** to skip ahead. Often sublinear in practice (about O(n/m) best case), worst case O(nm) (O(n + m) with extra rules).

### Comparison

|   |   |   |   |
|---|---|---|---|
|Algorithm|Preprocessing|Matching (worst case)|Remark|
|Naive|0|O(nm)|Simple|
|Rabin-Karp|O(m)|O(nm), expected O(n + m)|Hashing; multiple patterns|
|Finite automaton|O(m Σ)|O(n)|Large preprocessing|
|KMP|O(m)|O(n)|Linear worst case|
|Boyer-Moore|O(m + Σ)|O(nm) typical, fast in practice|Best in practice|

## 5.3 Non-deterministic Algorithms: P, NP, NP-Hard and NP-Completeness

### Types of problems

- **Decision problem**: answer is yes/no (e.g., "does graph G have a Hamiltonian cycle?").
- **Optimization problem**: find the best solution; each has a decision version (e.g., "is there a tour of cost <= k?").

### Polynomial vs exponential time

An algorithm is **polynomial time** if its running time is O(n^k) for a constant k in the input size n. These are considered _tractable_. Exponential times (2^n, n!) are _intractable_ for large n.

### Non-deterministic algorithms

A **non-deterministic algorithm** has special operations:

- **Choice(S)**: arbitrarily returns an element of S (the "guess").
- **Failure()**: signals unsuccessful completion.
- **Success()**: signals successful completion.

It always makes the choice that leads to success, if any exists. Typically it has two phases: **guessing** a candidate solution (non-deterministic) and **verifying** it (deterministic, polynomial time). A non-deterministic machine can be thought of as exploring all branches simultaneously.

### Complexity classes

- **P**: decision problems solvable by a **deterministic** algorithm in polynomial time (sorting, shortest path, MST, matching, linear programming).
- **NP** (Nondeterministic Polynomial): decision problems whose solutions can be **verified in polynomial time** given a certificate (equivalently, solvable in polynomial time by a non-deterministic algorithm). Examples: SAT, Hamiltonian cycle, clique, subset sum, graph coloring.
- **P is a subset of NP** (a solver can verify by solving). Whether **P = NP** is the biggest open problem in computer science.
- **co-NP**: problems whose complement is in NP (the "no" instances have short certificates).

### Reductions

Problem A **reduces** to problem B (A <=_p B) if there is a polynomial-time computable function f that maps every instance x of A to an instance f(x) of B such that x is a yes-instance of A **iff** f(x) is a yes-instance of B.

- Meaning: if B is solvable in polynomial time, so is A. B is "at least as hard" as A.
- Reductions are **transitive**.

### NP-Hard and NP-Complete

- **NP-Hard**: a problem H is NP-hard if **every** problem in NP reduces to H in polynomial time. It need not be in NP itself and need not be a decision problem (e.g., the halting problem, optimization TSP).
- **NP-Complete (NPC)**: a problem that is **both in NP and NP-hard**. These are the hardest problems in NP.
- If any NP-complete problem is solvable in polynomial time, then **P = NP**.

```
If P != NP:   P  |  NP-Complete  (inside NP)  |  NP-Hard extends beyond NP
If P  = NP:   P = NP = NP-Complete (except trivial languages)
```

### Proving a problem L is NP-complete

1. Show **L is in NP** (give a polynomial-time verifier for a certificate).
2. Show **L is NP-hard**: pick a known NP-complete problem L' and give a polynomial-time reduction L' <=_p L.

### Cook's Theorem (Cook-Levin)

**SAT (Boolean satisfiability) is NP-complete.** This was the first NP-complete problem; every NP problem reduces to SAT by encoding the computation of a non-deterministic Turing machine as a Boolean formula. All other NP-completeness proofs build on it.

### Chain of reductions (standard)

```
SAT  ->  3-SAT  ->  Clique  ->  Vertex Cover  ->  Hamiltonian Cycle  ->  TSP
                                 3-SAT -> Subset Sum -> Partition / Knapsack
                                 Vertex Cover <-> Independent Set (complements)
```

### Important NP-complete problems

|   |   |
|---|---|
|Problem|Question|
|SAT / 3-SAT|Is there a truth assignment making the formula true (3 literals per clause)?|
|Clique|Does G have a clique (complete subgraph) of size k?|
|Vertex Cover|Is there a set of k vertices touching every edge?|
|Independent Set|Is there a set of k mutually non-adjacent vertices?|
|Hamiltonian Cycle|Is there a cycle visiting every vertex exactly once?|
|TSP (decision)|Is there a tour of cost <= k?|
|Subset Sum / Partition|Is there a subset with sum exactly t?|
|0/1 Knapsack (decision)|Can value >= V be reached within capacity?|
|Graph Coloring (k >= 3)|Can the graph be colored with k colors?|

**Note**: 2-SAT is in P, while 3-SAT is NP-complete. Graph 2-coloring is in P; 3-coloring is NP-complete. Shortest path is in P but _longest simple path_ is NP-complete.

### Summary table

|   |   |
|---|---|
|Class|Meaning|
|P|Solvable in polynomial time|
|NP|Verifiable in polynomial time|
|NP-Hard|At least as hard as every problem in NP|
|NP-Complete|In NP and NP-hard|

## 5.4 Approximation Algorithms

### Idea

For NP-hard optimization problems we cannot expect exact polynomial solutions, so we find **near-optimal solutions in polynomial time** with a proven guarantee.

### Approximation ratio

An algorithm has **approximation ratio ρ(n)** if for every input of size n, its solution cost C satisfies _max(C / C, C_ / C) <= ρ(n)**, where C* is the optimal cost. For minimization, C <= ρ C*; for maximization, C >= C*/ρ. An algorithm with ratio ρ is a **ρ-approximation**.

- **PTAS** (Polynomial-Time Approximation Scheme): for any fixed ε > 0 gives a (1 + ε)-approximation in time polynomial in n.
- **FPTAS**: running time polynomial in both n and 1/ε (e.g., knapsack).

### A. Vertex Cover: 2-approximation

Repeatedly pick an arbitrary uncovered edge (u, v), add **both** u and v to the cover, and remove all edges incident to u or v.

- **Ratio 2**: the picked edges form a matching; any optimal cover must include at least one endpoint of each, so |OPT| >= (number of picked edges) and our cover has 2 × that many vertices.
- **Time**: O(V + E).

### B. Metric TSP: 2-approximation (MST-based)

1. Compute an MST T of the graph.
2. Do a **preorder walk** of T and list vertices in that order (shortcutting repeats); this is the tour H.

- Cost(MST) <= Cost(OPT tour) (removing one edge from the optimal tour gives a spanning tree).
- A full walk of the tree costs 2 × Cost(MST), and shortcuts do not increase cost because of the **triangle inequality**.
- So Cost(H) <= 2 × Cost(OPT). **Time** O(E log V).

**Christofides' algorithm** reaches ratio **1.5**: build the MST, compute a minimum-weight perfect matching on the odd-degree vertices, combine to get an Eulerian multigraph, take an Euler tour and shortcut it.

### C. Set Cover: greedy, ratio ln n (H_n)

Repeatedly pick the set that covers the **most uncovered elements**. Gives an H(max set size) <= ln n + 1 approximation. Essentially best possible unless P = NP.

### D. Other examples

- **Bin packing**: First Fit Decreasing, about 11/9 OPT + 6/9.
- **Knapsack**: FPTAS via DP with scaled values.
- **Max-3SAT**: random assignment satisfies 7/8 of clauses in expectation.
- **Load balancing / scheduling**: list scheduling is a 2-approximation (Graham).

### Inapproximability

General TSP has no constant-factor approximation unless P = NP; Clique cannot be approximated within n^(1-ε) unless P = NP.

## 5.5 PRAM Algorithms

### Parallel computation model

A **PRAM (Parallel Random Access Machine)** has p identical processors, each a RAM, that operate **synchronously** (every step all processors execute one instruction together) and share a **common memory**, where any cell is accessed in unit time. It abstracts away communication cost, making it an idealized model for designing parallel algorithms.

### Memory access variants

|   |   |   |   |
|---|---|---|---|
|Model|Concurrent read|Concurrent write|Strength|
|**EREW**|Not allowed|Not allowed|Weakest (most realistic)|
|**CREW**|Allowed|Not allowed|Middle|
|**ERCW**|Not allowed|Allowed|Rare|
|**CRCW**|Allowed|Allowed|Strongest|

CRCW write-conflict rules: **Common** (all writers must write the same value), **Arbitrary** (one chosen arbitrarily succeeds), **Priority** (lowest-index processor wins), **Combining/Sum** (a function of the values is stored). Power order: EREW <= CREW <= CRCW. Any CRCW algorithm can be simulated on EREW with an O(log p) slowdown.

### Performance measures

- **T_p(n)**: parallel time using p processors; **T_1(n)**: best sequential time.
- **Speedup** S = T_1 / T_p. **Efficiency** E = S / p.
- **Work (cost)** W = p × T_p. An algorithm is **work-optimal** if W = O(T_1).
- **Work-Time (Brent's) theorem**: if an algorithm does W total operations in T parallel steps, it can run on p processors in time O(W/p + T).
- A problem is in **NC** (Nick's Class) if solvable in polylogarithmic time (log^k n) using polynomially many processors; it is the class of efficiently parallelizable problems.

### A. Parallel sum / reduction (EREW)

Sum n numbers with n/2 processors by pairing: in each round, active processors add pairs. Step j adds elements 2^(j-1) apart. **Time O(log n)**, processors n/2, work O(n log n) (work-optimal version uses n/log n processors, each first summing log n elements locally, giving time O(log n) and work O(n)).

### B. Parallel prefix sums (scan)

Compute S[i] = A[1] + ... + A[i] for all i.

- **Pointer-jumping / doubling method**: in step j, each processor adds the value from 2^(j-1) positions to its left. **Time O(log n)** with n processors (work O(n log n)).
- Work-optimal **balanced-tree (up-sweep/down-sweep)** version: O(log n) time, O(n) work.

### C. List ranking by pointer jumping

Given a linked list stored in an array, compute each node's distance from the end. Repeat: rank[i] = rank[i] + rank[next[i]]; next[i] = next[next[i]]. After log n rounds every node points to the end. **Time O(log n)**, n processors, EREW.

### D. Finding the maximum

- CREW/EREW tree reduction: O(log n) time with n/2 processors.
- **CRCW** (Common): O(1) time with n^2 processors by comparing all pairs and writing the losers' flags.

### E. Other PRAM algorithms

Parallel merge and merge sort (O(log n) with n processors, Cole's algorithm), matrix multiplication (O(log n) time with n^3 processors on CREW), parallel BFS/connected components, Euler tour technique on trees.

### Key takeaways

- Think in terms of **time, processors, and work**.
- **Doubling / pointer jumping** and **balanced binary trees** are the standard PRAM techniques.
- The PRAM ignores communication and synchronization costs, so real machines may differ.

---

## Quick Revision: Complexity Cheat-Sheet

|   |   |
|---|---|
|Algorithm|Time|
|Matrix chain|O(n^3)|
|LCS|O(mn)|
|0/1 Knapsack (DP)|O(nW)|
|Fractional knapsack / Activity selection / Huffman|O(n log n)|
|BFS / DFS / Topological sort / SCC|O(V + E)|
|Kruskal|O(E log V)|
|Prim (binary heap)|O(E log V)|
|Dijkstra (binary heap)|O((V+E) log V)|
|Bellman-Ford|O(VE)|
|Floyd-Warshall|O(V^3)|
|Johnson|O(VE log V)|
|Held-Karp TSP|O(n^2 2^n)|
|Edmonds-Karp|O(VE^2)|
|KMP|O(n + m)|
|Rabin-Karp|O(n + m) expected|

---

# QUESTIONS

Each question follows the same layout: **Statement**, **What is the problem**, **How it is solved**, **Algorithm**, **Pseudocode**.

## Q1. Bubble Sort

**Statement**: Explain Bubble Sort with algorithm and pseudocode. Give its time complexity.

**What is the problem**: Given an array A[1..n], rearrange it into non-decreasing order (the sorting problem).

**How it is solved**: Repeatedly walk through the array comparing **adjacent** elements and swapping them if they are in the wrong order. After pass i, the i-th largest element has "bubbled up" to its final position at the end. If a full pass makes no swap, the array is sorted and we stop early.

**Algorithm**:

1. For i = 1 to n-1 (passes), set swapped = false.
2. For j = 1 to n-i, compare A[j] and A[j+1]; swap if A[j] > A[j+1] and set swapped = true.
3. If swapped is false after a pass, stop.

**Pseudocode**:

```
BubbleSort(A, n)
    for i = 1 to n-1
        swapped = false
        for j = 1 to n-i
            if A[j] > A[j+1]
                swap A[j], A[j+1]
                swapped = true
        if swapped == false
            break
```

**Complexity**: Worst/average O(n^2); best O(n) (already sorted, with early exit). Space O(1). **Stable**, in-place.

## Q2. Selection Sort

**Statement**: Explain Selection Sort with algorithm and pseudocode.

**What is the problem**: Sort an array A[1..n] in non-decreasing order.

**How it is solved**: Divide the array into a sorted prefix and an unsorted suffix. In each pass, **select the minimum** element of the unsorted part and swap it into the first position of that part. Exactly n-1 swaps are needed.

**Algorithm**:

1. For i = 1 to n-1, assume the minimum is at index i.
2. Scan j = i+1 to n; if A[j] < A[min], set min = j.
3. Swap A[i] with A[min].

**Pseudocode**:

```
SelectionSort(A, n)
    for i = 1 to n-1
        min = i
        for j = i+1 to n
            if A[j] < A[min]
                min = j
        swap A[i], A[min]
```

**Complexity**: O(n^2) in all cases (best, average, worst); O(1) space; not stable (standard version); only O(n) swaps.

## Q3. Merge Sort

**Statement**: Explain Merge Sort using the divide and conquer technique. Write the algorithm and pseudocode and derive its complexity.

**What is the problem**: Sort an array A[1..n] efficiently, in O(n log n).

**How it is solved** (divide and conquer):

- **Divide**: split the array into two halves.
- **Conquer**: recursively sort each half.
- **Combine**: **merge** the two sorted halves into one sorted array using two pointers.

**Algorithm**:

1. If the subarray has one element (p >= r), return.
2. Find the middle q = floor((p + r) / 2).
3. Sort A[p..q] and A[q+1..r] recursively.
4. Merge the two sorted halves.

**Pseudocode**:

```
MergeSort(A, p, r)
    if p < r
        q = floor((p + r) / 2)
        MergeSort(A, p, q)
        MergeSort(A, q+1, r)
        Merge(A, p, q, r)

Merge(A, p, q, r)
    L = A[p..q], R = A[q+1..r]   // copies, append sentinel infinity
    i = 1, j = 1
    for k = p to r
        if L[i] <= R[j]
            A[k] = L[i]; i = i + 1
        else
            A[k] = R[j]; j = j + 1
```

**Complexity**: Recurrence T(n) = 2T(n/2) + O(n), so **O(n log n)** in best, average and worst cases. Space O(n). **Stable**.

## Q4. Quick Sort

**Statement**: Explain Quick Sort with algorithm and pseudocode. Analyze best, worst and average cases.

**What is the problem**: Sort an array in place, in O(n log n) on average.

**How it is solved** (divide and conquer): Choose a **pivot** and **partition** the array so that elements <= pivot are on its left and elements > pivot on its right; the pivot is then in its final position. Recursively sort the two parts. No merge step is needed.

**Algorithm**:

1. Pick pivot (here the last element, A[r]).
2. Partition: keep index i for the boundary of the "<= pivot" region; scan j from p to r-1 and swap A[j] into that region when A[j] <= pivot.
3. Place the pivot at position i+1; recurse on both sides.

**Pseudocode**:

```
QuickSort(A, p, r)
    if p < r
        q = Partition(A, p, r)
        QuickSort(A, p, q-1)
        QuickSort(A, q+1, r)

Partition(A, p, r)
    pivot = A[r]
    i = p - 1
    for j = p to r-1
        if A[j] <= pivot
            i = i + 1
            swap A[i], A[j]
    swap A[i+1], A[r]
    return i + 1
```

**Complexity**:

- Best / average: T(n) = 2T(n/2) + O(n) gives **O(n log n)**.
- Worst (already sorted, bad pivots): T(n) = T(n-1) + O(n) gives **O(n^2)**.
- Space O(log n) stack on average; in place; not stable. A **random pivot** makes the worst case very unlikely.

## Q5. Heap Sort

**Statement**: Explain Heap Sort with algorithm and pseudocode.

**What is the problem**: Sort an array in O(n log n) time using O(1) extra space.

**How it is solved**: Use a **binary max-heap** (a complete binary tree stored in an array where every parent >= its children; for node i, children are 2i and 2i+1). Build a max-heap from the array, then repeatedly swap the root (maximum) with the last element, shrink the heap by one, and restore the heap property with **Max-Heapify**.

**Algorithm**:

1. **Build-Max-Heap**: for i = floor(n/2) down to 1, call Max-Heapify(A, i).
2. For i = n down to 2: swap A[1] and A[i]; decrease heap size; call Max-Heapify(A, 1).

**Pseudocode**:

```
HeapSort(A, n)
    BuildMaxHeap(A, n)
    heapSize = n
    for i = n down to 2
        swap A[1], A[i]
        heapSize = heapSize - 1
        MaxHeapify(A, 1, heapSize)

BuildMaxHeap(A, n)
    for i = floor(n/2) down to 1
        MaxHeapify(A, i, n)

MaxHeapify(A, i, heapSize)
    l = 2i;  r = 2i + 1;  largest = i
    if l <= heapSize and A[l] > A[largest]  largest = l
    if r <= heapSize and A[r] > A[largest]  largest = r
    if largest != i
        swap A[i], A[largest]
        MaxHeapify(A, largest, heapSize)
```

**Complexity**: Build-heap O(n); n-1 heapify calls each O(log n), so total **O(n log n)** in all cases. O(1) space, in place, not stable.

## Q6. Radix Sort

**Statement**: Explain Radix Sort with algorithm and pseudocode.

**What is the problem**: Sort n integers (or fixed-length keys) of d digits without comparing whole keys.

**How it is solved**: Sort the numbers **digit by digit**, starting from the **least significant digit (LSD)** to the most significant, using a **stable** sort (usually Counting Sort) for each digit. Stability ensures earlier-digit order is preserved among ties.

**Algorithm**:

1. Find the number of digits d of the largest key.
2. For each digit position from 1 (units) to d: stably sort the whole array by that digit.

**Pseudocode**:

```
RadixSort(A, d)
    for i = 1 to d              // i = 1 is the least significant digit
        use a stable sort (CountingSort) to sort A on digit i
```

**Example**: 170, 45, 75, 90 sorts by units digit: 170, 90, 45, 75; then by tens digit: 45, 170, 75, 90; then hundreds: 45, 75, 90, 170.

**Complexity**: O(d (n + k)) where k is the digit range (10 for decimal). Linear when d and k are constant. Space O(n + k). Stable.

## Q7. Counting Sort

**Statement**: Explain Counting Sort with algorithm and pseudocode.

**What is the problem**: Sort n integers whose values lie in a small known range 0..k, in linear time.

**How it is solved**: It is **not comparison based**. Count how many times each value occurs, convert the counts into **cumulative counts** (the cumulative count of v = the number of elements <= v, which is the last position of v in the output), then place each element into its correct position scanning the input **from right to left** to keep the sort stable.

**Algorithm**:

1. Create count array C[0..k] = 0; for each A[j], increment C[A[j]].
2. For i = 1 to k: C[i] = C[i] + C[i-1].
3. For j = n down to 1: B[C[A[j]]] = A[j]; C[A[j]] = C[A[j]] - 1.
4. B is the sorted output.

**Pseudocode**:

```
CountingSort(A, B, n, k)
    let C[0..k] be a new array
    for i = 0 to k
        C[i] = 0
    for j = 1 to n
        C[A[j]] = C[A[j]] + 1
    for i = 1 to k
        C[i] = C[i] + C[i-1]
    for j = n down to 1
        B[C[A[j]]] = A[j]
        C[A[j]] = C[A[j]] - 1
```

**Complexity**: **O(n + k)** time, O(n + k) space. Stable. Good when k = O(n); poor when the range k is huge.

## Q8. Bucket Sort

**Statement**: Explain Bucket Sort with algorithm and pseudocode.

**What is the problem**: Sort n real numbers that are **uniformly distributed** over the interval [0, 1) in expected linear time.

**How it is solved**: Divide [0, 1) into n equal-sized **buckets**. Distribute each element into bucket floor(n · A[i]). Since input is uniform, each bucket has few elements. Sort each bucket (usually Insertion Sort), then **concatenate** the buckets in order.

**Algorithm**:

1. Create n empty buckets B[0..n-1].
2. For each A[i], insert it into B[floor(n · A[i])].
3. Sort every bucket with insertion sort.
4. Concatenate B[0], B[1], ..., B[n-1].

**Pseudocode**:

```
BucketSort(A, n)
    let B[0..n-1] be a new array of empty lists
    for i = 1 to n
        insert A[i] into list B[floor(n * A[i])]
    for i = 0 to n-1
        InsertionSort(B[i])
    concatenate B[0], B[1], ..., B[n-1] in order
```

**Complexity**: Expected **O(n)** for uniform input; worst case O(n^2) (all elements in one bucket). Space O(n). Stable if the bucket sort is stable.

## Q9. Strassen's Matrix Multiplication

**Statement**: Explain Strassen's matrix multiplication algorithm. Write its algorithm, pseudocode and complexity, and compare it with the conventional method.

**What is the problem**: Multiply two n x n matrices A and B to get C = A · B. The standard method computes each of the n^2 entries with n multiplications, so it takes **O(n^3)**.

**How it is solved** (divide and conquer): Assume n is a power of 2 (pad with zeros otherwise). Split each matrix into four n/2 x n/2 blocks:

A = [A11 A12; A21 A22], B = [B11 B12; B21 B22], C = [C11 C12; C21 C22].

The straightforward divide and conquer needs **8** multiplications of half-size matrices: T(n) = 8T(n/2) + O(n^2) = O(n^3), no gain. Strassen reduces this to **7** multiplications using extra additions and subtractions.

**Algorithm**:

1. Divide A, B, C into n/2 x n/2 blocks.
2. Compute the seven products:
    - M1 = (A11 + A22)(B11 + B22)
    - M2 = (A21 + A22) B11
    - M3 = A11 (B12 - B22)
    - M4 = A22 (B21 - B11)
    - M5 = (A11 + A12) B22
    - M6 = (A21 - A11)(B11 + B12)
    - M7 = (A12 - A22)(B21 + B22)
3. Combine:
    - C11 = M1 + M4 - M5 + M7
    - C12 = M3 + M5
    - C21 = M2 + M4
    - C22 = M1 - M2 + M3 + M6

**Pseudocode**:

```
Strassen(A, B, n)
    if n == 1
        return A * B
    divide A, B into n/2 x n/2 blocks A11..A22, B11..B22
    M1 = Strassen(A11 + A22, B11 + B22, n/2)
    M2 = Strassen(A21 + A22, B11,       n/2)
    M3 = Strassen(A11,       B12 - B22, n/2)
    M4 = Strassen(A22,       B21 - B11, n/2)
    M5 = Strassen(A11 + A12, B22,       n/2)
    M6 = Strassen(A21 - A11, B11 + B12, n/2)
    M7 = Strassen(A12 - A22, B21 + B22, n/2)
    C11 = M1 + M4 - M5 + M7
    C12 = M3 + M5
    C21 = M2 + M4
    C22 = M1 - M2 + M3 + M6
    return C
```

**Complexity**: T(n) = 7T(n/2) + O(n^2), so by the Master theorem T(n) = O(n^(log2 7)) = **O(n^2.81)**. It beats O(n^3) for large n but has larger constants and lower numerical stability, so it is used for big matrices.

## Q10. Convex Hull Problem

**Statement**: Explain the convex hull problem. Write the Graham Scan algorithm with pseudocode and complexity.

**What is the problem**: Given a set Q of n points in the plane, find the **convex hull**: the smallest convex polygon containing all points (like a rubber band stretched around nails). The output is the hull's vertices in order.

**How it is solved** (Graham Scan, greedy with a stack):

- Pick the point p0 with the **lowest y-coordinate** (leftmost if tied); it is certainly on the hull.
- Sort the remaining points by **polar angle** around p0 (counter-clockwise).
- Process points in this order using a stack. For each point, while the last two points on the stack and the new point make a **non-left turn** (clockwise or collinear, found by the sign of the cross product), pop the stack. Then push the new point.
- The stack at the end holds the hull.

**Cross product test**: for points a, b, c: cross = (b.x - a.x)(c.y - a.y) - (b.y - a.y)(c.x - a.x). cross > 0 means a left turn (keep), cross <= 0 means pop.

**Algorithm**:

1. Find p0 (lowest y).
2. Sort other points by polar angle w.r.t. p0.
3. Push p0, p1, p2 on a stack S.
4. For i = 3 to n-1: while the turn (second-from-top, top, pi) is not a left turn, pop; push pi.
5. Return S.

**Pseudocode**:

```
GrahamScan(Q)
    p0 = point with minimum y (leftmost if tie)
    sort remaining points by polar angle around p0: p1, p2, ..., p(n-1)
    S = empty stack
    push(S, p0); push(S, p1); push(S, p2)
    for i = 3 to n-1
        while size(S) >= 2 and cross(nextToTop(S), top(S), pi) <= 0
            pop(S)
        push(S, pi)
    return S
```

**Complexity**: Sorting O(n log n) dominates; the scan is O(n) (each point is pushed and popped at most once). Total **O(n log n)**. **Jarvis March** (gift wrapping) is the alternative with O(nh), where h is the number of hull points.

## Q11. Activity Selection Problem

**Statement**: Explain the activity selection problem and solve it with the greedy method. Write the algorithm and pseudocode.

**What is the problem**: Given n activities, each with start time s[i] and finish time f[i], all needing one shared resource (e.g. a hall), select the **maximum number of mutually compatible (non-overlapping) activities**.

**How it is solved** (greedy): Sort activities by **finish time**. Select the first one. Then repeatedly select the next activity whose start time is >= the finish time of the last selected activity. Choosing the earliest-finishing activity leaves the most room for later ones; correctness follows from an exchange argument.

**Algorithm**:

1. Sort activities in increasing order of finish time.
2. Select the first activity; set last = its finish time.
3. For each remaining activity i: if s[i] >= last, select i and set last = f[i].

**Pseudocode**:

```
ActivitySelector(s, f, n)      // activities sorted by f
    A = {1}
    k = 1
    for m = 2 to n
        if s[m] >= f[k]
            A = A union {m}
            k = m
    return A
```

**Example**: (s, f) = (1,4), (3,5), (0,6), (5,7), (3,9), (5,9), (6,10), (8,11), (8,12), (2,14), (12,16) gives selected activities (1,4), (5,7), (8,11), (12,16), so 4 activities.

**Complexity**: O(n log n) for sorting, O(n) for the selection.

## Q12. 0/1 Knapsack

**Statement**: Solve the 0/1 knapsack problem using dynamic programming. Write the algorithm and pseudocode.

**What is the problem**: Given n items with weights w[i] and values v[i], and a knapsack of capacity W, choose a subset of items (each item taken **entirely or not at all**) with total weight <= W and **maximum total value**.

**How it is solved** (dynamic programming): Let K[i][j] be the maximum value using the first i items with capacity j. For item i, either skip it, or take it (if it fits) and add its value to the best for the remaining capacity:

- K[0][j] = 0 and K[i][0] = 0
- if w[i] > j: K[i][j] = K[i-1][j]
- else: K[i][j] = max( K[i-1][j], v[i] + K[i-1][j - w[i]] )

The answer is K[n][W]. To find which items were chosen, trace back: if K[i][j] != K[i-1][j], item i was taken, and move to j - w[i].

**Algorithm**:

1. Build table K with (n+1) rows and (W+1) columns, row 0 and column 0 are zero.
2. Fill row by row using the recurrence.
3. K[n][W] is the optimal value; backtrack to list the items.

**Pseudocode**:

```
Knapsack01(w, v, n, W)
    for j = 0 to W: K[0][j] = 0
    for i = 1 to n
        K[i][0] = 0
        for j = 1 to W
            if w[i] <= j
                K[i][j] = max(K[i-1][j], v[i] + K[i-1][j - w[i]])
            else
                K[i][j] = K[i-1][j]
    return K[n][W]

// Trace back
j = W
for i = n down to 1
    if K[i][j] != K[i-1][j]
        print item i
        j = j - w[i]
```

**Complexity**: **O(nW)** time and space (pseudo-polynomial). Space can be cut to O(W) if only the value is needed.

## Q13. Fractional Knapsack

**Statement**: Solve the fractional knapsack problem using the greedy method. Write the algorithm and pseudocode.

**What is the problem**: Same setting as 0/1 knapsack, but items **can be broken**: a fraction x[i] in [0, 1] of item i may be taken. Maximize the total value with total weight <= W.

**How it is solved** (greedy): Compute the **value-to-weight ratio** v[i]/w[i] for each item. Sort items in decreasing order of ratio. Take whole items while they fit; for the first item that does not fit, take the fraction that fills the remaining capacity. This is optimal because the highest-ratio items give the most value per unit of capacity.

**Algorithm**:

1. Compute ratio r[i] = v[i] / w[i] and sort in decreasing order.
2. Set remaining capacity = W and total value = 0.
3. For each item in order: if w[i] <= remaining, take all of it; otherwise take remaining / w[i] of it and stop.

**Pseudocode**:

```
FractionalKnapsack(v, w, n, W)
    sort items by v[i]/w[i] in decreasing order
    for i = 1 to n: x[i] = 0
    remaining = W
    for i = 1 to n
        if w[i] <= remaining
            x[i] = 1
            remaining = remaining - w[i]
        else
            x[i] = remaining / w[i]
            break
    return sum of x[i] * v[i]
```

**Example**: W = 50, items (v, w) = (60, 10), (100, 20), (120, 30). Ratios 6, 5, 4. Take items 1 and 2 fully (weight 30, value 160), then 20/30 of item 3 (value 80). Total = 240.

**Complexity**: O(n log n) for sorting (O(n) selection afterward).

## Q14. Minimum Spanning Tree (Prim's and Kruskal's)

**Statement**: Explain Prim's and Kruskal's algorithms for finding a minimum spanning tree. Give algorithms, pseudocode and complexity.

**What is the problem**: Given a connected, undirected, weighted graph G = (V, E), find a **spanning tree** (connects all vertices, V - 1 edges, no cycle) with **minimum total weight**.

**How it is solved**: Both are greedy and use the **cut property**: the lightest edge crossing any cut that respects the chosen edges is safe to add.

### Kruskal's Algorithm (edge-based)

Sort all edges by weight and add the next cheapest edge if it does not create a cycle (checked with **Union-Find**).

**Algorithm**:

1. Sort edges in non-decreasing order of weight.
2. Make each vertex its own set.
3. For each edge (u, v) in order: if Find(u) != Find(v), add the edge and Union(u, v).
4. Stop after V - 1 edges.

**Pseudocode**:

```
Kruskal(G, w)
    A = empty set
    for each vertex v in V: MakeSet(v)
    sort edges of E by weight w
    for each edge (u, v) in sorted order
        if FindSet(u) != FindSet(v)
            A = A union {(u, v)}
            Union(u, v)
    return A
```

**Complexity**: O(E log E) = O(E log V).

### Prim's Algorithm (vertex-based)

Start from a root vertex and grow a single tree by repeatedly adding the cheapest edge connecting a tree vertex to a non-tree vertex.

**Algorithm**:

1. Set key[v] = infinity for all v; key[root] = 0; put all vertices in a min-priority queue Q.
2. Extract u with the smallest key; add it to the tree.
3. For each neighbor v of u still in Q: if w(u, v) < key[v], set parent[v] = u and key[v] = w(u, v).
4. Repeat until Q is empty.

**Pseudocode**:

```
Prim(G, w, root)
    for each u in V
        key[u] = infinity;  parent[u] = NIL
    key[root] = 0
    Q = V      // min-priority queue on key
    while Q is not empty
        u = ExtractMin(Q)
        for each v in Adj[u]
            if v in Q and w(u, v) < key[v]
                parent[v] = u
                key[v] = w(u, v)
    // MST edges are (v, parent[v])
```

**Complexity**: O(E log V) with a binary heap, O(V^2) with an array.

**Comparison**: Kruskal is better for sparse graphs, Prim for dense graphs.

## Q15. Single-Source Shortest Path

**Statement**: Explain the single-source shortest path problem. Discuss relaxation and the algorithms used to solve it.

**What is the problem**: Given a weighted directed graph G = (V, E) and a source vertex s, find the minimum-weight path from s to **every** other vertex.

**How it is solved**: All algorithms maintain d[v], the current estimate of the distance from s to v, and parent π[v]. They start with d[s] = 0, d[v] = infinity, and repeatedly apply **relaxation**: if going through u gives a shorter route to v, update it. The algorithms differ in the order of relaxation:

- **Dijkstra**: greedy, relaxes edges of the closest unfinished vertex (non-negative weights).
- **Bellman-Ford**: relaxes all edges V - 1 times (negative weights allowed, detects negative cycles).
- **DAG shortest path**: relax edges in topological order, O(V + E).

**Algorithm** (generic):

1. Initialize-Single-Source.
2. Repeatedly relax edges in some order until no estimate changes.

**Pseudocode**:

```
InitializeSingleSource(G, s)
    for each v in V
        d[v] = infinity
        pi[v] = NIL
    d[s] = 0

Relax(u, v, w)
    if d[v] > d[u] + w(u, v)
        d[v] = d[u] + w(u, v)
        pi[v] = u

DagShortestPaths(G, w, s)
    topologically sort the vertices of G
    InitializeSingleSource(G, s)
    for each vertex u in topological order
        for each v in Adj[u]
            Relax(u, v, w)
```

**Complexity**: Dijkstra O((V + E) log V); Bellman-Ford O(VE); DAG O(V + E). A negative cycle reachable from s makes shortest paths undefined.

## Q16. All-Pairs Shortest Path (Floyd-Warshall)

**Statement**: Explain the Floyd-Warshall algorithm for the all-pairs shortest path problem. Give the algorithm, pseudocode and complexity.

**What is the problem**: Given a weighted directed graph with n vertices (negative edges allowed, but no negative cycles), find the shortest path distance between **every pair** of vertices.

**How it is solved** (dynamic programming): Let D^(k)[i][j] = shortest path weight from i to j using only intermediate vertices from {1, ..., k}. For each new vertex k, the shortest path either avoids k or goes through k (i to k, then k to j):

D^(k)[i][j] = min( D^(k-1)[i][j], D^(k-1)[i][k] + D^(k-1)[k][j] )

Start with D^(0) = the weight matrix (0 on the diagonal, infinity where no edge). After k = n, D^(n) holds all shortest distances. A predecessor matrix π is updated along with D to recover the paths.

**Algorithm**:

1. D = W (weight matrix).
2. For k = 1 to n, for every pair (i, j), check if the route through k is shorter and update.
3. If any D[i][i] < 0, a negative cycle exists.

**Pseudocode**:

```
FloydWarshall(W, n)
    D = W
    for k = 1 to n
        for i = 1 to n
            for j = 1 to n
                if D[i][k] + D[k][j] < D[i][j]
                    D[i][j] = D[i][k] + D[k][j]
                    pi[i][j] = pi[k][j]
    return D
```

**Complexity**: **O(n^3)** time, O(n^2) space. Preferred for dense graphs; for sparse graphs Johnson's algorithm is better.

## Q17. N-Queens Problem

**Statement**: Solve the N-Queens problem using backtracking. Write the algorithm and pseudocode.

**What is the problem**: Place N queens on an N x N chessboard so that **no two queens attack each other**: no two share the same row, column or diagonal.

**How it is solved** (backtracking): Place exactly one queen per row. For row k, try each column in turn; a position is **safe** if no earlier queen is in the same column or on the same diagonal. If safe, place the queen and move to the next row; if no column in a row is safe, **backtrack** to the previous row and move that queen. When all N rows are filled, a solution is found.

**Safety test**: queens at (i, x[i]) and (k, x[k]) attack each other if x[i] = x[k] (same column) or |x[i] - x[k]| = |i - k| (same diagonal).

**Algorithm**:

1. Start with row k = 1.
2. For each column c in 1..N, if Place(k, c) is true, set x[k] = c.
3. If k = N, print the solution; otherwise recurse for row k + 1.
4. If no column works, return (backtrack).

**Pseudocode**:

```
NQueens(k, N)
    for c = 1 to N
        if Place(k, c)
            x[k] = c
            if k == N
                print x[1..N]
            else
                NQueens(k + 1, N)

Place(k, c)
    for i = 1 to k - 1
        if x[i] == c or abs(x[i] - c) == abs(i - k)
            return false
    return true
```

**Example**: for 4-queens, solutions are x = (2, 4, 1, 3) and (3, 1, 4, 2). 8-queens has 92 solutions.

**Complexity**: Worst case O(N!), but pruning makes it much faster in practice.

## Q18. Dijkstra's Algorithm

**Statement**: Explain Dijkstra's single-source shortest path algorithm. Write the algorithm, pseudocode and complexity.

**What is the problem**: In a weighted graph with **non-negative edge weights**, find the shortest path from a source s to all other vertices.

**How it is solved** (greedy): Keep a set S of vertices whose shortest distance is final. Repeatedly pick the vertex u not in S with the **smallest distance estimate d[u]**, add it to S, and **relax** all edges leaving u. Because weights are non-negative, once a vertex is picked its distance cannot improve.

**Algorithm**:

1. Set d[s] = 0, d[v] = infinity for all others; Q = all vertices.
2. While Q is non-empty: u = vertex in Q with minimum d; remove u from Q.
3. For each neighbor v of u: if d[u] + w(u, v) < d[v], update d[v] and π[v] = u.

**Pseudocode**:

```
Dijkstra(G, w, s)
    for each v in V
        d[v] = infinity;  pi[v] = NIL
    d[s] = 0
    S = empty set
    Q = V                       // min-priority queue keyed by d
    while Q is not empty
        u = ExtractMin(Q)
        S = S union {u}
        for each v in Adj[u]
            if d[v] > d[u] + w(u, v)
                d[v] = d[u] + w(u, v)
                pi[v] = u
```

**Complexity**: O(V^2) with an array; **O((V + E) log V)** with a binary heap; O(E + V log V) with a Fibonacci heap. Does **not** work with negative edges.

## Q19. Bellman-Ford Algorithm

**Statement**: Explain the Bellman-Ford algorithm. How does it detect negative cycles? Give the algorithm and pseudocode.

**What is the problem**: Find single-source shortest paths in a weighted directed graph that **may contain negative edge weights**, and report if a negative-weight cycle is reachable from the source.

**How it is solved** (dynamic programming): A shortest path (without cycles) has at most V - 1 edges. So relaxing **all edges** V - 1 times is enough to settle all distances: after pass i, all shortest paths using at most i edges are correct. Then do one more pass: if any edge can still be relaxed, there is a **negative cycle**.

**Algorithm**:

1. Initialize d[s] = 0, d[v] = infinity.
2. Repeat V - 1 times: for every edge (u, v), relax it.
3. For every edge (u, v): if d[v] > d[u] + w(u, v), report a negative cycle.
4. Otherwise d[] holds the shortest distances.

**Pseudocode**:

```
BellmanFord(G, w, s)
    for each v in V
        d[v] = infinity;  pi[v] = NIL
    d[s] = 0
    for i = 1 to |V| - 1
        for each edge (u, v) in E
            if d[v] > d[u] + w(u, v)
                d[v] = d[u] + w(u, v)
                pi[v] = u
    for each edge (u, v) in E
        if d[v] > d[u] + w(u, v)
            return FALSE          // negative cycle exists
    return TRUE
```

**Complexity**: **O(VE)** time, O(V) space. Slower than Dijkstra but handles negative weights.

## Q20. Resource Allocation Problem

**Statement**: Explain the resource allocation problem and solve it using dynamic programming. Give the algorithm and pseudocode.

**What is the problem**: A total of m units of a resource (money, machines, manpower) must be distributed among n activities/projects. If activity i receives x units it yields profit p[i][x] (a given table, p[i][0] = 0). Choose integer allocations x1, ..., xn with x1 + ... + xn = m (or <= m) that **maximize total profit**.

**How it is solved** (dynamic programming): Let F[i][j] = the maximum profit obtained by distributing j units among the **first i activities**. For activity i, try giving it x units (0 <= x <= j) and the remaining j - x units to the first i-1 activities:

F[i][j] = max over 0 <= x <= j of { p[i][x] + F[i-1][j - x] }, with F[0][j] = 0.

The answer is F[n][m]. Record the best x at each step to recover the allocation by tracing back.

**Algorithm**:

1. Initialize F[0][j] = 0 for all j.
2. For i = 1 to n and j = 0 to m, compute F[i][j] with the recurrence and store the best x in choice[i][j].
3. The maximum profit is F[n][m]; trace back with j = m, for i = n down to 1: x[i] = choice[i][j]; j = j - x[i].

**Pseudocode**:

```
ResourceAllocation(p, n, m)
    for j = 0 to m: F[0][j] = 0
    for i = 1 to n
        for j = 0 to m
            F[i][j] = -infinity
            for x = 0 to j
                if p[i][x] + F[i-1][j-x] > F[i][j]
                    F[i][j] = p[i][x] + F[i-1][j-x]
                    choice[i][j] = x
    // trace back
    j = m
    for i = n down to 1
        x[i] = choice[i][j]
        j = j - x[i]
    return F[n][m]
```

**Complexity**: O(n m^2) time, O(n m) space.

## Q21. Sum of Subsets

**Statement**: Solve the sum of subsets problem using backtracking. Write the algorithm and pseudocode.

**What is the problem**: Given n positive numbers w[1..n] and a target M, find all subsets whose elements sum **exactly** to M. (Example: w = {5, 10, 12, 13, 15, 18}, M = 30 gives {5, 10, 15}, {5, 12, 13}, {12, 18}.)

**How it is solved** (backtracking): Sort the weights in increasing order and build a binary state-space tree: at level k decide whether to include w[k] (x[k] = 1) or not (x[k] = 0). Keep the current sum s and the sum of remaining weights r. **Prune** a node when:

- s + w[k] > M (adding the next item overshoots), or
- s + r < M (even taking all remaining items cannot reach M).

When s = M, a subset is found.

**Algorithm**:

1. Start with k = 1, s = 0, r = sum of all weights.
2. **Include** w[k]: set x[k] = 1; if s + w[k] = M print the subset; else if s + w[k] + w[k+1] <= M, recurse with k + 1.
3. **Exclude** w[k]: if s + r - w[k] >= M and s + w[k+1] <= M, set x[k] = 0 and recurse with k + 1.

**Pseudocode**:

```
SumOfSubsets(s, k, r)          // x[] is the solution vector, weights sorted
    x[k] = 1                    // include w[k]
    if s + w[k] == M
        print x[1..k]
    else if s + w[k] + w[k+1] <= M
        SumOfSubsets(s + w[k], k + 1, r - w[k])
    if (s + r - w[k] >= M) and (s + w[k+1] <= M)
        x[k] = 0                // exclude w[k]
        SumOfSubsets(s, k + 1, r - w[k])
```

**Complexity**: Worst case O(2^n), but pruning removes many branches.

## Q22. Hamiltonian Circuit

**Statement**: Explain the Hamiltonian circuit (cycle) problem and solve it using backtracking. Write the algorithm and pseudocode.

**What is the problem**: Given a graph G = (V, E), find a **Hamiltonian cycle**: a closed path that visits **every vertex exactly once** and returns to the start vertex. (The problem is NP-complete.)

**How it is solved** (backtracking): Fix vertex 1 as the start (x[1] = 1). Build the path one vertex at a time. For position k, try each vertex v and accept it only if:

- v is **adjacent** to x[k-1], and
- v is **not already** in the path;
- for the last position k = n, v must also be adjacent to x[1] (to close the cycle).

If no vertex can be placed at position k, backtrack to k - 1 and try another vertex there.

**Algorithm**:

1. Set x[1] = 1 and all other x[i] = 0.
2. For position k, generate the next valid vertex x[k] (NextValue).
3. If no vertex is available, backtrack; if k = n, print the cycle; otherwise move to k + 1.

**Pseudocode**:

```
Hamiltonian(k)
    repeat
        NextValue(k)
        if x[k] == 0 return
        if k == n
            print x[1..n]
        else
            Hamiltonian(k + 1)
    until false

NextValue(k)
    repeat
        x[k] = (x[k] + 1) mod (n + 1)
        if x[k] == 0 return
        if G[x[k-1]][x[k]] != 0               // adjacent to previous
            for j = 1 to k - 1
                if x[j] == x[k] break         // already used
            if j == k                         // distinct
                if k < n or (k == n and G[x[n]][x[1]] != 0)
                    return
    until false
```

**Complexity**: Worst case O(n!) (O(n^n) naive), exponential.

## Q23. Graph Coloring

**Statement**: Explain the graph coloring problem and solve the m-coloring problem using backtracking. Write the algorithm and pseudocode.

**What is the problem**: Given a graph G with n vertices and an integer m, can the vertices be colored with **at most m colors** so that **no two adjacent vertices have the same color**? The smallest such m is the **chromatic number** of G. (The m-coloring decision problem is NP-complete for m >= 3; planar graphs need at most 4 colors.)

**How it is solved** (backtracking): Color vertices one by one, vertex 1 to n. For vertex k, try colors 1..m; a color c is valid if no adjacent vertex already has color c. If a valid color exists, assign it and move to vertex k + 1; if none exists, backtrack and change the color of the previous vertex.

**Algorithm**:

1. Set color[] = 0 for all vertices; start with vertex k = 1.
2. Find the next valid color for vertex k (NextColor).
3. If none, backtrack; if k = n, print the coloring; otherwise continue with k + 1.

**Pseudocode**:

```
MColoring(k)
    repeat
        NextColor(k)
        if color[k] == 0 return
        if k == n
            print color[1..n]
        else
            MColoring(k + 1)
    until false

NextColor(k)
    repeat
        color[k] = (color[k] + 1) mod (m + 1)
        if color[k] == 0 return
        for j = 1 to n
            if G[k][j] != 0 and color[k] == color[j]
                break                          // conflict
        if j == n + 1 return                   // no conflict found
    until false
```

**Complexity**: Worst case O(n · m^n) (m^n colorings, each checked in O(n)); pruning helps in practice.

## Q24. Traveling Salesman Problem

**Statement**: Explain the Traveling Salesman Problem (TSP). Solve it using dynamic programming (Held-Karp). Write the algorithm and pseudocode, and mention the branch and bound approach.

**What is the problem**: Given n cities and the distance d(i, j) between every pair, find the **shortest tour** that starts at a city, visits **every other city exactly once**, and returns to the start. It is **NP-hard**.

**How it is solved**:

- **Brute force**: try all (n-1)! tours, which is O(n!).
- **Dynamic programming (Held-Karp)**: let C(S, j) = the minimum cost of a path that starts at city 1, visits exactly the cities in subset S (which contains j), and ends at city j. The previous city i must be in S - {j}:  
    C(S, j) = min over i in S - {j} of { C(S - {j}, i) + d(i, j) }, with C({1}, 1) = 0.  
    The optimal tour cost is min over j of { C(all cities, j) + d(j, 1) }.
- **Branch and bound**: use a reduced cost matrix to compute a lower bound at each node, and expand the node with the least bound first; prune nodes whose bound >= the best tour found.
- **Approximation**: for metric TSP, the MST-based 2-approximation or Christofides' 1.5-approximation.

**Algorithm** (Held-Karp):

1. For each city j != 1, set C({1, j}, j) = d(1, j).
2. For subset sizes s = 3 to n, for every subset S of size s containing city 1 and every j in S, j != 1, compute C(S, j) by the recurrence.
3. The answer is min over j of { C(all, j) + d(j, 1) }; keep parent pointers to rebuild the tour.

**Pseudocode**:

```
TSP(d, n)
    for j = 2 to n
        C[{1, j}][j] = d[1][j]
    for s = 3 to n
        for each subset S of {1..n} with |S| = s and 1 in S
            for each j in S, j != 1
                C[S][j] = infinity
                for each i in S, i != 1 and i != j
                    C[S][j] = min(C[S][j], C[S - {j}][i] + d[i][j])
    best = infinity
    for j = 2 to n
        best = min(best, C[{1..n}][j] + d[j][1])
    return best
```

**Complexity**: Held-Karp takes **O(n^2 · 2^n)** time and O(n · 2^n) space, much better than O(n!) but still exponential.




## **1. What are PRAM Algorithms?**

**PRAM (Parallel Random Access Machine)** is a theoretical computational model used to design and analyse parallel algorithms.

Unlike conventional algorithms, where a single processor executes instructions sequentially, PRAM algorithms use multiple processors to perform computations simultaneously, reducing execution time.

## **2. PRAM Architecture**

The PRAM model assumes:

- Multiple processors operate simultaneously and synchronously.
    
- All processors have access to shared global memory.
    
- Each processor can perform a computation in unit time.
    
- Memory access takes constant time.
    
- Communication and synchronization overhead are ignored.
    

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(13%2C%2013%2C%2013\)%22%20viewBox%3D%220%200%20340%20258%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%224.25%22%20y%3D%228%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2221.25%22%20y%3D%2226%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E2%3C%2Ftext%3E%3Crect%20x%3D%2246.75%22%20y%3D%228%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2263.75%22%20y%3D%2226%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E4%3C%2Ftext%3E%3Crect%20x%3D%2289.25%22%20y%3D%228%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22106.25%22%20y%3D%2226%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E6%3C%2Ftext%3E%3Crect%20x%3D%22131.75%22%20y%3D%228%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22148.75%22%20y%3D%2226%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E8%3C%2Ftext%3E%3Crect%20x%3D%22174.25%22%20y%3D%228%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22191.25%22%20y%3D%2226%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E10%3C%2Ftext%3E%3Crect%20x%3D%22216.75%22%20y%3D%228%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22233.75%22%20y%3D%2226%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E12%3C%2Ftext%3E%3Crect%20x%3D%22259.25%22%20y%3D%228%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22276.25%22%20y%3D%2226%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E14%3C%2Ftext%3E%3Crect%20x%3D%22301.75%22%20y%3D%228%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22318.75%22%20y%3D%2226%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E16%3C%2Ftext%3E%3Cline%20x1%3D%2221.25%22%20y1%3D%2235%22%20x2%3D%2242.5%22%20y2%3D%2273%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Cline%20x1%3D%2263.75%22%20y1%3D%2235%22%20x2%3D%2242.5%22%20y2%3D%2273%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Crect%20x%3D%2225.5%22%20y%3D%2273%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2242.5%22%20y%3D%2291%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E6%3C%2Ftext%3E%3Cline%20x1%3D%22106.25%22%20y1%3D%2235%22%20x2%3D%22127.5%22%20y2%3D%2273%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Cline%20x1%3D%22148.75%22%20y1%3D%2235%22%20x2%3D%22127.5%22%20y2%3D%2273%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Crect%20x%3D%22110.5%22%20y%3D%2273%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22127.5%22%20y%3D%2291%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E14%3C%2Ftext%3E%3Cline%20x1%3D%22191.25%22%20y1%3D%2235%22%20x2%3D%22212.5%22%20y2%3D%2273%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Cline%20x1%3D%22233.75%22%20y1%3D%2235%22%20x2%3D%22212.5%22%20y2%3D%2273%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Crect%20x%3D%22195.5%22%20y%3D%2273%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22212.5%22%20y%3D%2291%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E22%3C%2Ftext%3E%3Cline%20x1%3D%22276.25%22%20y1%3D%2235%22%20x2%3D%22297.5%22%20y2%3D%2273%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Cline%20x1%3D%22318.75%22%20y1%3D%2235%22%20x2%3D%22297.5%22%20y2%3D%2273%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Crect%20x%3D%22280.5%22%20y%3D%2273%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22297.5%22%20y%3D%2291%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E30%3C%2Ftext%3E%3Cline%20x1%3D%2242.5%22%20y1%3D%22100%22%20x2%3D%2285%22%20y2%3D%22138%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Cline%20x1%3D%22127.5%22%20y1%3D%22100%22%20x2%3D%2285%22%20y2%3D%22138%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Crect%20x%3D%2268%22%20y%3D%22138%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2285%22%20y%3D%22156%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E20%3C%2Ftext%3E%3Cline%20x1%3D%22212.5%22%20y1%3D%22100%22%20x2%3D%22255%22%20y2%3D%22138%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Cline%20x1%3D%22297.5%22%20y1%3D%22100%22%20x2%3D%22255%22%20y2%3D%22138%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Crect%20x%3D%22238%22%20y%3D%22138%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22255%22%20y%3D%22156%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E52%3C%2Ftext%3E%3Cline%20x1%3D%2285%22%20y1%3D%22165%22%20x2%3D%22170%22%20y2%3D%22203%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Cline%20x1%3D%22255%22%20y1%3D%22165%22%20x2%3D%22170%22%20y2%3D%22203%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.3%22%2F%3E%3Crect%20x%3D%22153%22%20y%3D%22203%22%20width%3D%2234%22%20height%3D%2227%22%20rx%3D%224%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%220.24%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22221%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E72%3C%2Ftext%3E%3Ctext%20x%3D%225%22%20y%3D%2253%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EStep%201%3A%204%20processors%3C%2Ftext%3E%3Ctext%20x%3D%225%22%20y%3D%22118%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EStep%202%3A%202%20processors%3C%2Ftext%3E%3Ctext%20x%3D%225%22%20y%3D%22183%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EStep%203%3A%201%20processor%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22248%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EFinal%20sum%20%3D%2072%3C%2Ftext%3E%3C%2Fsvg%3E)
## **3. Types of PRAM Models**

PRAM models are classified according to whether multiple processors can read or write to the same memory location simultaneously.

|Model|Concurrent Read|Concurrent Write|
|---|---|---|
|EREW|No|No|
|CREW|Yes|No|
|ERCW|No|Yes|
|CRCW|Yes|Yes|

Here, **E = Exclusive** and **C = Concurrent**.

In CRCW, simultaneous writes are resolved using policies such as priority-based writing, arbitrary processor selection, or requiring all processors to write the same value.

## **4. Example: Parallel Array Summation**

Suppose we want to calculate the sum of eight elements using PRAM.

In each step, processors simultaneously add pairs of elements, reducing the number of remaining elements by half.

|Approach|Time Complexity|
|---|---|
|Sequential summation|O(n)|
|Parallel summation|O(log n)|

The parallel algorithm requires only three computational rounds for eight elements.

## **5. Performance Analysis**

PRAM algorithms are analysed using the following parameters:

|Parameter|Formula|
|---|---|
|Parallel time|\(T_p\)|
|Number of processors|\(p\)|
|Cost|\(p \times T_p\)|
|Speedup|\(S=T_s/T_p\)|
|Efficiency|\(E=S/p\)|

Where \(T_s\) is the sequential execution time.

An algorithm is **cost-optimal** if its parallel cost is asymptotically equal to the time complexity of the optimal sequential algorithm.

## **6. Applications**

- Parallel searching and sorting
    
- Matrix multiplication
    
- Prefix sum computation
    
- Graph algorithms
    
- Finding minimum and maximum elements
    
- Computational geometry
    

## **7. Limitations**

PRAM is an idealized model. Real-world parallel systems face memory contention, synchronization overhead, communication latency and limited processor availability.

**The primary purpose of PRAM is to study how efficiently a computational problem can be parallelized, independently of hardware limitations.**