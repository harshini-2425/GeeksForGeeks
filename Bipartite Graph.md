## 01. Bipartite Graph

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bipartite-graph/1)

### Problem Description

**Task:** Given an undirected graph represented by an adjacency list adj[][], check whether the graph is bipartite or not.A bipartite graph is a graph whose vertices can be colored using two colors such that no two adjacent vertices have the same color. Equivalently, the vertices can be divided into two disjoint sets such that:Every edge connects a vertex from one set to a vertex in the other set.No edge connects two vertices within the same set.Examples:Input: adj[][] = [[1], [0, 2], [1]]

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The vertices can be colored using two colors such that every pair of adjacent vertices has different colors.Input: adj[][] = [[3, 2], [2], [0, 1, 3], [0, 2]]Output: false Explanation: The vertices form a triangle, so it is not possible to color them using two colors without two adjacent vertices having the same color.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-02 23:05:24
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def dfs(self,node,clr,color,adj):
        color[node] = clr
        for neigh in adj[node]:
            if color[neigh] == -1:
                if not self.dfs(neigh,1-clr,color,adj):
                    return False
            elif color[neigh]==clr:
                return False
        return True
    def isBipartite(self, adj: list[list[int]]) -> bool:
        # code here
        V=len(adj)
        color = [-1]*V
        for i in range(V):
            if color[i]==-1:
                if not self.dfs(i,0,color,adj):
                    return False
        return True
```

*Generated on: 02/12/2026, 23:05:32*