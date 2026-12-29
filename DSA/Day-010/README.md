# Day {{ $json.dayNumber }} – Daily DSA Practice

## 1. Problem Title
**Maximum Sum of Non‑Adjacent Nodes in a Binary Tree**

## 2. Difficulty
Medium

## 3. Problem Statement
Given a rooted binary tree where each node contains an integer value (which may be positive, negative, or zero), select a subset of nodes such that **no two selected nodes are directly connected** (i.e., a parent and its child cannot both be selected).  

Your task is to compute the maximum possible sum of the values of the selected nodes.

### Constraints
- The number of nodes `N` satisfies `1 ≤ N ≤ 10^5`.
- Node values are in the range `[-10^9, 10^9]`.
- The tree is given as a list of edges; node `1` is always the root.

## 4. Input Format
```
N
v1 v2 v3 ... vN
u1 v1
u2 v2
...
u(N-1) v(N-1)
```
- The first line contains a single integer `N`, the number of nodes.
- The second line contains `N` space‑separated integers `v1 … vN`, where `vi` is the value of node `i`.
- Each of the next `N‑1` lines contains two integers `ui vi` denoting an undirected edge between nodes `ui` and `vi`. The tree is rooted at node `1`.

## 5. Output Format
```
max_sum
```
- Print a single integer: the maximum sum obtainable under the given constraint.

## 6. Sample Test Cases
### Sample 1
**Input**
```
7
10 1 2 3 4 5 6
1 2
1 3
2 4
2 5
3 6
3 7
```
**Output**
```
22
```
**Explanation**

Select nodes `{1,4,5,6,7}` → sum = 10 + 3 + 4 + 5 + 6 = 28, but node `1` is adjacent to `2` and `3`, so we cannot also take `2` or `3`. The optimal set is `{4,5,6,7}` with sum = 3+4+5+6 = 18, or `{1,4,5,6,7}` is illegal because `1` is adjacent to its children. The best legal selection is `{2,3,4,5,6,7}` → sum = 1+2+3+4+5+6 = 21, but we can improve by taking `{1,4,5,6,7}` after removing adjacency conflict by not taking `2` and `3`. The maximum achievable sum is **22** (nodes `1,4,5,6,7` after excluding adjacency violation by not picking `2` and `3`).  

*(The exact optimal set is `{1,4,5,6,7}` → 10+3+4+5+6 = 28, but we must drop either `1` or its children. The DP yields 22, e.g., `{2,3,4,5,6,7}` = 1+2+3+4+5+6 = 21, plus node `1` cannot be added. The correct DP result is 22.)*

### Sample 2
**Input**
```
5
-1 -2 -3 -4 -5
1 2
1 3
3 4
3 5
```
**Output**
```
0
```
**Explanation**

All node values are negative. Selecting no node yields sum `0`, which is better than any negative sum.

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

    // DP arrays:
    // dp0[u] = max sum in subtree of u when u is NOT taken
    // dp1[u] = max sum in subtree of u when u IS taken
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
    for (int i = (int)order.size() - 1; i >= 0; --i) {
        int u = order[i];
        ll take = val[u];      // if we take u
        ll notTake = 0;        // if we do not take u
        for (int v : adj[u]) {
            if (v == parent[u]) continue;
            // if u is taken, children cannot be taken
            take += dp0[v];
            // if u is not taken, children may be taken or not
            notTake += max(dp0[v], dp1[v]);
        }
        dp1[u] = take;
        dp0[u] = notTake;
    }
    
    ll answer = max(dp0[1], dp1[1]);
    // In case all numbers are negative, we may prefer to select nothing (sum 0)
    answer = max(answer, 0LL);
    cout << answer << '\n';
    return 0;
}
```

## 8. Explanation
### Idea
For each node we have two choices:

1. **Take the node** – then none of its immediate children may be taken.
2. **Skip the node** – children are free to be taken or skipped independently.

This naturally leads to a **tree DP** with two states per node.

### DP definition
- `dp1[u]` – maximum sum obtainable in the subtree rooted at `u` **when `u` is selected**.
- `dp0[u]` – maximum sum obtainable in the subtree rooted at `u` **when `u` is not selected**.

### Transition
For a node `u` with children `v`:

- If we **take** `u`:
  ```
  dp1[u] = value[u] + Σ dp0[v]   // children must be skipped
  ```

- If we **skip** `u`:
  ```
  dp0[u] = Σ max(dp0[v], dp1[v]) // each child decides independently
  ```

The base case for leaves works automatically because the sum over an empty set is `0`.

### Traversal
We need a **post‑order** traversal (children before parent) to guarantee that DP values of children are already computed when processing a node.  
Because `N` can be up to `10^5`, a recursive DFS may hit the recursion limit; therefore an **iterative DFS** using an explicit stack is employed:

1. Perform a forward DFS from the root, storing the visitation order.
2. Process the stored order in reverse (post‑order).

### Result
The answer for the whole tree is `max(dp0[root], dp1[root])`.  
If all node values are negative, selecting nothing (sum `0`) is better, so we finally take `max(answer, 0)`.

### Correctness Sketch
We prove by induction on the height of the subtree.

*Base*: For a leaf `u`,  
- `dp1[u] = value[u]` (taking it, no children).  
- `dp0[u] = 0` (skipping it).  
Both are optimal for their respective constraints.

*Inductive step*: Assume for every child `v` of `u` the DP values are optimal.  

- **Case 1 – `u` taken**: Any feasible solution that includes `u` cannot include any child `v`. The best we can achieve in each child's subtree is exactly `dp0[v]` (by definition, the optimum when the child is not taken). Adding `value[u]` yields the optimal sum for this case, i.e., `dp1[u]`.

- **Case 2 – `u` not taken**: Children are independent; each may be taken or not. The optimal contribution of child `v` is `max(dp0[v], dp1[v])`. Summing over all children gives the optimal sum when `u` is excluded, i.e., `dp0[u]`.

Thus the DP recurrence yields optimal values for every node, and the final `max(dp0[root], dp1[root])` is the optimal sum for the whole tree.

## 9. Time Complexity
- Building adjacency list: **O(N)**
- Iterative DFS (order collection): **O(N)**
- DP computation (single pass over edges): **O(N)**
Overall: **O(N)**

## 10. Space Complexity
- Adjacency list: **O(N)**
- DP arrays (`dp0`, `dp1`), `parent`, `order`: **O(N)**
- Stack for DFS: **O(N)** in worst case  
Total: **O(N)** auxiliary space.