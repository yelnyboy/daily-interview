# 灯泡开关 II（Bulb Switcher II）

**日期**: 2026-12-25 | **类型**: Algorithm | **原始分类**: 算法 | **路线图模块**: 13-算法 | **难度**: 中级 | **来源**: LeetCode

**Tags**: 位运算, 深度优先搜索, 广度优先搜索, 数学

## 解答

思路：n个灯泡，可执行4种操作：翻转全部、翻转偶数位、翻转奇数位、翻转3k+1位，按m次后求不同状态数。关键洞察是操作顺序无关且同一操作执行两次等于没执行，因此本质是求4种操作子集在m次内可达的状态数。当n>=3时，前3个灯泡的状态组合决定了整个序列（操作4与操作1、2、3存在依赖），状态空间最多8种。分类讨论：m==0时只有1种；n==1时灯泡只有开/关2种（m>=1）；n==2时m==1有3种，m>=2有4种；n>=3时m==1有4种，m==2有7种，m>=3有8种。也可用BFS对前3个灯泡的状态做搜索验证。代码框架：

class Solution:
    def flipLights(self, n: int, m: int) -> int:
        n = min(n, 3)
        if m == 0: return 1
        if n == 1: return 2
        if n == 2: return 3 if m == 1 else 4
        if m == 1: return 4
        if m == 2: return 7
        return 8

常见追问：为什么只需考虑前3个灯泡？为什么m>=3后结果不再增加？如何用BFS/DFS暴力验证？

## 核心考点

- 状态压缩与去重
- 操作可交换性与幂等性
- 分类讨论数学规律
- BFS状态搜索验证
- 边界条件处理（n、m较小的情况）

## 常见追问

> 如果操作次数m很大或灯泡数n很大，如何避免暴力搜索并证明状态数上限是8？

**参考链接**: [https://leetcode.cn/problems/bulb-switcher-ii/](https://leetcode.cn/problems/bulb-switcher-ii/)
