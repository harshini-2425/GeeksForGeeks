## 01. Count Paths Between Two Vertices

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[i] contains all vertices reachable from vertex i through a directed edge. You are also given two vertices u and v, count the total number of distinct paths from vertex u to vertex v. If no path exists between vertex u and vertex v, return 0.Note: Since the number of distinct paths can be very large, return modulo 10⁹ + 7.Examples:Input: adj[][] = [[1, 2, 4], [3, 4], [4], [2], []], u = 0, v = 4Output: 4

#### Examples

##### Example 1

- **Explanation:** There are 4 paths from 0 to 4. 0 - > 4 0 - > 1 - > 4 0 - > 2 - > 4 0 - > 1 - > 3 - > 2 - > 4.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 3], [2, 3], [3], []], u = 0, v = 3Output: 3 There are 3 paths from 0 to 3. 0 - > 3 0 - > 1 - > 3 0 - > 1 - > 2 - > 3.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-11-30 23:23:40
- **Status:** Correct
- **Marks:** 4

```python
from collections import deque
class Solution:
    def countPaths(self, adj: list[list[int]], u: int, v: int) -> int:
        # code here
        MOD = 1000000007
        V = len(adj)
        indegree = [0]*V
        for i in range(V):
            for node in adj[i]:
                indegree[node]+= 1
        q = deque()
        topo = []
        for i in range(V):
            if indegree[i] == 0:
                q.append(i)
        while q:
            node = q.popleft()
            topo.append(node)
            for next_node in adj[node]:
                indegree[next_node] -= 1
                if indegree[next_node] == 0:
                    q.append(next_node)
        dp = [0]*V
        dp[v]= 1
        for i in range(len(topo)-1,-1,-1):
            node = topo[i]
            if node == v:
                continue
            for next_node in adj[node]:
                dp[node] = (dp[node]+dp[next_node])%MOD
        return dp[u]
```

*Generated on: 30/11/2026, 23:23:48*