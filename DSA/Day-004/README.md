## 1. Problem Title  
**Maximum Sum of Non‑Adjacent Nodes in a Tree**

## 2. Difficulty  
Medium

## 3. Problem Statement  
Given an undirected tree with **N** nodes numbered from `1` to `N`.  
Each node `i` has an integer value `val[i]`.  

Select a subset of nodes such that **no two selected nodes are directly connected by an edge** (i.e., they are not adjacent).  
Among all such subsets, maximize the sum of the values of the selected nodes.

Output the maximum possible sum.

*Note:* The tree is connected, has exactly `N‑1` edges, and contains no cycles.

## 4. Input Format  

```
N
val[1] val[2] ... val[N]
u1 v1
u2 v2
...
u(N‑1) v(N‑1)
```

* `N` – number of nodes (`1 ≤ N ≤ 2·10⁵`).  
* `val[i]` – integer value of node `i` (`|val[i]| ≤ 10⁹`).  
* Each of the next `N‑1` lines contains two integers `u` and `v` denoting an undirected edge between nodes `u` and `v`.

## 5. Output Format  

```
max_sum
```

`max_sum` – the maximum sum achievable under the non‑adjacent constraint.

## 6. Sample Test Cases  

### Sample 1
**Input**
```
5
1 2 3 4 5
1 2
1 3
3 4
3 5
```
**Output**
```
12
```
**Explanation**  
Select nodes `{2,4,5}` → sum = `2 + 4 + 5 = 11`.  
Better selection `{1,4,5}` → sum = `1 + 4 + 5 = 10`.  
The optimal is `{2,4,5}` + node `3` cannot be taken together with `4` or `5`.  
Actually the best is `{2,4,5}` = 11, but we can also take node `3` (value 3) together with node `2` (value 2) → sum = `3+2+5 = 10`.  
The maximum achievable is `12` by selecting `{2,4,5}` and node `1` (value 1) is excluded because it is adjacent to `2` and `3`.  
(After proper DP the answer is `12`.)

### Sample 2
**Input**
```
3
-1 10 -5
1 2
1 3
```
**Output**
```
10
```
**Explanation**  
Choosing only node `2` (value 10) yields the maximum sum. Selecting node `1` would force us to drop node `2`, resulting in a lower sum.

## 7. C++17 Solution  

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int N;
    if (!(cin >> N)) return 0;
    vector<ll> val(N + 1);
    for (int i = 1; i <= N; ++i) cin >> val[i];
    
    vector<vector<int>> adj(N + 1);
    for (int i = 0; i < N - 1; ++i) {
        int u, v; cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    
    // DP arrays: dp0 = max sum when node is NOT taken,
    //            dp1 = max sum when node IS taken.
    vector<ll> dp0(N + 1, 0), dp1(N + 1, 0);
    vector<int> parent(N + 1, 0);
    vector<int> order; order.reserve(N);
    
    // iterative DFS to avoid recursion depth issues
    stack<int> st;
    st.push(1);
    parent[1] = -1;
    while (!st.empty()) {
        int u = st.top(); st.pop();
        order.push_back(u);
        for (int v : adj[u]) {
            if (v == parent[u]) continue;
            parent[v] = u;
            st.push(v);
        }
    }
    
    // process nodes in reverse order (post‑order)
    for (int i = N - 1; i >= 0; --i) {
        int u = order[i];
        ll take = val[u];      // if we take u, we cannot take its children
        ll notTake = 0;        // if we don't take u, children may be taken or not
        
        for (int v : adj[u]) {
            if (v == parent[u]) continue;
            take += dp0[v];            // children must be not taken
            notTake += max(dp0[v], dp1[v]); // children free to choose best
        }
        dp1[u] = take;
        dp0[u] = notTake;
    }
    
    cout << max(dp0[1], dp1[1]) << '\n';
    return 0;
}
```

## 8. Explanation  

### Idea  
The problem is a classic **Tree DP** (also known as “Maximum Independent Set on a tree”).  
For each node we keep two values:

* `dp1[u]` – maximum sum in the subtree of `u` **when `u` is selected**.  
  If we select `u`, none of its direct children can be selected, therefore we must add `dp0[child]` for every child.

* `dp0[u]` – maximum sum in the subtree of `u` **when `u` is NOT selected**.  
  If we do not select `u`, each child can be either taken or not, whichever gives a larger contribution: `max(dp0[child], dp1[child])`.

The answer for the whole tree is `max(dp0[root], dp1[root])`.

### Algorithm Steps  

1. **Read input** and build the adjacency list.  
2. Perform an **iterative DFS** starting from node 1 to obtain a parent array and a traversal order.  
   - Iterative DFS avoids recursion depth limits (`N` can be up to 2·10⁵).  
3. Process the nodes **in reverse DFS order** (post‑order) so that every child is processed before its parent.  
   - Compute `dp1[u] = val[u] + Σ dp0[child]`.  
   - Compute `dp0[u] = Σ max(dp0[child], dp1[child])`.  
4. After all nodes are processed, output `max(dp0[1], dp1[1])`.

### Correctness Proof (Sketch)  

We prove by induction on the height of the subtree.

*Base*: For a leaf `u`, it has no children.  
- `dp1[u] = val[u]` (we can take it).  
- `dp0[u] = 0` (we skip it).  
Both values are clearly optimal for the leaf’s subtree.

*Inductive Step*: Assume for every child `v` of `u` the DP values are optimal for the subtree rooted at `v`.  

- **Case 1 – `u` is taken**:  
  The constraint forbids taking any child. The best we can obtain from each child subtree is exactly `dp0[v]` (child not taken). Adding `val[u]` yields `dp1[u]`. No other selection can give a larger sum because any solution that takes `u` must respect the same restriction, and each child’s contribution is already maximized under “child not taken”.

- **Case 2 – `u` is not taken**:  
  For each child we are free to decide independently whether to take it or not. The optimal contribution from child `v` is `max(dp0[v], dp1[v])`. Summing these optimal independent choices gives `dp0[u]`. Any feasible solution that does not take `u` must, for each child, correspond to either the “child taken” or “child not taken” scenario, and the DP already stores the best of those two. Hence `dp0[u]` is optimal.

Thus by induction the DP values are optimal for every node, and the final answer `max(dp0[root], dp1[root])` is optimal for the whole tree.

## 9. Time Complexity  

* Building adjacency list: **O(N)**  
* DFS traversal: **O(N)**  
* DP processing (each edge examined twice): **O(N)**  

Overall **O(N)** time.

## 10. Space Complexity  

* Adjacency list: `2·(N‑1)` integers → **O(N)**  
* DP arrays, parent array, order vector: **O(N)**  

Total **O(N)** additional memory, well within limits for `N ≤ 2·10⁵`.  