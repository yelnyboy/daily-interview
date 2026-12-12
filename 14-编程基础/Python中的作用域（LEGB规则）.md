# Python中的作用域（LEGB规则）

**日期**: 2026-12-12 | **类型**: Theory | **原始分类**: Python基础 | **路线图模块**: 14-编程基础 | **难度**: 初级 | **来源**: GitHub

## 解答

Python 作用域采用 LEGB 规则，按顺序查找名称：
1. Local（局部）：函数内部定义的变量，仅在函数执行期间存在。
2. Enclosing（闭包外层）：外层函数的作用域，常见于嵌套函数和闭包场景。
3. Global（全局）：模块级别定义的变量。
4. Built-in（内置）：Python 内置名称，如 len、print、range。
查找顺序为 L→E→G→B，找到即停止。关键点：
- 函数内读取全局变量无需声明，但若要修改（重新绑定）全局变量，必须使用 global 关键字。
- 嵌套函数中修改外层函数（非全局）变量，需使用 nonlocal 关键字。
- Python 的作用域在编译期确定（静态作用域），但名称绑定发生在运行期；函数内任何地方出现赋值语句，该变量在整个函数内被视为局部变量，这就是为什么赋值前访问会报 UnboundLocalError。
- 闭包：内层函数引用外层函数的变量，外层函数返回后这些变量仍被闭包持有（延迟绑定特性，经典循环闭包陷阱）。
- Python 只有函数、类、模块会创建作用域，if/for/while 等代码块不创建新作用域，这一点与 Java/C++ 不同。
常见追问点：global 与 nonlocal 的区别；经典的循环中创建 lambda 闭包输出相同值的问题及解决方法（默认参数或 functools.partial）；使用 globals() 和 locals() 查看命名空间。

## 核心考点

- LEGB查找顺序
- global关键字
- nonlocal关键字
- 闭包与延迟绑定
- UnboundLocalError

## 常见追问

> 为什么在循环中创建的多个 lambda 闭包引用同一个变量时会得到相同结果，如何避免？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
