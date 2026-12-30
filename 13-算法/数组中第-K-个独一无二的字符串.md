# 数组中第 K 个独一无二的字符串

**日期**: 2026-12-30 | **类型**: Algorithm | **原始分类**: 算法 | **路线图模块**: 13-算法 | **难度**: 初级 | **来源**: LeetCode

**Tags**: 数组, 哈希表, 字符串, 计数

## 解答

思路：
1. 题目要求找出数组中所有只出现一次的字符串（即"独一无二"的字符串），按原顺序返回第 k 个。
2. 核心是两次遍历：第一次用哈希表统计每个字符串的出现次数；第二次按原数组顺序遍历，跳过出现次数大于1的字符串，对只出现一次的字符串计数，计数到 k 时返回。
3. 若遍历结束仍未找到第 k 个，返回空字符串 ""。

代码框架（Python）：
def kthDistinct(arr, k):
    from collections import Counter
    cnt = Counter(arr)
    for s in arr:
        if cnt[s] == 1:
            k -= 1
            if k == 0:
                return s
    return ""

复杂度分析：时间复杂度 O(n·L)，其中 n 是数组长度，L 是字符串平均长度（哈希计算需要遍历字符串）；空间复杂度 O(n·L) 存储哈希表。

常见追问点：
1. 为什么用 Counter 而不是 list.count()？——list.count() 每次调用是 O(n)，整体会退化为 O(n²)。
2. 如果数组非常大且字符串很长，如何优化哈希开销？——可以考虑字符串哈希（如滚动哈希）或先比较长度再比较内容。
3. 如果要求第 k 个出现恰好 m 次的字符串，如何扩展？——只需把判断条件改为 cnt[s] == m。

## 核心考点

- 哈希表计数
- 两次遍历
- Counter 的使用
- 时间复杂度分析
- 保持原始顺序

## 常见追问

> 如果不用哈希表，还有什么方法可以统计出现次数，各有什么优缺点？

**参考链接**: [https://leetcode.cn/problems/kth-distinct-string-in-an-array/](https://leetcode.cn/problems/kth-distinct-string-in-an-array/)
