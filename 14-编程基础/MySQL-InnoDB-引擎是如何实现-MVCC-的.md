# MySQL InnoDB 引擎是如何实现 MVCC 的

**日期**: 2026-12-06 | **类型**: Theory | **原始分类**: 数据库 | **路线图模块**: 14-编程基础 | **难度**: 中级 | **来源**: GitHub

## 解答

InnoDB 的 MVCC（多版本并发控制）通过以下机制实现：

1) 隐藏字段：每行记录包含 DB_TRX_ID（最近修改事务 ID）、DB_ROLL_PTR（回滚指针，指向 undo log 中的上一版本）、DB_ROW_ID（隐藏主键）。

2) undo log 版本链：每次修改都会把旧版本写入 undo log，通过 roll_pointer 串成版本链，构成行的多个历史版本。

3) Read View（读视图）：事务执行快照读时生成 Read View，包含 m_ids（活跃事务集合）、min_trx_id、max_trx_id、creator_trx_id 等信息。

4) 可见性判断规则：沿版本链从新到旧遍历，若某版本的 trx_id 等于 creator_trx_id 则可见；若小于 min_trx_id 可见；若大于等于 max_trx_id 不可见；若在 m_ids 中（还未提交）不可见，否则可见。

5) 隔离级别差异：RC（读已提交）每次 select 都生成新 Read View，所以能看到已提交的最新数据；RR（可重复读）只在第一次快照读时生成 Read View 并复用，保证可重复读。

6) 快照读 vs 当前读：普通 select 是快照读走 MVCC；select ... for update、update、delete 是当前读，读最新版本并加锁。

常见追问：RR 级别如何解决幻读（MVCC 解决快照读幻读，间隙锁解决当前读幻读）；Read View 的可见性算法细节；undo log 何时清理。

## 核心考点

- 隐藏字段 DB_TRX_ID / DB_ROLL_PTR
- undo log 版本链
- Read View 可见性判断
- RC 与 RR 生成 Read View 时机差异
- 快照读与当前读

## 常见追问

> 在可重复读隔离级别下，MVCC 如何配合间隙锁来解决幻读问题？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
