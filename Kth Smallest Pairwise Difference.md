## 01. Kth Smallest Pairwise Difference

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/smallest-absolute-difference4320/1)

### Problem Description

**Task:** Given an integer array arr[] of size n and an integer k, consider the absolute difference of arr[i] and arr[j] for every pair of indices i ! = j. Find the k^th smallest value among all these pairwise differences.Examples :Input: arr[] = [1, 2, 3, 4], k = 3

#### Examples

##### Example 1

- **Output:**
```text
0Explanation: Every pair of elements is identical, so all 6 pairwise differences are 0. Hence, the 6th smallest is 0.
```
- **Explanation:** The pairwise differences are [1, 2, 3, 1, 2, 1]. Sorted differences are [1, 1, 1, 2, 2, 3]. The 3rd smallest is 1.Input: arr[] = [10, 10, 10, 10], k = 6

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-24 18:52:26
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def count(self,arr,dist):
        c =l = 0
        for r in range(len(arr)):
            while arr[r] - arr[l] > dist:
                l += 1
            c += r-l
        return c
    def kthSmallest(self, arr, k):
        # code here
        arr.sort()
        low,high = 0,arr[-1]-arr[0]
        while low < high:
            mid = (low+high)//2
            if self.count(arr,mid) < k:
                low = mid+1
            else:
                high = mid
        return low
```

*Generated on: 24/12/2026, 18:52:36*