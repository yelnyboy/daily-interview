# 灯泡开关（Bulb Switcher）

**日期**: 2026-12-24 | **类型**: Algorithm | **原始分类**: 算法 | **路线图模块**: 13-算法 | **难度**: 中级 | **来源**: LeetCode

**Tags**: 脑筋急转弯, 数学

## 解答

思路：n个灯泡初始全灭，第i轮切换所有编号为i倍数的灯泡。最终灯泡k被切换的次数等于k的约数个数。只有约数个数为奇数的灯泡才会保持亮着，而只有完全平方数的约数个数是奇数（约数成对出现，完全平方数有一个自乘的约数）。因此答案就是1到n中完全平方数的个数，即 floor(sqrt(n))。

代码框架（Python）：
```python
class Solution:
    def bulbSwitch(self, n: int) -> int:
        return int(math.isqrt(n))
```
注意用 math.isqrt 避免浮点精度问题，不要用 int(math.sqrt(n))，因为大数时浮点误差可能导致结果偏差。

常见追问点：
1. 为什么约数个数为奇数的数是完全平方数？——因为约数d与n/d配对，只有d*d=n时落单。
2. 如果不能使用sqrt函数，如何求整数平方根？——可用二分查找或牛顿迭代法。
3. 时间复杂度：O(log n)（isqrt内部）或二分的O(log n)，空间O(1)。
4. 变体：如果要求输出哪些灯亮着，则遍历i*i<=n输出i*i。

## 核心考点

- 约数个数奇偶性
- 完全平方数
- 整数平方根
- 浮点精度陷阱
- 脑筋急转弯建模

## 常见追问

> 如果面试官禁止使用sqrt，如何用二分法或牛顿迭代求整数平方根？

**参考链接**: [https://leetcode.cn/problems/bulb-switcher/](https://leetcode.cn/problems/bulb-switcher/)
