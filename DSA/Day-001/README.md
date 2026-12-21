**1. Problem Title**  
Largest BST Subtree Size  

**2. Difficulty**  
Medium  

**3. Problem Statement**  
Given a binary tree with `N` nodes (nodes are numbered from `1` to `N`), each node stores an integer value.  
A *Binary Search Tree (BST)* is a binary tree in which for every node, all values in its left subtree are **strictly less** than the node’s value and all values in its right subtree are **strictly greater** than the node’s value.

Your task is to determine the size (i.e., number of nodes) of the **largest** subtree that is a BST.  
A subtree is defined by selecting any node as its root and including **all** descendants of that node.

**4. Input Format**  

```
N
v1 v2 v3 … vN
u1 v1
u2 v2
…
u(N‑1) v(N‑1)
```

* `N` – number of nodes (`1 ≤ N ≤ 2·10⁵`).  
* `v1 … vN` – values of nodes `1 … N` (`|vi| ≤ 10⁹`).  
* The next `N‑1` lines each contain two integers `ui vi` describing an undirected edge between nodes `ui` and `vi`.  
* The tree is rooted at node `1`.  

**5. Output Format**  

```
S
```

* `S` – the number of nodes in the largest BST subtree.

**6. Sample Test Cases**  

*Sample 1*  

```
7
10 5 15 1 8 7 20
1 2
1 3
2 4
2 5
3 6
3 7
```

**Explanation**  

The tree  

```
        10
       /  \
      5    15
     / \   / \
    1   8 7  20
```

The subtree rooted at node `2` (`5,1,8`) is a BST of size `3`.  
The subtree rooted at node `3` is **not** a BST because `7` is in the right subtree of `15` but is smaller than `15`.  
Hence the answer is `3`.

**Output**

```
3
```

*Sample 2*  

```
5
4 2 6 1 3
1 2
1 3
2 4
2 5
```

**Explanation**  

The whole tree is a BST, so the largest BST subtree size equals `5`.

**Output**

```
5
```

**7. C++17 Solution**  

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Info {
    bool isBST;          // does the subtree satisfy BST property?
    long long mn;        // minimum value in the subtree
    long long mx;        // maximum value in the subtree
    int size;            // number of nodes in the subtree
    int best;            // size of the largest BST in this subtree
    Info(bool b, long long mi, long long ma, int s, int be)
        : isBST(b), mn(mi), mx(ma), size(s), best(be) {}
};

int N;
vector<long long> val;
vector<vector<int>> g;
vector<int> parentNode;

Info dfs(int u) {
    long long curVal = val[u];
    bool leftOK = true, rightOK = true;
    long long leftMin = LLONG_MAX, leftMax = LLONG_MIN;
    long long rightMin = LLONG_MAX, rightMax = LLONG_MIN;
    int leftSize = 0, rightSize = 0;
    int bestInChildren = 0;

    for (int v : g[u]) {
        if (v == parentNode[u]) continue;
        parentNode[v] = u;
        Info child = dfs(v);
        bestInChildren = max(bestInChildren, child.best);
        if (!child.isBST) {
            // this child already breaks BST, propagate failure later
            leftOK = rightOK = false;
        }
        if (val[v] < curVal) {               // candidate left child
            leftOK = leftOK && child.isBST && child.mx < curVal;
            leftMin = min(leftMin, child.mn);
            leftMax = max(leftMax, child.mx);
            leftSize += child.size;
        } else {                             // candidate right child
            rightOK = rightOK && child.isBST && child.mn > curVal;
            rightMin = min(rightMin, child.mn);
            rightMax = max(rightMax, child.mx);
            rightSize += child.size;
        }
    }

    // treat empty side as valid BST with appropriate min/max
    if (leftSize == 0) leftMin = curVal, leftMax = curVal;
    if (rightSize == 0) rightMin = curVal, rightMax = curVal;

    bool isBSTNow = leftOK && rightOK;
    int totalSize = leftSize + rightSize + 1;
    int bestHere = isBSTNow ? totalSize : max(bestInChildren, max(leftSize, rightSize));

    long long subtreeMin = min({leftMin, curVal, rightMin});
    long long subtreeMax = max({leftMax, curVal, rightMax});

    return Info(isBSTNow, subtreeMin, subtreeMax, totalSize, bestHere);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    if (!(cin >> N)) return 0;
    val.assign(N + 1, 0);
    for (int i = 1; i <= N; ++i) cin >> val[i];

    g.assign(N + 1, {});
    for (int i = 0; i < N - 1; ++i) {
        int u, v; cin >> u >> v;
        g[u].push_back(v);
        g[v].push_back(u);
    }

    parentNode.assign(N + 1, 0);
    Info rootInfo = dfs(1);
    cout << rootInfo.best << '\n';
    return 0;
}
```

**8. Explanation**  

1. **Observation**  
   For any node we need to know whether the subtree rooted at it is a BST, its size, and the minimum / maximum value inside it.  
   With this information we can decide whether the current node can be the root of a larger BST that includes both its left and right sub‑trees.

2. **Post‑order traversal**  
   We perform a DFS from the root (node 1).  
   While returning from a child we already know:
   * `isBST` – does the child’s subtree satisfy BST rules?  
   * `mn`, `mx` – smallest / largest value inside that child’s subtree.  
   * `size` – number of nodes in the child’s subtree.  
   * `best` – size of the biggest BST found **anywhere** inside that child’s subtree.

3. **Merging child information**  
   For the current node `u` (value `val[u]`):
   * Children with a value **smaller** than `val[u]` belong to the *left* side, otherwise to the *right* side (the tree is not guaranteed to be a BST, but this classification works for the purpose of checking the BST property).  
   * The left side is a valid BST only if **all** left children are BSTs **and** their maximum value `< val[u]`.  
   * The right side is valid only if **all** right children are BSTs **and** their minimum value `> val[u]`.

4. **Determine if the current subtree is a BST**  
   `isBSTNow = leftOK && rightOK`.  
   If it is a BST, its size is `leftSize + rightSize + 1` and this becomes a candidate for the answer.  
   If it is **not** a BST, the best BST inside this subtree is the maximum of:
   * the best BST found in any child (`bestInChildren`), and
   * the largest pure left or right subtree (they may be BSTs on their own).

5. **Return information**  
   The DFS returns an `Info` object containing:
   * Whether the whole subtree is a BST.
   * Its global minimum and maximum (needed by the parent).
   * Its total size.
   * The size of the largest BST found anywhere inside it (`best`).

6. **Result**  
   After the DFS finishes, `rootInfo.best` holds the size of the largest BST subtree in the entire tree, which we output.

**Why this works** – The algorithm examines every node exactly once, and at each node it uses only constant‑time operations on the data already computed for its children. Therefore it correctly evaluates the BST condition for every possible subtree and propagates the maximum size upward.

**9. Time Complexity**  

The DFS visits each of the `N` nodes once and processes each edge a constant number of times.

```
Time   :  O(N)
```

**10. Space Complexity**  

*Adjacency list* stores `2·(N‑1)` integers → `O(N)`  
*Recursive call stack* depth ≤ `N` in the worst case (a line tree) → `O(N)`  

```
Space  :  O(N)
```

The program conforms to the C++17 standard and is ready to be added to a daily‑practice repository on GitHub.