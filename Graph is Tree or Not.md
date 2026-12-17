## 01. Graph is Tree or Not

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/is-it-a-tree/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1 and an edge list edges[][], where each edge is represented as [u, v], indicating an edge between vertices u and v, check whether the graph is a tree.Return true if the graph is a tree; otherwise, return false.Note: The input graph can have self-loops and multiple edges.Examples:Input: V = 4, edges = [[0, 1], [0, 2], [1, 2], [2, 3]] Output: false

#### Examples

##### Example 1

- **Explanation:** The graph contains a cycle, therefore it is not a tree.

##### Example 2

- **Input:**
```text
V = 4, edges = [[0, 1], [1, 2], [2, 3]] Output: true
```
- **Explanation:** Every node is connected and the graph has no cycles, so it is a tree.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-17 22:50:28
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def unionSets(self,u,v,parent,rank):
        pu = self.findParent(u,parent)
        pv = self.findParent(v,parent)
        if pu == pv:
            return False
        if rank[pu] < rank[pv]:
            parent[pu] = pv
        elif rank[pu] >rank[pv]:
            parent[pv] = pu
        else:
            parent[pv] = pu
            rank[pu]+= 1
        return True
    def findParent(self,node,parent):
        if parent[node] == node:
            return node
        parent[node] = self.findParent(parent[node],parent)
        return parent[node]
    def isTree(self, V: int, edges: list[list[int]]) -> bool:
        # code here
        if len(edges) !=V-1:
            return False
        parent = [i for i in range(V)]
        rank = [0]*V
        for edge in edges:
            u = edge[0]
            v = edge[1]
            if not self.unionSets(u,v,parent,rank):
                return False
        return True
```

*Generated on: 17/12/2026, 22:50:31*