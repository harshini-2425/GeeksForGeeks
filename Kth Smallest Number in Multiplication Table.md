## 01. Kth Smallest Number in Multiplication Table

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/kth-smallest-number-in-multiplication-table/1)

### Problem Description

**Task:** Given three integers n, m and k. Consider a grid of n * m, where mat[i][j] = i * j (1 based index). The task is to return the k^th smallest element in the n * m multiplication table.

#### Examples

##### Example 1

- **Input:**
```text
n = 3, m = 5, k = 7
```
- **Output:**
```text
4 Sorted form of all the element of this matrix is [1, 2, 2, 3, 3, 4, 4, 5, 6, 6, 8, 9, 10, 12, 15] and the 7th smallest element is 4.
```

##### Example 2

- **Input:**
```text
n = 2, m = 2, k = 3
```
- **Output:**
```text
2Explanation: Sorted form of all the element of this matrix is [1, 2, 2, 4] and 3rd smallest element is 2.
```

#### Constraints

- **1.** `1 ≤ n, m ≤ 3 * 10⁴¹ ≤ k ≤ n * m`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * log (n*m))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-07-25 07:15:07
- **Status:** Correct
- **Marks:** 8

```python
class Solution():
    def kthSmallest(self, n, m, k):
        # code here
        l,h = 1,n*m
        while l <h:
            mid = (l+h)//2
            if self.count(mid,n,m) < k:
                l = mid+1
            else:
                h = mid
        return l
    def count(self,val,n,m):
        cnt = 0
        for i in range(1,n+1):
            cnt += min(val//i,m)
        return cnt
```

*Generated on: 24/12/2026, 15:30:29*