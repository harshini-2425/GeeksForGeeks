## 01. Count Substrings with a, b and c

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-substring/1)

### Problem Description

**Task:** Given a string s consisting only a, b, c. return the number of substrings containing at least one occurrence of all characters a, b, and c.

#### Examples

##### Example 1

- **Input:**
```text
s = "abcabc"
```
- **Output:**
```text
10
```
- **Explanation:** The required substrings are "abc", "abca", "abcab", "abcabc", "bca", "bcab", "bcabc", "cab", "cabc" and "abc".

##### Example 2

- **Input:**
```text
s = "aaacb"
```
- **Output:**
```text
3Explanation: The required substring are "acb", "aacb", "aaacb".
```

#### Constraints

- **1.** `3 ≤ s.length ≤ 5 x 10⁴ s only contains a, b, c.`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 14:19:10
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def countSubstring(self, s):
        # Code here
        cnt = {'a':0,'b':0,'c':0}
        left = 0
        ans = 0
        n = len(s)
        for right in range(n):
            cnt[s[right]] += 1
            while cnt['a'] and cnt['b'] and cnt['c']:
                ans += n-right
                cnt[s[left]] -= 1
                left += 1
        return ans
```

*Generated on: 05/12/2026, 17:07:34*