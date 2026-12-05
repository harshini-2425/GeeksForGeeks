## 01. Longest Substring with K Uniques

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-k-unique-characters-substring0853/1)

### Problem Description

**Task:** You are given a string s consisting only lowercase alphabets and an integer k. Your task is to find the length of the longest substring that contains exactly k distinct characters.Note : If no such substring exists, return -1. Examples:Input: s = "aabacbebebe", k = 3

#### Examples

##### Example 1

- **Output:**
```text
7
```
- **Explanation:** The longest substring with exactly 3 distinct characters is "cbebebe", which includes 'c', 'b', and 'e'.

##### Example 2

- **Input:**
```text
s = "aaaa", k = 2
```
- **Output:**
```text
7
```
- **Explanation:** The entire string "aabaaab" has exactly 2 unique characters 'a' and 'b', making it the longest valid substring.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 17:06:51
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def longestKSubstr(self, s, k):
        # code here
        i = 0
        j = 0
        cnt = 0
        maxi = -1
        freq = [0]*26
        for j in range(len(s)):
            freq[ord(s[j]) - ord('a')] += 1
            if freq[ord(s[j]) - ord('a')] == 1:
                cnt += 1
            while cnt > k:
                freq[ord(s[i])-ord('a')] -= 1
                if freq[ord(s[i])-ord('a')] == 0:
                    cnt -= 1
                i += 1
            if cnt == k:
                maxi=max(maxi,j-i+1)
        return maxi
```

*Generated on: 05/12/2026, 17:07:06*