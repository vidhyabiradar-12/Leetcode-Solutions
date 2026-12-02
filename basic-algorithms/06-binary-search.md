# Binary Search

**Problem:** Binary Search  
**Difficulty:** Easy  
**Language:** C  
**LeetCode:** https://leetcode.com/problems/binary-search/

## Approach
I used the binary search technique on a sorted array. I checked the middle element and reduced the search range based on whether the target was smaller or larger.

## Complexity
- **Time:** O(log n)
- **Space:** O(1)

## Notes
Tested with the array [-1, 0, 3, 5, 9, 12]. The target 9 returned index 4, while target 2 returned -1. Successfully submitted the solution on LeetCode.