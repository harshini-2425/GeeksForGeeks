## 01. Original Array from Prefix Sums

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/original-array-from-prefix-sums/1)

### Problem Description

**Task:** Given an array presum[] representing the prefix sums of an original array, reconstruct and return the original array.The prefix sum at index i represents the sum of all elements from index 0 to i in the original array.Examples:Input: presum[] = [5, 7, 10, 11, 18]Output: [5, 2, 3, 1, 7]Explanation: The given presum array [5, 7, 10, 11, 18] is sum of prefixes of [5, 2, 3, 1, 7] Prefix sum array for the output array can be validated as {5, 5+2, 5+2+3, 5+2+3+1, 5+2+3+1+7} = {5, 7, 10, 11, 18}Input: presum[] = [45, 57, 63, 78, 89, 97]Output: [45, 12, 6, 15, 11, 8]Explanation: The given presum array [45, 57, 63, 78, 89, 97] is sum of prefixes of [45, 12, 6, 15, 11, 8]. Prefix sum array for the output array can be validated as {45, 45+12, 45+12+6, 45+12+6+15, 45+12+6+15+11, 45+12+6+15+11+8} = [45, 57, 63, 78, 89, 97]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 22:32:56
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def decodeArray(self, presum: list[int]) -> list[int]:
        # code here
        n = len(presum)
        for i in range(n-1,0,-1):
            presum[i] = presum[i]-presum[i-1]
        return presum
```

*Generated on: 21/12/2026, 22:33:03*