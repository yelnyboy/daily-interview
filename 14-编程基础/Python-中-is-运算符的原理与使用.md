# Python 中 is 运算符的原理与使用

**日期**: 2026-11-30 | **类型**: Theory | **原始分类**: Python基础 | **路线图模块**: 14-编程基础 | **难度**: 初级 | **来源**: GitHub

## 解答

核心概念：is 判断的是两个变量是否引用同一个对象（即 id 是否相同，本质是比较内存地址），而 == 判断的是两个对象的值是否相等（调用 __eq__ 方法）。

要点分述：
1. is 比较身份（identity），== 比较相等性（equality），这是二者最根本的区别。
2. 小整数缓存：CPython 中 [-5, 256] 范围内的整数是缓存的单例对象，所以 a = 256; b = 256; a is b 为 True，但 257 时结果不可靠（取决于实现）。
3. 字符串驻留（interning）：短字符串或标识符样式的字符串可能被驻留共享，导致 is 判断碰巧为 True，但这属于实现细节，不应依赖。
4. is 的正确使用场景：与 None、True、False 等单例比较，如 if x is None，这是 PEP 8 推荐的写法。
5. 常见陷阱：在 if x == True 和 if x is True 之间，前者会匹配 truthy 值的自定义 __eq__，后者要求严格是 bool 的 True。

常见追问：为什么判断 None 要用 is 而不是 ==？因为 None 是单例，且某些对象可能重载 __eq__ 导致行为异常，is 更安全高效；另外 is 不能被重载，语义绝对可靠。

## 核心考点

- 身份 vs 相等
- id/内存地址
- 小整数缓存
- 字符串驻留
- None 判断用 is

## 常见追问

> 为什么 PEP 8 推荐用 is 而不是 == 来判断 None？is 运算符能否被重载？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
