# Move Zeroes

**Problem:** Move Zeroes  
**Difficulty:** Easy  
**Language:** C  
**LeetCode:** https://leetcode.com/problems/move-zeroes/

## Approach
I used the two-pass approach. First, I moved all non-zero elements to the beginning of the array while maintaining their order. Then I filled the remaining positions with zeros.

## Complexity
- **Time:** O(n)
- **Space:** O(1)

## Notes
Tested with [0,1,0,3,12] (output: [1,3,12,0,0]) and [0] (output: [0]). Successfully submitted the solution on LeetCode.