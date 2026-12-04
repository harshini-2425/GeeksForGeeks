## 01. Directed Graph Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)

### Problem Description

**Task:** Given a directed graph with V vertices, numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices reachable from vertex u through a directed edge, check whether the graph contains a cycle.Return true if cycle exists, otherwise; return false.Note: The graph may have multiple connected components. Self-loops are allowed, but repeated edges are not allowed.Examples:Input: adj[][] = [[1], [2], [0, 3], []]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The graph does not contain any cycle.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-04 22:23:38
- **Status:** Correct
- **Marks:** 4

```python
from collections import deque
class Solution:
    def isCyclic(self, adj: list[list[int]]) -> bool:
        # code here
        V = len(adj)
        inDegree = [0]*V
        q = deque()
        visited = 0
        for u in range(V):
            for v in adj[u]:
                inDegree[v] += 1
        for u in range(V):
            if inDegree[u] == 0:
                q.append(u)
        while q:
            u = q.popleft()
            visited += 1
            for v in adj[u]:
                inDegree[v] -= 1
                if inDegree[v] == 0:
                    q.append(v)
        return visited != V
```

*Generated on: 04/12/2026, 22:23:45*