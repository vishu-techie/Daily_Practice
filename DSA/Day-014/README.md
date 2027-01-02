## 1. Problem Title  
**Maximum Sum Subarray with One Deletion**

## 2. Difficulty  
Medium  

## 3. Problem Statement  
Given an array `A` of `N` integers (positive, zero or negative), you may delete **at most one** element from the array. After the deletion (or without deleting any element) you must choose a non‑empty contiguous subarray and compute its sum.  

Return the maximum possible sum obtainable.

*Note:* The deleted element does **not** have to belong to the chosen subarray. If you decide not to delete any element, the answer is simply the maximum subarray sum (Kadane’s algorithm).

### Constraints
- `1 ≤ N ≤ 10^5`
- `-10^4 ≤ A[i] ≤ 10^4`

## 4. Input Format  
```
N
A1 A2 A3 ... AN
```
- The first line contains a single integer `N`, the size of the array.  
- The second line contains `N` space‑separated integers `A[i]`.

## 5. Output Format  
A single integer – the maximum sum achievable after deleting at most one element.

## 6. Sample Test Cases  

| # | Input | Output | Explanation |
|---|-------|--------|-------------|
| 1 | `5`<br>`1 -2 0 3 -1` | `4` | Delete `-2`. The subarray `[1,0,3]` sums to `4`. |
| 2 | `6`<br>`-1 -2 -3 -4 -5 -6` | `-1` | Deleting any element still leaves only negative numbers. The best is to take subarray `[-1]` without deletion. |

## 7. C++17 Solution  
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int N;
    if(!(cin >> N)) return 0;
    vector<int> a(N);
    for (int &x : a) cin >> x;

    // forward[i] = max subarray sum ending at i (no deletion)
    vector<int> forward(N);
    forward[0] = a[0];
    for (int i = 1; i < N; ++i)
        forward[i] = max(a[i], forward[i-1] + a[i]);

    // backward[i] = max subarray sum starting at i (no deletion)
    vector<int> backward(N);
    backward[N-1] = a[N-1];
    for (int i = N-2; i >= 0; --i)
        backward[i] = max(a[i], backward[i+1] + a[i]);

    int ans = *max_element(forward.begin(), forward.end()); // no deletion case

    // try deleting element i (0 < i < N-1)
    for (int i = 1; i < N-1; ++i) {
        ans = max(ans, forward[i-1] + backward[i+1]); // delete a[i]
    }

    cout << ans << '\n';
    return 0;
}
```

## 8. Explanation  

1. **Idea**  
   - Compute for every position `i` the best subarray sum **ending** at `i` (`forward[i]`).  
   - Compute for every position `i` the best subarray sum **starting** at `i` (`backward[i]`).  
   - If we delete element `i`, the best subarray that uses elements on both sides is `forward[i‑1] + backward[i+1]`.  
   - The answer is the maximum among:
     * the classic maximum subarray sum (no deletion), and  
     * all possibilities of deleting one element (including deletions at the ends, which are covered by the no‑deletion case).

2. **Computing `forward`**  
   - Standard Kadane DP: `forward[i] = max(a[i], forward[i-1] + a[i])`.  
   - It stores the maximum sum of any subarray that **must** end at `i`.

3. **Computing `backward`**  
   - Same idea but traversed from right to left:  
     `backward[i] = max(a[i], backward[i+1] + a[i])`.  
   - It stores the maximum sum of any subarray that **must** start at `i`.

4. **Evaluating deletions**  
   - For each interior index `i (1 … N‑2)`, the best sum after deleting `a[i]` is `forward[i‑1] + backward[i+1]`.  
   - Edge deletions (`i = 0` or `i = N‑1`) are equivalent to just taking a subarray that starts after or ends before the deleted element, which is already captured by the plain Kadane maximum.

5. **Result**  
   - Take the maximum over all candidates and output it.

The algorithm runs in linear time and uses linear extra memory.

## 9. Time Complexity  
`O(N)` – each of the three passes (forward, backward, final scan) traverses the array once.

## 10. Space Complexity  
`O(N)` – two auxiliary arrays `forward` and `backward`.  
(If desired, the backward array can be computed on the fly to reduce to `O(1)` extra space, but `O(N)` comfortably satisfies the constraints.)