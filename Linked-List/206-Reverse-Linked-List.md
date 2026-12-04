# 206. Reverse Linked List

- **Difficulty:** Easy
- **Topics:** `Linked List` `Recursion`
- **Problem Link:** [LeetCode 206 - Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)

---

## Intuition
To reverse a singly linked list in-place without allocating extra nodes, we simply need to flip the `next` pointer of every node so that it points to its **previous** node instead of its next node.

By maintaining three pointers (`prev`, `curr`, and `next`), we can safely store the rest of the list before breaking `curr->next`, redirect `curr->next` backward to `prev`, and advance both `prev` and `curr` one step forward until `curr` reaches `nullptr`.

---

## Approach
1. **Initialize Pointers:**
   - Set `prev = nullptr` (this will become the new tail's `next` pointer).
   - Set `curr = head` to start traversing from the beginning of the list.
2. **Iterate and Reverse Links:**
   - While `curr != nullptr`:
     - Save the next node: `ListNode* next = curr->next`.
     - Reverse the current node's pointer: `curr->next = prev`.
     - Advance `prev` to `curr` and `curr` to `next`.
3. **Return New Head:**
   - Once `curr` becomes `nullptr`, `prev` points to the original last node—which is now the new head of the reversed list. Return `prev`.

---

## Dry Run Example
Tracing `head = [1, 2, 3, 4, 5]`:

- **Initial State:** `prev = nullptr`, `curr = 1 -> 2 -> 3 -> 4 -> 5 -> nullptr`

| Step | `curr` | Saved `next` | Pointer Reversed (`curr->next = prev`) | Updated `prev` | Updated `curr` |
|---|---|---|---|---|---|
| 1 | `1` | `2` | `1 -> nullptr` | `1` | `2` |
| 2 | `2` | `3` | `2 -> 1 -> nullptr` | `2` | `3` |
| 3 | `3` | `4` | `3 -> 2 -> 1 -> nullptr` | `3` | `4` |
| 4 | `4` | `5` | `4 -> 3 -> 2 -> 1 -> nullptr` | `4` | `5` |
| 5 | `5` | `nullptr` | `5 -> 4 -> 3 -> 2 -> 1 -> nullptr` | `5` | `nullptr` |

Loop terminates when `curr == nullptr`, returning `prev` (`5`). **Final Output:** `[5, 4, 3, 2, 1]`.

---

## Complexity
- **Time Complexity:** $O(n)$, where $n$ is the number of nodes in the linked list. Each node is visited exactly once.
- **Space Complexity:** $O(1)$, since reversal is done completely in-place using only three pointers (`prev`, `curr`, and `next`).

---

## Solution (`C++`)

```cpp
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode() : val(0), next(nullptr) {}
 *     ListNode(int x) : val(x), next(nullptr) {}
 *     ListNode(int x, ListNode *next) : val(x), next(next) {}
 * };
 */
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        ListNode *prev = nullptr;
        ListNode *curr = head;

        while (curr != nullptr) {
            ListNode *next = curr->next;  //store the next node
            curr->next = prev;  //break the current link and reverse to the prev
            prev = curr;  //update the prev with recently processed node
            curr = next;  //update the curr to next node as stored in next node
        }
        return prev;  //prev points to the new head of the linkedlist so return it
    }
};
```

---

**Author:** [Rikesh Yadav](https://github.com/rieckace) • [LeetCode Profile](https://leetcode.com/u/rieckace/)
