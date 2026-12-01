# 326. Power of Three

**Difficulty:** Easy  
**Topics:** Math, Recursion  
**Problem Link:** [LeetCode 326 - Power of Three](https://leetcode.com/problems/power-of-three/)

---

## Problem Statement
Given an integer `n`, return `true` if it is a power of three. Otherwise, return `false`.  
An integer `n` is a power of three if there exists an integer `x` such that $n == 3^x$.

---

## Intuition
A positive integer is a power of three if it can be repeatedly divided by `3` with zero remainder until it reduces down to `1`. Any number less than or equal to `0` cannot be a power of three since $3^x > 0$ for all real $x$.

*(Follow-up $O(1)$ Math Trick: Since `3` is a prime number, the only divisors of $3^x$ are smaller powers of `3`. In a 32-bit signed integer, the largest power of three is $3^{19} = 1162261467$. Therefore, any positive integer `n` that divides `1162261467` evenly (`1162261467 % n == 0`) must be a power of three.)*

---

## Approach (Iterative Division)
1. **Base Check:** If `n <= 0`, return `false`.
2. **Divide by 3:** While `n` is divisible by `3` (`n % 3 == 0`), divide `n` by `3`.
3. **Final Check:** After the loop finishes, return `true` if `n == 1`, otherwise `false`.

---

## Dry Run
**Input:** `n = 27`
- `27 > 0` → proceed
- `27 % 3 == 0` → `n = 9`
- `9 % 3 == 0` → `n = 3`
- `3 % 3 == 0` → `n = 1`
- `1 % 3 != 0` → loop terminates
- `n == 1` is `true` → **Output:** `true`

---

## C++ Solution

```cpp
class Solution {
public:
    bool isPowerOfThree(int n) {
        // Optimal O(1) Math approach (3^19 = 1162261467 is max power of 3 in 32-bit int):
        // return (n > 0) && (1162261467 % n == 0);

        if (n <= 0) return false;

        while (n % 3 == 0) {
            n /= 3;
        }
        return n == 1;
    }
};
