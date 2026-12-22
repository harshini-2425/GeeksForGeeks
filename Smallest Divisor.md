## 01. Smallest Divisor

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/smallest-divisor/1)

### Problem Description

**Task:** Given an integer array arr[] and an integer k (where k ≥ arr.length), find the smallest positive integer divisor such that the sum of the ceiling values of each element in arr[] divided by this divisor is less than or equal to k.Examples:Input: arr[] = [1, 2, 5, 9], k = 6

#### Examples

##### Example 1

- **Output:**
```text
1Explanation: 1 is the smallest divisor having sum of quotients (1 + 1 + 1 + 1 = 4) less than or equal to 4.
```
- **Explanation:** 5 is the smallest divisor having sum of quotients (1 + 1 + 1 + 2 = 5) less than or equal to 6.Input: arr[] = [1, 1, 1, 1], k = 4

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * log(max(arr[i])))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-22 08:33:30
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def smallestDivisor(self, arr, k):
        # Code here
        def isPossible(arr,k,mid):
            return sum((a-1)//mid+1 for a in arr) <= k
        l,h = 1,max(arr)
        while l<h:
            mid = (l+h)//2
            if isPossible(arr,k,mid):
                h = mid
            else:
                l = mid+1
        return l
```

*Generated on: 22/12/2026, 08:33:46*