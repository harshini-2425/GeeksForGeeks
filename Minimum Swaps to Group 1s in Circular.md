## 01. Minimum Swaps to Group 1s in Circular

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-swaps-required-to-group-all-1s-together-ii/1)

### Problem Description

**Task:** Given a circular binary array arr[] consisting of only 0s and 1s, find the minimum swaps required to group all the 1s together at any position in the array.In a circular array, the first and the last elements are considered adjacent.Examples:Input : arr[] = [1, 0, 1, 0, 1]

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** Since the array is circular, the first and last elements are considered adjacent.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-15 17:20:48
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def minSwaps(self, arr):
        # code here
        n = len(arr)
        totalOnes = sum(arr)
        if totalOnes <= 1 or totalOnes == n:
            return 0
        cur_ones = 0
        maxWindow = 0
        for i in range(2*n):
            cur_ones += arr[i%n]
            if i >= totalOnes:
                cur_ones -= arr[(i-totalOnes)%n]
            if i >= totalOnes-1:
                maxWindow = max(maxWindow,cur_ones)
        return totalOnes - maxWindow
```

*Generated on: 15/12/2026, 17:20:56*