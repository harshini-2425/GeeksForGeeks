## 01. Binary subarray sum

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/binary-subarray-with-sum/1)

### Problem Description

**Task:** Given a binary array arr[] and an integer target, return the number of non-empty subarrays with a sum equal to the target.A subarray is the contiguous part of the array.Examples:Input: arr[] = [1, 0, 1, 0, 1], target = 2Output: 4Explanation: There are four subarrays with sum equal to target: arr[0..2], arr[0..3], arr[1..4], arr[2..4].Input: arr[] = [1, 1, 0, 1, 1], target = 5Output: 0Explanation: There are no subarrays with sum target.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 15:40:33
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def numberOfSubarrays(self, arr, target):
        # code here
        return self.atMost(arr,target)-self.atMost(arr,target-1)
    def atMost(self,arr,target):
        head= tail = sum_ = res = 0
        for head in range(len(arr)):
            sum_ += arr[head]
            while (sum_>target and tail <= head):
                sum_ -= arr[tail]
                tail += 1
            res += head-tail+1
        return res
```

*Generated on: 05/12/2026, 17:07:21*