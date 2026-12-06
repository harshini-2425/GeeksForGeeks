## 01. Ancestor Nodes in DAG

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/ancestor-nodes-in-dag/1)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with V vertices numbered from 0 to V - 1, represented as an adjacency list adj[][], where adj[u] contains all vertices directly reachable from vertex u.Return a 2D array containing all ancestors of each vertex, sorted in ascending order.A vertex u is considered an ancestor of vertex v if there exists a directed path from u to v in the graph.Examples:Input: adj[][] = [[4], [2], [], [], [1, 3]]Output: [[], [0, 4], [0, 1, 4], [0, 4], [0]]

#### Examples

##### Example 1

- **Explanation:** There is no ancestor of 0. Ancestors of 1 are 0, 4. Ancestors of 2 are 0, 1, 4. Ancestors of 3 are 0, 4. Ancestors of 4 is 0.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [2], [3], []]Output: [[], [0], [0, 1], [0, 1, 2]] There is no ancestor of 0. Ancestors of 1 is 0. Ancestors of 2 are 0, 1. Ancestors of 3 are 0, 1, 2.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V * (V + E))
- **Expected Auxiliary Space Complexity:** O(V^2)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-06 22:13:47
- **Status:** Correct
- **Marks:** 4

```python
from collections import deque
class Solution:
    def findAncestors(self, adj: list[list[int]]) -> list[list[int]]:
        # Code here
        n=len(adj)
        ancestors = [set() for _ in range(n)]
        inDeg = [0]*n
        q = deque()
        for u in range(n):
            for v in adj[u]:
                inDeg[v] += 1
        for i in range(n):
            if inDeg[i] == 0:
                q.append(i)
        count = 0
        while q:
            cur = q.popleft()
            count += 1
            for desc in adj[cur]:
                for anc in ancestors[cur]:
                    ancestors[desc].add(anc)
                ancestors[desc].add(cur)
                inDeg[desc] -= 1
                if inDeg[desc] == 0:
                    q.append(desc)
        if count != n:
            return []
        result = []
        for i in range(n):
            result.append(sorted(ancestors[i]))
        return result
```

*Generated on: 06/12/2026, 22:13:54*