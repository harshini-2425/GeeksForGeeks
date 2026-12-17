## 01. Subarrays with Sum in Range

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-the-number-of-subarrays/1)

### Problem Description

**Task:** Given an integer array arr[] and two integers l and r, find the number of subarrays whose sum lies in the range [l, r] (inclusive).A subarray is a contiguous sequence of elements within the array.Examples:Input: l = 3, r = 8, arr[] = [1, 4, 6]

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** The subarrays are [1,4], [4] and [6]. Therefore answer for this test case is 3.

##### Example 2

- **Input:**
```text
l = 4, r = 13, arr[] = [2, 3, 5, 8]
```
- **Output:**
```text
6
```
- **Explanation:** The subarrays are [2, 3], [2, 3, 5], [3, 5], [5], [5, 8] and [8]. Therefore answer for this test case is 6.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-17 18:45:01
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def countSubarray(self, arr: list[int], l: int, r: int) -> int:
        # code here
        n = len(arr)
        prefix = [0]*(n+1)
        for i in range(n):
            prefix[i+1] = prefix[i]+arr[i]
        return self.mergeSort(prefix,0,n+1,l,r)
    def mergeSort(self,prefix,left,right,l,r):
        if right-left <= 1:
            return 0
        mid = (left+right)//2
        cnt = self.mergeSort(prefix,left,mid,l,r)+self.mergeSort(prefix,mid,right,l,r)
        low = mid
        high = mid
        for i in range(left,mid):
            while low < right and prefix[low] - prefix[i] < l:
                low += 1
            while high < right and prefix[high]-prefix[i] <= r:
                high += 1
            cnt += (high-low)
        prefix[left:right] = sorted(prefix[left:right])
        return cnt
```

#### Solution 2 (Python)

- **Submitted:** 2026-08-06 09:01:57
- **Status:** Correct
- **Marks:** 8

```python
class Solution:
    def countSubarray(self, arr: list[int], l: int, r: int) -> int:
        # code here
        n = len(arr)
        prefix = [0]*(n+1)
        for i in range(n):
            prefix[i+1] = prefix[i]+arr[i]
        return self.mergeSort(prefix,0,n+1,l,r)
    def mergeSort(self,prefix,left,right,l,r):
        if right-left <= 1:
            return 0
        mid = (left+right)//2
        cnt = self.mergeSort(prefix,left,mid,l,r)+self.mergeSort(prefix,mid,right,l,r)
        low = mid
        high = mid
        for i in range(left,mid):
            while low < right and prefix[low] - prefix[i] < l:
                low += 1
            while high < right and prefix[high]-prefix[i] <= r:
                high += 1
            cnt += (high-low)
        prefix[left:right] = sorted(prefix[left:right])
        return cnt
```

*Generated on: 17/12/2026, 18:45:07*