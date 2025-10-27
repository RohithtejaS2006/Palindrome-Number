# Palindrome-Number
class Solution(object):     def isPalindrome(self, x):         if x &lt; 0:             return False                  # Convert integer to string         s = str(x)                  # Check if the string reads the same backward         return s == s[::-1]
