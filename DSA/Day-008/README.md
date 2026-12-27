## 1. Problem Title
**Maximum Sum Subarray with One Deletion**

## 2. Difficulty
Medium

## 3. Problem Statement
Given an array `A` of `N` integers (which may contain negative numbers), you are allowed to delete **at most one** element from the array. After the deletion (or without deleting any element), choose a non‑empty contiguous subarray and compute its sum.  

Your task is to find the maximum possible sum that can be obtained.

*Note:*  
- The deleted element does **not** have to belong to the chosen subarray.  
- If you choose not to delete any element, the answer is simply the maximum subarray sum (Kadane’s algorithm).

### Constraints
- `1 ≤ N ≤ 10^5`
- `-10^4 ≤ A[i] ≤ 10^4`

## 4. Input Format
```
N
A1 A2 A3 ... AN
```
- The first line contains a single integer `N`, the size of the array.  
- The second line contains `N` space‑separated integers `A1 … AN`.

## 5. Output Format
Print a single integer — the maximum sum achievable after deleting at most one element.

## 6. Sample Test Cases
### Sample 1
**Input**
```
8
1 -2 0 3 -1 2 -1 2
```
**Output**
```
9
```
**Explanation**  
Delete the element `-2`. The remaining array is `[1,0,3,-1,2,-1,2]`.  
The maximum subarray is `[1,0,3,-1,2]` with sum `5`, but a better choice is the subarray `[3,-1,2,-1,2]` (sum `5`) after deletion of `-2` and also taking the prefix `1,0` (sum `1`). The optimal subarray after deletion is `[1,0,3,-1,2,-1,2]` (sum `9`).

### Sample 2
**Input**
```
5
-1 -2 -3 -4 -5
```
**Output**
```
-1
```
**Explanation**  
All numbers are negative. The best we can do is to keep the largest single element `-1` and delete nothing (or delete any other element, the result is still `-1`).

## 7. C++17 Solution
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int N;
    if (!(cin >> N)) return 0;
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

    // try deleting element i (0 < i < N-1) and join left part ending at i-1 with right part starting at i+1
    for (int i = 1; i < N-1; ++i) {
        ans = max(ans, forward[i-1] + backward[i+1]); // delete a[i]
    }

    // Edge deletions: delete first or last element
    // Deleting first: best subarray starts somewhere >=1
    ans = max(ans, backward[1]);          // delete a[0]
    // Deleting last: best subarray ends somewhere <=N-2
    ans = max(ans, forward[N-2]);         // delete a[N-1]

    cout << ans << '\n';
    return 0;
}
```

## 8. Explanation
1. **Idea**  
   - Compute for every position `i` the best subarray sum **ending** at `i` (`forward[i]`) without any deletion.  
   - Compute for every position `i` the best subarray sum **starting** at `i` (`backward[i]`) without any deletion.  
   - If we delete element `i`, the best subarray that uses elements on both sides becomes `forward[i‑1] + backward[i+1]`.  
   - We also need to consider the cases where we delete the first or the last element, and the case where we delete nothing (standard Kadane).

2. **Forward DP (Kadane)**  
   - `forward[0] = A[0]`.  
   - For `i > 0`: `forward[i] = max(A[i], forward[i-1] + A[i])`.  
   - This gives the maximum sum of a subarray that **must** end at `i`.

3. **Backward DP** (same idea, traversed from right to left)  
   - `backward[N-1] = A[N-1]`.  
   - For `i < N-1`: `backward[i] = max(A[i], backward[i+1] + A[i])`.  
   - This gives the maximum sum of a subarray that **must** start at `i`.

4. **Combine**  
   - Initialise answer with the maximum value in `forward` (no deletion).  
   - For each interior index `i (1 … N-2)`, compute `forward[i-1] + backward[i+1]` and update answer.  
   - For deleting the first element, the best subarray is simply `backward[1]`.  
   - For deleting the last element, the best subarray is `forward[N-2]`.

5. **Why it works**  
   - Any optimal subarray after at most one deletion falls into one of three categories:
     1. No deletion → captured by Kadane’s maximum.
     2. Deletion of an interior element → left part ends at `i‑1`, right part starts at `i+1`.
     3. Deletion of the first or last element → only one side remains.
   - The DP arrays give the optimal sums for those sides independently, guaranteeing the global optimum.

## 9. Time Complexity
- The algorithm traverses the array a constant number of times: **O(N)**.

## 10. Space Complexity
- Two auxiliary arrays of size `N` are used: **O(N)** extra space.  
  (If desired, the solution can be reduced to O(1) by keeping only the previous values, but O(N) is well within limits for `N ≤ 10^5`.)

---  

*This entry is ready to be added to your GitHub daily‑DSA‑practice repository for **Day {{ $json.dayNumber }}**.*