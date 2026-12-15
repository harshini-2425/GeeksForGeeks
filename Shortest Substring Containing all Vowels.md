## 01. Shortest Substring Containing all Vowels

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-substring-containing-all-vowels/1)

### Problem Description

**Task:** You are given two strings, s1 and s2, where s1 contains distinct lowercase vowels (a, e, i, o, u), and s2 contains lowercase English letters. Your task is to find the length of the shortest contiguous substring within s2 that contains all the vowels present in s1 at least once, in any order.

> **Note:** If there is no such substring in s2, return -1.

#### Examples

##### Example 1

- **Input:**
```text
s1 = "ae", s2 = "acbaudeq"
```
- **Output:**
```text
4
```
- **Explanation:** The shortest substring of "acbaudeq" that contains both vowels 'a' and 'e' from s1 = "ae" is "aude", which has length 4.

##### Example 2

- **Input:**
```text
s1 = "iou", s2 = "iuixoiu"
```
- **Output:**
```text
3
```
- **Explanation:** The shortest substring of "iuixoiu" that contains all vowels 'i', 'o', and 'u' from s1 = "iou" is "oiu", which has length 3.

##### Example 3

- **Input:**
```text
s1 = "aeiou", s2 = "uoiee"
```
- **Output:**
```text
-1
```
- **Explanation:** The string s2 = "uoiee" is missing the vowel 'a' from s1 = "aeiou", so no substring can contain all required vowels, and the answer is -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-15 16:38:46
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def substrWithVowels(self, s1, s2):
        # code here
        required = [False] * 5
        reqcount = 0
        for s in s1:
            index = -1
            if s == "a":
                index = 0
            elif s == "e":
                index = 1
            elif s == "i":
                index = 2
            elif s == "o":
                index = 3
            elif s == "u":
                index = 4
            if index != -1 and not required[index]:
                required[index] = True
                reqcount += 1
        left = 0
        ans = float("inf")
        fond = 0
        freq = [0] * 5
        for right in range(len(s2)):
            index = -1
            if s2[right] == "a":
                index = 0
            elif s2[right] == "e":
                index = 1
            elif s2[right] == "i":
                index = 2
            elif s2[right] == "o":
                index = 3
            elif s2[right] == "u":
                index = 4
            if index != -1 and required[index]:
                freq[index] += 1
                if freq[index] == 1:
                    fond += 1
            while fond == reqcount:
                ans = min(ans, right - left + 1)
                leftindex = -1
                if s2[left] == "a":
                    leftindex = 0
                elif s2[left] == "e":
                    leftindex = 1
                elif s2[left] == "i":
                    leftindex = 2
                elif s2[left] == "o":
                    leftindex = 3
                elif s2[left] == "u":
                    leftindex = 4
                if leftindex != -1 and required[leftindex]:
                    freq[leftindex] -= 1
                    if freq[leftindex] == 0:
                        fond -= 1
                left += 1
        return ans if ans != float("inf") else -1
```

*Generated on: 15/12/2026, 16:38:58*