# 231. Power of Two

**Difficulty:** Easy  
**Topics:** Math, Bit Manipulation, Recursion  
**Problem Link:** [LeetCode 231 - Power of Two](https://leetcode.com/problems/power-of-two/)

---

## Problem Statement
Given an integer `n`, return `true` if it is a power of two. Otherwise, return `false`.  
An integer `n` is a power of two if there exists an integer `x` such that $n == 2^x$.

---

## Intuition
A positive integer is a power of two if it can be repeatedly divided by `2` without leaving a remainder until we reach `1`. Negative numbers and `0` can never be powers of two since $2^x > 0$ for all real $x$.

*(Alternative Bit Manipulation Intuition: In binary, powers of two have strictly a single `1` bit—for example, `1` is `0001`, `2` is `0010`, `4` is `0100`, and `8` is `1000`. Subtracting `1` flips all bits after that single `1`, meaning `n & (n - 1)` will always equal `0`.)*

---

## Approach (Iterative Division)
1. **Base Check:** If `n <= 0`, immediately return `false`.
2. **Divide by 2:** While `n` is cleanly divisible by `2` (`n % 2 == 0`), divide `n` by `2`.
3. **Final Check:** Once the loop ends, return `true` if `n == 1`, otherwise `false`.

---

## Dry Run
**Input:** `n = 16`
- `16 > 0` → proceed
- `16 % 2 == 0` → `n = 8`
- `8 % 2 == 0` → `n = 4`
- `4 % 2 == 0` → `n = 2`
- `2 % 2 == 0` → `n = 1`
- `1 % 2 != 0` → loop terminates
- `n == 1` is `true` → **Output:** `true`

---

## C++ Solution

```cpp
class Solution {
public:
    bool isPowerOfTwo(int n) {
        // Optimal O(1) Bit Manipulation approach:
        // return (n > 0) && ((n & (n - 1)) == 0);

        if (n <= 0) return false;

        while (n % 2 == 0) {
            n /= 2;
        }
        return n == 1;
    }
};
