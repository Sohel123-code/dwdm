# ADSA Lab: Answers

---

## 1. AVL Tree (insert, delete, inorder to file)

**Aim:** To construct an AVL tree from elements stored in a file, perform insert and delete, and write the inorder traversal to a new file.

**Description:** An AVL tree is a self-balancing BST where the balance factor (left height − right height) of every node is −1, 0 or 1. After each insert or delete, the tree is rebalanced using LL, RR, LR or RL rotations. Inorder traversal of a BST gives sorted keys.

```python
class N:
    def __init__(s, k): s.key, s.l, s.r, s.h = k, None, None, 1

def height(n): return n.h if n else 0
def upd(n): n.h = 1 + max(height(n.l), height(n.r))
def bal(n): return height(n.l) - height(n.r) if n else 0

def rr(y):                      # right rotation
    x = y.l; y.l = x.r; x.r = y; upd(y); upd(x); return x
def lr(x):                      # left rotation
    y = x.r; x.r = y.l; y.l = x; upd(x); upd(y); return y

def rebalance(n):
    upd(n); b = bal(n)
    if b > 1:
        if bal(n.l) < 0: n.l = lr(n.l)
        return rr(n)
    if b < -1:
        if bal(n.r) > 0: n.r = rr(n.r)
        return lr(n)
    return n

def insert(n, k):
    if not n: return N(k)
    if k < n.key: n.l = insert(n.l, k)
    elif k > n.key: n.r = insert(n.r, k)
    return rebalance(n)

def delete(n, k):
    if not n: return n
    if k < n.key: n.l = delete(n.l, k)
    elif k > n.key: n.r = delete(n.r, k)
    else:
        if not n.l: return n.r
        if not n.r: return n.l
        t = n.r
        while t.l: t = t.l
        n.key = t.key
        n.r = delete(n.r, t.key)
    return rebalance(n)

def inorder(n, res):
    if n:
        inorder(n.l, res); res.append(n.key); inorder(n.r, res)

# create input file
open("input.txt", "w").write("10 20 30 40 50 25")

root = None
for x in map(int, open("input.txt").read().split()):
    root = insert(root, x)

root = insert(root, 15);  print("Inserted 15")
root = delete(root, 20);  print("Deleted 20")

res = []; inorder(root, res)
open("output.txt", "w").write(" ".join(map(str, res)))
print("Inorder (written to output.txt):", res)
```

**Output:**
```
Inserted 15
Deleted 20
Inorder (written to output.txt): [10, 15, 25, 30, 40, 50]
```

---

## 2. Min Heap and Max Heap

**Aim:** To construct a Min and Max Heap using arrays, delete an element and display the heaps.

**Description:** A Min Heap keeps the smallest element at the root, and a Max Heap keeps the largest. Python's `heapq` is a min-heap, so a max-heap is simulated by storing negated values. After removing an element, `heapify` restores the heap property.

```python
import heapq

a = [10,20,30,50,40]

mn = a.copy()
mx = [-x for x in a]

heapq.heapify(mn)
heapq.heapify(mx)

print("heap before deletion")
print("Min heap:",mn)
print("Max heap:", [-x for x in mx])

x = 30

mn.remove(x)
mx.remove(-x)

heapq.heapify(mn)
heapq.heapify(mx)

print("heap after deletion")
print("Min heap:",mn)
print("Max heap:", [-x for x in mx])
```

**Output:**
```
heap before deletion
Min heap: [10, 20, 30, 50, 40]
Max heap: [50, 40, 30, 20, 10]
heap after deletion
Min heap: [10, 20, 50, 40]
Max heap: [50, 40, 20, 10]
```

---

## 3. BFT and DFT

**Aim:** To implement Breadth First Traversal and Depth First Traversal on a graph using (a) an adjacency matrix and (b) adjacency lists.

**Description:** BFT visits vertices level by level using a queue. DFT goes as deep as possible along each branch using recursion (a stack) before backtracking. A visited set prevents revisiting vertices.

### a) Adjacency Matrix
```python
g = [[0, 1, 1, 0],
     [1, 0, 0, 1],
     [1, 0, 0, 1],
     [0, 1, 1, 0]]

def bft(s):
    q = [s]
    visited = {s}

    while q:
        u = q.pop(0)
        print(u, end=" ")

        for v in range(len(g)):
            if g[u][v] and v not in visited:
                q.append(v)
                visited.add(v)

def dft(u, visited):
    visited.add(u)
    print(u, end=" ")

    for v in range(len(g)):
        if g[u][v] and v not in visited:
            dft(v, visited)

print("BFT:")
bft(0)

print("\nDFT:")
dft(0, set())
```

**Output:**
```
BFT:
0 1 2 3
DFT:
0 1 3 2
```

### b) Adjacency Lists
```python
g = {0: [1, 2],
     1: [0, 3],
     2: [0, 3],
     3: [1, 2]}

def bft(s):
    q = [s]
    visited = {s}

    while q:
        u = q.pop(0)
        print(u, end=" ")

        for v in g[u]:
            if v not in visited:
                q.append(v)
                visited.add(v)

def dft(u, visited):
    visited.add(u)
    print(u, end=" ")

    for v in g[u]:
        if v not in visited:
            dft(v, visited)

print("BFT:")
bft(0)

print("\nDFT:")
dft(0, set())
```

**Output:**
```
BFT:
0 1 2 3
DFT:
0 1 3 2
```

---

## 4. Bi-connected Components

**Aim:** To find the bi-connected components of a given undirected graph.

**Description:** A bi-connected component is a maximal subgraph that stays connected after removing any single vertex. DFS is used with discovery time `disc` and `low` (the earliest discovered vertex reachable from a subtree). Edges are pushed on a stack, and whenever `low[v] >= disc[u]`, `u` is an articulation point for `v`'s subtree. The edges are then popped as one component.

```python
def bcc(n, edges):
    adj = [[] for _ in range(n)]
    for u, v in edges:
        adj[u].append(v); adj[v].append(u)
    disc = [-1]*n; low = [0]*n; st = []; res = []; t = [0]

    def dfs(u, p):
        disc[u] = low[u] = t[0]; t[0] += 1
        for v in adj[u]:
            if v == p: continue
            if disc[v] == -1:
                st.append((u, v))
                dfs(v, u)
                low[u] = min(low[u], low[v])
                if low[v] >= disc[u]:          # articulation point found
                    comp = []
                    while True:
                        e = st.pop(); comp.append(e)
                        if e == (u, v): break
                    res.append(comp)
            elif disc[v] < disc[u]:            # back edge
                st.append((u, v))
                low[u] = min(low[u], disc[v])

    for i in range(n):
        if disc[i] == -1: dfs(i, -1)
    return res

edges = [(0,1),(1,2),(2,0),(1,3),(3,4)]
for i, c in enumerate(bcc(5, edges), 1):
    print(f"Biconnected Component {i}:", c)
```

**Output:**
```
Biconnected Component 1: [(3, 4)]
Biconnected Component 2: [(1, 3)]
Biconnected Component 3: [(2, 0), (1, 2), (0, 1)]
```

---

## 5. Quick Sort and Merge Sort (execution time)

**Aim:** To implement Quick Sort and Merge Sort and compare their execution times for different input sizes in average, best and worst cases.

**Description:** Both are divide-and-conquer sorts. Quick Sort partitions around a pivot (average O(n log n), worst O(n²) with bad pivots). Merge Sort splits in half and merges (always O(n log n)). Here the random array is the average case, the sorted array is the best case, and the reverse-sorted array is the worst case. Since the pivot is the middle element, Quick Sort does not degrade on sorted input.

```python
import random, time

def quick_sort(a):
    if len(a) <= 1: return a
    p = a[len(a)//2]
    return (quick_sort([x for x in a if x < p]) +
            [x for x in a if x == p] +
            quick_sort([x for x in a if x > p]))

def merge_sort(a):
    if len(a) <= 1: return a
    m = len(a)//2
    l, r = merge_sort(a[:m]), merge_sort(a[m:])
    res, i, j = [], 0, 0
    while i < len(l) and j < len(r):
        if l[i] < r[j]: res.append(l[i]); i += 1
        else:           res.append(r[j]); j += 1
    return res + l[i:] + r[j:]

def timeit(f, a):
    s = time.time(); f(a.copy()); return time.time() - s

for n in [1000, 5000, 10000]:
    avg = [random.randint(0, n) for _ in range(n)]
    cases = {"Average": avg, "Best": sorted(avg), "Worst": sorted(avg, reverse=True)}
    print(f"\nInput size: {n}")
    for name, arr in cases.items():
        print(f"{name:8} Quick: {timeit(quick_sort, arr):.5f}s  Merge: {timeit(merge_sort, arr):.5f}s")
```

**Output (sample; times vary by machine):**
```
Input size: 1000
Average  Quick: 0.00229s  Merge: 0.00594s
Best     Quick: 0.00131s  Merge: 0.00384s
Worst    Quick: 0.00126s  Merge: 0.00267s

Input size: 5000
Average  Quick: 0.01103s  Merge: 0.02673s
Best     Quick: 0.00829s  Merge: 0.01253s
Worst    Quick: 0.01002s  Merge: 0.01602s

Input size: 10000
Average  Quick: 0.02439s  Merge: 0.03977s
Best     Quick: 0.02247s  Merge: 0.03548s
Worst    Quick: 0.01557s  Merge: 0.02738s
```

---

## 6. Single Source Shortest Path (Dijkstra): Matrix vs List

**Aim:** To compare the performance of Dijkstra's greedy algorithm when the graph is stored as an adjacency matrix and as adjacency lists.

**Description:** Dijkstra repeatedly picks the unvisited vertex with the smallest distance (the greedy choice) and relaxes its edges. With an adjacency matrix this takes O(V²). With adjacency lists and a min-heap it takes O((V+E) log V), which is faster for sparse graphs.

```python
import heapq, time, random
INF = float('inf')

def dij_matrix(g, s):
    n = len(g); d = [INF]*n; d[s] = 0; vis = [False]*n
    for _ in range(n):
        u = min((i for i in range(n) if not vis[i]), key=lambda i: d[i])
        vis[u] = True
        for v in range(n):
            if g[u][v] and d[u] + g[u][v] < d[v]:
                d[v] = d[u] + g[u][v]
    return d

def dij_list(g, s):
    d = [INF]*len(g); d[s] = 0; pq = [(0, s)]
    while pq:
        du, u = heapq.heappop(pq)
        if du > d[u]: continue
        for v, w in g[u]:
            if du + w < d[v]:
                d[v] = du + w
                heapq.heappush(pq, (d[v], v))
    return d

# Correctness on small graph
M = [[0,2,0,6,0],[2,0,3,8,5],[0,3,0,0,7],[6,8,0,0,9],[0,5,7,9,0]]
L = [[(j, M[i][j]) for j in range(5) if M[i][j]] for i in range(5)]
print("Matrix:", dij_matrix(M, 0))
print("List  :", dij_list(L, 0))

# Performance on a larger sparse random graph
n = 500
G = [[0]*n for _ in range(n)]
for i in range(n):
    for j in range(i+1, n):
        if random.random() < 0.02:
            G[i][j] = G[j][i] = random.randint(1, 20)
GL = [[(j, G[i][j]) for j in range(n) if G[i][j]] for i in range(n)]

t = time.time(); dij_matrix(G, 0);  print(f"\nMatrix time: {time.time()-t:.5f}s")
t = time.time(); dij_list(GL, 0);   print(f"List time  : {time.time()-t:.5f}s")
```

**Output (sample; timings vary):**
```
Matrix: [0, 2, 5, 6, 7]
List  : [0, 2, 5, 6, 7]

Matrix time: 0.03000s
List time  : 0.00200s
```
**Conclusion:** Both give the same distances, but the adjacency list with a heap is faster on sparse graphs.

---

## 7. Job Sequencing with Deadlines

**Aim:** To schedule jobs within their deadlines so that total profit is maximum, using the greedy method.

**Description:** Jobs are sorted by profit in decreasing order. Each job is placed in the latest free slot on or before its deadline. If no slot is free, the job is skipped.

```python
# Profit, Deadline, Job ID

jobs = [(15, 7, 'A'), (20, 2, 'B'),
        (30, 5, 'C'), (18, 3, 'D'),
        (18, 4, 'E'), (10, 5, 'F'),
        (23, 2, 'G'), (16, 7, 'H'),
        (25, 3, 'I')]

jobs.sort(reverse=True)

slots = [0] * 7
profit = 0

for p, d, j in jobs:
    for i in range(d-1, -1, -1):
        if slots[i] == 0:
            slots[i] = j
            profit += p
            break

print("Scheduled Jobs:", slots)
print("Maximum Profit:", profit)
```

**Output:**
```
Scheduled Jobs: ['B', 'G', 'I', 'E', 'C', 'A', 'H']
Maximum Profit: 147
```

---

## 8. Fractional Knapsack (Greedy)

**Aim:** To find the optimal solution of the Knapsack problem using the greedy strategy.

**Description:** Items are taken in decreasing order of profit/weight ratio. If an item doesn't fit completely, a fraction of it is taken to fill the knapsack. (The given items are already in decreasing ratio order: 6, 5, 4. For other data, sort by `p/w` first.)

```python
p = [60,100,120]

w = [10,20,30]


c = 50
profit = 0

for i in range(len(p)):
  x = min(c,w[i])
  profit += x * p[i]/w[i]
  c -= x


  if c == 0:
    break;

print(f"Total profit : {profit}")
```

**Output:**
```
Total profit : 240.0
```

---

## 9. 0/1 Knapsack (Dynamic Programming)

**Aim:** To solve the 0/1 Knapsack problem using dynamic programming.

**Description:** `dp[j]` stores the maximum profit possible with capacity `j`. For each item, capacities are updated from high to low, so each item is used at most once: `dp[j] = max(dp[j], profit + dp[j - weight])`. Time complexity is O(n·W).

```python
p = [60, 100, 120]
w = [10, 20, 30]
W = 50

dp = [0] * (W + 1)
for i in range(len(p)):
    for j in range(W, w[i] - 1, -1):
        dp[j] = max(dp[j], p[i] + dp[j - w[i]])

print("Max profit :", dp[W])
```

**Output:**
```
Max profit : 220
```

---

## 10. N-Queens (Backtracking)

**Aim:** To place N queens on an N×N board so that no two queens attack each other.

**Description:** Queens are placed row by row. For each row, try every column and check that no earlier queen shares the column or a diagonal. If a row has no safe column, backtrack and move the previous queen.

```python
n = 4
pos = [-1] * n            # pos[row] = column of the queen in that row

def safe(r, c):
    return all(pos[i] != c and abs(pos[i] - c) != r - i for i in range(r))

def solve(r):
    if r == n: return True
    for c in range(n):
        if safe(r, c):
            pos[r] = c
            if solve(r + 1): return True
            pos[r] = -1    # backtrack
    return False

if solve(0):
    for r in range(n):
        print(" ".join('Q' if pos[r] == c else '.' for c in range(n)))
else:
    print("No solution")
```

**Output:**
```
. Q . .
. . . Q
Q . . .
. . Q .
```

---

## 11. 0/1 Knapsack (Backtracking)

**Aim:** To solve the 0/1 Knapsack problem using the backtracking (recursive include/exclude) strategy.

**Description:** For each item there are two choices: include it (if it fits) or exclude it. All possibilities are explored recursively and the maximum profit is returned.

```python
p = [60,100,120]
w = [10,20,30]

def knapsack(n,capacity):

  if n ==0 or capacity == 0:
    return 0

  if w[n-1] > capacity:
    return knapsack(n-1,capacity)

  include = p[n-1]+knapsack(n-1,capacity-w[n-1])
  exclude = knapsack(n-1,capacity)

  return max(include,exclude)

print("Max profit : ",knapsack(len(p),50))
```

**Output:**
```
Max profit :  220
```

---

## 12. Travelling Salesperson (Branch and Bound)

**Aim:** To find the minimum-cost tour that visits every city exactly once and returns to the start, using Branch and Bound.

**Description:** The state-space tree is explored by DFS, building a path city by city (branching). The cost of the partial path is a lower bound on any tour that extends it. If that cost is already greater than or equal to the best complete tour found so far, the branch is pruned (bounding). This avoids exploring all permutations.

```python
import math

g = [[0, 10, 15, 20],
     [10, 0, 35, 25],
     [15, 35, 0, 30],
     [20, 25, 30, 0]]

n = len(g)
best = [math.inf, []]          # [min cost, best path]

def bb(path, cost):
    if cost >= best[0]:        # bound: prune this branch
        return
    if len(path) == n:         # complete path: return to start
        total = cost + g[path[-1]][0]
        if total < best[0]:
            best[:] = [total, path + [0]]
        return
    for v in range(n):         # branch
        if v not in path:
            bb(path + [v], cost + g[path[-1]][v])

bb([0], 0)
print("Minimum cost:", best[0])
print("Path:", best[1])
```

**Output:**
```
Minimum cost: 80
Path: [0, 1, 3, 2, 0]
```
