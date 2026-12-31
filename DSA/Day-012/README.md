## 1. Problem Title
**Maximum Subarray Sum with One Deletion**

## 2. Difficulty
Medium

## 3. Problem Statement
Given an integer array `nums` of length `n`, you may optionally delete **at most one** element from the array.  
After the deletion (or without deleting any element), you must choose a **contiguous subarray** and compute its sum.  

Your task is to find the maximum possible sum of such a subarray.

- The subarray must contain at least one element after the optional deletion.
- Deleting no element is also allowed.

### Example
For `nums = [1, -2, 0, 3]` the answer is `4` obtained by deleting `-2` and taking the subarray `[1,0,3]`.

## 4. Input Format
The input is given in the following format:

```
n
a1 a2 a3 ... an
```

- `n` – the number of elements in the array (`1 ≤ n ≤ 10^5`).
- `a1 … an` – the array elements (`-10^4 ≤ ai ≤ 10^4`).

## 5. Output Format
Print a single integer – the maximum subarray sum achievable after deleting at most one element.

## 6. Sample Test Cases
**Sample Input 1**
```
4
1 -2 0 3
```

**Sample Output 1**
```
4
```

**Explanation:** Delete `-2` and take subarray `[1,0,3]`.

---

**Sample Input 2**
```
5
-1 -2 -3 -4 -5
```

**Sample Output 2**
```
-1
```

**Explanation:** No deletion helps; the best subarray is `[-1]`.

## 7. C++17 Solution
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n;
    if(!(cin >> n)) return 0;
    vector<int> a(n);
    for (int &x : a) cin >> x;

    // forward[i] = max subarray sum ending at i (no deletion)
    vector<long long> forward(n);
    forward[0] = a[0];
    for (int i = 1; i < n; ++i)
        forward[i] = max<long long>(a[i], forward[i-1] + a[i]);

    // backward[i] = max subarray sum starting at i (no deletion)
    vector<long long> backward(n);
    backward[n-1] = a[n-1];
    for (int i = n-2; i >= 0; --i)
        backward[i] = max<long long>(a[i], backward[i+1] + a[i]);

    long long ans = *max_element(forward.begin(), forward.end()); // no deletion case

    // consider deleting element i (0 < i < n-1)
    for (int i = 1; i + 1 < n; ++i) {
        ans = max(ans, forward[i-1] + backward[i+1]); // delete a[i]
    }

    cout << ans << '\n';
    return 0;
}
```

## 8. Explanation
We need the maximum sum of a contiguous subarray when we may delete at most one element.

### Observations
1. If we **do not delete** any element, the classic Kadane’s algorithm gives the answer.
2. If we **delete exactly one element** at position `i`, the optimal subarray will be formed by:
   - a suffix that ends at `i‑1` (no deletion inside it) and
   - a prefix that starts at `i+1` (no deletion inside it).
   The sum becomes `maxEndingAt[i‑1] + maxStartingAt[i+1]`.

Thus we only need:
- `maxEndingAt[i]` – maximum subarray sum **ending** at `i` without any deletion.
- `maxStartingAt[i]` – maximum subarray sum **starting** at `i` without any deletion.

Both can be computed in O(n) with Kadane’s forward and backward passes.

### Algorithm
1. **Forward pass** (`forward[i]`):
   ```
   forward[0] = a[0]
   forward[i] = max(a[i], forward[i-1] + a[i])
   ```
   This is Kadane’s DP for subarrays ending at `i`.

2. **Backward pass** (`backward[i]`):
   ```
   backward[n-1] = a[n-1]
   backward[i] = max(a[i], backward[i+1] + a[i])
   ```
   Symmetric to the forward pass, gives best subarray **starting** at `i`.

3. Initialise answer with the best value from the forward array (no deletion).

4. For each possible deletion position `i` (`1 … n‑2`), update:
   ```
   ans = max(ans, forward[i-1] + backward[i+1])
   ```

5. Output `ans`.

The algorithm runs in linear time and uses linear extra space.

### Correctness Sketch
- **No deletion case:** Kadane’s algorithm is known to return the maximum subarray sum, so `max(forward)` is optimal when we keep all elements.
- **Exactly one deletion case:**  
  Suppose the optimal subarray after deleting element `i` consists of elements `l … r` with `l ≤ i ≤ r` and `i` removed. The remaining part is a concatenation of a suffix `l … i‑1` and a prefix `i+1 … r`. Because we never delete inside those two parts, each part must be an optimal subarray ending at `i‑1` and starting at `i+1` respectively; otherwise we could replace it with a better one and increase the total sum. Hence its sum equals `forward[i-1] + backward[i+1]`. Our loop checks this value for every possible `i`, therefore the maximum over all deletions is considered.
- Since we also consider the “no deletion” case, the final `ans` is the optimum among all allowed solutions.

Thus the algorithm always returns the required maximum sum.

## 9. Time Complexity
`O(n)` – one forward pass, one backward pass, and one linear scan.

## 10. Space Complexity
`O(n)` – two auxiliary arrays of size `n`.  
(If needed, the space can be reduced to `O(1)` by keeping only the previous values, but `O(n)` easily fits the constraints.)