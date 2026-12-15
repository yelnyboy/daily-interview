# Python 的 List 详解

**日期**: 2026-12-15 | **类型**: Theory | **原始分类**: Python基础 | **路线图模块**: 14-编程基础 | **难度**: 初级 | **来源**: GitHub

## 解答

Python 的 List（列表）是最常用的内置数据结构之一，面试常考其底层实现与特性：

1. 定义：List 是有序、可变的容器，可存储任意类型的元素，支持异构存储（如 [1, 'a', True]）。
2. 底层实现：List 基于动态数组实现，通过 PyObject** 指针数组存储元素引用，支持 O(1) 随机访问。
3. 动态扩容：当容量不足时，Python 会按约 1.125 倍（CPython 中为 newsize + newsize >> 3 + 6）的策略扩容并重新分配内存，因此 append 均摊时间复杂度为 O(1)。
4. 常用操作复杂度：append/pop 尾部操作 O(1)；insert(0, x)/pop(0) 头部操作 O(n)；in 查找 O(n)；切片产生浅拷贝。
5. 常见陷阱：乘法复制嵌套列表 [[0]*3]*3 会产生三个对同一内层列表的引用；浅拷贝 copy() 与深拷贝 deepcopy() 的区别；遍历时修改列表导致跳过元素。
6. 与其他结构对比：需要频繁头部插入删除时用 collections.deque；需要哈希查找时用 set/dict；需要不可变序列时用 tuple。

常见追问：list 与 tuple 的区别？list 的内存开销为什么比 array 模块大？如何实现一个线程安全的 list 操作？

## 核心考点

- 动态数组底层实现
- 扩容机制
- 操作时间复杂度
- 浅拷贝与深拷贝
- 与tuple/deque对比

## 常见追问

> 为什么 list 的 insert(0, x) 是 O(n)，有什么替代方案？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
