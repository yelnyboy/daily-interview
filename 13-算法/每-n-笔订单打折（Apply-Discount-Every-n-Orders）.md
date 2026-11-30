# 每 n 笔订单打折（Apply Discount Every n Orders）

**日期**: 2026-11-30 | **类型**: Algorithm | **原始分类**: 算法 | **路线图模块**: 13-算法 | **难度**: 中级 | **来源**: LeetCode

**Tags**: 设计, 数组, 哈希表

## 解答

思路：这是一道设计类模拟题。需要实现 Cashier 类：初始化时记录折扣率 discount、间隔 n、商品价格表 prices；维护一个计数器 count 记录当前是第几位顾客。每次 getBill(product, amount) 时先累加总价 total = Σ price[i] * amount[i]，然后 count 加 1；若 count 是 n 的倍数，则对 total 应用折扣（total = total * (100 - discount) / 100），并将 count 重置为 0。用哈希表存储商品 id 到价格的映射，查询 O(1)。注意浮点问题：题目保证结果精确到小数点后两位，Python 直接用浮点除法即可，Java 可用 double 或先乘后除避免精度损失。整体每次结算时间复杂度 O(k)，k 为购买的商品种类数。

代码框架（Python）：
class Cashier:
    def __init__(self, n, discount, products, prices):
        self.n = n
        self.discount = discount
        self.price = dict(zip(products, prices))
        self.count = 0

    def getBill(self, product, amount):
        total = sum(self.price[p] * a for p, a in zip(product, amount))
        self.count += 1
        if self.count == self.n:
            self.count = 0
            total = total * (100 - self.discount) / 100
        return total

常见追问：如何处理精度问题（先乘后除、使用 Decimal）；如果要求并发安全如何改造（加锁或用原子计数器）；如果折扣规则更复杂（如满减、阶梯折扣）如何扩展设计。

## 核心考点

- 哈希表存价格
- 计数器取模判断
- 浮点精度处理
- 设计类模拟
- O(1)查询

## 常见追问

> 如果多个线程同时调用 getBill，如何保证第 n 位顾客的折扣判断不出错？

**参考链接**: [https://leetcode.cn/problems/apply-discount-every-n-orders/](https://leetcode.cn/problems/apply-discount-every-n-orders/)
