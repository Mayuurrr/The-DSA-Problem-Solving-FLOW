# The DSA Problem-Solving FLOW

A repeatable process for turning any unfamiliar DSA problem into a clean solution. Use it at any point: before you start, when you are stuck, or after you finish.

**Contents**

1. [The core idea](#1-the-core-idea)
2. [The 6-step flow](#2-the-6-step-flow)
3. [Reading constraints](#3-reading-constraints)
4. [Signal to pattern map](#4-signal-to-pattern-map)
5. [Pattern templates](#5-pattern-templates)
6. [Thinking in DP](#6-thinking-in-dp)
7. [Modeling graph problems](#7-modeling-graph-problems)
8. [When you are stuck](#8-when-you-are-stuck)
9. [Hard problems are combinations](#9-hard-problems-are-combinations)
10. [Worked example: reading constraints](#10-worked-example-reading-constraints)
11. [Complexity quick reference](#11-complexity-quick-reference)
12. [Bug and edge-case checklist](#12-bug-and-edge-case-checklist)
13. [One-page cheat sheet](#13-one-page-cheat-sheet)

---

## 1. The core idea

Memorizing "this problem uses this pattern" does not transfer to new problems. What transfers is **signal → technique**: noticing a property of the problem that points to a technique.

> Every optimization removes **repeated work**. Your job is to find what is being repeated, then pick the tool that stops repeating it.

---

## 2. The 6-step flow

### Step 1. Restate and clarify (2 min)

- Is the input sorted? Can it contain duplicates, negatives or empty values?
- Can I modify the input in place?
- What is the output: a value, an index, a count, or all solutions?
- Work through 1-2 small examples by hand, including one edge case.

### Step 2. Read the constraints and set a complexity budget (1 min)

Constraints tell you which complexity is allowed, and therefore which techniques are even possible. See [section 3](#3-reading-constraints).

### Step 3. State the brute force and find the waste (3 min)

Always say the brute force aloud with its complexity. Then ask: **what is being recomputed or rescanned?** The answer is your optimization.

| What is wasteful | Fix |
|---|---|
| Re-summing a range | Prefix sum, sliding window |
| Searching for a value again and again | Hash map, or sort + binary search |
| Re-solving the same subproblem | Memoization / DP |
| Scanning for the next larger or smaller value | Monotonic stack |
| Finding min/max repeatedly | Heap, or monotonic deque |
| Checking every candidate answer | Binary search on the answer |
| Trying pairs in unsorted data | Sort, then two pointers |
| Recomputing connectivity | Union-Find |

### Step 4. Run the signal checklist (3 min)

Go through [section 4](#4-signal-to-pattern-map) in order and shortlist 1-2 patterns. Say them aloud: "This looks like X because of Y."

### Step 5. Define the state (for DP, recursion and graphs)

Most people stall here. Ask two questions:

- What is the **minimum information** I need to make the next decision? That is your DP state or recursion parameters.
- What **choices** do I have at each step? Those are your transitions.

Write the state as a sentence:

> `dp[i][j]` = the best answer using the first `i` items with capacity `j`.

If you cannot write that sentence, you have not found the state yet.

### Step 6. Code it, then dry-run it (10 min)

- Walk through your small example line by line, as if you were the computer.
- Test the edges: empty input, one element, all equal, all negative, maximum size.
- State the final time and space complexity.

---

## 3. Reading constraints

Roughly 10^8 simple operations fit in a second.

| n | Target complexity | Likely techniques |
|---|---|---|
| up to 20 | O(2^n), O(n!) | Backtracking, bitmask |
| up to 100 | O(n^3) | Triple loops, Floyd-Warshall, interval DP |
| up to 1,000 | O(n^2) | 2D DP, nested loops |
| up to 10^5 | O(n log n) or O(n) | Sort, heap, binary search, two pointers, hash, prefix sum, monotonic stack |
| up to 10^6 | O(n) | Single pass, hash, sliding window |
| 10^9 or more | O(log n) or O(1) | Binary search, math |

Also read the **value range**, not only the size:

- **Negatives allowed?** Plain sliding window usually breaks because extending the window no longer reliably grows the sum. Think prefix sum + hash map or Kadane.
- **Small bounded values?** Index by value: frequency array, counting sort, buckets.
- **Overflow risk?** Check whether sums, products or squares exceed the integer range (about 2.1 x 10^9 for 32-bit).
- **Only lowercase letters?** A size-26 array can replace a hash map.
- **Tiny n (up to 20) or "all possible" in the statement?** The intended solution is exponential. Do not hunt for a clever polynomial one.
- **Values are in the range 1..n?** The array can act as its own hash table (cyclic sort, index marking).

---

## 4. Signal to pattern map

Ask these questions in order. Each row is a clue in the problem statement and the technique it points to.

| # | Category | Signal in the problem | Think |
|---|---|---|---|
| 1 | Array / string | Answer is a **contiguous subarray or substring** | Sliding window, prefix sum + hash map, Kadane |
| 2 | Array / string | **Pair or triplet** in sorted data, compare from both ends, palindrome check, in-place dedupe or partition | Two pointers |
| 3 | Search | Input is **sorted or monotonic**, or "if X works then X+1 also works" | Binary search |
| 4 | Search | "**Minimize the maximum**" or "**maximize the minimum**" | Binary search on the answer |
| 5 | Array | Many **range-sum queries**, or sums over a 2D region | Prefix sum (2D for matrices); with updates: BIT / segment tree |
| 6 | Array | Values in **1..n**, find missing or duplicate, O(1) extra space | Cyclic sort, index marking |
| 7 | Hash | "Have I seen this?", counting, grouping, complement lookup | Hash map / set |
| 8 | String | Match a pattern, many substring comparisons | Rolling hash, KMP / Z-function |
| 9 | String | **Prefixes across many words**, autocomplete, word search | Trie |
| 10 | Stack | **Next greater/smaller** element, histograms, nested brackets, "remove k digits" | Monotonic stack |
| 11 | Heap | **Top K**, K-th element, a stream, running median, merge K sorted lists | Heap (two heaps for median) |
| 12 | Linked list | Cycle, middle, K-th from the end | Fast/slow pointers |
| 13 | Linked list | Reverse, reorder, merge, delete nodes | Pointer reversal, dummy node |
| 14 | Tree | Anything on a tree | DFS recursion (return info from children), or BFS level order; for a BST, inorder is sorted |
| 15 | Graph | **Relationships, dependencies, grids, connectivity** | Graph modeling (see [section 7](#7-modeling-graph-problems)) |
| 16 | Enumeration | Need **all** subsets, permutations or combinations, n is small | Backtracking |
| 17 | Optimization | **Count ways**, or min/max cost where choices depend on earlier choices, with overlapping subproblems | DP |
| 18 | Optimization | Local choice seems safe and never needs undoing | Greedy (then try to prove it) |
| 19 | Intervals | Overlapping ranges, meeting rooms, scheduling | Sort by start (or end), then sweep or merge |
| 20 | Recursion | Split in halves, solve each, combine (count inversions, merge sort) | Divide and conquer |
| 21 | Bits | "**Unique element**", XOR, parity, subsets of up to ~20 items | Bit manipulation |
| 22 | Math | gcd, primes, modulo, powers, digits | Euclid, sieve, fast exponentiation |
| 23 | Matrix | Spiral, rotate, search in a sorted matrix, flood fill | Simulation with boundaries, grid graph, binary search or heap |

If two rows fit, write the brute force for both and see which one has the more obvious bottleneck.

---

## 5. Pattern templates

Skeletons you should be able to write from memory. Every template below has been run against test cases.

### Arrays and strings

#### Sliding window (longest valid window)

```js
let left = 0;
let best = 0;
for (let right = 0; right < nums.length; right++) {
  add(nums[right]);                  // include the new element
  while (!valid()) {                 // shrink until valid again
    remove(nums[left]);
    left++;
  }
  best = Math.max(best, right - left + 1);
}
```

For "shortest valid window", update the answer **inside** the `while (valid())` loop instead.

#### Two pointers (opposite ends, sorted input)

```js
let l = 0;
let r = nums.length - 1;
while (l < r) {
  const sum = nums[l] + nums[r];
  if (sum === target) return [l, r];
  if (sum < target) l++;             // need a larger sum
  else r--;                          // need a smaller sum
}
```

#### Prefix sum + hash map (count subarrays with sum k)

```js
const count = new Map([[0, 1]]);     // empty prefix
let prefix = 0;
let answer = 0;
for (const x of nums) {
  prefix += x;
  answer += count.get(prefix - k) ?? 0;
  count.set(prefix, (count.get(prefix) ?? 0) + 1);
}
```

#### Kadane (maximum subarray sum)

```js
let cur = nums[0];
let best = nums[0];
for (let i = 1; i < nums.length; i++) {
  cur = Math.max(nums[i], cur + nums[i]);   // extend or restart
  best = Math.max(best, cur);
}
```

#### Cyclic sort (first missing positive, values in 1..n)

```js
let i = 0;
while (i < nums.length) {
  const j = nums[i] - 1;                    // correct index for this value
  if (nums[i] >= 1 && nums[i] <= nums.length && nums[i] !== nums[j]) {
    [nums[i], nums[j]] = [nums[j], nums[i]];
  } else {
    i++;
  }
}
// first index where nums[k] !== k + 1 gives the answer k + 1
```

### Searching

#### Binary search (first index with value >= target)

```js
let lo = 0;
let hi = nums.length;                // search in [lo, hi)
while (lo < hi) {
  const mid = lo + Math.floor((hi - lo) / 2);
  if (nums[mid] < target) lo = mid + 1;
  else hi = mid;
}
return lo;                           // equals nums.length if none found
```

#### Binary search on the answer (smallest feasible value)

```js
let lo = minPossible;
let hi = maxPossible;
while (lo < hi) {
  const mid = lo + Math.floor((hi - lo) / 2);
  if (feasible(mid)) {
    hi = mid;                        // mid works, try smaller
  } else {
    lo = mid + 1;
  }
}
return lo;
```

The only problem-specific part is `feasible(mid)`, which is usually a simple O(n) greedy check.

### Stack, deque and heap

#### Monotonic stack (next greater element)

```js
const result = new Array(nums.length).fill(-1);
const stack = [];                    // indices with decreasing values
for (let i = 0; i < nums.length; i++) {
  while (stack.length && nums[stack[stack.length - 1]] < nums[i]) {
    result[stack.pop()] = nums[i];
  }
  stack.push(i);
}
```

#### Monotonic deque (max of every window of size k)

```js
const dq = [];                       // indices, values decreasing
let head = 0;                        // front pointer, O(1) removal
const res = [];
for (let i = 0; i < nums.length; i++) {
  while (dq.length > head && nums[dq[dq.length - 1]] <= nums[i]) dq.pop();
  dq.push(i);
  if (dq[head] <= i - k) head++;     // front left the window
  if (i >= k - 1) res.push(nums[dq[head]]);
}
```

#### Heap (K-th largest)

```js
const heap = new MinHeap();          // min-heap of size k (implementation below)
for (const x of nums) {
  heap.push(x);
  if (heap.size > k) heap.pop();
}
return heap.peek();
```

#### Min-heap implementation (when no built-in exists)

```js
class MinHeap {
  constructor(cmp = (a, b) => a - b) {
    this.h = [];
    this.cmp = cmp;
  }
  get size() { return this.h.length; }
  peek() { return this.h[0]; }

  push(v) {
    const h = this.h;
    h.push(v);
    let i = h.length - 1;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (this.cmp(h[i], h[p]) >= 0) break;
      [h[i], h[p]] = [h[p], h[i]];
      i = p;
    }
  }

  pop() {
    const h = this.h;
    if (h.length === 0) return undefined;
    const top = h[0];
    const last = h.pop();
    if (h.length) {
      h[0] = last;
      let i = 0;
      while (true) {
        const l = 2 * i + 1;
        const r = l + 1;
        let s = i;
        if (l < h.length && this.cmp(h[l], h[s]) < 0) s = l;
        if (r < h.length && this.cmp(h[r], h[s]) < 0) s = r;
        if (s === i) break;
        [h[i], h[s]] = [h[s], h[i]];
        i = s;
      }
    }
    return top;
  }
}

// Max-heap:           new MinHeap((a, b) => b - a)
// Pairs by first val: new MinHeap((a, b) => a[0] - b[0])
```

### Linked list

#### Reverse a list

```js
let prev = null;
let cur = head;
while (cur) {
  const next = cur.next;             // save before overwriting
  cur.next = prev;
  prev = cur;
  cur = next;
}
return prev;                         // new head
```

#### Fast and slow pointers (cycle detection, middle)

```js
let slow = head;
let fast = head;
while (fast && fast.next) {
  slow = slow.next;
  fast = fast.next.next;
  if (slow === fast) return true;    // cycle found
}
return false;                        // for the middle node, return slow after the loop
```

Tip: when the head itself may be deleted or changed, start with `const dummy = { next: head }` and return `dummy.next`.

### Trees

#### DFS (return information from children)

```js
function dfs(node) {
  if (!node) return baseValue;       // empty tree
  const left = dfs(node.left);
  const right = dfs(node.right);
  return combine(node, left, right); // e.g. 1 + Math.max(left, right) for height
}
```

#### BFS level order

```js
const queue = root ? [root] : [];
let head = 0;
const levels = [];
while (head < queue.length) {
  const size = queue.length - head;  // nodes in this level
  const level = [];
  for (let i = 0; i < size; i++) {
    const node = queue[head++];
    level.push(node.val);
    if (node.left) queue.push(node.left);
    if (node.right) queue.push(node.right);
  }
  levels.push(level);
}
```

### Graphs

#### BFS (shortest path, unweighted)

```js
const queue = [[start, 0]];
let head = 0;                        // front pointer, O(1) dequeue
const seen = new Set([start]);
while (head < queue.length) {
  const [node, dist] = queue[head++];
  if (node === target) return dist;
  for (const next of neighbors(node)) {
    if (!seen.has(next)) {
      seen.add(next);                // mark when enqueuing, not when popping
      queue.push([next, dist + 1]);
    }
  }
}
return -1;
```

#### Grid DFS (flood fill, count islands)

```js
function dfs(r, c) {
  if (r < 0 || c < 0 || r >= R || c >= C || grid[r][c] !== "1") return;
  grid[r][c] = "0";                  // mark visited
  for (const [dr, dc] of dirs) dfs(r + dr, c + dc);
}
```

#### Topological sort (Kahn's algorithm)

```js
const indegree = new Array(n).fill(0);
for (const [u, v] of edges) {        // edge u -> v
  graph[u].push(v);
  indegree[v]++;
}
const queue = [];
let head = 0;
for (let i = 0; i < n; i++) if (indegree[i] === 0) queue.push(i);
const order = [];
while (head < queue.length) {
  const u = queue[head++];
  order.push(u);
  for (const v of graph[u]) {
    if (--indegree[v] === 0) queue.push(v);
  }
}
return order.length === n ? order : [];   // shorter means a cycle exists
```

#### Dijkstra (weighted shortest path, non-negative weights)

```js
const dist = new Array(n).fill(Infinity);
dist[src] = 0;
const heap = new MinHeap((a, b) => a[0] - b[0]);   // [distance, node]
heap.push([0, src]);
while (heap.size) {
  const [d, u] = heap.pop();
  if (d > dist[u]) continue;                       // stale entry
  for (const [v, w] of graph[u]) {                 // graph[u] = [[neighbor, weight], ...]
    if (d + w < dist[v]) {
      dist[v] = d + w;
      heap.push([dist[v], v]);
    }
  }
}
```

#### Union-Find (dynamic connectivity)

```js
const parent = Array.from({ length: n }, (_, i) => i);

function find(x) {
  while (parent[x] !== x) {
    parent[x] = parent[parent[x]];   // path compression
    x = parent[x];
  }
  return x;
}

function union(a, b) {
  const ra = find(a);
  const rb = find(b);
  if (ra === rb) return false;       // already connected
  parent[ra] = rb;
  return true;
}
```

### Recursion and DP

#### Backtracking (choose, explore, un-choose)

```js
const result = [];
function dfs(path, start) {
  if (isSolution(path)) {
    result.push([...path]);          // copy the path
    return;
  }
  for (let i = start; i < choices.length; i++) {
    if (shouldSkip(i)) continue;     // duplicates, pruning
    path.push(choices[i]);           // choose
    dfs(path, i + 1);                // explore
    path.pop();                      // un-choose
  }
}
dfs([], 0);
```

#### DP with memoization (top-down)

```js
const memo = new Map();
function solve(i, j) {
  if (baseCase(i, j)) return baseValue;
  const key = i * (m + 1) + j;       // encode the state as one number
  if (memo.has(key)) return memo.get(key);
  const res = Math.max(
    solve(nextI1, nextJ1),           // choice 1
    solve(nextI2, nextJ2)            // choice 2
  );
  memo.set(key, res);
  return res;
}
```

#### DP with a table (bottom-up, 0/1 knapsack in one row)

```js
const dp = new Array(W + 1).fill(0);
for (let i = 0; i < items; i++) {
  for (let w = W; w >= weight[i]; w--) {          // backwards: each item used once
    dp[w] = Math.max(dp[w], dp[w - weight[i]] + value[i]);
  }
}
return dp[W];
```

For unlimited use of each item (coin-change style), loop `w` forwards instead.

### Intervals, tries and bits

#### Merge intervals

```js
if (!intervals.length) return [];
intervals.sort((a, b) => a[0] - b[0]);
const merged = [[...intervals[0]]];
for (let i = 1; i < intervals.length; i++) {
  const last = merged[merged.length - 1];
  if (intervals[i][0] <= last[1]) {
    last[1] = Math.max(last[1], intervals[i][1]);  // overlap: extend
  } else {
    merged.push([...intervals[i]]);
  }
}
return merged;
```

#### Trie

```js
const root = {};

function insert(word) {
  let node = root;
  for (const ch of word) node = node[ch] ??= {};
  node.isEnd = true;
}

function startsWith(prefix) {
  let node = root;
  for (const ch of prefix) {
    node = node[ch];
    if (!node) return false;
  }
  return true;
}
```

#### Bit tricks

```js
n & (n - 1)          // clears the lowest set bit; result 0 means power of two (for n > 0)
n & -n               // isolates the lowest set bit
a ^ a                // 0: XOR cancels pairs, so XOR of all items finds the single one
(mask >> i) & 1      // test bit i
mask | (1 << i)      // set bit i
mask & ~(1 << i)     // clear bit i
```

### Common building blocks

```js
// Grid directions
const dirs = [[1, 0], [-1, 0], [0, 1], [0, -1]];

// Frequency map
const count = new Map();
for (const x of nums) count.set(x, (count.get(x) ?? 0) + 1);

// Adjacency list (omit the second push for directed graphs)
const graph = Array.from({ length: n }, () => []);
for (const [u, v] of edges) {
  graph[u].push(v);
  graph[v].push(u);
}

// Sort intervals by start, then end
intervals.sort((a, b) => a[0] - b[0] || a[1] - b[1]);
```

---

## 6. Thinking in DP

DP feels hard because people jump straight to the table. Go through these stages instead:

1. **Write the brute-force recursion.** Define a function that tries every choice. Do not worry about speed yet.
2. **Identify the state.** Which parameters change between calls? Those are your state variables.
3. **Add memoization.** If the same parameters repeat, cache them. This is already a valid DP.
4. **Convert to a table (optional).** Fill it bottom-up in an order that respects dependencies.
5. **Compress space (optional).** If row `i` only reads row `i-1`, keep two rows or one.

Common DP shapes and what the state usually looks like:

| Shape | Typical state | Examples |
|---|---|---|
| 1D linear | `dp[i]` = answer for the first i elements | Climbing stairs, house robber |
| Knapsack | `dp[i][w]` = best using first i items, capacity w | Subset sum, coin change |
| Two strings | `dp[i][j]` = answer for prefix i of A and prefix j of B | LCS, edit distance |
| Grid | `dp[r][c]` = answer reaching cell (r, c) | Unique paths, min path sum |
| Interval | `dp[l][r]` = answer for the range l..r | Burst balloons, palindrome partitioning |
| State machine | `dp[i][state]` | Stock problems with cooldown or k transactions |
| Bitmask | `dp[mask]` = answer for the chosen set | Traveling salesman, assignment |
| Tree | `dp[node][state]` = answer for the subtree | House robber III, tree diameter |

Self-check before coding: *Can I state the recurrence in one sentence in plain English?*

---

## 7. Modeling graph problems

Many graph problems do not say "graph". Convert them first.

| Problem looks like | Model as |
|---|---|
| Grid of cells, move up/down/left/right | Nodes = cells, edges = adjacent cells |
| Course prerequisites, build order | Directed graph, **topological sort** |
| "Minimum steps" to transform one state into another | Nodes = states, edges = one move, **BFS** |
| Connected groups, "number of provinces" | **DFS/BFS** components or **Union-Find** |
| Weighted routes, cheapest path | **Dijkstra** (non-negative weights), using a heap |
| Negative weights or limited number of stops | Bellman-Ford |
| All-pairs shortest paths, n up to ~100 | Floyd-Warshall |
| Connect everything at minimum total cost | **MST** (Kruskal with Union-Find, or Prim with a heap) |
| Detect a cycle | DFS with colors (directed), Union-Find or parent check (undirected) |
| Two-coloring, "can we split into two groups" | Bipartite check with BFS/DFS |

Questions to ask: What is a **node**? What is an **edge**? Is it **directed**? Is it **weighted**? Do I need **shortest path**, **reachability**, or **ordering**? Can the graph be **disconnected**?

---

## 8. When you are stuck

Use these moves in order.

1. **Solve a tiny version by hand** and notice what you actually do. Your brain often finds the greedy or DP rule before you can name it.
2. **Drop one constraint** (for example, assume the array is sorted), solve that, then add the constraint back.
3. **Reverse the problem.** Count the complement, process from the right, or work backwards from the answer.
4. **Find the bottleneck** in your brute force and ask which data structure removes it.
5. **Transform it.** Sort, build a graph, build a prefix array, or model it as a known problem.
6. **Write the recursive brute force.** If subproblems repeat, that is your DP.
7. **Look for an invariant.** What stays true after every step? Two pointers, sliding window and monotonic structures all rest on one.

---

## 9. Hard problems are combinations

Hard problems are usually two patterns glued together. Learn to split them.

| Problem | Combination |
|---|---|
| Sliding Window Maximum | Sliding window + monotonic deque |
| Shortest Subarray with Sum at least K | Prefix sum + monotonic deque |
| Count of Range Sum | Prefix sum + merge sort or BIT |
| Trapping Rain Water | Two pointers (or prefix max + suffix max, or monotonic stack) |
| Substring with Concatenation of All Words | Sliding window + hash map |
| Minimum Window Substring | Variable window + frequency map |
| Split Array Largest Sum | Binary search on answer + greedy check |
| Word Ladder | BFS on an implicit graph |
| Median of a Data Stream | Two heaps |
| LRU Cache | Hash map + doubly linked list |
| Word Search II | Trie + backtracking |
| Network Delay Time | Graph + Dijkstra (heap) |
| Longest Increasing Subsequence (fast) | DP + binary search |

When a problem feels impossible, ask: *which two simpler problems is this made of?*

---

## 10. Worked example: reading constraints

```
1 <= nums.length <= 10^5
-10^4 <= nums[i] <= 10^4
```

- **n up to 10^5**: O(n^2) is about 10^10 operations, too slow. You need O(n) or O(n log n), so nested loops are out.
- **Negatives allowed**: plain sliding window usually breaks. Think prefix sum + hash map or Kadane.
- **Small bounded values** (20,001 possibilities): consider a frequency array indexed by `nums[i] + 10000`, counting sort or buckets.
- **Overflow**: the max sum is 10^5 x 10^4 = 10^9, which fits in 32-bit. A product or a sum of squares would not.

Result: before thinking about the actual problem, you already have 3-4 hypotheses and have eliminated a whole family of slow solutions.

---

## 11. Complexity quick reference

| Operation or algorithm | Cost |
|---|---|
| Array access / append | O(1) |
| Array search (unsorted) | O(n) |
| Binary search (sorted) | O(log n) |
| Hash map / set insert, lookup, delete | O(1) average |
| Sorting | O(n log n) |
| Heap push / pop | O(log n) |
| Heap peek | O(1) |
| Build a heap from n items | O(n) |
| BFS / DFS / topological sort | O(V + E) |
| Dijkstra with a heap | O((V + E) log V) |
| Union-Find (with path compression) | nearly O(1) amortized |
| Trie insert / search a word of length L | O(L) |
| All subsets / all permutations | O(2^n * n) / O(n! * n) |
| DP | (number of states) x (work per state) |
| Recursion space | O(depth); tree DFS is O(height) |

---

## 12. Bug and edge-case checklist

Run through this before saying "done".

**Input edge cases**

- Empty input, single element, two elements
- All elements equal, all negative, all zero
- Already sorted, reverse sorted
- Maximum size (does it still finish in time, and does recursion depth survive?)

**Structure-specific edge cases**

- Linked list: empty list, one node, deleting the head (use a dummy node), null checks before `.next.next`
- Tree: null root, skewed tree (depth equals n), missing children
- Graph: disconnected components, self-loops, cycles, duplicate edges
- DP: base cases, iteration order matches dependencies, off-by-one in table size
- Heap-based graph algorithms: stale entries popped after a better distance was found

**Common implementation bugs**

- Off-by-one in loop bounds or window size (`right - left + 1`)
- Binary search infinite loop (check `lo = mid` vs `lo = mid + 1`, and `mid` rounding)
- Forgetting to copy `path` before saving it in backtracking
- Marking `seen` too late in BFS, causing duplicates in the queue
- Mutating a collection while iterating over it
- Integer overflow when summing or multiplying
- Not handling duplicates in sort-based pointer problems (skip repeated values)
- Mixing up `<` and `<=` for strict vs non-strict conditions

**Before you finish**

- Re-read the problem statement once more for missed conditions
- State time and space complexity, including recursion stack space

---

## 13. One-page cheat sheet

```
1. Clarify        -> inputs, edge cases, examples
2. Constraints    -> n and value range -> complexity budget
3. Brute force    -> what is recomputed or rescanned?
4. Signals        -> contiguous? sorted? min-max? all combos? count ways?
                     next greater? top K? graph? intervals? prefixes? bits?
5. State          -> "dp[i][j] = ..." and the choices
6. Code + dry run -> small example, edge cases, complexity

Stuck?  small example -> drop a constraint -> reverse it -> find the bottleneck
        -> transform it -> write the recursive brute force -> look for an invariant

Hard?   split it into two simpler patterns.
```