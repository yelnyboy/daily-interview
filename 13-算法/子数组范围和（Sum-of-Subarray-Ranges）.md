# 子数组范围和（Sum of Subarray Ranges）

**日期**: 2026-12-20 | **类型**: Algorithm | **原始分类**: 算法 | **路线图模块**: 13-算法 | **难度**: 中级 | **来源**: LeetCode

**Tags**: 栈, 数组, 单调栈

## 解答

思路：题目要求所有子数组的（最大值-最小值）之和。暴力法是枚举所有子数组并维护max/min，时间复杂度O(n²)。更优解法是贡献法+单调栈：分别计算每个元素作为最大值和作为最小值时对答案的贡献。对于'作为最大值的贡献'，用单调递减栈找到每个元素左边第一个大于等于它的位置left和右边第一个大于它的位置right，则该元素作为最大值的子数组个数为(i-left)*(right-i)，贡献为nums[i]*该数量；'作为最小值'同理用单调递减/递增栈处理。最终答案=Σ(作为max的贡献)-Σ(作为min的贡献)。注意处理相等元素时避免重复计数，一侧取'>='另一侧取'>'即可。时间复杂度O(n)，空间O(n)。代码框架：
def subArrayRanges(nums):
    def sum_contrib(cmp):
        n = len(nums); stack = []; res = 0
        for i in range(n + 1):
            while stack and (i == n or cmp(nums[stack[-1]], nums[i])):
                j = stack.pop()
                left = stack[-1] if stack else -1
                res += nums[j] * (j - left) * (i - j)
            stack.append(i)
        return res
    return sum_contrib(lambda a, b: a < b) - sum_contrib(lambda a, b: a > b)
常见追问：为什么相等元素要一侧取等号？能否用两次遍历分别求max和min贡献？

## 核心考点

- 单调栈
- 贡献法
- 子数组计数
- 边界去重处理
- 时间复杂度优化O(n²)到O(n)

## 常见追问

> 如果改成求所有子数组最大值之和（LeetCode 907），如何修改这个解法？

**参考链接**: [https://leetcode.cn/problems/sum-of-subarray-ranges/](https://leetcode.cn/problems/sum-of-subarray-ranges/)
