# 695. Max Area of Island

- **Difficulty:** Medium
- **Topics:** `Array` `Depth-First Search` `Breadth-First Search` `Union-Find` `Matrix`
- **Problem Link:** [LeetCode 695 - Max Area of Island](https://leetcode.com/problems/max-area-of-island/)

---

## Intuition
This problem builds directly on **Number of Islands (LeetCode 200)**. Instead of simply counting how many separate connected components of land (`1`s) exist in the grid, we need to measure the **size (area)** of each connected island and return the largest one.

When we encounter an unvisited land cell (`1`), we launch a **Depth-First Search (DFS)** that sinks every connected land cell (`1` $\rightarrow$ `0`) while returning `1 +` the sum of the areas discovered in all four orthogonal directions. Tracking the maximum area returned across all islands gives us the answer in a single pass.

---

## Approach
1. **Scan the Grid:**
   - Initialize `maxArea = 0` and iterate through every cell `(i, j)` in the $m \times n$ matrix.
2. **Compute Area via DFS:**
   - Whenever `grid[i][j] == 1`, invoke `dfs(grid, i, j)` to compute the total area of that connected island, and update `maxArea = max(area, maxArea)`.
3. **Recursive DFS Traversal (`dfs`):**
   - **Base Case:** If `(i, j)` is out of bounds (`i < 0`, `i >= m`, `j < 0`, `j >= n`) or is water/already visited (`grid[i][j] == 0`), return `0`.
   - **Mark Visited:** Sink the current cell (`grid[i][j] = 0`) so it is not counted again.
   - **Accumulate Area:** Return `1 + dfs(up) + dfs(down) + dfs(left) + dfs(right)`.
4. **Return Result:**
   - Return `maxArea` after scanning the entire grid (if there are no islands, `maxArea` remains `0`).

---

## Dry Run Example
Tracing a $4 \times 5$ grid:

- **Row 0:** `0 0 1 0 0`
- **Row 1:** `0 1 1 1 0`
- **Row 2:** `0 0 1 0 0`
- **Row 3:** `1 1 0 0 1`

| Step | Cell Visited | Action Taken | Island Area | `maxArea` |
|---|---|---|---|---|
| 1 | `(0, 2) == 1` | New island $\rightarrow$ `dfs(0, 2)` sinks `(0,2)`, `(1,1)`, `(1,2)`, `(1,3)`, `(2,2)` | `5` | `5` |
| 2 | `(3, 0) == 1` | New island $\rightarrow$ `dfs(3, 0)` sinks `(3,0)`, `(3,1)` | `2` | `5` |
| 3 | `(3, 4) == 1` | New island $\rightarrow$ `dfs(3, 4)` sinks `(3,4)` | `1` | `5` |

**Final Output:** `5`

---

## Complexity
- **Time Complexity:** $O(m \times n)$, where $m$ is the number of rows and $n$ is the number of columns. Every cell in the grid is visited at most once.
- **Space Complexity:** $O(m \times n)$ in the worst case due to the recursive DFS call stack when the entire grid is filled with `1`s.

---

## Solution (`C++`)

```cpp
class Solution {
public:
    int dfs(vector<vector<int>>& grid, int i, int j) {
        int m = grid.size();
        int n = grid[0].size();
        
        // Check edges and visited cells
        if (i < 0 || i >= m || j < 0 || j >= n || grid[i][j] == 0) {
            return 0;
        }
        
        // Mark current cell as visited
        grid[i][j] = 0;
        
        // Explore all four directions and accumulate area
        return 1 + dfs(grid, i - 1, j)
                 + dfs(grid, i + 1, j)
                 + dfs(grid, i, j - 1)
                 + dfs(grid, i, j + 1);
    }

    int maxAreaOfIsland(vector<vector<int>>& grid) {
        if (grid.empty()) return 0;
        
        int m = grid.size();
        int n = grid[0].size();
        int maxArea = 0;
        
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    int area = dfs(grid, i, j);
                    maxArea = max(area, maxArea);
                }
            }
        }
        return maxArea;
    }
};
```

---

**Author:** [Rikesh Yadav](https://github.com/rieckace) • [LeetCode Profile](https://leetcode.com/u/rieckace/)
