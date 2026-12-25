# Python的is关键字

**日期**: 2026-12-25 | **类型**: Theory | **原始分类**: Python基础 | **路线图模块**: 14-编程基础 | **难度**: 初级 | **来源**: GitHub

## 解答

is是Python中的身份运算符，用于判断两个变量是否引用同一个对象（即id()相同），而==调用__eq__方法比较值是否相等。要点如下：
1. is比较对象身份（内存地址），==比较对象的值。
2. 判断变量是否为None必须用 is None，因为None是全局单例，且自定义类可能重载__eq__导致==行为异常。
3. CPython对小整数（-5到256）和短字符串有缓存/驻留机制，所以 a is b 可能为True，但这属于实现细节，不应依赖。
4. is not 是合法写法，等价于 not (a is b)，推荐写 is not 而非 not ... is。
5. is运算的性能比==更高（只需比较指针），但仅用于单例判断（None、True、False、哨兵对象）和身份判断场景。
常见陷阱：a = 1000; b = 1000; a is b 在交互式环境可能为False（不同对象），而 a = 256; b = 256 时为True，面试常以此考察对解释器缓存机制的理解。示例：

x = [1, 2]; y = [1, 2]
x == y  # True
x is y  # False

常见追问：为什么比较None要用is？字符串驻留在什么情况下生效？

## 核心考点

- is与==的区别
- None判断规范（is None）
- 小整数缓存机制
- 字符串驻留（intern）
- 对象身份与id()

## 常见追问

> 为什么自定义类中重载__eq__后，用==判断None可能出现意外结果？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
