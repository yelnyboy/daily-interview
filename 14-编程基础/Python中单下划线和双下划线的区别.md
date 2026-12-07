# Python中单下划线和双下划线的区别

**日期**: 2026-12-07 | **类型**: Theory | **原始分类**: Python基础 | **路线图模块**: 14-编程基础 | **难度**: 初级 | **来源**: GitHub

## 解答

Python中下划线有多种语义，需分点说明：
1. 单前导下划线 _var：约定俗成的“内部使用”标记，表示该属性或函数是模块/类的私有实现，仅是惯例，解释器不会强制阻止外部访问。
2. 单末尾下划线 var_：用于避免与Python关键字冲突，如 class_、list_，纯粹是命名规避手段。
3. 双前导下划线 __var：触发名称修饰（name mangling），解释器会将其改写为 _ClassName__var，主要用于避免子类中的命名冲突，实现伪私有属性。
4. 双前后下划线 __var__（dunder）：保留给Python特殊方法/魔法方法，如 __init__、__len__、__call__，用户不应自创此类命名。
5. 单独的下划线 _：在交互式解释器中表示上一个表达式的结果；在循环或解包中作为“丢弃变量”，如 for _ in range(10)、a, _ = (1, 2)。
常见追问点：name mangling的具体规则及如何访问 __var（obj._ClassName__var）；为什么说Python的私有是“君子协定”；__slots__、__dict__ 等常见魔法方法的作用。

## 核心考点

- 名称修饰 name mangling
- 私有属性约定
- 魔法方法/dunder
- 丢弃变量
- 关键字冲突规避

## 常见追问

> 双下划线属性的名称修饰机制是如何实现的，子类中如何正确访问或覆盖父类的 __var 属性？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
