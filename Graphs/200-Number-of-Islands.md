# 200. Number of Islands

- **Difficulty:** Medium
- **Topics:** `Array` `Depth-First Search` `Breadth-First Search` `Union-Find` `Matrix`
- **Problem Link:** [LeetCode 200 - Number of Islands](https://leetcode.com/problems/number-of-islands/)

---

## Intuition
We can model the 2D grid as an undirected graph where every land cell (`'1'`) is a node connected horizontally and vertically to its neighboring land cells. Finding the number of islands is equivalent to counting the number of **connected components** in this grid.

Whenever we encounter an unvisited land cell (`'1'`), we increment our island counter and trigger a **Depth-First Search (DFS)** to visit every land cell reachable from it—sinking them (`'1'` $\rightarrow$ `'0'`) so the same island is never counted twice.

---

## Approach
1. **Scan the Grid:**
   - Iterate through every cell `(i, j)` in the $m \times n$ matrix.
2. **Trigger DFS on New Land:**
   - Whenever `grid[i][j] == '1'`, increment `count++` (we discovered a new island) and invoke `dfs(grid, i, j)`.
3. **Sink the Connected Component (`dfs`):**
   - Check boundary conditions (`i < 0`, `i >= m`, `j < 0`, `j >= n`) and stop if the cell is water/visited (`grid[i][j] == '0'`).
   - Mark the current cell as visited by setting `grid[i][j] = '0'`.
   - Recursively explore all 4 orthogonal directions: up `(i - 1, j)`, down `(i + 1, j)`, left `(i, j - 1)`, and right `(i, j + 1)`.
4. **Return Result:**
   - Once the entire grid has been scanned, return `count`.

---

## Dry Run Example
Tracing a $4 \times 5$ grid:

```text
1 1 0 0 0
1 1 0 0 0
0 0 1 0 0
0 0 0 1 1
```

| Step | Cell Visited | Action Taken | `count` | Grid Effect |
|---|---|---|---|---|
| 1 | `(0, 0) == '1'` | New island found $\rightarrow$ run `dfs(0, 0)` | `1` | Sinks `(0,0)`, `(0,1)`, `(1,0)`, `(1,1)` to `'0'` |
| 2 | `(0, 1)` – `(2, 1)` | All `'0'` (water or already sunk) $\rightarrow$ skip | `1` | No change |
| 3 | `(2, 2) == '1'` | New island found $\rightarrow$ run `dfs(2, 2)` | `2` | Sinks `(2,2)` to `'0'` |
| 4 | `(3, 3) == '1'` | New island found $\rightarrow$ run `dfs(3, 3)` | `3` | Sinks `(3,3)` and `(3,4)` to `'0'` |

**Final Output:** `3`

---

## Complexity
- **Time Complexity:** $O(m \times n)$, where $m$ is the number of rows and $n$ is the number of columns. Each cell is visited at most once during the grid scan and once during DFS.
- **Space Complexity:** $O(m \times n)$ in the worst case due to the recursive DFS call stack when the entire grid consists of land (`'1'`).

---

## Solution (`C++`)

```cpp
class Solution {
public:
    void dfs(vector<vector<char>>& grid, int i, int j) {
        int m = grid.size();
        int n = grid[0].size();
        
        // Boundary and visited checks
        if (i < 0 || i >= m || j < 0 || j >= n || grid[i][j] == '0') {
            return;
        }
        
        // Mark current cell as visited
        grid[i][j] = '0';
        
        // Explore four directions
        dfs(grid, i - 1, j);
        dfs(grid, i + 1, j);
        dfs(grid, i, j - 1);
        dfs(grid, i, j + 1);
    }

    int numIslands(vector<vector<char>>& grid) {
        if (grid.empty()) return 0;
        
        int m = grid.size();
        int n = grid[0].size();
        int count = 0;
        
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == '1') {
                    count++;
                    dfs(grid, i, j);
                }
            }
        }
        
        return count;
    }
};
```

---

**Author:** [Rikesh Yadav](https://github.com/rieckace) • [LeetCode Profile](https://leetcode.com/u/rieckace/)
