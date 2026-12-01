# 丑数 III

**日期**: 2026-12-01 | **类型**: Algorithm | **原始分类**: 算法 | **路线图模块**: 13-算法 | **难度**: 中级 | **来源**: LeetCode

**Tags**: 数学, 二分查找, 组合数学, 最大公约数, 数论

## 解答

思路：丑数 III 定义为只能被 a、b、c 整除的正整数，求第 n 个。由于丑数序列随数值增大单调递增，可以二分答案：给定一个数 x，能计算出 [1, x] 内的丑数个数，从而判断第 n 个丑数是偏大还是偏小。

计数使用容斥原理：count(x) = x//a + x//b + x//c - x//lcm(a,b) - x//lcm(a,c) - x//lcm(b,c) + x//lcm(a,b,c)。其中 lcm 通过 gcd（欧几里得算法）计算。二分范围为 [1, n * min(a,b,c)]。

代码框架：
```python
def nthUglyNumber(n, a, b, c):
    def gcd(x, y):
        return x if y == 0 else gcd(y, x % y)
    def lcm(x, y):
        return x * y // gcd(x, y)
    ab, ac, bc = lcm(a, b), lcm(a, c), lcm(b, c)
    abc = lcm(ab, c)
    def count(x):
        return x//a + x//b + x//c - x//ab - x//ac - x//bc + x//abc
    lo, hi = 1, n * min(a, b, c)
    while lo < hi:
        mid = (lo + hi) // 2
        if count(mid) < n:
            lo = mid + 1
        else:
            hi = mid
    return lo
```

常见追问：为什么二分上界取 n*min(a,b,c)（因为最小因子的倍数至少覆盖 n 个）；容斥原理如何推导（奇加偶减）；时间复杂度 O(log(n·min(a,b,c)))；与丑数 I（只含 2,3,5 因子，DP 三指针）和丑数 II（三指针 DP）的区别。

## 核心考点

- 二分查找答案
- 容斥原理
- 最小公倍数与最大公约数
- 单调性判定
- 数论

## 常见追问

> 如果 a、b、c 中存在相同的数或互为倍数关系，容斥计数是否仍然正确，如何优化？

**参考链接**: [https://leetcode.cn/problems/ugly-number-iii/](https://leetcode.cn/problems/ugly-number-iii/)
