## 01. Queries for kth Smallest in Ranges

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-k-th-smallest-element-in-given-n-ranges/1)

### Problem Description

**Task:** Given a 2D integer array range[], where each range is represented as [l, r] and includes all integers from l to r (both inclusive). For each query k in queries[] array, return the kth smallest in the combined sorted sequence of distinct integers. If the kth smallest does not exist, return -1.Examples:Input: range[] = [[1, 4], [6, 8]], queries[] = [2, 6, 10]

#### Examples

##### Example 1

- **Output:**
```text
6 -1
```
- **Explanation:** After combining the given ranges, the resulting sequence is 2 3 4 5 6 7. The overlapping elements are included only once. The 5th smallest element is 6, and since the sequence contains only 6 elements, the 8th smallest element does not exist. Hence, the answer is 6 -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O((n + q) log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-25 11:47:43
- **Status:** Correct
- **Marks:** 8

```python
class Solution:
    def mergeInterval(self,ranges):
        ranges.sort()
        merged = []
        for range in ranges:
            if not merged or merged[-1][1] < range[0]:
                merged.append([range[0],range[1]])
            else:
                merged[-1][1] = max(merged[-1][1] ,range[1])
        return merged
    def kthSmallest(self, ranges: list[list[int]],
                       queries: list[int]) -> list[int]:
        # code here
        merged = self.mergeInterval(ranges)
        pre = []
        total = 0
        for range in merged:
            total += range[1]-range[0]+1
            pre.append(total)
        ans = []
        for k in queries:
            if k > total:
                ans.append(-1)
                continue
            l,r = 0,len(pre)-1
            while l <r:
                mid = l+(r-l)//2
                if pre[mid] >= k:
                    r = mid
                else:
                    l = mid+1
            idx = l
            prev = 0 if idx == 0 else pre[idx-1]
            ans.append(merged[idx][0]+(k-prev)-1)
        return ans
```

*Generated on: 25/12/2026, 11:47:55*