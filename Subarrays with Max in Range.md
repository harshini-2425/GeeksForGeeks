## 01. Subarrays with Max in Range

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-of-subarrays-with-maximum-values-in-given-range5949/1)

### Problem Description

**Task:** Given an integer array arr[] and two integers l and r. Find the count of subarrays where the maximum element in that subarray is in range [l, r]. In other words, the max element is at least l and at most r.Examples :Input: arr[] = [1, 2, 3, 4, 5], l = 2, r = 5

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** There is no subarray where the maximum is at least 5 and at most 7.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-16 18:29:07
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def countSubarrays(self, arr, l, r):
        # code here
        n = len(arr)
        lstInvalid = -1
        lstvalid = -1
        cnt = 0
        for i in range(len(arr)):
            if arr[i] > r:
                lstInvalid = i
                lstvalid= -1
            if l <= arr[i] <= r:
                lstvalid = i
            if lstvalid != -1:
                cnt += lstvalid-lstInvalid
        return cnt
```

*Generated on: 16/12/2026, 18:29:12*