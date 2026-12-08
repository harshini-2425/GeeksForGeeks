## 01. Minimum Spanning Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)

### Problem Description

**Task:** Given an undirected, weighted, and connected graph represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an edge between vertices u and v with weight w.A Minimum Spanning Tree (MST) is a subset of edges that connects all vertices of the graph without forming any cycle and has the minimum possible total edge weight.Find the total weight of the Minimum Spanning Tree (MST) using Prim's Algorithm.Examples:Input: adj[][][] = [[[1, 5], [2, 1]], [[0, 5], [2, 3]], [[0, 1], [1, 3]]]

#### Examples

##### Example 1

- **Output:**
```text
4 The MST contains edges (0, 2) with weight 1 and (1, 2) with weight 3. The total weight is 1 + 3 = 4.Input: adj[][][] = [[[1, 5]], [[0, 5]]] Output: 5 Explanation: Only one Spanning Tree is possible which has a weight of 5.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O((V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-08 22:38:31
- **Status:** Correct
- **Marks:** 4

```python
import heapq
class Solution:
    def primMST(self, adj: list[list[list[int]]]) -> int:
        # code here
        V = len(adj)
        pq = []
        visited = [False]*V
        res = 0
        heapq.heappush(pq,(0,0))
        while pq:
            wt,u = heapq.heappop(pq)
            if visited[u]:
                continue
            res += wt
            visited[u] = True
            for v in adj[u]:
                if not visited[v[0]]:
                    heapq.heappush(pq,(v[1],v[0]))
        return res
```

*Generated on: 08/12/2026, 22:38:39*