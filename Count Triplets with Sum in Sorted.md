## 01. Count Triplets with Sum in Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-all-triplets-with-given-sum-in-sorted-array/1)

### Problem Description

**Task:** Given a sorted array arr[] and a target value, the task is to count triplets (i, j, k) of valid indices, such that arr[i] + arr[j] + arr[k] = target and i < j < k.Examples:Input: arr[] = [-3, -1, -1, 0, 1, 2], target = -2Output: 4Explanation: Four triplets that add up to -2 are:arr[0] + arr[3] + arr[4] = (-3) + 0 + (1) = -2arr[0] + arr[1] + arr[5] = (-3) + (-1) + (2) = -2arr[0] + arr[2] + arr[5] = (-3) + (-1) + (2) = -2arr[1] + arr[2] + arr[3] = (-1) + (-1) + (0) = -2Input: arr[] = [-2, 0, 1, 1, 5], target = 1Output: 0Explanation: There is no triplet whose sum is equal to 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 18:14:00
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def countTriplets(self, arr, target):
        # code here
        n = len(arr)
        res = 0
        for i in range(n-2):
            left = i +1
            right = n-1
            while left <right:
                s = arr[i]+arr[left]+arr[right]
                if s < target:
                    left += 1
                elif s > target:
                    right -= 1
                else:
                    ele1 = arr[left]
                    ele2 = arr[right]
                    cnt1 = 0
                    cnt2 = 0
                    while left <= right and arr[left] == ele1:
                        left += 1
                        cnt1 += 1
                    while left <= right and arr[right] == ele2:
                        right -=1
                        cnt2 += 1
                    if ele1 == ele2:
                        res += (cnt1*(cnt1-1))//2
                    else:
                        res += (cnt1*cnt2)
        return res
```

#### Solution 2 (Python)

- **Submitted:** 2025-01-04 19:20:33
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def countTriplets(self, arr, target):
        n = len(arr)
        res = 0
        for i in range(n-2):
            left = i+1
            right = n-1
            while left < right :
                sum = arr[i]+arr[left]+arr[right]
                if sum < target:
                    left += 1
                elif sum > target:
                    right -= 1
                else :
                    ele1 = arr[left]
                    ele2 = arr[right]
                    cnt1 = 0
                    cnt2 = 0
                    while left <= right and arr[left] == ele1:
                        left += 1
                        cnt1 += 1
                    while left <= right and arr[right] == ele2:
                        right -= 1
                        cnt2 += 1
                    if ele1 == ele2:
                        res += (cnt1*(cnt1-1))//2
                    else:
                        res += (cnt1*cnt2)
        return res        
                    # code here
```

*Generated on: 05/12/2026, 18:14:21*