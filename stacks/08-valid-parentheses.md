# Valid Parentheses

**Problem:** Valid Parentheses  
**Difficulty:** Easy  
**Language:** C  
**LeetCode:** https://leetcode.com/problems/valid-parentheses/

## Approach
I used the Stack data structure to check whether brackets are balanced. Opening brackets are pushed onto the stack. For closing brackets, I check whether the top element is the matching opening bracket. If all brackets match and the stack is empty at the end, the string is valid.

## Complexity
- **Time:** O(n)
- **Space:** O(n)

## Notes
Tested with "()[]{}" (true), "(]" (false), and "{[]}" (true). Successfully submitted the solution on LeetCode.