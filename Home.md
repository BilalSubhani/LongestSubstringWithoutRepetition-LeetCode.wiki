# Welcome to the LongestSubstringWithoutRepetition-LeetCode wiki!

## Problem Statement

Given a string s, find the length of the longest substring without repeating characters. 

### Example 1:

Input: s = "abcabcbb"  <br>
Output: 3  <br>
Explanation: The answer is "abc", with the length of 3.

### Example 2:

Input: s = "pwwkew"  <br>
Output: 3  <br>
Explanation: The answer is "wke", with the length of 3.  <br>
Notice that the answer must be a substring, "pwke" is a subsequence and not a substring.

### Constraints:

0 <= s.length <= 5 * 104 <br>
s consists of English letters, digits, symbols and spaces. 

### Possible Solution

1. Using Two Pointers (Sliding Window): Iterate through the string with two pointers, expanding the window until a repeating character is found, then move the start pointer until the repeating character is no longer in the window, keeping track of the maximum length of the window.

2. Using Hash Map: Iterate through the string, maintaining a hash map to store the most recent index of each character encountered, adjusting the window boundaries dynamically to ensure no repeating characters, and keeping track of the maximum length of the window. 

### Output

![image](https://github.com/BilalSubhani/LongestSubstringWithoutRepetition-LeetCode/assets/139504369/722243af-8d3f-4516-8d62-0f8ce6b1d342)

### Run-Time

![image](https://github.com/BilalSubhani/LongestSubstringWithoutRepetition-LeetCode/assets/139504369/f3ee6726-e61c-4d20-b726-e49900dc3693)

