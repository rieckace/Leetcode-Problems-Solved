# 342. Power of Four

**Difficulty:** Easy  
**Topics:** Math, Bit Manipulation, Recursion  
**Problem Link:** [LeetCode 342 - Power of Four](https://leetcode.com/problems/power-of-four/)

---

## Problem Statement
Given an integer `n`, return `true` if it is a power of four. Otherwise, return `false`.  
An integer `n` is a power of four if there exists an integer `x` such that $n == 4^x$.

---

## Intuition
A positive integer is a power of four if it can be repeatedly divided by `4` with zero remainder until it reduces down to `1`. Any number less than or equal to `0` cannot be a power of four since $4^x > 0$ for all real $x$.

*(Follow-up $O(1)$ Bit Manipulation Trick: Every power of four is also a power of two (`n > 0 && (n & (n - 1)) == 0`), with the additional property that its single set `1` bit always sits at an even 0-indexed bit position (`1` = $2^0$, `4` = $2^2$, `16` = $2^4$). Masking with `0x55555555`—which has `1`s in all even bit positions—or checking `(n - 1) % 3 == 0` verifies this in $O(1)$ time.)*

---

## Approach (Iterative Division)
1. **Base Check:** If `n <= 0`, return `false`.
2. **Divide by 4:** While `n` is divisible by `4` (`n % 4 == 0`), divide `n` by `4`.
3. **Final Check:** Once the loop ends, return `true` if `n == 1`, otherwise `false`.

---

## Dry Run
**Input:** `n = 16`
- `16 > 0` → proceed
- `16 % 4 == 0` → `n = 4`
- `4 % 4 == 0` → `n = 1`
- `1 % 4 != 0` → loop terminates
- `n == 1` is `true` → **Output:** `true`

---

## C++ Solution

```cpp
class Solution {
public:
    bool isPowerOfFour(int n) {
        // Optimal O(1) Bit Manipulation approach:
        // return (n > 0) && ((n & (n - 1)) == 0) && ((n & 0x55555555) != 0);

        if (n <= 0) return false;

        while (n % 4 == 0) {
            n /= 4;
        }
        return n == 1;
    }
};
