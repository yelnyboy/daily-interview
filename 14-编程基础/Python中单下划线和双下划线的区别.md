# Python中单下划线和双下划线的区别

**日期**: 2026-12-29 | **类型**: Theory | **原始分类**: Python基础 | **路线图模块**: 14-编程基础 | **难度**: 初级 | **来源**: GitHub

## 解答

Python中下划线有多种约定和机制，需分点说明：1. 单前导下划线 _var：仅是一种命名约定，表示"内部使用/私有"，Python不会强制阻止外部访问，但 from module import * 不会导入以单下划线开头的名称；2. 单尾随下划线 var_：用于避免与Python关键字冲突，如 class_、list_；3. 双前导下划线 __var：触发名称修饰（name mangling），解释器将其改写为 _ClassName__var，主要用于避免子类中的命名冲突，实现弱私有；4. 双前导加双尾随 __var__：Python的魔术方法/魔法属性（dunder），如 __init__、__len__，由解释器或内置协议调用，开发者不应自创此类名称；5. 单独的下划线 _：在交互式解释器中表示上一个表达式的结果，在循环或解包中作为"丢弃变量"使用，如 for _ in range(10)、a, _, b = (1, 2, 3)。需要注意：双下划线不是真正的访问控制，仍可通过 obj._ClassName__var 访问，Python的哲学是"we are all consenting adults"。常见追问：__var在继承中如何表现？子类定义同名属性不会覆盖父类的，因为mangling后的名字不同，这正是其设计目的。

## 核心考点

- 名称修饰
- 命名约定
- 魔术方法
- 导入机制
- 丢弃变量

## 常见追问

> 双下划线的名称修饰在多继承场景下会产生什么效果？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
