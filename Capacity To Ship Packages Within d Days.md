## 01. Capacity To Ship Packages Within d Days

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/capacity-to-ship-packages-within-d-days/1)

### Problem Description

**Task:** Given arr[] of weights, find the minimum boat capacity to ship all weights within d days.
The items are loaded in the same order as their appearance.
The total weight should not exceed the computed capacity on any day.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 2, 1], d = 2
```
- **Output:**
```text
3
```
- **Explanation:** We can ship with boat capacity 3 in 2 days. Day 1- 1, 2 Day 2- 1

##### Example 2

- **Input:**
```text
arr[] = [9, 8, 10], d = 3
```
- **Output:**
```text
10
```
- **Explanation:** We can ship with boat capacity 10 in 3 days. Day 1- 9 Day 2- 8 Day 3- 10

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * log(sum(arr)))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 21:03:37
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def leastWeightCapacity(self, arr, d):
        # code here
        l,h=max(arr),sum(arr)
        while l<h:
            mid,need,cur = l+(h-l)//2,1,0
            for w in arr:
                if cur+w > mid:
                    need += 1
                    cur= 0
                cur+= w
            if need > d:
                l = mid+1
            else:
                h = mid
        return l
```

*Generated on: 21/12/2026, 21:03:51*