## 01. Search in Rotated Sorted Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/search-in-a-rotated-array4618/1)

### Problem Description

**Task:** Given an array arr[] of distinct elements, which was initially sorted in ascending order but then rotated at some unknown pivot, the task is to find the index of a target key. If the key is not present in the array, return -1.Examples :Input: arr[] = [5, 6, 7, 8, 9, 10, 1, 2, 3], key = 3

#### Examples

##### Example 1

- **Output:**
```text
1
```
- **Explanation:** 42 is found at index 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (4)

#### Solution 1 (Python)

- **Submitted:** 2026-12-20 17:28:03
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def search(self, arr, key):
        # code here
        l,r = 0,len(arr)-1
        while l<=r:
            mid = (l+r)//2
            if arr[mid]==key:
                return mid
            if arr[mid] >= arr[l]:
                if arr[l] <= key < arr[mid]:
                    r = mid-1
                else:
                    l = mid+1
            else:
                if arr[mid] < key <= arr[r]:
                    l = mid+1
                else:
                    r = mid-1
        return -1
```

#### Solution 2 (Python)

- **Submitted:** 2026-06-30 10:28:10
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def search(self, arr, key):
        # code here
        l = 0
        h = len(arr)-1
        while l <= h:
            mid = l + (h-l)//2
            if arr[mid] == key:
                return mid
            if arr[mid] >= arr[l]:
                if key >= arr[l] and key < arr[mid]:
                    h = mid-1
                else:
                    l = mid+1
            else:
                if key > arr[mid] and key <= arr[h]:
                    l = mid +1
                else:
                    h = mid-1
                
        return -1
```

#### Solution 3 (Python)

- **Submitted:** 2026-06-30 10:03:07
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def search(self, arr, key):
        # code here
        for i in range(len(arr)):
            if arr[i] == key:
                return i 
        return -1
```

#### Solution 4 (Python)

- **Submitted:** 2026-06-11 21:43:12
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def search(self, arr, key):
        # code here
        for i in range(len(arr)):
            if arr[i] == key:
                return i
        return -1
```

*Generated on: 20/12/2026, 17:28:16*