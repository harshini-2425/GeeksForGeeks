## 01. Minimum K Consecutive Bit Flips

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-number-of-k-consecutive-bit-flips--171650/1)

### Problem Description

**Task:** Given a binary array arr[] (containing only 0's and 1's) and an integer k. In one operation, you can select a contiguous subarray of length k and flip all its bits (i.e., change every 0 to 1 and every 1 to 0).
Find the minimum number of such operations required to make the entire array consist of only 1's. If it is not possible, return -1.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 1, 0, 0, 0, 1, 1, 0, 1, 1, 1], k = 2Output: 4 Explanation: 4 operations are required to convert all 0's to 1's.Select subarray [2, 3] and flip all bits resulting array will be [1, 1, 1, 1, 0, 1, 1, 0, 1, 1, 1]Select subarray [4, 5] and flip all bits resulting array will be [1, 1, 1, 1, 1, 0, 1, 0, 1, 1, 1]Select subarray [5, 6] and flip all bits resulting array will be [1, 1, 1, 1, 1, 1, 0, 0, 1, 1, 1]Select subarray [6, 7] and flip all bits resulting array will be [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]
```

##### Example 2

- **Input:**
```text
arr[] = [0, 0, 1, 1, 1, 0, 0], k = 3Output: -1Explanation: It is not possible to convert all elements to 1's by performing any number of operations.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-17 13:39:54
- **Status:** Correct
- **Marks:** 8

```python
from collections import deque
class Solution:
    def kBitFlips(self, arr, k):
        # code here
        dq = deque()
        n = len(arr)
        res = 0
        flag = 0
        for i in range(n):
            if i >= k:
                flag ^= dq.popleft()
            if flag == 1:
                arr[i] ^= 1
            if arr[i] == 0:
                if i+k > n:
                    return -1
                flag ^= 1
                res += 1
                dq.append(1)
            else:
                dq.append(0)
        return res
```

*Generated on: 17/12/2026, 13:40:07*