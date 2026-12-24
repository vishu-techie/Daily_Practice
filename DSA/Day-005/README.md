# Day {{ $json.dayNumber }} – Daily DSA Practice

---

## 1. Problem Title
**Longest Subarray with Bounded Difference**

## 2. Difficulty
Medium

## 3. Problem Statement
Given an array `A` of `N` integers and an integer `K`, find the length of the longest contiguous subarray such that the difference between the maximum and minimum elements in that subarray is **at most** `K`.

If no such subarray exists, output `0`.

### Constraints
- `1 ≤ N ≤ 10^5`
- `-10^9 ≤ A[i] ≤ 10^9`
- `0 ≤ K ≤ 2·10^9`

## 4. Input Format
The input is given as follows:

```
N K
A1 A2 A3 ... AN
```

- The first line contains two integers `N` (size of the array) and `K`.
- The second line contains `N` space‑separated integers representing the array `A`.

## 5. Output Format
Print a single integer — the maximum length of a subarray satisfying the condition. If none exists, print `0`.

## 6. Sample Test Cases
### Sample 1
**Input**
```
7 3
1 3 6 4 2 5 7
```
**Output**
```
4
```
**Explanation**  
The subarray `[3, 6, 4, 2]` (indices 2‑5) has max = 6, min = 2, difference = 4 > 3 → not valid.  
The longest valid subarray is `[4, 2, 5]` (indices 4‑6) with max = 5, min = 2, diff = 3, length = 3.  
But `[1,3,4,2]` (indices 1‑4) has max = 4, min = 1, diff = 3, length = 4, which is maximal.

### Sample 2
**Input**
```
5 0
5 5 5 5 5
```
**Output**
```
5
```
**Explanation**  
All elements are equal, so any subarray satisfies the condition. The whole array length `5` is the answer.

## 7. C++17 Solution
```cpp
#include <bits/stdc++.h>
using namespace std;

// ---------------------------------------------------------------
// Longest subarray where max - min <= K
// ---------------------------------------------------------------
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int N;
    long long K;
    if (!(cin >> N >> K)) return 0;
    vector<long long> A(N);
    for (int i = 0; i < N; ++i) cin >> A[i];

    deque<int> maxD, minD;          // store indices
    int left = 0, best = 0;

    for (int right = 0; right < N; ++right) {
        // maintain decreasing deque for maximum
        while (!maxD.empty() && A[maxD.back()] <= A[right]) maxD.pop_back();
        maxD.push_back(right);

        // maintain increasing deque for minimum
        while (!minD.empty() && A[minD.back()] >= A[right]) minD.pop_back();
        minD.push_back(right);

        // shrink window from left while condition violated
        while (!maxD.empty() && !minD.empty() &&
               A[maxD.front()] - A[minD.front()] > K) {
            if (maxD.front() == left) maxD.pop_front();
            if (minD.front() == left) minD.pop_front();
            ++left;
        }

        // update answer
        best = max(best, right - left + 1);
    }

    cout << best << '\n';
    return 0;
}
```

## 8. Explanation
We need the longest contiguous segment where `max - min ≤ K`.  
A classic sliding‑window technique works because when we extend the right end of the window, the condition can only become *more* restrictive; if it breaks, we must move the left end forward until it holds again.

**Key data structures**

- `maxD` – a deque that keeps indices of elements in **non‑increasing** order. The front always holds the index of the current window's maximum.
- `minD` – a deque that keeps indices in **non‑decreasing** order. The front always holds the index of the current window's minimum.

Both deques allow O(1) access to current max/min and O(1) amortised updates when the window slides.

**Algorithm steps**

1. Initialise `left = 0`, `best = 0`.
2. Iterate `right` from `0` to `N‑1`:
   * Insert `right` into `maxD` and `minD` while preserving order (pop back while the new element is larger/smaller).
   * While the window `[left, right]` violates `max - min > K`:
     * If the element at `left` is at the front of either deque, pop it (it leaves the window).
     * Increment `left`.
   * Now the window is valid; update `best` with its length.
3. After the loop, `best` is the answer.

The deques each store each index at most once, so total work is linear.

## 9. Time Complexity
`O(N)` – each array element is inserted and removed from each deque at most once.

## 10. Space Complexity
`O(N)` in the worst case for the two deques (actually `O(N)` is a safe upper bound; typical size is much smaller). The algorithm uses only the input array plus the deques.

--- 

*Happy coding! 🎯*