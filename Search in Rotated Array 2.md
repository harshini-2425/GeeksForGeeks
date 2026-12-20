## 01. Search in Rotated Array 2

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/search-in-rotated-array-2/1)

### Problem Description

**Task:** Given a sorted and rotated array arr[] and a target key. Check whether the key is present in the array or not.Note: The array may contains duplicate elements.Examples:Input: arr[] = [3, 3, 3, 1, 2, 3], key = 3

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** 6 is not present in the array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Python)

- **Submitted:** 2026-12-20 17:44:43
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def search(self, arr, key):
        # code here
        l,r = 0,len(arr)-1
        while l<=r:
            mid = (l+r)//2
            if arr[mid] == key:
                return True
            if arr[mid] == arr[l]:
                l += 1
                continue
            if arr[l] <= arr[mid]:
                if arr[l] <= key < arr[mid]:
                    r = mid-1
                else:
                    l = mid+1
            else:
                if arr[mid] < key <= arr[r]:
                    l = mid+1
                else:
                    r = mid-1
        return False
```

#### Solution 2 (Python)

- **Submitted:** 2026-07-04 07:13:24
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def search(self, arr, key):
        # code here
        if key in arr:
            return True
        else:
            return False
```

#### Solution 3 (Python)

- **Submitted:** 2026-06-11 21:44:33
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def search(self, arr, key):
        # code here
        for i in range(len(arr)):
            if arr[i] == key:
                return True
        return False
```

*Generated on: 20/12/2026, 17:45:53*