## 1. Problem Title
**Longest Substring with At Most Two Occurrences per Character**

## 2. Difficulty
Medium  

## 3. Problem Statement
Given a string `S` consisting only of lowercase English letters, find the length of the longest contiguous substring in which **each distinct character appears no more than two times**.

In other words, for the chosen substring, for every character `c` that occurs in it, `count(c) ≤ 2`.

Return the maximum possible length among all such substrings.

## 4. Input Format
The input is read from standard input.

```
S
```

- `S` – a non‑empty string (`1 ≤ |S| ≤ 10^6`) containing only characters `'a'` … `'z'`.

## 5. Output Format
Print a single integer – the length of the longest substring satisfying the condition.

## 6. Sample Test Cases
| # | Input | Output | Explanation |
|---|-------|--------|-------------|
| 1 | `abacbbc` | `5` | The substring `"acbbc"` (positions 3‑7) has counts `a:1, c:2, b:2`. No character exceeds two occurrences, and its length 5 is maximal. |
| 2 | `aaaa` | `2` | Any substring longer than 2 would contain `'a'` three times. The longest valid substrings are `"aa"` (positions 1‑2, 2‑3 or 3‑4). |

## 7. C++17 Solution
```cpp
#include <bits/stdc++.h>
using namespace std;

// ------------------------------------------------------------
// Sliding window: keep the longest window where each char count ≤ 2
// ------------------------------------------------------------
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    string S;
    if (!(cin >> S)) return 0;

    const int ALPH = 26;
    vector<int> cnt(ALPH, 0);
    int left = 0, best = 0;

    for (int right = 0; right < (int)S.size(); ++right) {
        int idx = S[right] - 'a';
        ++cnt[idx];

        // If any character exceeds 2, shrink from the left
        while (cnt[idx] > 2) {
            int lIdx = S[left] - 'a';
            --cnt[lIdx];
            ++left;
        }

        // Window [left, right] is now valid
        best = max(best, right - left + 1);
    }

    cout << best << '\n';
    return 0;
}
```

## 8. Explanation
### Idea
We need the longest *contiguous* segment where each character appears at most twice.  
This is a classic **sliding‑window (two‑pointer)** problem:

* Expand the right end of the window one character at a time.
* Maintain a frequency array `cnt[26]` for the characters inside the window.
* If adding the new character makes its count become `3`, the window is no longer valid.
* Move the left end forward, decreasing frequencies, until the offending character’s count drops back to `2`.
* After each expansion the window `[left, right]` is valid, so we can update the answer.

Because each pointer moves monotonically from left to right, the total work is linear.

### Algorithm
```
left = 0
best = 0
cnt[26] = {0}

for right = 0 … n-1
        idx = S[right] - 'a'
        ++cnt[idx]

        while cnt[idx] > 2               // window invalid
                lIdx = S[left] - 'a'
                --cnt[lIdx]
                ++left

        best = max(best, right-left+1)
output best
```

### Correctness Proof  
We prove that the algorithm returns the length of the longest valid substring.

*Lemma 1*  
At any iteration of the outer loop, after the inner `while` finishes, the window `[left, right]` satisfies `cnt[c] ≤ 2` for **all** characters `c`.

*Proof.*  
The only character whose count can exceed `2` right after increment is `S[right]` (call it `x`).  
The `while` loop runs exactly while `cnt[x] > 2`. Each iteration removes the leftmost character from the window, decreasing its count by one. The loop stops only when `cnt[x] ≤ 2`. All other characters were already ≤ 2 and never increase during the loop, thus they remain ≤ 2. ∎

*Lemma 2*  
During the whole execution, the algorithm examines **every** maximal valid substring exactly once as a window.

*Proof.*  
Consider any maximal valid substring `S[l..r]`.  
When `right` first reaches `r`, the window has been expanded to include `S[r]`.  
If the current `left` were `< l`, then `cnt[S[r]]` would be `3` (because `S[l..r]` is maximal, adding the character left of `l` would already violate the condition). The inner `while` would then advance `left` until it becomes `l`. Hence the window becomes exactly `[l, r]`.  
Later, when `right` moves beyond `r`, the window can no longer be `[l, r]`. Thus `[l, r]` appears exactly once. ∎

*Lemma 3*  
`best` is always the length of the longest valid window seen so far.

*Proof.*  
`best` is updated only after the window has been made valid (Lemma 1). The update uses `max`, therefore it stores the maximum length among all valid windows encountered up to the current iteration. ∎

*Theorem*  
After processing the whole string, `best` equals the length of the longest substring of `S` in which every character appears at most twice.

*Proof.*  
By Lemma 2 every maximal valid substring appears as a window at some iteration, and at that moment its length is considered for `best`. By Lemma 3 `best` is at least the length of the longest such substring. Conversely, `best` can never exceed the length of a valid substring because it is only set to lengths of valid windows (Lemma 1). Hence `best` is exactly the optimum length. ∎

## 9. Time Complexity
The two pointers each move at most `n` steps (`n = |S|`). All operations inside the loops are `O(1)`.  
**Overall:** `O(n)`.

## 10. Space Complexity
We store a frequency array of size `26`.  
**Overall:** `O(1)` auxiliary space (ignoring the input string).