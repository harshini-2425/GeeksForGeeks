## 01. Minimum Weight Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)

### Problem Description

**Task:** Given an undirected and weighted graph represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an edge between vertices u and v with weight w.Find the minimum weight cycle in the graph and return its total weight.Note: The graph is guaranteed to contain at least one cycle.Examples:Input: adj[][][] = [[[1, 2], [4, 3]], [[0, 2], [2, 2], [3, 1], [4, 1]], [[1, 2], [3, 4]], [[1, 1], [2, 4]], [[1, 1], [0, 3]]]Output: 6

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** Minimum-weighted cycle is 1 - > 3 - > 4 - > 1 with a total weight of 5(1 + 2 + 2).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(E * (V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-09 22:52:56
- **Status:** Correct
- **Marks:** 8

```python
import heapq
class Solution:
    def shortestPath(self,V,adj,src,dest):
        dist = [float('inf')]*V
        dist[src]=0
        pq=[(0,src)]
        while pq:
            d,u = heapq.heappop(pq)
            if d> dist[u]:
                continue
            for neighbour in adj[u]:
                v=neighbour[0]
                w=neighbour[1]
                if(u==src and v==dest) or (u==dest and v == src):
                    continue
                if dist[v]>dist[u]+w:
                    dist[v]=dist[u]+w
                    heapq.heappush(pq,(dist[v],v))
        return dist[dest]
    def findMinCycle(self, adj: list[list[list[int]]]) -> int:
        # code here
        V = len(adj)
        minCycle = float('inf')
        for u in range(V):
            for edge in adj[u]:
                v = edge[0]
                w= edge[1]
                if u<v:
                    dist = self.shortestPath(V,adj,u,v)
                    if dist != float('inf'):
                        minCycle = min(minCycle,dist+w)
        return minCycle
```

*Generated on: 09/12/2026, 22:53:06*