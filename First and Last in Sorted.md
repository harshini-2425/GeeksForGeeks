## 01. First and Last in Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/first-and-last-occurrences-of-x3116/1)

### Problem Description

**Task:** Given a sorted array arr[] with possibly some duplicates, find the first and last occurrences of an element x in the given array.Note: If the number x is not found in the array then return both the indices as -1.Examples:Input: arr[] = [1, 3, 5, 5, 5, 5, 67, 123, 125], x = 5

#### Examples

##### Example 1

- **Output:**
```text
[2, 5]
```
- **Explanation:** First occurrence of 5 is at index 2 and last occurrence of 5 is at index 5

##### Example 2

- **Input:**
```text
arr[] = [1, 3, 5, 5, 5, 5, 7, 123, 125], x = 7
```
- **Output:**
```text
[-1, -1]
```
- **Explanation:** No occurrence of 4 in the array, so, output is [-1, -1]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-20 17:04:26
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def first(self,arr,x):
        st = -1
        l,r = 0,len(arr)-1
        while l<=r:
            mid = (l+r)//2
            if arr[mid] == x:
                st = mid
                r = mid-1
            elif arr[mid] >x:
                r = mid-1
            else:
                l = mid+1
        return st
    def last(self,arr,x):
        ed = -1
        l,r = 0,len(arr)-1
        while l<=r:
            mid = (l+r)//2
            if arr[mid] == x:
                ed = mid
                l = mid+1
            elif arr[mid] >x:
                r = mid-1
            else:
                l = mid+1
        return ed
    def find(self, arr: list[int], x: int) -> list[int]:
        # code here
        f = self.first(arr,x)
        l = self.last(arr,x)
        return [f,l]
```

*Generated on: 20/12/2026, 17:06:16*