# 0009. Palindrome Number (Easy)

## Description
Determine whether an integer `x` is a palindrome. An integer is a palindrome when it reads the same backward as forward.

---

## Intuition
The simplest way to check if a number is a palindrome is to look at it as a sequence of characters. If we can compare the characters from both ends moving towards the middle and they all match, then the number is a palindrome.

---

## Approach
1. **Handle Negative Numbers:** Any negative number (like -121) is not a palindrome because of the negative sign. We return `false` immediately for `x < 0`.
2. **String Conversion:** We convert the integer `x` to a string `n` using `to_string(x)` to gain access to individual digits via indices.
3. **Two Pointers Technique:**
 - Set a `start` pointer at index `0`.
    - Set an `end` pointer at index `n.length() - 1`.
4. **Iterative Comparison:** - Use a `while` loop that continues as long as `start < end`.
    - Compare `n[start]` with `n[end]`. If they differ, the number is not a palindrome, so return `false`.
    - Move the pointers: `start++` and `end--`.
5. **Final Result:** If the loop completes without finding a mismatch, return `true`.

---

## Complexity Analysis
- **Time Complexity:** $O(n)$
  - *Why?* We iterate through the digits of the number exactly once (or half of them, which is still linear).
- **Space Complexity:** $O(n)$
  - *Why?* We create a string representation of the integer, which requires space proportional to the number of digits.

---

## LeetCode Link
[View Problem on LeetCode](https://leetcode.com/problems/palindrome-number/)
