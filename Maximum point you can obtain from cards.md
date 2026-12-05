## 01. Maximum point you can obtain from cards

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-point-you-can-obtain-from-cards/1)

### Problem Description

**Task:** Given an integer array cardPoints[], where each element represents the points associated with a card. The cards are arranged in a row. In one step, you can take one card either from the beginning or the end of the row. You must take exactly k cards. Your goal is to maximize the total score from the cards you take.Given the array cardPoints[], and the integer k, return the maximum score you can obtain.Examples:Input: cardPoints[] = [1, 2, 3, 4, 5, 6, 1], k = 3Output: 12Explanation: Taking the rightmost three cards yields a total score of 1 + 6 + 5 = 12.Input: cardPoints[] = [8, 6, 2, 4, 5], k = 5Output: 25Explanation: You need to take all the cards, so the score is 8 + 6 + 2 + 4 + 5 = 25.Expected Time Complexity: O(n)Expected Auxiliary Space: O(1)

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 13:59:26
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def maxScore(self, cardPoints, k):
        # code here.
        n = len(cardPoints)
        if k == n:
            return sum(cardPoints)
        wd_sz= n-k
        total = sum(cardPoints)
        wd_sm = sum(cardPoints[:wd_sz])
        min_sum = wd_sm
        for i in range(wd_sz,n):
            wd_sm += cardPoints[i]
            wd_sm -= cardPoints[i-wd_sz]
            min_sum = min(min_sum,wd_sm)
        return total-min_sum
```

*Generated on: 05/12/2026, 17:07:48*