# MySQL InnoDB 引擎是如何实现 MVCC 的

**日期**: 2026-12-19 | **类型**: Theory | **原始分类**: 数据库 | **路线图模块**: 14-编程基础 | **难度**: 高级 | **来源**: GitHub

## 解答

MVCC（多版本并发控制）是 InnoDB 在 RC 和 RR 隔离级别下代替传统读锁、实现读写不阻塞的核心机制，主要依赖三个组件：

1. 隐藏列：每行记录有两个隐藏列——trx_id（最近修改该行的事务ID）和 roll_pointer（回滚指针，指向该行的上一个版本，构成版本链）。

2. Undo Log 版本链：每次修改都会把旧版本写入 undo log，通过 roll_pointer 将历史版本串成链表，行的旧版本可被读取。

3. Read View（读视图）：事务执行快照读时生成 Read View，包含：m_ids（生成时活跃事务ID集合）、min_trx_id、max_trx_id、creator_trx_id。判断某个版本是否可见的规则：若 trx_id == creator_trx_id 则可见；若 trx_id < min_trx_id 则可见；若 trx_id >= max_trx_id 则不可见；若在 m_ids 中则不可见，否则可见。不可见就沿版本链找上一个版本继续判断。

RC 与 RR 的区别：RC（读已提交）每次 select 都生成新的 Read View，所以能看到其他已提交事务的最新数据；RR（可重复读）只在第一次快照读时生成 Read View 并复用，因此整个事务内看到的数据一致。

注意：MVCC 只作用于快照读（普通 select），当前读（select ... for update、update、delete）走加锁机制。

常见追问：RR 如何解决幻读（MVCC解决快照读幻读 + 间隙锁解决当前读幻读）；undo log 何时清理（无事务再需要该版本时由 purge 线程回收）。

## 核心考点

- 隐藏列 trx_id 与 roll_pointer
- Undo Log 版本链
- Read View 可见性判断规则
- RC 与 RR 生成 Read View 的时机差异
- 快照读与当前读的区别

## 常见追问

> 在 RR 隔离级别下，事务 A 快照读看不到事务 B 新提交的数据，但如果 A 执行 update 更新了 B 提交的那一行，之后再 select 会看到什么？为什么？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
