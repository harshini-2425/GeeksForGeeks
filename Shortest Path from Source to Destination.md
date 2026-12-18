## 01. Shortest Path from Source to Destination

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-path-in-weighted-undirected-graph/1)

### Problem Description

**Task:** Given an undirected weighted graph with V vertices numbered from 1 to V, represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an undirected edge between vertices u and v with weight w.You are also given two vertices src and dest. Find the shortest path from src to dest.If multiple shortest paths exist with the same total weight, return the one whose sequence of vertices is lexicographically smallest.If no path exists between src and dest, return {-1}.Note: The graph contains only positive-weighted edges, and the adjacency list follows 1-based indexing.Examples:Input: adj[][][] = [[[2, 2], [4, 1]], [[1, 2], [5, 5], [3, 4]], [[2, 4], [4, 3], [5, 1]], [[1, 1], [3, 3]], [[2, 5], [3, 1]]], src = 1, dest = 5Output: [1, 4, 3, 5]

#### Examples

##### Example 1

- **Explanation:** Since there is no path between vertices 1 and 5, so return [-1].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O((V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-18 22:56:13
- **Status:** Correct
- **Marks:** 4

```python
import heapq
class Solution:
    def shortestPath(self, adj: list[list[list[int]]], src: int, dest: int) -> list[int]:
        # code here
        V = len(adj)
        dist = [float('inf')]*(V+1)
        dist[dest] = 0
        pq = [(0,dest)]
        while pq:
            d,node = heapq.heappop(pq)
            if d > dist[node]:
                continue
            for adj_node,wt in adj[node-1]:
                if dist[node]+wt < dist[adj_node]:
                    dist[adj_node] = dist[node]+wt
                    heapq.heappush(pq,(dist[adj_node],adj_node))
        if dist[src] == float('inf'):
            return [-1]
        path = [src]
        node = src
        while node != dest:
            next_node = -1
            for adj_node,wt in adj[node-1]:
                if dist[adj_node] != float('inf') and dist[node] == dist[adj_node]+wt:
                    if next_node == -1 or adj_node<next_node:
                        next_node = adj_node
            node = next_node
            path.append(node)
        return path
```

*Generated on: 18/12/2026, 22:56:15*