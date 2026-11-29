# 受限的好友请求（Process Restricted Friend Requests）

**日期**: 2026-11-29 | **类型**: Algorithm | **原始分类**: 算法 | **路线图模块**: 13-算法 | **难度**: 高级 | **来源**: LeetCode

**Tags**: 并查集, 图

## 解答

思路：使用并查集（Union-Find）维护当前的好友关系。对每个请求 [u, v]，需要检查：如果合并 u 和 v 所在的连通分量，是否会违反任何一条限制 [a, b]（即 a 和 b 不能在同一个分量中）。具体做法：对每个请求，遍历所有限制条件，若 find(u) 与 find(a) 同组且 find(v) 与 find(b) 同组（或对称情况），则该请求被拒绝；否则执行 union(u, v) 并批准。为提高效率，find 使用路径压缩，union 使用按秩合并。时间复杂度约为 O(R × E × α(n))，其中 R 为请求数、E 为限制数。代码框架：

class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]
            x = self.parent[x]
        return x
    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra != rb:
            self.parent[ra] = rb

def friendRequests(n, restrictions, requests):
    dsu = DSU(n)
    res = []
    for u, v in requests:
        ru, rv = dsu.find(u), dsu.find(v)
        ok = True
        for a, b in restrictions:
            if {dsu.find(a), dsu.find(b)} == {ru, rv}:
                ok = False
                break
        if ok:
            dsu.union(u, v)
        res.append(ok)
    return res

常见追问：并查集路径压缩与按秩合并的复杂度；为什么不能预先处理限制条件；请求是动态的，每次需实时检查。

## 核心考点

- 并查集
- 路径压缩
- 按秩合并
- 连通分量判断
- 动态查询

## 常见追问

> 如果限制条件数量极大，如何优化每个请求的检查效率？

**参考链接**: [https://leetcode.cn/problems/process-restricted-friend-requests/](https://leetcode.cn/problems/process-restricted-friend-requests/)
