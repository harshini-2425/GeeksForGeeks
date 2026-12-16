## 01. Euler Circuit and Path

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/euler-circuit-and-path/1)

### Problem Description

**Task:** An Eulerian Path is a path in a graph that visits every edge exactly once. An Eulerian Circuit is an Eulerian Path that starts and ends at the same vertex.Given an undirected graph represented by an adjacency list adj[][], where adj[i] contains all vertices connected to vertex i by an edge, determine whether the graph contains an Eulerian Path or an Eulerian Circuit.Return 2 if the graph contains an Eulerian Circuit.Return 1 if the graph contains an Eulerian Path but not an Eulerian Circuit.Return 0 if the graph contains neither.ExamplesInput: adj[][] = [[1, 2], [0, 2], [0, 1]]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Following is an eulerian path in the mentioned graph: 1 - > 0 - > 2

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-16 23:43:22
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def dfsUtil(self,u,vis,adj):
        vis[u] = True
        for v in adj[u]:
            if not vis[v]:
                self.dfsUtil(v,vis,adj)
    def isConnected(self,adj):
        V = len(adj)
        vis = [False]*V
        i=0
        while i<V:
            if len(adj[i]) > 0:
                break
            i += 1
        if i == V:
            return True
        self.dfsUtil(i,vis,adj)
        for i in range(V):
            if not vis[i] and len(adj[i]) > 0:
                return False
        return True
    def isEulerCircuit(self, adj):
        # code here
        V = len(adj)
        if not self.isConnected(adj):
            return 0
        odd = 0
        for i in range(V):
            if len(adj[i]) &1:
                odd+= 1
        if odd > 2:
            return 0
        return 1 if odd else 2
```

*Generated on: 16/12/2026, 23:43:26*