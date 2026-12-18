# leetcode
1. Jewels and Stones
class Solution(object):
    def numJewelsInStones(self, jewels, stones):
        count=0
        for i in stones:
            if i in jewels:
                count+=1
        return count
   
2. Contains Duplicate
class Solution:
    def containsDuplicate(self, nums):
        if len(nums) != len(set(nums)):
            return True
        else:
            return False

3. Intersection of Two Arrays
class Solution(object):
    def intersection(self, nums1, nums2):
        return list(set(nums1)&set(nums2))

4. Check if the Sentence Is Pangram
class Solution:
    def checkIfPangram(self, sentence):
        return len(set(sentence)) == 26
   
6. Single Number
class Solution:
    def missingNumber(self, nums):
        n = len(nums)
        total = n * (n + 1) // 2
        return total - sum(nums)

7. Find All Numbers Disappeared in an Array
