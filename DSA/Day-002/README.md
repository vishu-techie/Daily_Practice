# Day {{ $json.dayNumber }} – Daily DSA Practice  

## 1. Problem Title  
Maximum Subarray Sum with At Most One Deletion  

## 2. Difficulty  
Medium  

## 3. Problem Statement  

You are given an integer array `A` of length `N` (`1 ≤ N ≤ 2·10⁵`).  
You may delete **at most one** element from the array (deleting nothing is also allowed).  
After the optional deletion, choose a non‑empty contiguous subarray and compute its sum.

Your task is to obtain the **maximum possible sum** among all such choices.  
If every possible subarray sum is negative, you are allowed to delete the whole array and obtain a sum of `0`.

**Input** – an array `A`.  
**Output** – the maximum sum achievable under the above rules.

## 4. Input Format  

```
N
A1 A2 A3 … AN
```

* `N` – number of elements.  
* `Ai` – the i‑th integer (`|Ai| ≤ 10⁹`).  

## 5. Output Format  

```
S
```

* `S` – the maximum sum obtainable after deleting at most one element (or `0` if all sums are negative).  

## 6. Sample Test Cases  

### Sample 1  

```
8
1 -2 0 3 -1 2 -1 2
```

**Explanation**  
Delete the element `-2` (index 2) and take the subarray `[0, 3, -1, 2, -1, 2]` → sum = `5`.  
A better choice is to delete `-1` at index 5 and take `[1, -2, 0, 3, 2, -1, 2]` → sum = `7`.  

**Output**

```
7
```

### Sample 2  

```
5
-1 -2 -3 -4 -5
```

All numbers are negative; the best we can do is delete the whole array and obtain `0`.

**Output**

```
0
```

### Sample 3  

```
6
5 -1 5 5 -10 5
```

Delete `-10` and take the whole remaining array → sum = `5 + (-1) + 5 + 5 + 5 = 19`.

**Output**

```
19
```

## 7. C++17 Solution  

```cpp
#include <bits/stdc++.h>
using namespace std;
using int64 = long long;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int N;
    if (!(cin >> N)) return 0;
    vector<int64> a(N);
    for (int i = 0; i < N; ++i) cin >> a[i];

    // forward[i] = max subarray sum ending at i (no deletion)
    vector<int64> forward(N);
    forward[0] = a[0];
    for (int i = 1; i < N; ++i)
        forward[i] = max(a[i], forward[i - 1] + a[i]);

    // backward[i] = max subarray sum starting at i (no deletion)
    vector<int64> backward(N);
    backward[N - 1] = a[N - 1];
    for (int i = N - 2; i >= 0; --i)
        backward[i] = max(a[i], backward[i + 1] + a[i]);

    int64 ans = 0;                     // we may delete everything
    // case: no deletion at all
    ans = *max_element(forward.begin(), forward.end());

    // case: delete exactly one element at position i (0‑based)
    for (int i = 1; i < N - 1; ++i) {
        // take best subarray ending before i and starting after i
        ans = max(ans, forward[i - 1] + backward[i + 1]);
    }

    // also consider deleting first or last element
    ans = max(ans, backward[1]);   // delete a[0]
    ans = max(ans, forward[N - 2]); // delete a[N-1]

    // if all numbers are negative, ans may be negative; clamp to 0
    ans = max<int64>(ans, 0);
    cout << ans << '\n';
    return 0;
}
```

## 8. Explanation  

### 8.1. Key Insight  
The subarray we finally keep is **contiguous**.  
If we delete an element at position `i`, the remaining subarray can be seen as the concatenation of:

* a best subarray that **ends** at `i‑1` (no deletion inside it), and  
* a best subarray that **starts** at `i+1` (no deletion inside it).

Thus, for every possible deletion position we only need the best prefix ending just before it and the best suffix starting just after it.

### 8.2. Pre‑computations  

1. **Forward Kadane** (`forward[i]`) – maximum sum of a subarray that **ends** at `i` without any deletion.  
   ```
   forward[0] = a[0];
   forward[i] = max(a[i], forward[i-1] + a[i]);
   ```

2. **Backward Kadane** (`backward[i]`) – maximum sum of a subarray that **starts** at `i` without deletion.  
   ```
   backward[N-1] = a[N-1];
   backward[i] = max(a[i], backward[i+1] + a[i]);
   ```

Both runs are linear (`O(N)`) and store the optimal “one‑sided” sums.

### 8.3. Combining  

* **No deletion** – the answer is simply `max(forward[i])`.
* **Delete element i (1 ≤ i ≤ N‑2)** – possible sum = `forward[i‑1] + backward[i+1]`.
* **Delete first element** – we can only take a suffix: `backward[1]`.
* **Delete last element** – we can only take a prefix: `forward[N‑2]`.

Take the maximum over all these candidates and also compare with `0` (the “delete everything” option).

### 8.4. Correctness Sketch  

*Lemma 1*: `forward[i]` is the maximum sum of any subarray that ends at `i` and uses **no deletion*.  
*Proof*: Directly follows from Kadane’s recurrence – either we start a new subarray at `i` (`a[i]`) or we extend the optimal subarray ending at `i‑1`.

*Lemma 2*: `backward[i]` is the maximum sum of any subarray that starts at `i` with no deletion.  
*Proof*: Symmetric to Lemma 1, scanning from right to left.

*Lemma 3*: If we delete exactly one element at position `i`, the optimal remaining subarray is the concatenation of the optimal prefix ending at `i‑1` and the optimal suffix starting at `i+1`.  
*Proof*: Any valid subarray after deleting `i` must consist of a (possibly empty) left part that ends at `i‑1` and a (possibly empty) right part that starts at `i+1`. Because the two parts are independent, maximizing each separately yields the global optimum for that deletion position.

*Theorem*: The algorithm returns the maximum possible subarray sum after deleting at most one element (or none).  
*Proof*:  
- For the “no deletion” case, Lemma 1 guarantees we examine all feasible subarrays.  
- For the “exactly one deletion” case, Lemma 3 together with Lemma 1 and Lemma 2 shows that for each deletion position we evaluate the optimal sum.  
- The algorithm also checks deletions of the first and last element, which are edge cases of the same reasoning.  
- Finally we compare with `0`, covering the option of deleting the whole array.  
Since every admissible solution belongs to one of the examined categories, the maximum among them is the true optimum. ∎

## 9. Time Complexity  

Two linear passes for `forward` and `backward` + one linear scan to combine →  

```
O(N)
```

## 10. Space Complexity  

Two auxiliary arrays of size `N` →  

```
O(N)   // can be reduced to O(1) with a few extra variables, but O(N) is well within limits
```

The program complies with the C++17 standard and is ready to be added to your GitHub daily‑DSA repository.