## 01. Shortest Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-cycle/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V-1, represented by a 2D adjacency list adj[][], where adj[i] contains all vertices adjacent to vertex i.Find the length of the shortest cycle in the graph. If the graph does not contain any cycle, return -1. Note: A cycle is a path that starts and ends at the same vertex without repeating any edge or vertex (except the start/end vertex). The shortest cycle is the one with the minimum number of edges.Examples:Input: adj[][] = [[5, 6], [5, 6, 4], [6, 3], [2, 4], [3, 1], [0, 1], [0, 1, 2]]Output: 4

#### Examples

##### Example 1

- **Explanation:** Possible cycles include:1 - > 2 - > 6 - > 1 (length = 3)1 - > 2 - > 3 - > 4 - > 1 (length = 4)0 - > 5 - > 1 - > 6 - > 0 (length = 4)The smallest one is 1 - > 2 - > 6 - > 1, with length 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V  * (V + E))
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-10 22:25:27
- **Status:** Correct
- **Marks:** 8

```python
from collections import deque
import sys
class Solution:
    def shortCycle(self, adj: list[list[int]]) -> int:
        # code here
        V = len(adj)
        ans = sys.maxsize
        edges = []
        for u in range(V):
            for v in adj[u]:
                if u<v:
                    edges.append([u,v])
        for e in edges:
            u,v = e[0],e[1]
            dist = [-1]*V
            q = deque()
            dist[u] = 0
            q.append(u)
            while q:
                node = q.popleft()
                for nei in adj[node]:
                    if (node == u and nei == v) or (node == v and nei == u):
                        continue
                    if dist[nei] == -1:
                        dist[nei] = dist[node]+1
                        q.append(nei)
            if dist[v] != -1:
                ans = min(ans,dist[v]+1)
        return -1 if ans == sys.maxsize else ans
```

*Generated on: 10/12/2026, 22:25:49*