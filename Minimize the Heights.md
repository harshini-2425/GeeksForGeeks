## 01. Minimize the Heights

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimize-the-heights3351/1)

### Problem Description

**Task:** Given an array arr[] representing the heights of n towers and a positive integer k. For each tower, perform exactly one of the following operations exactly once:Increase its height by k, orDecrease its height by k.After performing the operation on every tower, the height of any tower must not become negative.Return the minimum possible difference between the heights of the tallest and the shortest towers after modifying all the towers.Examples :Input: k = 2, arr[] = [1, 5, 8, 10]

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** The array can be modified as [1+k, 5-k, 8-k, 10-k] = [3, 3, 6, 8]. The difference between the largest and the smallest is 8-3 = 5.

##### Example 2

- **Input:**
```text
k = 3, arr[] = [3, 9, 12, 16, 20]
```
- **Output:**
```text
11
```
- **Explanation:** The array can be modified as [3+k, 9+k, 12-k, 16-k, 20-k] = [6, 12, 9, 13, 17]. The difference between the largest and the smallest is 17-6 = 11.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-19 23:15:09
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def getMinDiff(self, arr: list[int], k: int) -> int:
        # code here
        n = len(arr)
        arr.sort()
        res = arr[n-1]-arr[0]
        for i in range(1,len(arr)):
            if arr[i]-k<0:
                continue
            minH = min(arr[0]+k,arr[i]-k)
            maxH = max(arr[i-1]+k,arr[n-1]-k)
            res = min(res,maxH-minH)
        return res
```

#### Solution 2 (Python)

- **Submitted:** 2026-06-01 20:01:13
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def getMinDiff(self, arr, k):
        # code here
        arr.sort()
        if len(arr) == 1:
            return 0
        ans = arr[-1]-arr[0]
        small = 0
        large = 0
        for i in range(len(arr)-1):
            if arr[i+1] < k:
                continue
            small = min(arr[0]+k,arr[i+1]-k)
            large = max(arr[i]+k,arr[-1]-k)
            ans = min(ans,large-small)
        return ans
```

*Generated on: 19/12/2026, 23:16:06*