# 按组排序项目并满足依赖关系（Sort Items by Groups Respecting Dependencies）

**日期**: 2026-12-03 | **类型**: Algorithm | **原始分类**: 算法 | **路线图模块**: 13-算法 | **难度**: 高级 | **来源**: LeetCode

**Tags**: 深度优先搜索, 广度优先搜索, 图, 拓扑排序, 有向无环图

## 解答

思路：本题是双层拓扑排序。第一层是组间排序，第二层是组内排序。关键在于处理'未分组'的物品（beforeItems 中的组号为 -1）：为每个未分组物品单独分配一个虚拟组，避免依赖关系混乱。步骤：1) 将所有 group 为 -1 的物品分配新的独立组号；2) 建立组间图和组内图两张图，同时统计入度；3) 对组间图做拓扑排序，得到组的合法顺序；4) 对每个组内部做拓扑排序，得到组内物品顺序；5) 按组顺序拼接各组内排序结果。任一拓扑排序检测到环则返回空数组。代码框架：

def sortItems(n, m, group, beforeItems):
    # 1. 未分组物品分配虚拟组
    for i in range(n):
        if group[i] == -1:
            group[i] = m
            m += 1
    # 2. 建图
    item_graph = [[] for _ in range(n)]
    group_graph = [[] for _ in range(m)]
    item_indeg = [0]*n; group_indeg = [0]*m
    for i in range(n):
        for pre in beforeItems[i]:
            item_graph[pre].append(i)
            item_indeg[i] += 1
            if group[pre] != group[i]:
                group_graph[group[pre]].append(group[i])
                group_indeg[group[i]] += 1
    # 3. 拓扑排序函数（BFS，Kahn算法）
    def topo_sort(graph, indeg):
        from collections import deque
        q = deque(i for i in range(len(indeg)) if indeg[i]==0)
        res = []
        while q:
            u = q.popleft(); res.append(u)
            for v in graph[u]:
                indeg[v] -= 1
                if indeg[v]==0: q.append(v)
        return res if len(res)==len(indeg) else []
    # 4. 组间+组内排序并拼接
    group_order = topo_sort(group_graph, group_indeg)
    if not group_order: return []
    group_to_items = defaultdict(list)
    item_order = topo_sort(item_graph, item_indeg)
    if not item_order: return []
    for i in item_order: group_to_items[group[i]].append(i)
    return [x for g in group_order for x in group_to_items[g]]

常见追问：为什么未分组物品必须单独成组？（否则不同未分组物品间的依赖会被错误合并）；拓扑排序如何检测环（入度队列处理不完）；DFS 与 BFS 实现拓扑排序的区别。

## 核心考点

- 拓扑排序
- 双层图建模
- 虚拟组处理未分组节点
- 环检测
- Kahn算法/BFS

## 常见追问

> 如果依赖关系存在环，如何在排序前快速检测并定位环所在的组？

**参考链接**: [https://leetcode.cn/problems/sort-items-by-groups-respecting-dependencies/](https://leetcode.cn/problems/sort-items-by-groups-respecting-dependencies/)
