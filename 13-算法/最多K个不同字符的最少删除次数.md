# 最多K个不同字符的最少删除次数

**日期**: 2026-12-22 | **类型**: Algorithm | **原始分类**: 算法 | **路线图模块**: 13-算法 | **难度**: 初级 | **来源**: LeetCode

**Tags**: 贪心, 哈希表, 字符串, 计数, 排序

## 解答

思路：贪心 + 哈希计数。统计字符串中每个字符的出现次数，若不同字符种类数不超过K，直接返回0。若超过K，则应保留出现次数最多的K种字符，删除其余字符的全部出现。因为删除一个字符只能减少该字符的计数，要让种类数减少1必须把某一种字符全部删光，所以贪心策略是：按出现次数从小到大删除，直到剩余种类数不超过K，这样总删除次数最少。代码框架（Python）：

def minDeletions(s, k):
    from collections import Counter
    cnt = Counter(s)
    if len(cnt) <= k:
        return 0
    freqs = sorted(cnt.values())
    remove = len(cnt) - k
    return sum(freqs[:remove])

时间复杂度O(n + m log m)，m为字符集大小（如26个小写字母时排序近似常数）；空间复杂度O(m)。常见追问：为什么贪心正确（交换论证：删除次数少的种类换成次数多的不会更优）；如果要求删除后子串连续性如何变化；k=0的边界情况（答案为len(s)）。

## 核心考点

- 贪心策略
- 哈希表计数
- 排序
- 字符串处理
- 边界条件

## 常见追问

> 证明为什么每次删除出现次数最少的字符是最优解？

**参考链接**: [https://leetcode.cn/problems/minimum-deletions-for-at-most-k-distinct-characters/](https://leetcode.cn/problems/minimum-deletions-for-at-most-k-distinct-characters/)
