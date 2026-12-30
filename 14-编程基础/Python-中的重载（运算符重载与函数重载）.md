# Python 中的重载（运算符重载与函数重载）

**日期**: 2026-12-30 | **类型**: Theory | **原始分类**: Python基础 | **路线图模块**: 14-编程基础 | **难度**: 中级 | **来源**: GitHub

## 解答

理论解答：
1. Python 不支持传统意义上的函数重载（同名函数后者覆盖前者），因为函数名只是绑定到对象的引用，后定义的会覆盖先定义的。
2. Python 通过默认参数、*args/**kwargs、类型判断（isinstance）等方式模拟函数重载的灵活性。
3. Python 3.4+ 提供 functools.singledispatch 装饰器，可根据第一个参数的类型注册不同的实现，实现单分派重载。
4. Python 真正原生支持的是运算符重载，通过实现特殊方法（魔术方法）完成，如 __add__、__sub__、__eq__、__lt__、__len__、__getitem__ 等。
5. 运算符重载示例：自定义类实现 __add__ 后，对象之间可以使用 + 号；实现 __eq__ 和 __lt__ 后可支持比较和排序。
6. 反向运算符方法（如 __radd__）在左操作数不支持时被调用，用于处理不同类型间的混合运算。

代码示例：
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

常见追问点：
1. __new__ 和 __init__ 的区别？
2. 为什么 Python 不设计静态类型式的函数重载？——动态类型 + 鸭子类型哲学，参数类型在运行时确定。
3. __str__ 与 __repr__ 的区别？
4. 如何让自定义类支持 with 语句？——实现 __enter__ 和 __exit__。

## 核心考点

- 魔术方法（特殊方法）
- 运算符重载
- functools.singledispatch
- 反向运算符 __radd__
- Python 无原生函数重载

## 常见追问

> 请解释 __getattr__ 和 __getattribute__ 的区别及调用时机？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
