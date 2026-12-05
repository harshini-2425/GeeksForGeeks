## 01. First Negative in Windows of Size K

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/first-negative-integer-in-every-window-of-size-k3345/1)

### Problem Description

**Task:** Given an array arr[] and a positive integer k, find the first negative integer for each and every window(contiguous subarray) of size k.Note: If a window does not contain a negative integer, then return 0 for that window.Examples:Input: arr[] = [-8, 2, 3, -6, 10] , k = 2

#### Examples

##### Example 1

- **Output:**
```text
[0, 0] Explanation:Window [12, 1, 3] No negative integers, output is 0. Window [1, 3, 5] No negative integers, output is 0.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 17:45:26
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def firstNegInt(self, arr, k):
        res = []
        i = 0
        n = len(arr)
        for j in range(k-1,n):
            while (i<j and (i <= j-k or arr[i] >= 0)):
                i += 1
            if i < n and arr[i] < 0:
                res.append(arr[i])
            else:
                res.append(0)
        return res
```

*Generated on: 05/12/2026, 17:45:52*