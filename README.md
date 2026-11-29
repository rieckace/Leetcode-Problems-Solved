#Arrays-and-Hashing/560-Subarray-Sum-Equals-K
# 560. Subarray Sum Equals K

- **Difficulty:** Medium
- **Topics:** `Array` `Hash Table` `Prefix Sum`
- **Problem Link:** [LeetCode 560 - Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)

---

## Intuition
Checking every contiguous subarray with two nested loops requires $O(n^2)$ time. To optimize this to linear time, we can track running cumulative sums (**Prefix Sums**) in a hash map.

If the cumulative sum at index `i` is `sum`, and a previous index had a cumulative sum of `sum - k`, the elements strictly between those two positions must sum to `k`. Recording how many times each prefix sum has occurred lets us count all valid subarrays ending at `i` in $O(1)$ average time.

---

## Approach
1. **Initialize Hash Map & State:**
   - Create an `unordered_map<int, int> mp` mapping `prefix_sum -> frequency`.
   - Seed `mp[0] = 1` so subarrays starting from index `0` (where `sum - k == 0`) are counted.
   - Set `sum = 0` and `count = 0`.
2. **Single Pass Over `nums`:**
   - Add `nums[i]` to the running `sum`.
   - Look up `sum - k` in `mp`; if present, add `mp[sum - k]` to `count`.
   - Increment `mp[sum]++` **after** the lookup so an element does not match itself as an empty subarray when `k = 0`.
3. **Return Result:**
   - Return `count` once the loop finishes.

---

## Dry Run Example
Tracing `nums = [1, 2, 3]` with `k = 3`:

- **Initial State:** `mp = {0: 1}`, `sum = 0`, `count = 0`
1. **`i = 0` (`nums[0] = 1`):**
   - `sum = 1`
   - `sum - k = -2` (not in `mp`)
   - Update map: `mp = {0: 1, 1: 1}`
2. **`i = 1` (`nums[1] = 2`):**
   - `sum = 3`
   - `sum - k = 0` (found in `mp` with frequency `1`) $\rightarrow$ `count = 1` *(Subarray: `[1, 2]`)*
   - Update map: `mp = {0: 1, 1: 1, 3: 1}`
3. **`i = 2` (`nums[2] = 3`):**
   - `sum = 6`
   - `sum - k = 3` (found in `mp` with frequency `1`) $\rightarrow$ `count = 2` *(Subarray: `[3]`)*
   - Update map: `mp = {0: 1, 1: 1, 3: 1, 6: 1}`
- **Final Output:** `2`

---

## Complexity
- **Time Complexity:** $O(n)$, where $n$ is the number of elements in `nums`. We traverse the array once with $O(1)$ average-case hash map lookups and insertions.
- **Space Complexity:** $O(n)$, as the hash map can store up to $n$ distinct prefix sums in the worst case.

---

## Solution (`C++20`)

```cpp
// Brute-force baseline (O(n^2) time, O(1) space)
/*
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        int n = nums.size();
        int count = 0;
        for (int i = 0; i < n; i++) {
            int sum = 0;
            for (int j = i; j < n; j++) {
                sum += nums[j];
                if (sum == k) count++;
            }
        }
        return count;
    }
};
*/

// Optimal Prefix Sum + Hash Map approach (O(n) time, O(n) space)
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        int n = nums.size();
        unordered_map<int, int> mp;
        mp[0] = 1;
        
        int count = 0;
        int sum = 0;
        
        for (int i = 0; i < n; i++) {
            sum += nums[i];
            if (mp.contains(sum - k)) {
                count += mp[sum - k];
            }
            mp[sum]++;
        }
        return count;
    }
};
