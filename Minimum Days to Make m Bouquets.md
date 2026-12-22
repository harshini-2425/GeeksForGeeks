## 01. Minimum Days to Make m Bouquets

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-days-to-make-m-bouquets/1)

### Problem Description

**Task:** In a row of flowers, each flower blooms on a specific day. Given an integer array arr[], where arr[i] denotes the day on which the flower at position i blooms.To make a bouquet, you need to collect k adjacent flowers that have already bloomed. Each flower can be used in at most one bouquet.Find the minimum number of days required to make m bouquets. If it is impossible to do so, return -1.Examples:Input: arr[] = [3, 4, 2, 7, 13, 8, 5], m = 3, k = 2

#### Examples

##### Example 1

- **Output:**
```text
10
```
- **Explanation:** We need to make 2 bouquets, each consisting of 3 adjacent flowers. - > By day 5, all flowers have bloomed except the flower at position 5 (1-indexed). - > We can form the 1st bouquet using the first 3 bloomed flowers. - > It is not possible to form the 2nd bouquet now. - > By day 10, all the flowers have bloomed. - > We can then form 2 bouquets, each consisting of 3 adjacent flowers.Input: m = 3, k = 2, arr[] = [1, 10, 3, 10, 2]Output: -1Explanation: We need to make 3 bouquets, each consisting of 2 flowers. - > This requires a total of 6 flowers. - > There are only 5 flowers available. - > Therefore, it is impossible to make the required bouquets.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * log(max(arr[i])))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-22 07:42:38
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def minDaysBloom(self, arr, k, m):
        # Code here
        if m*k > len(arr):
            return -1
        def isPossible(arr,k,m,days):
            tot = 0
            flow = 0
            for a in arr:
                if a <= days:
                    flow += 1
                    if flow == k:
                        tot += 1
                        flow = 0
                else:
                    flow = 0
                if tot == m:
                    return True
            return False
                        
        l,h = 1,max(arr)
        while l<h:
            mid = (l+h)//2
            if isPossible(arr,k,m,mid):
                h = mid
            else:
                l = mid+1
        return l
```

*Generated on: 22/12/2026, 07:42:48*