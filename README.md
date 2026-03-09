# Contains Duplicate (Java)

## Problem
Given an integer array `nums`, return `true` if any value appears more than once in the array. Otherwise, return `false`.

## Example 1
Input:
nums = [1, 2, 3, 3]

Output:
true

Explanation:
The number `3` appears more than once in the array.

## Example 2
Input:
nums = [1, 2, 3, 4]

Output:
false

Explanation:
All elements in the array are unique.

## Approach
This solution uses a `HashSet` to detect duplicate elements.

1. Create an empty `HashSet`.
2. Traverse the array using a loop.
3. For each element:
   - Check if it already exists in the set.
   - If it exists, return `true` because a duplicate is found.
   - Otherwise, add the element to the set.
4. If the loop completes without finding duplicates, return `false`.

## Time Complexity
**O(n)** – The array is traversed once.

## Space Complexity
**O(n)** – Extra space is used for the `HashSet`.

## Language Used
Java
