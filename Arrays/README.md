
# Array Problems in Java

This folder contains solutions to common array problems using Java.

## 1. Two Sum

**Problem:** Given an array of integers and a target, return the indices of two numbers whose sum equals the target.

### Example

Input:
- nums = [2, 7, 11, 15]
- target = 9

Output:
- [0, 1]

Explanation:
- nums[0] + nums[1] = 2 + 7 = 9

### Approach
- Use a HashMap to store previously visited numbers and their indices.
- Calculate the complement (`target - nums[i]`).
- If the complement exists in the map, return both indices.
- Otherwise, store the current number and its index.

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(n)

### Java Solution
See [TwoSum.java](TwoSum.java).
