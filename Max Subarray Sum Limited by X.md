## 01. Max Subarray Sum Limited by X

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-sum-of-subarray-less-than-or-equal-to-x4033/1)

### Problem Description

**Task:** Given an array arr[] of integers and a number x, find the sum of subarray having a maximum sum less than or equal to the given value of x.Examples:Input: arr[] = [1, 2, 3, 4, 5], x = 11

#### Examples

##### Example 1

- **Output:**
```text
10
```
- **Explanation:** Subarray having maximum sum is [2, 4] or [6].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-11 18:29:04
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def maxSum(self, arr, x):
        # code her
        cur = arr[0]
        start = 0
        ans = 0
        for i in range(1,len(arr)):
            if cur <= x:
                ans = max(ans,cur)
            while cur+arr[i] > x and start < i:
                cur -= arr[start]
                start += 1
            cur += arr[i]
        if cur <=x:
            ans = max(ans,cur)
        return ans
```

*Generated on: 11/12/2026, 18:29:20*