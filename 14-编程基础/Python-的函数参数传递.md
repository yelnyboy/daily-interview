# Python 的函数参数传递

**日期**: 2026-11-29 | **类型**: Theory | **原始分类**: Python基础 | **路线图模块**: 14-编程基础 | **难度**: 初级 | **来源**: GitHub

## 解答

核心结论：Python 中一切传递都是“传对象引用”（pass by object reference），也常被称为“传共享”（call by sharing）。要点：
1. 变量是名字绑定到对象的引用，函数传参传递的是引用的副本，不复制对象本身。
2. 不可变对象（int、str、tuple）：函数内重新赋值只改变局部名字的绑定，不影响外部变量。
3. 可变对象（list、dict、set）：函数内原地修改（如 append、更新键值）会影响外部对象。
4. 默认参数陷阱：默认值在函数定义时只求值一次，可变默认值（如 def f(a, lst=[])）会在多次调用间共享同一列表。
5. 参数类型顺序：位置参数、默认参数、*args、关键字参数、**kwargs。
示例：
def f(x, lst=[]):
    lst.append(x)
    return lst
f(1); f(2)  # 返回 [1, 2]，而非 [2]
正确写法：def f(x, lst=None): lst = lst if lst is not None else []。
常见追问：为什么修改 list 会影响外部而重新赋值不会；如何避免默认参数共享；is 与 == 的区别。

## 核心考点

- 传对象引用
- 可变与不可变对象
- 默认参数求值时机
- 可变默认值陷阱
- 参数类型顺序

## 常见追问

> 为什么 Python 不支持真正的函数重载，如何用默认参数或 functools.singledispatch 模拟？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
