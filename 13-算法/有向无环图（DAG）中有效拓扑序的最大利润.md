# 有向无环图（DAG）中有效拓扑序的最大利润

**日期**: 2026-12-29 | **类型**: Algorithm | **原始分类**: 算法 | **路线图模块**: 13-算法 | **难度**: 高级 | **来源**: LeetCode

**Tags**: 位运算, 图, 拓扑排序, 数组, 动态规划

## 解答

思路：DAG中节点的有效拓扑序需满足所有前驱节点排在后继节点之前。本题通常要求在满足拓扑约束下选择一个子集并按拓扑序处理，最大化利润。由于节点数较小（位掩码标签提示n≤20左右），采用状态压缩动态规划：用二进制掩码mask表示已选入当前拓扑序的节点集合。状态定义：dp[mask]表示已放置集合为mask时的最大利润。转移：对每个不在mask中的节点u，若u的所有前驱都已在mask中（即 (pred[u] & mask) == pred[u]），则可将其加入，转移为 dp[mask | (1<<u)] = max(dp[mask | (1<<u)], dp[mask] + profit(u, mask))，其中profit根据题意计算（可能与位置或已选集合相关）。初始dp[0]=0，答案为所有状态的max。时间复杂度O(2^n * n)。代码框架：
```python
def maxProfit(n, edges, profit):
    pred = [0]*n
    for u, v in edges:
        pred[v] |= (1 << u)
    dp = [float('-inf')]*(1 << n)
    dp[0] = 0
    ans = 0
    for mask in range(1 << n):
        if dp[mask] == float('-inf'): continue
        ans = max(ans, dp[mask])
        for u in range(n):
            if not (mask >> u) & 1 and (pred[u] & mask) == pred[u]:
                dp[mask | (1 << u)] = max(dp[mask | (1 << u)], dp[mask] + profit(u, mask))
    return ans
```
常见追问：如何判断节点可加入（前驱全覆盖检查）？为什么不能直接用Kahn算法贪心？贪心在利润与顺序相关时会失效，而状压DP枚举所有合法序。若n较大（>25）如何优化？可考虑按层DP或记忆化搜索剪枝。

## 核心考点

- 拓扑排序
- 状态压缩动态规划
- 位掩码表示集合
- 前驱约束检查
- DAG性质

## 常见追问

> 如果节点数达到10^5，状压DP不可行，该如何设计算法？

**参考链接**: [https://leetcode.cn/problems/maximum-profit-from-valid-topological-order-in-dag/](https://leetcode.cn/problems/maximum-profit-from-valid-topological-order-in-dag/)
