## 01. Median in Row-Wise Sorted Matrix

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/median-in-a-row-wise-sorted-matrix1527/1)

### Problem Description

**Task:** Given a row-wise sorted matrix mat[][], where the number of rows and columns is always odd. Return the median of the matrix.Examples:Input: mat[][] = [[1, 3, 5], [2, 6, 9], [3, 6, 9]]

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** Sorting matrix elements gives us [1, 2, 3, 3, 5, 6, 6, 9, 9]. Hence, 5 is median.

##### Example 2

- **Input:**
```text
mat[][] = [[2, 4, 9], [3, 6, 7], [4, 7, 10]]
```
- **Output:**
```text
4
```
- **Explanation:** Sorting matrix elements gives us [3, 4, 8]. Hence, 4 is median.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log m * log(maxVal – minVal))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-23 16:35:35
- **Status:** Correct
- **Marks:** 4

```python
from bisect import bisect_right
class Solution:
    def median(self, mat: list[list[int]]) -> int:
        # code here
        n = len(mat)
        m = len(mat[0])
        desired = (n*m+1)//2
        minval = float('inf')
        maxval = float('-inf')
        for i in range(n):
            minval = min(minval,mat[i][0])
            maxval = max(maxval,mat[i][m-1])
        lo = minval
        hi = maxval
        while lo < hi:
            mid = (lo+hi)//2
            place=0
            for i in range(n):
                place += bisect_right(mat[i],mid)
            if place < desired:
                lo = mid+1
            else:
                hi = mid
        return lo
```

*Generated on: 23/12/2026, 16:35:48*