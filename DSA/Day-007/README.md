# 1. Problem Title
**Maximum Sum Subarray with One Deletion**

# 2. Difficulty
Medium

# 3. Problem Statement
Given an integer array `A` of size `N`, you may delete **at most one** element from the array.  
After the optional deletion, choose a non‑empty contiguous subarray and compute its sum.  
Your task is to find the maximum possible sum obtainable under these rules.

If you choose not to delete any element, the answer is simply the maximum subarray sum (Kadane’s algorithm).  
If you delete one element, the subarray must still be contiguous after the deletion (i.e., the elements left of the deleted element and the elements right of it become adjacent).

**Constraints**

- `1 ≤ N ≤ 10^5`
- `-10^4 ≤ A[i] ≤ 10^4`

# 4. Input Format
```
N
A1 A2 A3 … AN
```
- The first line contains a single integer `N`, the length of the array.
- The second line contains `N` space‑separated integers representing the array `A`.

# 5. Output Format
Print a single integer — the maximum sum achievable after optionally deleting at most one element.

# 6. Sample Test Cases
**Sample Input 1**
```
5
1 -2 0 3 -1
```
**Sample Output 1**
```
4
```
*Explanation*: Delete `-2` and take subarray `[1,0,3]` → sum = 4.

---

**Sample Input 2**
```
6
-1 -2 -3 -4 -5 -6
```
**Sample Output 2**
```
-1
```
*Explanation*: Deleting any element still leaves a negative number; the best we can do is pick the single element `-1`.

# 7. C++17 Solution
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
    vector<int> forward(N);
    forward[0] = A[0];
    for (int i = 1; i < N; ++i)
        forward[i] = max(A[i], forward[i-1] + A[i]);

    // backward[i] = max subarray sum starting at i (no deletion)
    vector<int> backward(N);
    backward[N-1] = A[N-1];
    for (int i = N-2; i >= 0; --i)
        backward[i] = max(A[i], backward[i+1] + A[i]);

    // answer without any deletion
    int ans = *max_element(forward.begin(), forward.end());

    // consider deleting element i (0 < i < N-1)
    for (int i = 1; i < N-1; ++i) {
        ans = max(ans, forward[i-1] + backward[i+1]); // delete A[i]
    }

    cout << ans << '\n';
    return 0;
}
```

# 8. Explanation
1. **Idea**  
   We need the best sum of a contiguous subarray when we are allowed to delete at most one element.  
   - If we never delete, the classic Kadane algorithm gives the answer.  
   - If we delete exactly one element at position `i`, the optimal subarray will consist of a suffix ending at `i‑1` (no deletion) concatenated with a prefix starting at `i+1` (no deletion).  
   Therefore we pre‑compute:
   * `forward[i]` – maximum subarray sum that **ends** at index `i` (no deletion).  
   * `backward[i]` – maximum subarray sum that **starts** at index `i` (no deletion).

2. **Computing `forward`**  
   Iterate left‑to‑right:
   ```
   forward[0] = A[0];
   forward[i] = max(A[i], forward[i-1] + A[i]);
   ```
   This is exactly Kadane’s recurrence for subarrays ending at `i`.

3. **Computing `backward`**  
   Iterate right‑to‑left:
   ```
   backward[N-1] = A[N-1];
   backward[i] = max(A[i], backward[i+1] + A[i]);
   ```
   Symmetric to `forward`, but for subarrays starting at `i`.

4. **Combine**  
   *The answer without deletion* = max over all `forward[i]`.  
   *The answer with deletion of element `i`* (for `1 ≤ i ≤ N‑2`) = `forward[i-1] + backward[i+1]`.  
   Take the maximum over all possibilities.

5. **Edge Cases**  
   - When `N == 1`, the loop for deletions is skipped; the answer is simply `A[0]`.  
   - All numbers negative: Kadane still returns the largest (least negative) element, which is correct.

6. **Why it works**  
   Any optimal subarray after at most one deletion falls into one of two categories:
   - No deletion → captured by Kadane (`forward`).  
   - Exactly one deletion at position `i` → the subarray is a concatenation of a best suffix ending before `i` and a best prefix starting after `i`. Those suffix/prefix values are precisely `forward[i-1]` and `backward[i+1]`.  
   Since we examine every possible deletion position, the maximum of all candidates is the global optimum.

# 9. Time Complexity
`O(N)` – we traverse the array a constant number of times.

# 10. Space Complexity
`O(N)` – two auxiliary arrays `forward` and `backward`.  
(If needed, they can be reduced to `O(1)` by keeping only the previous values, but `O(N)` comfortably fits the limits.)

---  

*This entry is ready to be added to your GitHub daily‑DSA‑practice repository for **Day {{ $json.dayNumber }}**.*