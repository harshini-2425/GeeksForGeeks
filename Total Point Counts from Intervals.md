## 01. Total Point Counts from Intervals

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/total-point-counts-from-intervals/1)

### Problem Description

**Task:** Given an integer n representing the number of points numbered from 0 to n - 1 and a 2D array intervals[][], where each intervals[i] = [l, r, count] represents an operation that adds count to every point in the range [l, r] (inclusive).Initially, the count at each point is 0. Return an array of size n containing the total count at each point after applying all the given operations.Examples:Input: n = 5, intervals[][] = [[0, 1, 9], [1, 3, 5], [2, 4, 7]]Output: [9, 14, 12, 12, 7]Explanation: Initially, all points have a count of 0.Interval [0, 1, 9] updates the counts to [9, 9, 0, 0, 0].Interval [1, 3, 5] updates the counts to [9, 14, 5, 5, 0].Interval [2, 4, 7] updates the counts to [9, 14, 12, 12, 7].Input: n = 4, intervals[][] = [[0, 2, 2], [1, 3, 3]]Output: [2, 5, 5, 3]Explanation: Initially, all points have a count of 0. Interval [0, 2, 2] updates the counts to [2, 2, 2, 0]. Interval [1, 3, 3] updates the counts to [2, 5, 5, 3].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(m + n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-22 23:29:03
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def pointCounts(self, n: int, intervals: list[list[int]]) -> list[int]:
        # code here
        ans = [0]*n
        for interval in intervals:
            l = interval[0]
            r = interval[1]
            count = interval[2]
            ans[l] += count
            if r+1 < n:
                ans[r+1] -= count
        for i in range(1,n):
            ans[i] += ans[i-1]
        return ans
```

*Generated on: 22/12/2026, 23:29:11*