## 01. Undirected Graph Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices adjacent to vertex u, find if the graph contains a cycle.Return true if the graph contains a cycle; otherwise, return false.Note: The graph may consist of multiple connected components.Examples:Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3], [2]]

#### Examples

##### Example 1

- **Output:**
```text
true 1 - > 2 - > 0 - > 1 is a cycle.
```

##### Example 2

- **Input:**
```text
adj[][] = [[1], [0, 2], [1, 3], [2]]
```
- **Output:**
```text
false No cycle in the graph.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-01 23:19:55
- **Status:** Correct
- **Marks:** 4

```python
from collections import deque
class Solution:
    def bfs(self,start,adj,visited):
        q = deque()
        q.append([start,-1])
        visited[start] = True
        while q:
            node = q[0][0]
            parent = q[0][1]
            q.popleft()
            for neighbour in adj[node]:
                if not visited[neighbour]:
                    visited[neighbour] = True
                    q.append([neighbour,node])
                elif neighbour != parent:
                    return True
        return False
    def isCycle(self, adj: list) -> bool:
        # Code here
        V = len(adj)
        visited =[False]*V
        for i in range(V):
            if not visited[i]:
                if self.bfs(i,adj,visited):
                    return True
        return False
```

*Generated on: 01/12/2026, 23:20:04*