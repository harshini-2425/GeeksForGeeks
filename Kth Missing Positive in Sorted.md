## 01. Kth Missing Positive in Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/kth-missing-positive-number-in-a-sorted-array/1)

### Problem Description

**Task:** Given a sorted array of distinct positive integers arr[] and a number k, You need to find the kth positive number that is missing from the arr[].Examples:Input: arr[] = [2, 3, 4, 7, 11], k = 5Output: 9

#### Examples

##### Example 1

- **Explanation:** Missing are 1, 5, 6, 8, 9, 10… and 5th missing number is 9.

##### Example 2

- **Input:**
```text
arr[] = [1, 2, 3], k = 2
```
- **Output:**
```text
2
```
- **Explanation:** Missing are 1, 2, 4, 6… and 2nd missing number is 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 19:33:59
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def kthMissing(self, arr, k):
        # code here
        st,ed = 0,len(arr)
        while st<ed:
            mid = (st+ed)//2
            if arr[mid]-mid-1<k:
                st = mid+1
            else:
                ed = mid
        return ed+k
```

#### Solution 2 (Python)

- **Submitted:** 2026-07-16 06:46:09
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def kthMissing(self, arr, k):
        # code here
        l = 0
        h = len(arr)-1
        r = len(arr)+k
        while l <= h:
            mid = (l+h)//2
            if arr[mid] > mid+k:
                r = mid+k
                h = mid-1
            else:
                l = mid+1
        return r
```

#### Solution 3 (Python)

- **Submitted:** 2026-06-11 23:20:35
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def kthMissing(self, arr, k):
        # code here
        s = set(arr)
        m = max(arr)
        res = []
        for i in range(1,m+1):
            if i not in s:
                res.append(i)
        if len(res) >= k:
            return res[k-1]
        return m+ (k-len(res))
```

#### Solution 4 (Python)

- **Submitted:** 2024-12-19 19:40:37
- **Status:** Correct
- **Marks:** 0

```python
#User function Template for python3
class Solution:
    def kthMissing(self, arr, k):
        n = len(arr)
        for i in range(n):
            if arr[i] > k+i :
                return k+i
        
        return k+n        # code here
```

#### Solution 5 (Python)

- **Submitted:** 2024-12-19 19:39:20
- **Status:** Correct
- **Marks:** 4

```python
#User function Template for python3
class Solution:
    def kthMissing(self, arr, k):
        n = len(arr)
        for i in range(n):
            if arr[i] > k+i :
                return k+i
        
        return k+n        # code here
```

*Generated on: 21/12/2026, 19:34:16*