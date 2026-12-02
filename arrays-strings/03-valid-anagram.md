# Valid Anagram

**Problem:** Valid Anagram  
**Difficulty:** Easy  
**Language:** C  
**LeetCode:** https://leetcode.com/problems/valid-anagram/

## Approach
I used a frequency counting array of size 26. I increased the count for each character in the first string and decreased it for each character in the second string. If all counts are zero, the strings are anagrams.

## Complexity
- **Time:** O(n)
- **Space:** O(1)

## Notes
Tested with "anagram" and "nagaram" (true), and "rat" and "car" (false). Successfully submitted the solution on LeetCode.