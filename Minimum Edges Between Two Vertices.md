## 01. Minimum Edges Between Two Vertices

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-number-of-edges-between-two-vertices/1)

### Problem Description

**Task:** Given an undirected graph represented by an adjacency list adj[][] and two vertices u and v, find the minimum number of edges in a path from vertex u to vertex v. If no path exists between the two vertices, return -1.Examples:Input: adj[][] = [[1], [0, 2], [1, 3], [2, 4, 5], [3, 5], [4, 3]], u = 2, v = 5Output: 2Explanation: The path between vertex 2 and vertex 5: 2 - > 3 - > 5, has 2 edges.Input: adj[][] = [[2, 3], [2], [1, 0], [0], [5], [4]], u = 1, v = 5Output: -1

#### Examples

##### Example 1

- **Explanation:** There is no path between the two vertices.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-11-29 22:59:55
- **Status:** Correct
- **Marks:** 2

```python
from collections import deque
class Solution:
    def minEdges(self, adj: list[list[int]], u: int, v: int) -> int:
        # code here
        V = len(adj)
        visited = [False]*V
        res = self.bfs(u,v,adj,visited)
        return -1 if res == 10**9 else res
    def bfs(self,src,dest,adj,visited):
        queue = deque()
        queue.append((src,0))
        while queue:
            curr,edges = queue.popleft()
            if visited[curr]:
                continue
            if curr == dest:
                return edges
            visited[curr] = True
            for next_node in adj[curr]:
                queue.append((next_node,edges+1))
        return -1
    def addEdge(self,adj,u,v):
        adj[u].append(v)
        adj[v].append(u)
```

*Generated on: 29/11/2026, 23:00:06*