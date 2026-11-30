# 49. Group Anagrams

- **Difficulty:** Medium
- **Topics:** `Array` `Hash Table` `String` `Sorting`
- **Problem Link:** [LeetCode 49 - Group Anagrams](https://leetcode.com/problems/group-anagrams/)

---

## Intuition
Two strings are anagrams of each other if and only if they contain the exact same characters with the exact same frequencies. If we sort the characters of any two anagrams alphabetically, both produce the **exact same canonical string** (e.g., `"eat"`, `"tea"`, and `"ate"` all sort to `"aet"`).

Using this sorted string as a key in a hash map lets us group all matching anagrams into the same bucket in a single pass.

---

## Approach
1. **Initialize a Hash Map:**
   - Create `unordered_map<string, vector<string>> mp` to map each sorted canonical string (`key`) to its group of original anagram strings.
2. **Group Words by Sorted Key:**
   - Iterate through each string `s` in `strs`.
   - Copy `s` into `key` and sort its characters alphabetically (`sort(key.begin(), key.end())`).
   - Append the original string `s` to `mp[key]`.
3. **Collect the Grouped Result:**
   - Initialize `vector<vector<string>> ans`.
   - Iterate over all entries in `mp` and push each grouped vector (`it.second`) into `ans`.
   - Return `ans`.

---

## Dry Run Example
Tracing `strs = ["eat", "tea", "tan", "ate", "nat", "bat"]`:

| Step | Word (`s`) | Sorted Key (`key`) | Map State (`mp`) |
|---|---|---|---|
| 1 | `"eat"` | `"aet"` | `{"aet": ["eat"]}` |
| 2 | `"tea"` | `"aet"` | `{"aet": ["eat", "tea"]}` |
| 3 | `"tan"` | `"ant"` | `{"aet": ["eat", "tea"], "ant": ["tan"]}` |
| 4 | `"ate"` | `"aet"` | `{"aet": ["eat", "tea", "ate"], "ant": ["tan"]}` |
| 5 | `"nat"` | `"ant"` | `{"aet": ["eat", "tea", "ate"], "ant": ["tan", "nat"]}` |
| 6 | `"bat"` | `"abt"` | `{"aet": ["eat", "tea", "ate"], "ant": ["tan", "nat"], "abt": ["bat"]}` |

**Final Output:** `[["bat"], ["tan", "nat"], ["eat", "tea", "ate"]]` *(group order may vary)*

---

## Complexity
- **Time Complexity:** $O(n \cdot k \log k)$, where $n$ is the number of strings in `strs` and $k$ is the maximum string length. Sorting each string takes $O(k \log k)$ time across $n$ strings.
- **Space Complexity:** $O(n \cdot k)$, as the hash map stores all $n$ strings of length up to $k$.

---

## Solution (`C++`)

```cpp
class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        unordered_map<string, vector<string>> mp;
        
        // Traverse each word and process it
        for (string s : strs) {
            string key = s;
            sort(key.begin(), key.end());
            
            // Store the original word under its sorted canonical key
            mp[key].push_back(s);
        }
        
        vector<vector<string>> ans;
        for (auto& it : mp) {
            ans.push_back(it.second);
        }
        
        return ans;
    }
};
```
---

**Author:** [Rikesh Yadav](https://github.com/rieckace) • [LeetCode Profile](https://leetcode.com/u/rieckace/)
