## 01. Koko Eating Bananas

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/koko-eating-bananas/1)

### Problem Description

**Task:** Koko is given an array arr[], where each element represents a pile of bananas. She has exactly k hours to eat all the bananas.Each hour, Koko can choose one pile and eat up to s bananas from it.If the pile has at least s bananas, she eats exactly s bananas.If the pile has fewer than s bananas, she eats the entire pile in that hour. Koko can only eat from one pile per hour. Your task is to find the minimum value of s (bananas per hour) such that Koko can finish all the piles within k hours.Examples:Input: arr[] = [5, 10, 3], k = 4

#### Examples

##### Example 1

- **Output:**
```text
10
```
- **Explanation:** If Koko eats at the rate of 10 bananas per hour, it will take 6 hours to finish all the piles.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * log(max(arr[i])))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 19:08:10
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def kokoEat(self, arr: list[int], k: int) -> int:
        # Code here
        def feasible(speed:int)->bool:
            return sum((a-1)//speed+1 for a in arr) <= k
        l,h = 1,max(arr)
        while l<h:
            mid = l+(h-l)//2
            if feasible(mid):
                h = mid
            else:
                l=mid+1
        return l
```

#### Solution 2 (Python)

- **Submitted:** 2026-07-19 15:32:53
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def kokoEat(self, arr, k):
        # Code here
        lo = 1
        hi = max(arr)
        while lo <= hi:
            mid = lo+(hi-lo)//2
            if self.check(arr,mid,k):
                hi = mid-1
                res = mid
            else:
                lo = mid+1
        return res
    def check(self,arr,mid,k):
        th = 0
        for i in range(len(arr)):
            th += (arr[i]+mid-1)//mid
        return th <= k
```

*Generated on: 21/12/2026, 19:08:24*