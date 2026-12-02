# Longest Common Prefix

**Problem:** Longest Common Prefix  
**Difficulty:** Easy  
**Language:** C  
**LeetCode:** https://leetcode.com/problems/longest-common-prefix/

## Approach
I compared characters of all strings one by one, starting from the first string. If a character did not match in any string, I stopped and returned the common prefix.

## Complexity
- **Time:** O(n × m), where n is the number of strings and m is the length of the shortest string.
- **Space:** O(1) auxiliary space.

## Notes
Tested with ["flower", "flow", "flight"] (output: "fl") and ["dog", "racecar", "car"] (output: ""). Successfully submitted the solution on LeetCode.  