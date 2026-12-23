## 01. Bitonic Point

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-value-in-a-bitonic-array3001/1)

### Problem Description

**Task:** Given an array of integers arr[] that is first strictly increasing and then maybe strictly decreasing, find the bitonic point, that is the maximum element in the array.Bitonic Point is a point before which elements are strictly increasing and after which elements are strictly decreasing.

> **Note:** It is guaranteed that the array contains exactly one bitonic point.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 2, 4, 5, 7, 8, 3]
```
- **Output:**
```text
8
```
- **Explanation:** Elements before 8 are strictly increasing [1, 2, 4, 5, 7] and elements after 8 are strictly decreasing [3].

##### Example 2

- **Input:**
```text
arr[] = [10, 20, 30, 40, 50]
```
- **Output:**
```text
50
```
- **Explanation:** Elements before 50 are strictly increasing [10, 20, 30 40] and there are no elements after 50.

##### Example 3

- **Input:**
```text
arr[] = [120, 100, 80, 20, 0]
```
- **Output:**
```text
120
```
- **Explanation:** There are no elements before 120 and elements after 120 are strictly decreasing [100, 80, 20, 0].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-23 16:07:38
- **Status:** Correct
- **Marks:** 0

```python
class Solution:

    def findMaximum(self, arr):
        n = len(arr)
        if n == 1 or arr[0] > arr[1]:
            return arr[0]
        if arr[n-1] > arr[n-2]:
            return arr[n-1]
        l,h = 1,n-2
        while l <= h:
            mid = l+(h-l)//2
            if arr[mid] > arr[mid-1] and arr[mid]> arr[mid+1]:
                return arr[mid]
            elif arr[mid] < arr[mid+1]:
                l = mid+1
            else:
                h = mid-1
        return arr[h]
```

#### Solution 2 (Python)

- **Submitted:** 2026-05-29 11:12:18
- **Status:** Correct
- **Marks:** 2

```python
#User function Template for python3
class Solution:

    def findMaximum(self, arr):
        # code here
        return max(arr)
```

*Generated on: 23/12/2026, 16:07:56*