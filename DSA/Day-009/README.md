## 1. Problem Title
**Longest Zigzag Path in a Binary Tree**

## 2. Difficulty
Medium

## 3. Problem Statement
Given a binary tree, a *zigzag* path is a sequence of nodes where the direction of the edges alternates between left and right at each step.  
Formally, starting from any node, you may move to either its left or right child, then the next move must be to the opposite side, and so on. The path **does not** have to start at the root, and it may consist of a single node (length = 0).

Your task is to compute the length (number of edges) of the longest zigzag path in the given tree.

**Example**

```
        1
       / \
      2   3
       \   \
        4   5
       /   /
      6   7
```

The longest zigzag path is `2 → 4 → 6` (right, left) with length = 2.

## 4. Input Format
The input describes the binary tree in **level‑order** (breadth‑first) traversal.

```
N
v1 v2 v3 … vN
```

* `N` – number of nodes (1 ≤ N ≤ 2·10⁵).  
* `vi` – integer value of the *i*‑th node (values are irrelevant for the problem, they are only placeholders).  
* If a node is missing (i.e., a null child), it is represented by `-1`.  
* The tree is guaranteed to be valid and rooted at the first value.

**Note:** The input may contain trailing `-1`s that represent missing children beyond the last real node; they should be ignored.

## 5. Output Format
Print a single integer – the length (in edges) of the longest zigzag path.

## 6. Sample Test Cases

### Sample 1
**Input**
```
7
1 2 3 -1 4 -1 5
```
**Explanation**  
The tree is:

```
    1
   / \
  2   3
   \   \
    4   5
```

Longest zigzag: `2 → 4` (right) → (no left child) → length = 1.

**Output**
```
1
```

### Sample 2
**Input**
```
9
1 2 3 -1 4 5 -1 -1 -1
```
**Explanation**  
The tree is:

```
        1
       / \
      2   3
       \  /
        4 5
```

Longest zigzag: `2 → 4` (right) → (no left) → length = 1, but also `3 → 5` (left) → length = 1. Hence answer is 1.

**Output**
```
1
```

### Sample 3
**Input**
```
11
1 2 3 4 -1 -1 5 -1 -1 -1 -1
```
**Explanation**  
The tree is:

```
        1
       / \
      2   3
     /     \
    4       5
```

Longest zigzag: `2 → 4` (left) → (no right) → length = 1, or `3 → 5` (right) → length = 1. Answer = 1.

**Output**
```
1
```

## 7. C++17 Solution
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int val;
    Node *left, *right;
    Node(int v) : val(v), left(nullptr), right(nullptr) {}
};

/* Build tree from level order with -1 as null */
Node* buildTree(const vector<int>& a) {
    if (a.empty() || a[0] == -1) return nullptr;
    vector<Node*> nodes;
    nodes.reserve(a.size());
    for (int v : a) {
        nodes.push_back(v == -1 ? nullptr : new Node(v));
    }
    int idx = 0;               // index of current parent
    for (int i = 1; i < (int)a.size(); ++i) {
        if (!nodes[idx]) { ++idx; --i; continue; } // skip null parents
        if (nodes[i]) nodes[idx]->left = nodes[i];
        ++i;
        if (i < (int)a.size() && nodes[i]) nodes[idx]->right = nodes[i];
        ++idx;
    }
    return nodes[0];
}

/* DFS returning pair {lenIfPrevMoveWasLeft, lenIfPrevMoveWasRight}
   where each length is the longest zigzag starting from this node
   and the next move must be to the opposite side. */
pair<int,int> dfs(Node* cur, int& best) {
    if (!cur) return { -1, -1 };               // -1 so that leaf gives 0 after +1
    auto left  = dfs(cur->left,  best);
    auto right = dfs(cur->right, best);

    // If we came from parent via left edge, next must be right
    int leftFirst  = 1 + right.second; // move to left child, then expect right
    // If we came via right edge, next must be left
    int rightFirst = 1 + left.first;   // move to right child, then expect left

    best = max({best, leftFirst, rightFirst});

    // Return lengths for the two possible incoming directions
    return { leftFirst, rightFirst };
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int N;
    if(!(cin >> N)) return 0;
    vector<int> arr(N);
    for (int i = 0; i < N; ++i) cin >> arr[i];
    Node* root = buildTree(arr);
    
    int answer = 0;
    dfs(root, answer);
    cout << answer << '\n';
    return 0;
}
```

## 8. Explanation
### Idea
For each node we need to know two values:

* `L` – longest zigzag **starting** at this node when the *previous* move was **to the left** (so the next move must be to the right).
* `R` – longest zigzag **starting** at this node when the *previous* move was **to the right** (so the next move must be to the left).

If we are at node `u`:

* To compute `L` we must go to the **right** child (because we have to change direction).  
  After moving to the right child, the next required direction becomes *left*, therefore we add `1` (the edge we just traversed) to the `R` value of the right child.

* Symmetrically, `R = 1 + left_child.L`.

Leaf nodes have no children, so both `L` and `R` become `0`.  
In the implementation we return `-1` for a null child, making the formula `1 + (-1) = 0` automatically.

While traversing the tree (post‑order DFS) we keep a global variable `best` that records the maximum among all `L` and `R` values seen – this is exactly the length of the longest zigzag path in the whole tree.

### Algorithm
1. **Build the tree** from the given level‑order array (ignoring `-1` placeholders).  
2. Run a **post‑order DFS** (`dfs`) that returns a pair `{L, R}` for each node and updates `best`.  
3. After the DFS finishes, output `best`.

### Correctness Proof Sketch
We prove by induction on the height of a node that `dfs(u)` returns correct `{L,R}`.

*Base*: If `u` is `nullptr`, we return `{-1,-1}`. For a leaf node, both children are `nullptr`, thus:
```
L = 1 + right_child.R = 1 + (-1) = 0
R = 1 + left_child.L  = 1 + (-1) = 0
```
which matches the definition (no further edge can be taken).

*Inductive Step*: Assume for both children `cL` and `cR` the returned pairs are correct.
- To obtain a zigzag that arrives at `u` from the left, the next edge must go **right** to `u->right`. The longest continuation from there is exactly `right_child.R` (by definition of `R`). Adding the edge `u → right_child` gives `L = 1 + right_child.R`.  
- Analogously for arriving from the right we must go left, giving `R = 1 + left_child.L`.

Thus the pair computed by the formula satisfies the definition, completing the induction.

Since `best` records the maximum of all `L` and `R` values, it equals the length of the longest zigzag path anywhere in the tree.

## 9. Time Complexity
`O(N)` – each node is visited once during the DFS, and building the tree is also linear.

## 10. Space Complexity
`O(N)` for storing the tree nodes and the recursion stack (worst‑case depth `N` for a skewed tree).  

---  

*This entry is ready to be added to your GitHub repository for Day {{ $json.dayNumber }} of the daily DSA journey.*