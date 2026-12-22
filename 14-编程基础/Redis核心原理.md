# Redis核心原理

**日期**: 2026-12-22 | **类型**: Theory | **原始分类**: 中间件 | **路线图模块**: 14-编程基础 | **难度**: 中级 | **来源**: GitHub

## 解答

Redis原理可从以下几个层面回答：1. 数据结构层面：Redis底层使用SDS（简单动态字符串）而非C字符串，支持O(1)获取长度、二进制安全、预分配减少内存重分配；小数据使用ziplist/listpack编码，元素多时转为skiplist跳表（zset）或哈希表。2. 线程模型：Redis核心是单线程处理命令（6.0后引入多线程IO仅用于读写网络数据），命令执行串行化，避免了锁竞争，这也是它快的原因之一。3. 高性能原因：纯内存操作 + IO多路复用（epoll）事件驱动 + 高效数据结构 + 单线程避免上下文切换。4. 持久化：RDB定时快照（fork子进程写盘）与AOF追加日志（appendfsync策略：always/everysec/no），4.0后支持混合持久化。5. 过期与内存淘汰：惰性删除+定期删除清理过期键，内存不足时按LRU/LFU/random等策略淘汰。常见追问：跳表与红黑树对比；AOF重写机制；为什么不用多线程处理命令；缓存穿透/击穿/雪崩的解决方案。

## 核心考点

- SDS与底层数据结构
- 单线程模型与IO多路复用
- RDB/AOF持久化
- 过期删除与内存淘汰策略
- 高性能原因

## 常见追问

> Redis 6.0引入多线程IO后，为什么命令执行仍然是单线程？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
