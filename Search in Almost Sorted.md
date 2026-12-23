## 01. Search in Almost Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/search-in-an-almost-sorted-array/1)

### Problem Description

**Task:** Given a sorted integer array arr[] consisting of distinct elements, where some elements of the array are moved to either of the adjacent positions, i.e. arr[i] may be present at arr[i-1] or arr[i+1].Given an integer target, the task is to return the index of the target in the array. If target is not present return -1.Examples:Input: arr[] = [10, 3, 40, 20, 50, 80, 70], target = 40Output: 2Explanation: Index of 40 in the given array is 2.Input: arr[] = [10, 3, 40, 20, 50, 80, 70], target = 90Output: -1Explanation: 90 is not present in the array.Input: arr[] = [-20], target = -20Output: 0Explanation: -20 is the only element present in the array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-23 15:54:56
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def findTarget(self, arr, target):
        # code here
        l,r = 0,len(arr)-1
        while l<=r:
            mid = l+(r-l)//2
            if arr[mid] == target:
                return mid
            elif l<mid and arr[mid-1] == target:
                return mid-1
            elif mid < r and arr[mid+1] == target:
                return mid+1
            if arr[mid] > target:
                r = mid-2
            else:
                l = mid+2
        return -1
```

#### Solution 2 (Python)

- **Submitted:** 2026-06-11 22:42:04
- **Status:** Correct
- **Marks:** 4

```python
#User function Template for python3
class Solution:
    def findTarget(self, arr, target):
        # code here
        for i in range(len(arr)):
            if arr[i] == target:
                return i
        return -1
```

*Generated on: 23/12/2026, 15:55:40*