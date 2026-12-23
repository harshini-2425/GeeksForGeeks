## 01. Search in a Row-Column Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/search-in-a-matrix17201720/1)

### Problem Description

**Task:** Given a 2D integer matrix mat[][], where every row and column is sorted in increasing order and a number x, return true if the element x is present in the matrix. Otherwise, return false.Examples:Input: mat[][] = [[3, 30, 38], [20, 52, 54], [35, 60, 69]], x = 62

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** 3 is present in the matrix.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Python)

- **Submitted:** 2026-12-23 06:44:07
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def matSearch(self, mat, x):
        # code here
        r = 0
        c = len(mat[0])-1
        while r < len(mat) and c >= 0:
            if mat[r][c] == x:
                return True
            elif mat[r][c] > x:
                c -= 1
            else:
                r += 1
        return False
```

#### Solution 2 (Python)

- **Submitted:** 2026-06-11 23:13:29
- **Status:** Correct
- **Marks:** 0

```python
#User function Template for python3
class Solution:
    def matSearch(self, mat, x):
        # Complete this function
        for q in mat:
            i = 0
            while i < len(q):
                if q[i] == x:
                    return True
                i += 1
        return False
```

#### Solution 3 (Python)

- **Submitted:** 2024-12-22 18:48:20
- **Status:** Correct
- **Marks:** 2

```python
#User function Template for python3
class Solution:
    def matSearch(self, mat, x):
        n=len(mat)
        m=len(mat[0])
        for i in range(n):
            for j in range(m):
                if mat[i][j]==x:
                    return True
        return False
```

*Generated on: 23/12/2026, 06:44:21*