## 01. Allocate Minimum Pages

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/allocate-minimum-number-of-pages0937/1)

### Problem Description

**Task:** Given an array arr[] of integers, where each element arr[i] represents the number of pages in the i-th book. You also have an integer k representing the number of students. The task is to allocate books to each student such that:
Each student receives atleast one book.
Each student is assigned a contiguous sequence of books.
No book is assigned to more than one student.
All books must be allocated.
The objective is to minimize the maximum number of pages assigned to any student. In other words, out of all possible allocations, find the arrangement where the student who receives the most pages still has the smallest possible maximum. If it is not possible to allocate books to all students, return -1;

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [12, 34, 67, 90], k = 2
```
- **Output:**
```text
113
```
- **Explanation:** Allocation can be done in following ways: = > [12] and [34, 67, 90] Maximum Pages = 191 = > [12, 34] and [67, 90] Maximum Pages = 157 = > [12, 34, 67] and [90] Maximum Pages = 113.The third combination has the minimum pages assigned to a student which is 113.

##### Example 2

- **Input:**
```text
arr[] = [15, 17, 20], k = 5Output: -1Explanation: Since there are more students than total books, it's impossible to allocate a book to each student.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O( n × log(sum(arr)))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-23 15:01:29
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def findPages(self, arr, k):
        # code here
        if k > len(arr):
            return -1
        def check(arr,mid,k):
            pages = 0
            cur = 1
            for p in arr:
                if p+pages > mid:
                    cur += 1
                    pages = p
                else:
                    pages += p
            return cur <= k
        lo = max(arr)
        hi = sum(arr)
        res = -1
        while lo <= hi:
            mid = lo+(hi-lo)//2
            if check(arr,mid,k):
                res = mid
                hi = mid-1
            else:
                lo = mid+1
        return res
```

*Generated on: 23/12/2026, 15:01:51*