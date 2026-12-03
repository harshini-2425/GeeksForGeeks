## 01. M-Coloring Problem

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1)

### Problem Description

**Task:** Given an undirected graph consisting of V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], and an integer m, check whether the graph can be colored using at most m different colors such that no two adjacent vertices have the same color.Note: The graph may be connected or disconnected.Examples:Input: adj[][] = [[1, 3, 2], [0, 3], [3, 0], [1, 2, 0]], m = 3

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** It is possible to color the given graph using 3 colors, for example, one of the possible ways vertices can be colored as follows:Vertex 0: Color 1 Vertex 1: Color 2 Vertex 2: Color 2 Vertex 3: Color 3

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [0, 2], [0, 1]], m = 2
```
- **Output:**
```text
falseExplanation: It is not possible to color the given graph using only 2 colors because vertices 0, 1, and 2 form a triangle.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O( V  * m ^ V))
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-03 22:45:12
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def issafe(self,vertex,col,adj,color):
        for it in adj[vertex]:
            if color[it]!= -1 and col == color[it]:
                return False
        return True
    def cancolor(self,vertex,m,adj,color):
        if vertex == len(color):
            return True
        for i in range(m):
            if self.issafe(vertex,i,adj,color):
                color[vertex] = i
                if self.cancolor(vertex+1,m,adj,color):
                    return True
                color[vertex] = -1
        return False
    def graphColoring(self, adj, m):
        # code here
        v = len(adj)
        color = [-1]*v
        return self.cancolor(0,m,adj,color)
```

*Generated on: 03/12/2026, 22:45:31*