## 1. Problem Title  
**Maximum Sum Subarray with One Deletion**

## 2. Difficulty  
Medium  

## 3. Problem Statement  
Given an integer array `A` of length `N`, you may optionally delete **exactly one** element from the array (or delete none). After the deletion, choose a non‑empty contiguous subarray and compute its sum.  
Your task is to find the maximum possible sum obtainable.

- The subarray must contain at least one element after the optional deletion.  
- Deleting an element means it is completely removed from the array; the remaining elements keep their original order.

**Example**  
For `A = [1, -2, 0, 3]` you can delete `-2` and take the subarray `[1,0,3]` whose sum is `4`. This is the maximum possible sum.

## 4. Input Format  
The input is given as follows:

```
N
A1 A2 A3 ... AN
```

- `1 ≤ N ≤ 10^5` – length of the array.  
- `-10^4 ≤ Ai ≤ 10^4` – the elements of the array.

## 5. Output Format  
Print a single integer – the maximum sum achievable after optionally deleting one element and then taking a non‑empty contiguous subarray.

## 6. Sample Test Cases  

| # | Input | Output | Explanation |
|---|-------|--------|-------------|
| 1 | `5`<br>`1 -2 3 4 -5` | `8` | Delete `-5`, take subarray `[1,-2,3,4]` → sum = `6`; better is to delete `-2` and take `[1,3,4]` → sum = `8`. |
| 2 | `4`<br>`-1 -2 -3 -4` | `-1` | Deleting any element still leaves a negative number; the best is to keep the largest single element `-1`. |

## 7. C++17 Solution  

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int N;
    if (!(cin >> N)) return 0;
    vector<int> A(N);
    for (int &x : A) cin >> x;

    // forward[i] = max subarray sum ending at i (no deletion)
    vector<long long> forward(N);
    forward[0] = A[0];
    for (int i = 1; i < N; ++i)
        forward[i] = max<long long>(A[i], forward[i - 1] + A[i]);

    // backward[i] = max subarray sum starting at i (no deletion)
    vector<long long> backward(N);
    backward[N - 1] = A[N - 1];
    for (int i = N - 2; i >= 0; --i)
        backward[i] = max<long long>(A[i], backward[i + 1] + A[i]);

    long long ans = *max_element(forward.begin(), forward.end()); // no deletion case

    // try deleting element i (0 < i < N-1)
    for (int i = 1; i + 1 < N; ++i) {
        long long cand = forward[i - 1] + backward[i + 1];
        ans = max(ans, cand);
    }

    cout << ans << '\n';
    return 0;
}
```

## 8. Explanation  

1. **Observation**  
   - If we decide **not** to delete any element, the problem reduces to the classic *Maximum Subarray Sum* (Kadane’s algorithm).  
   - If we delete exactly one element at position `i`, the optimal subarray will consist of a suffix ending at `i‑1` (maybe empty) concatenated with a prefix starting at `i+1` (maybe empty). The sum equals `maxEndingAt[i‑1] + maxStartingAt[i+1]`.

2. **Pre‑computations**  
   - `forward[i]` – maximum sum of a subarray that **ends** at index `i` without any deletion. Compute with Kadane forward pass.  
   - `backward[i]` – maximum sum of a subarray that **starts** at index `i` without any deletion. Compute with Kadane backward pass.

3. **Answer construction**  
   - Initialise answer with the best value from `forward` (no deletion).  
   - For each possible deletion position `i` (`1 … N‑2`), combine the best suffix ending before `i` (`forward[i‑1]`) with the best prefix starting after `i` (`backward[i+1]`). Update the answer with the maximum of these candidates.  
   - Edge cases (`i = 0` or `i = N‑1`) are already covered by the “no deletion” case because deleting the first or last element would leave a subarray that starts at `1` or ends at `N‑2`; those are also captured when we consider `forward`/`backward` values directly.

4. **Why it works**  
   - Any optimal subarray after a single deletion either does not delete anything (covered by Kadane) or deletes exactly one element `i`. In the latter case the subarray is split into two parts that are contiguous on each side of `i`. The best possible left part is precisely `forward[i‑1]`, the best right part is `backward[i+1]`. Adding them yields the optimal sum for that deletion position. Taking the maximum over all `i` gives the global optimum.

5. **Complexities**  
   - We traverse the array a constant number of times → **O(N)** time.  
   - We store two auxiliary arrays of size `N` → **O(N)** extra space.

## 9. Time Complexity  
`O(N)`

## 10. Space Complexity  
`O(N)` (can be reduced to `O(1)` with two rolling variables, but `O(N)` keeps the code clear).