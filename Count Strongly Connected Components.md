## 01. Count Strongly Connected Components

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1)

### Problem Description

**Task:** Given a directed graph with V vertices labeled from 0 to V - 1, represented by an adjacency list adj[][], find the number of strongly connected components (SCCs) in the graph.A strongly connected component is a maximal set of vertices in which every vertex is reachable from every other vertex in the same set.Examples:Input: adj[][] = [[1], [2], [0, 3], [4], [3, 5], []]Output: 3Explanation: The strongly connected components are: {0, 1, 2}, {3, 4} and {5}. Therefore, the total number of SCCs is 3.

#### Examples

##### Example 1

- **Input:**
```text
adj[][] = [[1], [2], [0]]Output: 1
```
- **Explanation:** All of the nodes are connected to each other. So, there's only one SCC.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 22:55:20
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def fillOrder(self,u,adj,visited,st):
        visited[u] = True
        for v in adj[u]:
            if not visited[v]:
                self.fillOrder(v,adj,visited,st)
        st.append(u)
    def dfsTranspose(self,u,transpose,visited):
        visited[u] = True
        for v in transpose[u]:
            if not visited[v]:
                self.dfsTranspose(v,transpose,visited)
                
    def countSCC(self, adj):
        # code here
        n = len(adj)
        transpose = [[] for _ in range(n)]
        for u in range(n):
            for v in adj[u]:
                transpose[v].append(u)
        st = []
        visited = [False]*n
        for i in range(n):
            if not visited[i]:
                self.fillOrder(i,adj,visited,st)
        visited = [False]*n
        sccCount = 0
        while st:
            u = st.pop()
            if not visited[u]:
                self.dfsTranspose(u,transpose,visited)
                sccCount += 1
        return sccCount
```

*Generated on: 05/12/2026, 22:55:30*