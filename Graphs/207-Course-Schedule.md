# 207. Course Schedule

- **Difficulty:** Medium
- **Topics:** `Depth-First Search` `Breadth-First Search` `Graph` `Topological Sort`
- **Problem Link:** [LeetCode 207 - Course Schedule](https://leetcode.com/problems/course-schedule/)

---

## Intuition
We can model the courses and their prerequisites as a **Directed Graph**, where a directed edge `prerequisite -> course` means `prerequisite` must be completed before taking `course`.

Finishing all courses is possible if and only if the graph is a **Directed Acyclic Graph (DAG)**—meaning it contains **no cycles** (including self-loops like `[5, 5]`). Using **Kahn's Algorithm (BFS Topological Sort)**, we repeatedly take courses with `0` remaining prerequisites (`inDegree == 0`), remove their outgoing edges, and count how many courses we can complete. If `count == numCourses`, every course can be finished; otherwise, a cycle blocked the remaining courses.

---

## Approach
1. **Build the Graph & In-Degree Array:**
   - Initialize an adjacency list `adj` of size `numCourses` and an `inDegree` array of size `numCourses` filled with `0`.
   - For each pair `[course, prerequisite]` in `prerequisites`, add a directed edge `adj[prerequisite].push_back(course)` and increment `inDegree[course]++`.
2. **Initialize the BFS Queue:**
   - Push all courses `i` with `inDegree[i] == 0` (no prerequisites required) into a queue `q`.
3. **Process Courses Topologically:**
   - Initialize `count = 0`.
   - While `q` is not empty:
     - Pop `node` from `q` and increment `count++`.
     - For every dependent `next` in `adj[node]`, decrement `inDegree[next]--`.
     - If `inDegree[next] == 0`, push `next` into `q`.
4. **Check for Cycles:**
   - Return `count == numCourses`. If a cycle exists, the nodes inside or dependent on the cycle never reach `inDegree == 0`, leaving `count < numCourses`.

---

## Dry Run Example
Tracing `numCourses = 4`, `prerequisites = [[1,0], [2,0], [3,1], [3,2]]`:

- **Edges (`prereq -> course`):** `0 -> [1, 2]`, `1 -> [3]`, `2 -> [3]`
- **Initial `inDegree`:** `[0, 1, 1, 2]`

| Step | Queue `q` | Popped `node` | Updated `inDegree` | `count` |
|---|---|---|---|---|
| 1 | `[0]` | `0` | `[0, 0, 0, 2]` (push `1, 2`) | `1` |
| 2 | `[1, 2]` | `1` | `[0, 0, 0, 1]` | `2` |
| 3 | `[2]` | `2` | `[0, 0, 0, 0]` (push `3`) | `3` |
| 4 | `[3]` | `3` | `[0, 0, 0, 0]` | `4` |

Since `count (4) == numCourses (4)`, **Final Output:** `true`.

---

## Complexity
- **Time Complexity:** $O(V + E)$, where $V = \text{numCourses}$ and $E = \text{prerequisites.size()}$. Building the graph takes $O(E)$ time, and every vertex and directed edge is processed once during BFS.
- **Space Complexity:** $O(V + E)$ to store the adjacency list `adj`, the `inDegree` vector, and the BFS queue `q`.

---

## Solution (`C++`)

```cpp
class Solution {
public:
    bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> adj(numCourses);
        vector<int> inDegree(numCourses, 0);

        // Build the graph
        for (auto &p : prerequisites) {
            int course = p[0];
            int prerequisite = p[1];

            adj[prerequisite].push_back(course);
            inDegree[course]++;
        }

        queue<int> q;

        // Find the tasks without prerequisites
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) {
                q.push(i);
            }
        }

        int count = 0;
        while (!q.empty()) {
            int node = q.front();
            q.pop();
            count++;

            for (int next : adj[node]) {
                inDegree[next]--;

                if (inDegree[next] == 0) {
                    q.push(next);
                }
            }
        }

        return count == numCourses;
    }
};
```

---

**Author:** [Rikesh Yadav](https://github.com/rieckace) • [LeetCode Profile](https://leetcode.com/u/rieckace/)
