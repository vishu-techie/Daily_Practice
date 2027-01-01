# Day {{ $json.dayNumber }} – Daily DSA Practice

## 1. Problem Title
**Maximum Sum Subarray with One Deletion**

## 2. Difficulty
Medium

## 3. Problem Statement
Given an integer array `arr` of length `n`, you may delete **at most one** element from the array. After the deletion (or without deleting any element), you must choose a non‑empty contiguous subarray and calculate its sum.  
Your task is to find the maximum possible sum of such a subarray.

**Constraints**

- `1 ≤ n ≤ 10^5`
- `-10^4 ≤ arr[i] ≤ 10^4`

## 4. Input Format
The first line contains a single integer `n`, the size of the array.  
The second line contains `n` space‑separated integers representing `arr[0] … arr[n‑1]`.

## 5. Output Format
Print a single integer – the maximum sum obtainable after deleting at most one element.

## 6. Sample Test Cases

| # | Input | Output | Explanation |
|---|-------|--------|-------------|
| 1 | `5`<br>`1 -2 0 3 -1` | `4` | Delete `-2`; subarray `[1,0,3]` sums to `4`. |
| 2 | `6`<br>`-1 -2 -3 -4 -5 -6` | `-1` | Deleting any element still leaves all numbers negative; best is the single element `-1`. |

## 7. C++17 Solution
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n;
    if (!(cin >> n)) return 0;
    vector<int> a(n);
    for (int &x : a) cin >> x;

    // forward[i] = max subarray sum ending at i (no deletion)
    vector<int> forward(n);
    forward[0] = a[0];
    for (int i = 1; i < n; ++i)
        forward[i] = max(a[i], forward[i - 1] + a[i]);

    // backward[i] = max subarray sum starting at i (no deletion)
    vector<int> backward(n);
    backward[n - 1] = a[n - 1];
    for (int i = n - 2; i >= 0; --i)
        backward[i] = max(a[i], backward[i + 1] + a[i]);

    // answer without any deletion
    int ans = *max_element(forward.begin(), forward.end());

    // try deleting each element (except the first and last handled by forward/backward)
    for (int i = 1; i < n - 1; ++i) {
        ans = max(ans, forward[i - 1] + backward[i + 1]); // delete a[i]
    }

    cout << ans << '\n';
    return 0;
}
```

## 8. Explanation
1. **Idea**  
   The optimal subarray either  
   - does **not** use any deletion, or  
   - deletes exactly one element `arr[i]` and concatenates a best subarray that ends **before** `i` with a best subarray that starts **after** `i`.

2. **Forward DP (`forward[i]`)**  
   Standard Kadane’s algorithm: maximum sum of a subarray that **ends** at index `i` without any deletion.

3. **Backward DP (`backward[i]`)**  
   Same idea but processed from right to left: maximum sum of a subarray that **starts** at index `i`.

4. **Combine**  
   - The best answer without deletion is `max(forward)`.  
   - For each possible deletion position `i` (1 ≤ i ≤ n‑2) we can take `forward[i‑1] + backward[i+1]`.  
   - Edge deletions (first or last element) are already covered by the “no‑deletion” case because deleting them leaves a subarray that starts at 1 or ends at n‑2, which is represented in `forward`/`backward`.

5. **Result**  
   The maximum over all considered possibilities is the answer.

The algorithm runs in linear time and uses O(n) extra memory for the two DP arrays (can be reduced to O(1) with a few extra variables, but O(n) easily fits the limits).

## 9. Time Complexity
`O(n)` – each pass over the array is linear.

## 10. Space Complexity
`O(n)` for the two auxiliary arrays (`forward` and `backward`).  
(If desired, it can be reduced to `O(1)` by keeping only the previous values while iterating.)